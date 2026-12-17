---
layout: post
title: "35B Parameters, 3B Active: Benchmarking Qwen4 35B A3B for Agentic Coding on a 28.5 GiB Dual-GPU Rig"
date: 2026-12-16 22:00:00 +0800
categories: [AI, Benchmarks]
tags: [local-llm, qwen4, moe, dual-gpu, rtx-5060-ti, rtx-3060, agentic-coding, speculative-decoding, opencode, benchmarks]
description: "Real-workload benchmark of unsloth/Qwen4-35B-A3B-GGUF (UD-Q4_K_M) on an RTX 5060 Ti 16GB + RTX 3060 12GB rig: 38.7 tok/s sustained decode, 1.6 s median TTFT, 66.7% speculative-decoding acceptance, and the long-context prefill wall — measured across a 62-minute autonomous Spring Boot build."
toc: true
mermaid: true
---

[![GitHub](https://img.shields.io/badge/GitHub-@allensandiego-181717?style=for-the-badge&logo=github)](https://github.com/allensandiego){:target="_blank" rel="noopener noreferrer"}
[![YouTube](https://img.shields.io/badge/YouTube-@aenlesan-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@aenlesan){:target="_blank" rel="noopener noreferrer"}

---

## 💡 The MoE Sweet Spot: 35B of Capacity at 3B of Speed

My previous local-LLM saga ended on a frustrating note: a dense 9B model that was an **A+ in silicon efficiency** but an **F in autonomous software delivery** (full story in my [Qwen 3.8 9B Distill on RTX 3060 benchmark]({{ '/posts/benchmarking-qwen38-9b-distill-rtx-3060-agentic-coding/' | relative_url }})). Dense sub-10B models hit impressive token rates, but they run out of world-model the moment a real codebase gets involved.

Mixture-of-Experts architectures promise a way out: keep **total capacity high** while activating only a **small fraction of parameters per token**. [Qwen4 35B A3B](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) sits exactly on that curve — **35B total parameters, roughly 3B active per token**.

The question I wanted answered on my own hardware:

> Can a 35B-class MoE deliver *usable agentic coding throughput* on a budget dual-GPU rig with **28.5 GiB of combined VRAM** — and what does a real autonomous engineering session actually cost in tokens, latency, and watts?

Not a synthetic `llama-bench` run this time. A **real agent gauntlet**: a 62-minute autonomous OpenCode session building a Spring Boot application from a PRD, with hardware telemetry sampled every 5 seconds throughout.

```mermaid
flowchart TD
    A["OpenCode agent session: Spring Boot job-board MVP"] --> B["90 LLM predictions over 62 minutes"]
    B --> C["Decode: 38.7 tok/s avg, 111.5K tokens generated"]
    B --> D["Prefill: 8.18M prompt tokens (73:1 ratio)"]
    C --> E["Speculative decoding: 66.7% acceptance"]
    D --> F["TTFT: p50 1.6 s, max 156.8 s"]
    B --> G["Hardware telemetry: 844 samples at 5 s"]
    G --> H["VRAM 97.5% / 87.3% full, RAM 92%, thermals cool"]
```

---

## 🧠 The Model & The Rig

| Component | Specification | Role |
| :--- | :--- | :--- |
| **Model** | `unsloth/Qwen4-35B-A3B-GGUF` — **UD-Q4_K_M**, split as a 2-part GGUF | 35B-total / ~3B-active MoE, 4-bit class quantization |
| **GPU 0** | NVIDIA GeForce RTX 5060 Ti 16GB GDDR7 | Primary inference shard (~15.9 GB resident) |
| **GPU 1** | NVIDIA GeForce RTX 3060 12GB GDDR6 | Secondary inference shard (~10.7 GB resident) |
| **CPU** | AMD Ryzen 5 5600 (6C/12T @ 3.5 GHz) | Tokenization, sampling, agent orchestration |
| **RAM** | 31.92 GB system memory | Weights mmap headroom + OS + harness |
| **Host** | `AMD-R5600`, Windows | Telemetry host (`nvidia-smi` + system sensors, 5 s cadence) |

This is the same 28.5 GiB dual-GPU rig I documented in my [dual-GPU llama-bench post]({{ '/posts/dual-gpu-llama-bench-rtx-5060ti-rtx-3060-28gb-vram/' | relative_url }}) — that post measured synthetic throughput (up to **119.5 t/s** on MoE shapes); this one measures what happens when an **agent actually drives it**.

The model ran on a local GGUF inference server with **speculative decoding enabled**, driven through the **OpenCode** agent harness.

---

## 🧪 Methodology: A Real Agent Gauntlet, Not a Synthetic Bench

The workload was a genuine autonomous engineering task: the agent was pointed at a Java 21 / Spring Boot repository with an `AGENTS.md`, a `PRD.md`, and a `DATA-MODEL.md`, and told to implement a **job-board MVP** (candidates, applications, employer profiles, security scaffold) — reading files, writing code, and calling tools in a loop.

| Metric | Value |
| :--- | :--- |
| Run window | 2026-12-13 23:24 → 2026-12-14 00:26 UTC (**62.0 min**) |
| LLM predictions | **90** (87 ended in a tool call, 3 at EOS) |
| Prompt tokens consumed | **8,180,345** |
| Tokens generated | **111,497** |
| Total tokens | 8,291,842 |
| Telemetry samples | 844 @ 5 s (70.3 min window) |

Two things jump out before any speed numbers:

1. **The prefill:decode ratio is 73:1.** An agentic coding session is overwhelmingly a *reading* workload — every turn re-sends the full conversation plus file contents.
2. **Median prompt size was 89,286 tokens** (max 178,490). The agent's context grows relentlessly; per-call latency is dominated by what happens *before* the first generated token.

---

## 📊 Decode Throughput: The Headline Number

| Statistic | Tokens/sec |
| :--- | :--- |
| Min | 31.27 |
| **Avg** | **38.70** |
| p50 | 38.25 |
| p95 | 44.75 |
| Max | 47.84 |

**~38.7 tok/s sustained across 111.5K generated tokens under real agent load** — and the distribution is tight (p50 ≈ avg), meaning this is a stable plateau, not an average inflated by a few bursty requests.

Context from the same rig's synthetic runs:

- Dense 27B–31B models managed only **~20 t/s** in `llama-bench` — the 35B MoE delivers **nearly 2× that** in real decode while activating a fraction of the compute per token.
- Synthetic MoE peaks reached 119.5 t/s; real agent traffic (interleaved prefills, KV-cache churn, tool round-trips, sampling overhead) settles at ~38.7 t/s. That gap is the honest cost of autonomy.

For perspective: 38.7 tok/s is comfortable reading speed for generated code, and the MoE's 35B total capacity gives it a far larger world-model than the dense 9B class that struggled to deliver on the same harness.

---

## ⏱️ TTFT: Median vs. The Long-Context Tail

| Statistic | Seconds |
| :--- | :--- |
| Min | 0.129 |
| p50 | **1.605** |
| Avg | 6.169 |
| p95 | 19.772 |
| Max | **156.763** |

Per-request wall time told the same story: p50 **16.0 s**, p95 **163.3 s**, max **243.3 s**.

The five slowest time-to-first-token events:

| TTFT (s) | Prompt tokens |
| :--- | :--- |
| 156.8 | 96,633 |
| 52.7 | 70,786 |
| 44.5 | 28,312 |
| 35.2 | 22,558 |
| 22.9 | 36,003 |

Reading the tail carefully:

- **A 1.6 s median TTFT on ~89K-token median prompts is only possible with prefix/KV-cache reuse.** Agent loops resend nearly the entire conversation every turn; the server only prefills the delta. This is the single biggest lever in agentic latency.
- **The tail is cache-miss prefill.** The 156.8 s outlier on a 96.6K-token prompt is a full (or large partial) recompute. Note requests #3 and #4 — 44.5 s and 35.2 s on prompts of only 28K and 22.5K tokens — are *slower per token* than the biggest one, which points at cache eviction/invalidation rather than raw prompt size.
- With a 73:1 prefill:decode ratio, **prompt-processing throughput, not decode speed, is the real bottleneck** for long-context agent work on this rig.

Per-request totals (generation included): min 1.51 s, p50 15.99 s, avg 38.88 s, p95 163.29 s, max 243.29 s.

---

## 🎛️ Speculative Decoding: 66.7% Acceptance

The run's draft/accept counters:

| Counter | Value |
| :--- | :--- |
| Tokens drafted | 95,472 |
| Tokens accepted | 63,672 |
| Tokens rejected | 31,800 |
| **Acceptance rate** | **66.7%** |

Two out of every three drafted tokens made it into the output. That is consistent with what I saw chasing MTP/speculative decoding on smaller models (see my [throughput/TTFT/spec-decoding write-up]({{ '/posts/benchmarking-local-llms-throughput-ttft-speculative-decoding/' | relative_url }})) — and on a 3B-active MoE, the base model is cheap enough to verify per token that speculation stays firmly profitable.

---

## 🔥 Hardware Utilization: VRAM Is the Wall

844 telemetry samples across the full 70-minute window (averages include the inter-turn gaps while the agent thinks and executes tools, so peak figures matter more than averages):

| Resource | Avg | Max | Capacity | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **CPU** (Ryzen 5 5600) | 42.5% | 90.6% | 6C/12T | Tokenization + orchestration bursts |
| **System RAM** | 25.53 GB | 29.62 GB (**92%**) | 31.92 GB | Tight headroom at peak |
| **RTX 5060 Ti 16GB** — util | 21.9% | 98% | — | Spikes during prefill/decode bursts |
| **RTX 5060 Ti** — VRAM | 15,906 MB | 15,941 MB (**97.5%**) | 16,311 MB | Essentially full |
| **RTX 5060 Ti** — power | 40.9 W | 63.6 W | — | Cool: 54.1 °C avg / 67.8 °C max |
| **RTX 3060 12GB** — util | 29.9% | 100% | — | Same burst pattern |
| **RTX 3060** — VRAM | 10,717 MB | 10,733 MB (**87.3%**) | 12,288 MB | Secondary shard |
| **RTX 3060** — power | 65.4 W | 92.3 W | — | Cool: 61.1 °C avg / 72.2 °C max |

Takeaways:

1. **VRAM is the binding constraint.** The 2-part GGUF split left the 5060 Ti at 97.5% and the 3060 at 87.3% — the model plus KV cache for ~178K-token contexts fit, but with almost no margin. Growing context means re-sharding or a smaller quant.
2. **Low average GPU util is expected, not a problem.** Decode is memory-bandwidth-bound between bursts, and the agent spends real time running tools between LLM calls. Peaks hit 98–100%.
3. **Thermals and power are a non-issue.** Sub-75 °C on both cards, with per-card peaks of just 63.6 W / 92.3 W — this rig sips power compared to what a dense 35B would demand.
4. **System RAM at 92% peak** is the quiet warning shot: on a 32 GB host, mmap headroom for a 35B-class model plus the harness is thin.

---

## 🧮 The Scorecard

**Wins**

- ✅ **38.7 tok/s sustained decode** on a real 62-minute agent workload — nearly 2× the dense-27B-class baseline on the same rig.
- ✅ **1.6 s median TTFT** thanks to prefix-cache reuse across agent turns.
- ✅ **66.7% speculative-decoding acceptance** — speculation stays profitable on a 3B-active MoE.
- ✅ **35B-class total capacity** inside 28.5 GiB of consumer VRAM, at modest per-card power (≤ 92.3 W peak) and cool thermals.

**Pains**

- ❌ **TTFT tail up to 156.8 s** on ~97K-token prompts when the prefix cache misses — long-context agentic work is prefill-bound.
- ❌ **VRAM fully consumed** (97.5% / 87.3%): little headroom for larger contexts or bigger quantizations.
- ❌ **92% system-RAM peak** on a 32 GB host.

**Verdict:** Qwen4 35B A3B is the sweet-spot model for budget agentic coding. The MoE structure buys you capacity far beyond what 3B-active compute would suggest, at speeds that make interactive-to-autonomous coding genuinely usable. The constraint to plan around is **long-context prefill**, not decode: keep contexts lean, protect your prefix cache, and this 28.5 GiB rig keeps building software all night.

---

## 🔗 Related Reading

- [Budget 28.5 GiB Dual-GPU Local AI: llama-bench across the same rig]({{ '/posts/dual-gpu-llama-bench-rtx-5060ti-rtx-3060-28gb-vram/' | relative_url }})
- [Can a Local 9B LLM Build a Full-Stack App? Qwen 3.8 9B Distill on RTX 3060]({{ '/posts/benchmarking-qwen38-9b-distill-rtx-3060-agentic-coding/' | relative_url }})
- [Benchmarking Local LLMs: Throughput, TTFT & Speculative Decoding]({{ '/posts/benchmarking-local-llms-throughput-ttft-speculative-decoding/' | relative_url }})

*All figures in this post come from the raw run artifacts (`qwen4_run.jsonl`, `qwen4_run.hw.jsonl`) captured on 2026-12-13/14 UTC. Benchmark harness and data: [`allensandiego/ai` @ `spike/qwen4-35b-a3b`](https://github.com/allensandiego/ai/tree/spike/qwen4-35b-a3b).*
