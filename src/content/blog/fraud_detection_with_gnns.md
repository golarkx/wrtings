---
title: "Graph Neural Networks & Fraud Detection"
description: "Graph Neural Networks vs. Ensemble Tree-Based Models in Real-Time Payment Fraud Detection"
pubDate: 2026-11-30
tags: ["GNN", "XGBoost", "Fraud Detection", "infrastructure", "benchmark", "ONNX", "Triton"]

---

Below is a Graph Neural Network constructed from 590K payment transactions with the red cumulations indicating the fraudulent transaction. Visually it is quite pleasing to see these cumulations in support of the GNNs, in practice though it is quite a challenge to beat the production level performance of the decision trees such as Random Forest, and XGBoost. An ensemble tree trickles down to a sequence of boolean gates during inference with microsecond latency on CPU. They are cheap, fast & accurate. GNNs though are still useful as they can uncover hidden fraud rings that individual tabular profiles fail to expose. Yet, deploying GNNs within high-throughput production environments introduces severe computational, memory, and latency hurdles that challenge sub 100 millisecond real-time payment SLAs.

| ![](./media/gnn.png) 

- **Dataset:** ![IEEE-CIS Fraud Detection](https://www.kaggle.com/competitions/ieee-fraud-detection), with 590,540 transactions and 393 features. Only **3.50%** are fraud.
- **Models:** Random Forest (200 trees, depth 12), XGBoost (300 rounds, depth 8, lr 0.1), and a 2-layer GCN used as an embedding extractor for XGBoost.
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
request → feature/graph service (Redis: fetch k-hop neighbours, capped fanout)
        → Triton ensemble: [GNN embedder (PyTorch/TorchScript)] → [XGBoost (FIL)]
        → threshold / rules → decision
```

1. **Feature/graph service:** the request is keyed by its entities (card, device, email domain, address). The service fetches tabular features and the **k-hop neighbourhood** from Redis. 
2. **Triton ensemble:** a single ensemble model in NVIDIA Triton Inference Server chains the two steps, so tensors pass between them inside the server with no extra network hop:
   - **GNN embedder** (PyTorch exported to TorchScript): runs message passing over the fetched subgraph and outputs an embedding for the target transaction.
   - **XGBoost** on the **FIL backend** (Forest Inference Library): concatenates the embedding with the tabular features and returns a fraud probability. FIL runs tree ensembles on GPU or CPU, so the tree model keeps its microsecond-level scoring.

Key takeaway is that for real-time authorization, **XGBoost is the default**: accurate, around 3.5 µs per transaction, an 8 MB model, stateless and simple to scale. GNNs are useful for complex cases, but as an embedding step that feeds the tree model and runs asyncronously off the critical request path. 

## References

- Akoglu, L., Tong, H., and Koutra, D. (2015). *Graph based anomaly detection and description: A survey.* Data Mining and Knowledge Discovery, 29(3), 626–688.
- Saito, T. and Rehmsmeier, M. (2015). *The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets.* PLOS ONE, 10(3), e0118432.
- Zhang (2025). *FraudGNN-RL: A graph neural network with reinforcement learning.* https://eprints.glos.ac.uk/14982/1/14982%20Zhang%20%282025%29%20FraudGNN-RL%20a%20graph%20neural%20network%20with%20reinforcement%20learning.pdf
- Kaggle (2019). *IEEE-CIS Fraud Detection.* https://www.kaggle.com/competitions/ieee-fraud-detection
- Code: https://github.com/golark/gnn_vs_xgboost
