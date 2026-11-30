---
title: "The Ultimate AI Inference Dashboard"
description: "Multi layer observability into AI inference"
pubDate: 2026-11-30
tags: ["metrics", "monitoring", "observability", "inference", "dashboard"]
---

What does the ultimate AI infernce dashboard look like? 

A dashboard that marries traditional web-serving indicators with  AI inference telemetry, enabling a view into the user experience from gateway down to silicon. Layered views help isolate issues: "Is that tail latency coming from the serving layer or the underlying model execution?" Combining a carefully selected metrics enabling quick diagnosis "if this happens and that happens when thats also flashing red means..." 

Leaving the implementation details alone whether thats on datadog, splunk, or new relic, below illustrates the dashboard layout and metrics;
![](./media/ultimate_dashboard.png)


**Layered attiribution** is one of the perks of this multi layer view
- Imagine during a peak traffic window P99 tail latency spikes up, which could be attributed to many things such as a misconfigured rate limiter or TLS termination bottleneck at the Envoy/API Gateway is queuing incoming HTTP/gRPC connections, or autoscaler triggered a new pod rollout to handle traffic, but model weight download/initialization is taking 45 seconds per pod, or an influx of long-context prompts (e.g., 32k token document summaries) exhausted the allocated KV-cache block pool in vLLM/SGLang, forcing the engine scheduler to constantly swap memory blocks to host RAM, or a failing cooling fan on a server node caused the GPUs to enter thermal throttling, halving their clock frequencies and doubling token generation times across all assigned worker pods. Below is a flow diagram of how to go about isolating where the latency spike comes from; 

```text
[Is Layer 4 Latency High?] 
         │
         ├──► YES ──► Has Layer 3 Serving Request Duration P99 Spiked?
                           │
                           ├──► NO  ──► Fix Layer 4 ( Check Ingress Latency Overhad / Gateway / Auth / Quota Drops )
                           │
                           └──► YES ──► Is Layer 2 Engine TTFT/TPOT High?
                                             │
                                             ├──► NO  ──► Fix Layer 3 (Pod Cold Starts / Queueing / Traffic Distribution / Canary Metrics )
                                             │
                                             └──► YES ──► Check Layer 1 Hardware
                                                               ├─► Low Clocks/High Temp? ──► Fix Hardware Thermal Issue
                                                               └─► High KV Cache Usage? ──► Adjust Engine Batching / VRAM allocation
```

A side-by-side view these critical metrics help create defined scripts into the underlaying issue; if this happens and that happens when thats also flashing red means that... or there is smoke in the engine and dashbord lights up a thermometer floating in liquid, meaning coolant hitting hot engine parts; stop the car immediately and find the leak ( shame you can't just provision a new one like replacing a faulty node ). 

In our case, imagine layer 2 token throughput collapses, layer 3/4 latency goes up, a high TPOT, GPU Utilization looks high, but a high kv-cache usage, and high swap rate indicates GPU engine is running out of memory slots for key-value states. The engine is forced to swap KV blocks to CPU memory or stall request processing, remedy provision more kv-memory for a quick fix. Post mortem profile kv-cache requirements to ensure future requests don't saturate available slots. 

Request queues (Layer 3) and KV-cache space (Layer 2) look completely healthy. However, Layer 1 reveals Power & Temperature spiking above safety limits, while SM & Memory Clocks drop from 1980 MHz down to 1200 MHz, dragging down Decode MFU. Root Cause: A failing cooling fan on a server node caused the GPUs to enter thermal throttling, halving their clock frequencies and doubling token generation times across all assigned worker pods.
 
End-to-End Latency (Layer 4) and Queued / Waiting Request Depth (Layer 3) both jump. Cold Start Duration rises while Pod Replica Count shows pods in a Not Ready state. Root Cause: The cluster autoscaler triggered a new pod rollout to handle traffic, but model weight download/initialization is taking 45 seconds per pod, backing up requests in the KServe queue. Typical when k8 clusters are configured for web-serving but serve AI; here are a few ways to avoid the AI inference cold start: https://golarkx.com/blog/grokking_ai_on_k8/

Below is a snapshot of the serving layer dashboard implemented in grafana ( ( here is a link to the implementation covering all layers/metrics https://radianthaddock2503.grafana.net/goto/s9n5pp );
![](./media/grafana_dashboard_kv.png)




