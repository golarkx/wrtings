---
title: "Choosing an inference framework for agentic workloads"
description: "AI inference frameworks standoff - vLLM, SGLang and TensorRT-LLM"
pubDate: 2026-12-30
draft: false
---

On a single H100 PCIe, replaying recorded coding-agent sessions, vLLM and SGLang perform practically the same. Both serve 8 sessions at once comfortably. At 16, all three frameworks run out of KV cache, and on vLLM and SGLang output falls by about 74% compared with 8 sessions. TensorRT-LLM was about 23% slower with a single session; its speed under load was not measured due to GPU overheating during the run. 

This write-up compares the frameworks on inference metrics such as time-to-first-token (TTFT), inter-token latency (ITL), output throughput, and KV-cache memory usage. 

Top frameworks for the comparison as of late 2026 are SGLang, TensorRT-LLM and vLLM. The difference between these frameworks boils down to how they handle prefix caching, how they schedule the prefill and decode stages, and their cache hit rate under pressure. These are covered first, followed by the inference metrics. They also differ in their speculative decoding techniques, which are left out of this study.  

Prefix caching is a must for a serving framework, as it helps avoid redundant prompt recomputations; main idea is to cache previously computed blocks of requests and reuse the cache for incoming requests. There are various ways that prefix cache could be implemented, vLLM chooses a [hash based approach](https://github.com/vllm-project/vllm/blob/32a5b8bc8b30fc18d3874560309a08ce29b8eaa0/docs/design/prefix_caching.md) where blocks of tokens ( 64 tokens by default ) are hashed together, whereas SGLang matches prompts token by token in a tree, using a [Radix tree approach](https://github.com/sgl-project/sglang/blob/d13945b5875cd5d253fa3061b76fd200eebf7a76/python/sglang/srt/mem_cache/unified_cache/components/README.md) (unifies Full-attention, Sliding-Window-Attention and SSM caching ). Multiple [eviction strategies](https://github.com/sgl-project/sglang/blob/d13945b5875cd5d253fa3061b76fd200eebf7a76/docs/docs/advanced_features/radix_eviction_policy.mdx) are supported by SGLang with the default LRU being used for this across all 3 frameworks. TensorRT-LLM uses 32-token blocks but can also reuse part of one. The bigger difference for agents is what happens to a session's cache while it waits on a tool, since least-recently-used eviction tends to drop it just before it's needed again. SGLang can favour keeping the cache of active sessions, and TensorRT-LLM lets requests assign priorities that decide what is evicted first, while vLLM's comparable protection covers only cache already offloaded from the GPU. When memory runs out, vLLM and SGLang can pause running requests, and vLLM then recomputes the lost cache. TensorRT-LLM by default starts a request only when its whole output will fit, so it does not need to pause one. Each can also offload to host RAM and slower storage, but this is off by default, so memory settings need to match for a fair comparison.


Each framework nowadays supports overlap scheduling ([on by default in SGLang since late 2024](https://www.lmsys.org/blog/2024-12-04-sglang-v0-4/)), which means that the CPU does not sit idle during GPU generation steps. SGLang refers to this feature as zero-overhead batch scheduler; CPU performs its chores such as batch scheduling, memory allocation, prefix matching concurrently with the GPU busy with prefill/decoding. Once GPU is done with a step, CPU would have already prepped next step reducing idle time on GPU. According to SGLang this [increases throughput by 10 percent](https://www.lmsys.org/blog/2024-12-04-sglang-v0-4/). 
```
Without overlap (GPU waits for the CPU)
CPU  [prep 1]          [prep 2]          [prep 3]
GPU          [ step 1 ]        [ step 2 ]        [ step 3 ]

With overlap (prep happens during the previous step)
CPU  [prep 1][prep 2]  [prep 3]
GPU          [ step 1 ][ step 2 ][ step 3 ]
```

Structured output was not used in this analysis: no request asked for it, although the frameworks support it through libraries such as XGrammar and LLGuidance. Speculative decoding was disabled so that the comparison focuses on the inference engines themselves, without introducing framework-specific speculative-decoding configurations. 

There are slight differences in prefill and decode scheduling among the frameworks. On one GPU, vLLM and TensorRT-LLM put prefill and decode in the same step, while SGLang alternates between them and runs prefill first.  vLLM combines prefill and decode in the same step: sessions already generating are served first, and what remains of the token budget goes to chunks of waiting prompts. A long prompt therefore slows every session slightly but doesn't stop any of them. SGLang alternates instead, running prefill first by default, so new prompts start quickly but active sessions pause until the prompt is processed. In principle, SGLang's default favours time to first token, while the other two favour steady token timing. In our runs this gave SGLang no consistent advantage in time to first token. 


Rest of the writeup is a battle between the frameworks; which framework performs best under light/high load, what is the maximum capacity, how many concurrent sessions can it handle and when it breaks. Essentially it answers which squeezes the best performance out of the underlying GPU. The longest benchmark run took about 2.5 hours, hence reliability aspects are not covered in this study, neither are the security aspects. 

Hardware chosen for the performance benchmark is
```
GPU	1x NVIDIA H100 PCIe, 80 GB, driver 580.105.08
CPU / RAM	26 vCPUs (Xeon Platinum 8480+), 221 GiB
OS	Ubuntu 24.04.5, Docker 29.9.2
```
A single GPU is used to determine how many concurrent sessions can be fit into a single GPU. An SXM variant would be more performant than the PCIe variant, given its larger memory bandwidth (3.35 TB/s against 2 TB/s), higher FP8 compute (about 4.0 PFLOPS against 3.0, both assuming sparsity) and double the power limit (700 W against 350 W). 

The frameworks are vLLM 0.36.0, SGLang 1.0.1 and TensorRT-LLM 1.3.0. [AIPerf](https://github.com/ai-dynamo/aiperf) 0.15.0 replays the requests and measures latency and throughput. Exact settings and commands are in the README of the benchmark repository.

An MoE ( Qwen/Qwen3-Coder-30B-A3B-Instruct-FP8, revision dcaee4d4dfc5ee71ad501f01f530e5652438fde0 ) was chosen as the model
```
Mixture of experts (128 experts, 8 active per token), 48 layers, FP8 weights, about 31 GB to download
262,144-token native context; served here with a 131,072 limit
KV cache needs 96 KiB per token at 16-bit (2 x 48 layers x 4 KV heads x 128 dims x 2 bytes)
```

DCGM was utilized to extract SM ( occupancy & activity ) metrics during the sessions, as it exports them every second. The default nvidia-smi utilisation figure does not show them. Nsys was omitted due to potential interference with the GPU performance during the runs ( as nsys related activity slows down GPU ). 

In order to keep the load realistic Claude Code sessions recorded with gpt-oss-120b were used, including tool calls; dataset available at netpreme/coding_agent_traces, subset gpt-oss-120b-pro, revision d56ae0d0bc80f3663a7a61a38c4ee60c26ce7b67, MIT license. It holds 731 Claude Code sessions (23,964 requests) solving SWE-bench Pro tasks.
Each request carries its full recorded history, so every engine gets identical requests whatever it generates.
System prompt, tool definitions, tool calls and tool results are mapped from Anthropic to OpenAI format.
Recorded thinking is kept as assistant text, because this model has no separate thinking channel.
One blank turn in the sample is skipped (2 in the full subset have token counts but no text).
In 20 places a session's history does not simply extend the previous request. These are kept as recorded.
The dataset has no timestamps, so tool-execution delays between turns are not reproduced.

## GPU memory: model and KV cache

The card has 79.65 GiB of memory. All three frameworks were given the same KV cache size, so none has more room to keep sessions in.

| GiB | vLLM | SGLang | TensorRT-LLM |
|---|--:|--:|--:|
| Model weights (FP8) | 29.1 | 29.2 | 29.2 |
| KV cache (412,672 tokens) | 37.78 | 37.78 | 37.78 |
| CUDA graphs | 1.05 | 1.60 | not reported |
| Total in use during the 16-session run (peak, `nvidia-smi` count) | 70.9 | 70.5 | 69.6 |

The rest of the total is working memory and driver overhead. At least 8 GiB was left free in every case, so a larger cache is possible, but that is a tuning question.

At 96 KiB per token, one average request (about 40,000 input tokens) holds almost 4 GiB of KV cache. The cache therefore fits about 10 average requests, which already suggests that 16 sessions will not fit.

## Level playing field - how the runs were executed 

Each level replays the first sessions of the same random sample: 8 sessions one at a time, then 16, 32 and 64 sessions at 4, 8 and 16 at once. Each run starts with an empty cache and has no pauses between calls. All frameworks received identical requests and generated the recorded number of output tokens. Every request succeeded.

Each level was run once, and each framework ran on its own server, all with the same specification. The server used for TensorRT-LLM turned out to overheat, which affects its results from 4 sessions up (see below). Differences of a few percent should not be read as a win.

Time between tokens is measured to the end of the response, not to the last visible text, because SGLang often holds text back while it keeps generating.

## Summary: the three frameworks compared

vLLM and SGLang perform practically the same on this workload, with one run per level. TensorRT-LLM is slower with a single session, and its speed under load is still open because its GPU overheated. All three lose their cached context at 16 sessions, so on this card the cache size sets how many sessions fit, not the choice of framework.

| | Sessions at once | vLLM 0.36.0 | SGLang 1.0.1 | TensorRT-LLM 1.3.0 |
|---|--:|--:|--:|--:|
| **Output tokens per second** | 1 | 100 | 100 | 77 |
|  | 4 | 195 | 195 | 162* |
|  | 8 | 222 | 223 | 200* |
|  | 16 | 59 | 58 | 46* |
| **TTFT, median (s)** | 1 | 0.26 | 0.33 | 0.35 |
|  | 4 | 0.33 | 0.33 | 0.37* |
|  | 8 | 0.37 | 0.36 | 0.41* |
|  | 16 | 24.5 | 23.9 | 31.4* |
| **ITL, median (ms)** | 1 | 7.2 | 6.8 | 9.4 |
|  | 4 | 16.3 | 16.2 | 18.9* |
|  | 8 | 31.1 | 30.8 | 32.6* |
|  | 16 | 129.9 | 131.6 | 162.4* |
| **Input tokens served from cache** | 1 | 96.7% | 96.7% | 96.7% |
|  | 4 | 96.6% | 96.6% | 96.6% |
|  | 8 | 96.3% | 96.4% | 96.3% |
|  | 16 | 11.3% | 11.2% | 11.1% |

\* The GPU overheated and slowed down, so these speeds understate TensorRT-LLM and should not be compared. The cache hit rates depend little on GPU speed.

| | vLLM | SGLang | TensorRT-LLM |
|---|---|---|---|
| Light load (1 session) | Fastest first token | Tied with vLLM on throughput, slightly slower first token | About 23% less throughput |
| Heavier load (4 and 8 sessions) | Tied with SGLang | Tied with vLLM | To be repeated |
| Highest level that kept its cache | 8 sessions | 8 sessions | 8 sessions |
| At 16 sessions | Cache hit rate falls to 11% | Same | Same |

![The frameworks compared at 1, 4, 8 and 16 sessions, without the overheated TensorRT-LLM runs](./media/serving_standoff_comparison.png)

- **The largest gap between vLLM and SGLang is TTFT with a single session:** 0.26 s on vLLM against 0.33 s on SGLang. It disappears from 4 sessions up, so SGLang's prefill-first scheduling did not give it a consistently faster first token here.
- **The KV cache is the first hard limit.** vLLM and SGLang serve 8 sessions comfortably, and all three lose their cached context at 16, so the limit for this GPU, model and cache size lies in between. SM activity only passes 90% once the cache has overflowed and the GPU is redoing work. Compute is not far behind, though: throughput had nearly levelled off by 8 sessions and power was close to its limit. A larger cache may therefore keep 16 sessions working without raising throughput much.
- **`nvidia-smi` utilisation hides this.** It reads about 99% or more from 4 sessions up, both when the server is healthy and when it is not. The cache hit rate is the figure to watch.

These results are for equal cache sizes and near-default settings. They do not show what any of the frameworks can do when tuned, or with pauses while tools run, where SGLang's and TensorRT-LLM's options for protecting a session's cache may matter more.

## vLLM results (1 to 16 sessions)

| Sessions at once | 1 | 4 | 8 | 16 |
|---|--:|--:|--:|--:|
| Requests | 312 | 586 | 1,162 | 2,239 |
| Output tokens per second | 100 | 195 | 222 | 59 |
| TTFT, P50 / P90 (s) | 0.26 / 0.51 | 0.33 / 0.57 | 0.37 / 0.65 | 24.5 / 35.2 |
| ITL, P50 / P90 (ms) | 7.2 / 8.6 | 16.3 / 22.2 | 31.1 / 38.0 | 129.9 / 213.3 |
| Input tokens served from cache | 96.7% | 96.6% | 96.3% | 11.3% |
| KV cache used by running requests | 11% | 41% | 79% | 89% |
| SM activity / occupancy | 48% / 7% | 72% / 13% | 74% / 15% | 92% / 21% |
| Memory bandwidth activity | 43% | 64% | 65% | 27% |
| Power (W, limit 350) | 260 | 341 | 345 | 348 |
| Requests waiting, on average | 0 | 0 | 0 | 6.7 |

- **Up to 8 sessions, vLLM holds up well.** The first token arrives in well under half a second at the median, and nearly all input comes from the cache.
- **Throughput has almost levelled off by 8 sessions.** Going from 4 to 8 adds only 14% output, while the time between tokens nearly doubles.
- **At 16 sessions it breaks.** Sessions push each other out of the cache, so vLLM recomputes about 11,000 to 12,000 input tokens per second, against about 1,800 with 8 sessions. The GPU looks busier, but useful output falls by 74%.

With 8 sessions, the cache hit rate stays high for the whole run:

![vLLM with 8 sessions at once, every metric over time](./media/serving_standoff_vllm_08_sessions.png)

With 16, it drops to about 2% within minutes and only recovers at the end, when about 8 sessions are left:

![vLLM with 16 sessions at once, every metric over time](./media/serving_standoff_vllm_16_sessions.png)

<details>
<summary>Graphs for the lighter runs: 1 and 4 sessions</summary>

![vLLM with 1 session, every metric over time](./media/serving_standoff_vllm_01_sessions.png)

![vLLM with 4 sessions at once, every metric over time](./media/serving_standoff_vllm_04_sessions.png)

</details>

## SGLang results (1 to 16 sessions)

| Sessions at once | 1 | 4 | 8 | 16 |
|---|--:|--:|--:|--:|
| Requests | 312 | 586 | 1,162 | 2,239 |
| Output tokens per second | 100 | 195 | 223 | 58 |
| TTFT, P50 / P90 (s) | 0.33 / 0.59 | 0.33 / 0.58 | 0.36 / 0.68 | 23.9 / 33.7 |
| ITL, P50 / P90 (ms) | 6.8 / 8.2 | 16.2 / 21.8 | 30.8 / 37.5 | 131.6 / 215.3 |
| Input tokens served from cache | 96.7% | 96.6% | 96.4% | 11.2% |
| KV cache used by running requests | 10% | 41% | 79% | 91% |
| SM activity / occupancy | 51% / 6% | 77% / 10% | 79% / 11% | 93% / 19% |
| Memory bandwidth activity | 43% | 66% | 67% | 28% |
| Power (W, limit 350) | 245 | 336 | 344 | 346 |
| Requests waiting, on average | 0 | 0 | 0 | 6.6 |

- **SGLang follows the same curve:** steady up to 8 sessions, with throughput levelling off between 4 and 8.
- **It breaks in the same place.** With 16 sessions it evicted 80 million tokens from the cache, against 1.5 million with 8 sessions, and its hit rate also fell to about 2% for most of the run.

![SGLang with 8 sessions at once, every metric over time](./media/serving_standoff_sglang_08_sessions.png)

![SGLang with 16 sessions at once, every metric over time](./media/serving_standoff_sglang_16_sessions.png)

<details>
<summary>Graphs for the lighter runs: 1 and 4 sessions</summary>

![SGLang with 1 session, every metric over time](./media/serving_standoff_sglang_01_sessions.png)

![SGLang with 4 sessions at once, every metric over time](./media/serving_standoff_sglang_04_sessions.png)

</details>

## TensorRT-LLM results (1 to 16 sessions, only 1 session comparable)

**The GPU in this server overheated.** From 4 sessions up it averaged 85 to 87 °C, with peaks around 90 °C, and the driver lowered its clock to protect it. Only the 1-session run kept its normal clock speed. The speeds at 4, 8 and 16 sessions understate TensorRT-LLM and should not be compared with the other two; they need repeating on a healthy server.

| Sessions at once | 1 | 4 (overheated) | 8 (overheated) | 16 (overheated) |
|---|--:|--:|--:|--:|
| Comparable with vLLM and SGLang | Yes | No | No | No |
| SM clock, average (vLLM's in brackets, MHz) | 1,727 (1,709) | 1,474 (1,630) | 1,348 (1,572) | 1,050 (1,199) |
| Requests | 312 | 586 | 1,162 | 2,239 |
| Output tokens per second | 77 | 162 | 200 | 46 |
| TTFT, P50 / P90 (s) | 0.35 / 0.73 | 0.37 / 0.89 | 0.41 / 0.93 | 31.4 / 45.2 |
| ITL, P50 / P90 (ms) | 9.4 / 11.1 | 18.9 / 27.1 | 32.6 / 44.8 | 162.4 / 272.6 |
| Input tokens served from cache | 96.7% | 96.6% | 96.3% | 11.1% |
| KV cache used by running requests | not usable | 35% | 74% | 82% |
| SM activity / occupancy | 50% / 7% | 75% / 10% | 84% / 11% | 95% / 17% |
| Memory bandwidth activity | 33% | 54% | 60% | 22% |
| Power (W, limit 350) | 224 | 289 | 292 | 263 |

- **With 1 session TensorRT-LLM was slower.** It produced 77 output tokens per second against 100 on both vLLM and SGLang, mostly because the time between tokens was longer (9.4 ms against 7.2 and 6.8). The cause was not investigated, and this is one run with near-default settings.
- **It also runs out of KV cache at 16 sessions.** The hit rate fell to about 2% for most of the run, as on the other two. Cache reuse depends little on GPU speed, so this should hold despite the overheating.
- **It never paused a running request.** Its default policy starts a request only once its whole output is sure to fit in the cache.

TensorRT-LLM refreshes its cache figures only when a request finishes, so cache use cannot be read with 1 session and is approximate at the other levels. It does not report evictions, and the number of waiting requests was not recorded correctly, so both are left out.

The 1-session run:

![TensorRT-LLM with 1 session, every metric over time](./media/serving_standoff_trtllm_01_sessions.png)

The 16-session run, where the clock (bottom right) drops well below its 1,755 MHz maximum. In this graph, "running" also counts requests that were waiting for cache space:

![TensorRT-LLM with 16 sessions at once on the overheated GPU, every metric over time](./media/serving_standoff_trtllm_16_sessions.png)



