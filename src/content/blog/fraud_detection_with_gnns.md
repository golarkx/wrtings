---
title: "Graph Neural Networks & Fraud Detection"
description: "Graph Neural Networks vs. Ensemble Tree-Based Models in Real-Time Payment Fraud Detection"
pubDate: 2026-11-30
tags: ["GNN", "XGBoost", "Fraud Detection", "infrastructure", "benchmark", "ONNX", "Triton"]

---

Below is a graph built from 590K payment transactions. The red clusters are fraud. It makes a nice visual case for GNNs. In production, though, the real constraint is the **authorization SLA**: a card payment has to be approved or declined at the checkout terminal in **under 100ms**, end to end. Fraud scoring gets a small slice of that budget. That is where decision tree ensembles like XGBoost shine. At inference time they reduce to a sequence of boolean comparisons that runs in microseconds on a plain CPU. GNNs can uncover fraud rings that tabular models miss, but multi-hop inference doesn't fit on the critical path.

| ![](./media/gnn.png) | Nodes are linked by a dozen or so features such as transaction amount, product type, merchant location, issuer, payment processor, addresses linked to the consumer, email domain, and date and time. |
| --- | --- |

## Setup

- **Dataset:** IEEE-CIS Fraud Detection ( https://www.kaggle.com/competitions/ieee-fraud-detection ), with 590,540 transactions and 393 features. Only **3.50%** are fraud.
- **Metric:** PR-AUC. A model that predicts "not fraud" for everything scores 96.5% accuracy, and ROC-AUC barely moves when false positives pile up ( Saito and Rehmsmeier, 2015 ). In production every false positive is a declined legitimate customer, so precision matters.
- **Models:** Random Forest (200 trees, depth 12), XGBoost (300 rounds, depth 8, lr 0.1), and a 2-layer GCN used as an embedding extractor for XGBoost.
- **Hardware:** a single consumer CPU, with no GPU.
- **Code:** https://github.com/golark/gnn_vs_xgboost

## Results

| Model | PR-AUC | ROC-AUC | Recall | Precision | Train time | Inference / txn |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Random Forest | 0.5645 | 0.9115 | 0.77 | 0.21 | 42.4s | ~11.7 µs |
| XGBoost | **0.7582** | **0.9608** | **0.83** | **0.39** | **10.0s** | **~3.5 µs** |
| GNN (GCN) alone* | 0.0207 | 0.6624 | — | — | 4.6s (80 epochs) | ~10–100 ms |
| GNN + XGBoost* | 0.2529 | 0.7434 | — | — | — | — |

<sub>* Trained on a 6,000-transaction subgraph (edges = shared `card1` or device, max 8 neighbours), so these rows aren't directly comparable to the full-dataset rows.</sub>

- **XGBoost wins on accuracy and cost.** Its PR-AUC is 34% higher than Random Forest's, and it trains 4× faster and infers 3× faster. At 90% recall it falsely declines 3.2% of legitimate transactions, against 10.5% for Random Forest.
- **Graph features do add signal.** On the same subgraph, feeding GCN embeddings into XGBoost lifts PR-AUC 12× over the GCN alone. The top XGBoost features (`C8` counts, `R_emaildomain`) are already proxies for shared-entity relationships, which a graph models directly.

## Why GNNs struggle on the critical path

A tree ensemble scores a transaction from its own feature vector. The model is about 8 MB, so it fits in cache, has no I/O and keeps no state. Scaling is horizontal: add replicas behind a load balancer. With ~3.5 µs per transaction, the model is effectively free within a 100ms budget, and almost all the latency goes to feature lookups and the network.

A GNN needs the transaction's **neighbourhood** at request time:

- **Fan-out:** a 2-hop query with 8 neighbours per hop touches up to 64 nodes. Each hop is another round trip to a graph store, so tail latency grows with the number of hops, not with model FLOPs.
- **Dynamic graph:** new transactions keep adding nodes and edges. The graph has to accept writes and serve consistent reads at payment throughput.
- **Hot nodes:** popular merchants, shared IPs and big email domains become supernodes. Sampling caps the fan-out, but those nodes create hotspots and uneven p99 latency.
- **Memory:** the full graph, with features, has to sit somewhere with low-latency access. That is much harder to shard than a stateless model replica.

The result is **10–100ms** of inference. That can use up the whole authorization budget before anything else runs.

## Production architecture: GNN alongside XGBoost

The hybrid result points to the design. The GNN doesn't make the decision. It **produces embeddings**, and XGBoost scores the transaction on those embeddings plus the tabular features. The serving path looks like this:

```
request → feature/graph service (Redis / graph DB: fetch k-hop neighbours, capped fanout)
        → Triton ensemble: [GNN embedder (PyTorch/TorchScript)] → [XGBoost (FIL)]
        → threshold / rules → decision
```

1. **Feature/graph service:** the request is keyed by its entities (card, device, email domain, address). The service fetches tabular features and the **k-hop neighbourhood** from Redis or a graph DB. Fan-out is **capped** with a fixed number of sampled neighbours per hop, so a supernode like a popular merchant or a shared IP can't blow up the latency. In practice this stage sets the latency budget, so keep k small (1–2 hops) and co-locate the store with the inference servers.
2. **Triton ensemble:** a single ensemble model in NVIDIA Triton Inference Server chains the two steps, so tensors pass between them inside the server with no extra network hop:
   - **GNN embedder** (PyTorch exported to TorchScript): runs message passing over the fetched subgraph and outputs an embedding for the target transaction.
   - **XGBoost** on the **FIL backend** (Forest Inference Library): concatenates the embedding with the tabular features and returns a fraud probability. FIL runs tree ensembles on GPU or CPU, so the tree model keeps its microsecond-level scoring.
   - Triton's **dynamic batching** groups concurrent requests, which raises GNN throughput at a small, bounded cost in queueing delay.
3. **Threshold / rules → decision:** the score is compared to a threshold tuned for an operating point (for example, 90% recall at an acceptable false-decline rate). Business rules (velocity limits, allow and deny lists, regulatory checks) run alongside it, and the result is approve, decline or step-up authentication.

**Alternative: ONNX Runtime for both models.** Instead of running TorchScript and FIL as two separate backends, both models can be exported to ONNX and served by **ONNX Runtime**, either standalone or through Triton's `onnxruntime` backend.

- **GNN export:** `torch.onnx.export` with **dynamic axes** for the node and edge dimensions, because every request brings a different-sized subgraph. Message-passing layers such as GCN lower to gather and scatter ops (`ScatterElements` / `ScatterND`). Check that every layer you use exports cleanly, since custom or sparse ops are the usual sticking point.
- **XGBoost export:** `onnxmltools` (`convert_xgboost`) produces the ONNX-ML `TreeEnsembleClassifier` op, which ONNX Runtime runs natively and fast on CPU. Hummingbird is another option: it compiles trees into tensor ops, which suits GPU execution.
- **One runtime, one artifact:** with both models in ONNX, they can be merged into a **single graph** (`onnx.compose`): subgraph in, embedding concatenated with tabular features, fraud score out. That means one model file to version and deploy, no Python on the hot path, and no copies between frameworks.
- **Execution providers:** the same model runs on the CPU, CUDA, TensorRT or OpenVINO execution provider. That matters for fraud scoring, which is often CPU-bound and deployed in many regions where GPUs are expensive or unavailable.
- **Optimisations:** ONNX Runtime's graph optimisations (constant folding, operator fusion) and **INT8 quantization** of the GNN reduce latency and memory per replica.
- **Caveats:** verify **numerical parity** against the original models after export, especially the tree thresholds and the precision-recall operating point. Benchmark against FIL too: on GPU, FIL is usually faster for large tree ensembles, so ONNX Runtime wins on portability and simplicity rather than always on raw speed.

**Making it fit in 100ms.** If the online k-hop fetch and GNN pass are too slow at p99, move the GNN embedder **off the request path**. Run it asynchronously in micro-batches, write per-entity embeddings to the feature store, and have the online path do a single key lookup into XGBoost only. That gives the ~3.5 µs scoring time back. The cost is **freshness**: a ring that forms after the last embedding refresh isn't visible yet. A practical setup combines both: precomputed embeddings by default, with online k-hop inference only for high-risk or high-value transactions that can afford the extra milliseconds. Either way, splitting the GNN and XGBoost lets each be retrained on its own schedule to handle drift.

## Takeaway

For real-time authorization, **XGBoost is the default**: accurate, around 3.5 µs per transaction, an 8 MB model, stateless and simple to scale. GNNs are worth having for ring detection, but as an embedding step that feeds the tree model. That step runs online in a Triton ensemble with capped fan-out when the budget allows, and asynchronously through a feature store when it doesn't.

## References

- Akoglu, L., Tong, H., and Koutra, D. (2015). *Graph based anomaly detection and description: A survey.* Data Mining and Knowledge Discovery, 29(3), 626–688.
- Saito, T. and Rehmsmeier, M. (2015). *The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets.* PLOS ONE, 10(3), e0118432.
- Zhang (2025). *FraudGNN-RL: A graph neural network with reinforcement learning.* https://eprints.glos.ac.uk/14982/1/14982%20Zhang%20%282025%29%20FraudGNN-RL%20a%20graph%20neural%20network%20with%20reinforcement%20learning.pdf
- Kaggle (2019). *IEEE-CIS Fraud Detection.* https://www.kaggle.com/competitions/ieee-fraud-detection
- Code: https://github.com/golark/gnn_vs_xgboost
