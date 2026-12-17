---
layout: post
title: "175+ tok/s on One 16GB GPU: Benchmarking Qwen4 35B A3B with Basalt on an RTX 5060 Ti"
date: 2026-12-17 11:55:00 +0800
categories: [AI, Benchmarks]
tags: [local-llm, qwen4, moe, basalt, rtx-5060-ti, blackwell, agentic-coding, speculative-decoding, opencode, benchmarks]
description: "Running Qwen4-35B-A3B-STQ-3.000bpw-16GB on a single RTX 5060 Ti 16GB with Basalt v0.7.3: 175.67 tok/s weighted decode, 327.4 tok/s peak, 0.70 s median TTFT, 0.0% PCIe stalls, and 47/47 passing tests on a full-stack Spring Boot 4.1.1 build."
toc: true
mermaid: true
---

[![GitHub](https://img.shields.io/badge/GitHub-@allensandiego-181717?style=for-the-badge&logo=github)](https://github.com/allensandiego){:target="_blank" rel="noopener noreferrer"}
[![YouTube](https://img.shields.io/badge/YouTube-@aenlesan-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@aenlesan){:target="_blank" rel="noopener noreferrer"}

---

## ⚡ One 16GB GPU, 4.5× the Speed

In my [previous Qwen4 35B A3B benchmark]({{ '/posts/benchmarking-qwen4-35b-a3b-dual-gpu-agentic-coding/' | relative_url }}), running an autonomous OpenCode build of a Spring Boot Job Board MVP in LM Studio required **two GPUs** (RTX 5060 Ti 16GB + RTX 3060 12GB), consumed **26.05 GB of VRAM**, and took **62.01 minutes** at **38.70 tok/s**.

This time, I pointed OpenCode at the **exact same Spring Boot 4.1.1 + Thymeleaf + Playwright specification**, but swapped the inference engine to **Basalt `v0.7.3`** on a **single RTX 5060 Ti 16GB** — leaving the second GPU completely idle at `0%`.

The result:
- **175.67 tok/s** weighted average decode (**327.4 tok/s** peak) across the initial build — **4.5× faster** than the dual-GPU LM Studio baseline.
- **26.55 minutes** for the initial build (**45/45** tests passing), plus a **6.57-minute** 1-turn bug-fix session caught by manual QA (**33.12 minutes** total active inference, **47/47** tests passing).
- **178.09 tok/s** weighted decode even in the **200K–229.5K** context bucket, with **0.0% PCIe stalls** across all 168 requests.

> **GPU Architecture Note:** Basalt is a **Blackwell-exclusive** inference engine (`sm_120` / `sm_121` — NVIDIA RTX 50-series GPUs and DGX Spark / RTX Spark), requiring **CUDA 13** and **Driver R580+**. Older architectures such as RTX 40-series (Ada) and RTX 30-series (Ampere) are not supported.

```mermaid
flowchart TD
    A["OpenCode v1: Spring Boot 4.1.1 Job Board MVP"] --> B["Initial Build: 152 requests in 26.55 min"]
    B --> C["Decode: 175.67 tok/s weighted (327.4 peak), 200.3K tokens"]
    B --> D["Prefill: 98.21% KV reuse, 0.70 s median TTFT"]
    B --> E["45/45 JUnit 5 + Playwright tests passing"]
    E --> F["Manual QA catches /jobs/5 blank currency SQL CHECK bug"]
    F --> G["1-Turn Fix: 16 requests in 6.57 min at 152.1 tok/s"]
    G --> H["Final: 47/47 tests passing across 8 suites (33.12 min total)"]
```

---

## 🧠 Test Setup: Hardware, Model & Stack

| Component | Specification | Notes |
| :--- | :--- | :--- |
| **Inference GPU** | Single **NVIDIA GeForce RTX 5060 Ti 16GB** (Blackwell, `CUDA0`, 32 MB L2) | RTX 3060 12GB physically present but idle (`0%`, `0.0 GiB`) |
| **Host CPU / RAM** | AMD Ryzen 5 5600 • 32 GB DDR4-3200 | Windows 11 inference server |
| **Client** | MacBook Air M4 24GB | Running OpenCode v1 over LAN |
| **Engine** | **Basalt `v0.7.3`** | `--kv nvfp4 --max-context 262144 --ple-io direct --vision dynamic` |
| **Model** | `Qwen4-35B-A3B-STQ-3.000bpw-16GB.basalt` | 35B total / ~3B active MoE, STQ 3.000 bpw |
| **Speculative Decoding** | `dflash2` draft head | 40,282 listed tokens, window up to 8 tokens (`110.1 MiB` buffers) |
| **App Stack** | Java 21 • Spring Boot 4.1.1 • Thymeleaf 3.1 • Spring Security • JPA • H2 • CoreUI | Verified with JUnit 5 + Playwright E2E |

![Basalt WebUI Overview](/assets/img/posts/qwen4-35b-a3b-basalt/basalt_webui_hero.png)

---

## 🚀 Decode Speed, TTFT & `dflash2` Speculative Decoding

Across the combined **168 requests** (`152` initial build + `16` bug-fix pass), Basalt generated **227,044 tokens** over **33.12 minutes** of active inference while consuming **22,548,788 prompt tokens** (`97.59%` KV prefix cache reuse).

| Metric | Initial Build (152 reqs) | Bug-Fix Pass (16 reqs) | Combined (168 reqs) |
| :--- | :--- | :--- | :--- |
| **Active Duration** | **26.55 min** (1,592.92 s) | **6.57 min** (393.95 s) | **33.12 min** (1,986.87 s) |
| **Generated Tokens** | 200,308 | 26,736 | **227,044** |
| **Prompt Tokens (KV Reuse)** | 19,149,311 (**98.21%**) | 3,399,477 (**94.09%**) | 22,548,788 (**97.59%**) |
| **Weighted Decode** | **175.67 tok/s** | **152.10 tok/s** | **172.52 tok/s** |
| **Unweighted Mean Decode** | 185.80 tok/s | 175.11 tok/s | 184.78 tok/s |
| **Peak / Min Decode** | **327.4** / 76.4 tok/s | 242.2 / 134.9 tok/s | **327.4** / 76.4 tok/s |
| **Median TTFT (Max)** | **0.70 s** (21.5 s) | **0.55 s** (38.9 s) | **0.70 s** (38.9 s) |
| **Weighted Prefill (Peak)** | 2,524.67 (**5,572.0**) tok/s | 4,422.56 (5,135.0) tok/s | 3,000.98 (**5,572.0**) tok/s |
| **`dflash2` Acceptance** | **69.93%** (3.44 avg len) | 65.48% (3.26 avg len) | **69.40%** (3.42 avg len) |

![Basalt Speed and TTFT Telemetry](/assets/img/posts/qwen4-35b-a3b-basalt/slide_01_speed_and_ttft.png)

Two details stand out in the telemetry:

1. **NVFP4 KV cache + `98.21%` prefix reuse crushes TTFT.** In the dual-GPU LM Studio run, median TTFT was `1.605 s` with a worst-case cache-miss spike of `156.8 s`. On Basalt, median TTFT dropped to **0.70 s** (and `0.55 s` during the 210K-median bug-fix session), with a worst-case TTFT of `21.5 s` in the initial build (`38.9 s` in the bug-fix pass).
2. **`dflash2` speculative decoding stayed near 70% acceptance.** With a 40,282-token draft head and captured CUDA graphs for windows 1..8 (`447` programmatic dependent launches per window), `dflash2` averaged **3.44 drafted tokens** at **69.93% acceptance** during the initial build.

---

## 📈 Long-Context Throughput: 159+ tok/s All the Way to 229.5K

A common failure mode for single-GPU local inference is watching throughput collapse once an agent's context passes 100K tokens. Here is how Basalt held up across every context bucket:

| Context Bucket | Requests (Init / Comb) | Gen Tokens (Init / Comb) | Weighted Decode (Init / Comb) | Range (tok/s) | Median TTFT | Expert Hit Rate |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **0–50K** | 15 / 15 | 6,948 / 6,948 | **196.55** / 196.55 tok/s | 76.4–327.4 | 1.10 s | 97.20% |
| **50K–100K** | 36 / 36 | 38,309 / 38,309 | **196.30** / 196.30 tok/s | 125.8–294.4 | 0.40 s | 97.62% |
| **100K–150K** | 50 / 50 | 80,089 / 80,089 | **159.05** / 159.05 tok/s | 131.5–266.8 | 0.70 s | 97.01% |
| **150K–200K** | 40 / 41 | 56,086 / 60,074 | **186.83** / 182.94 tok/s | 135.6–259.5 | 0.80 s | 94.31% |
| **200K–250K** | 11 / 26 | 18,876 / 41,624 | **178.09** / 164.14 tok/s | 157.4–238.4 (Init) | 1.00 / 0.75 s | 92.75% / 94.47% |

![Long-Context Throughput up to 229.5K Tokens](/assets/img/posts/qwen4-35b-a3b-basalt/slide_02_long_context_100plus.png)

During the 152-request initial build (peaking at **229,518 tokens**), decode never dropped below `157.4 tok/s` in the 200K–250K bucket (`178.09 tok/s` weighted average). Even in the combined 168-request dataset (which adds 15 heavy 200K+ turns from the bug-fix pass at `210.1K` median context), the 200K–250K bucket still averaged **164.14 tok/s** with a **0.75 s** median TTFT.

---

## 🧩 89/11 Single-GPU MoE Tiering & Zero PCIe Stalls

How does a 35B MoE model + 229.5K context fit on a 16GB GPU without thrashing?

From `basalt-server.log` at startup:
- **Model load time:** **29.7 s** (`14.1 GiB` total: `12.4 GiB` on `cuda0`, `1.7 GiB` in RAM, leaving **806 MiB VRAM free**).
- **MoE experts (`11.4 GiB` total):**
  - **VRAM (`89%`):** **10.2 GiB** (`9,145` GPU cache slots; the prompt path can temporarily borrow up to 90% / `8,222` slots = `9.12 GiB`).
  - **Page-locked RAM (`11%`):** **1.2 GiB** (with `11.49 GiB` of experts resident in CUDA page-locked memory for adaptive swaps — zero SSD/file reads).
  - **Peer GPU / SSD:** **0.0 GiB (0%)** / **0.0 GiB (0%)**.
- *(During the bug-fix session reload, Basalt packed slightly more onto the GPU: **95% VRAM (`10.8 GiB`) / 5% RAM (`0.6 GiB`)**, leaving `809 MiB` VRAM free.)*

![Single-GPU MoE Memory Tiering and Zero PCIe Stalls](/assets/img/posts/qwen4-35b-a3b-basalt/slide_03_single_gpu_moe.png)

Because expert routing in Qwen4 35B A3B exhibits strong temporal locality across consecutive tokens, the GPU expert cache achieved a **96.15% mean hit rate** (`97.9%` in the WebUI summary) and **0.0% PCIe stalls** (`pcie_stall_pct_max: 0.0`). Even with `9` minor `basalt gap: warning` events (`66.5–73.1 ms` max gap across both sessions), the pipeline never stalled on PCIe transfers.

---

## 🆚 Basalt (1 GPU) vs. LM Studio (2 GPUs)

Comparing the exact same OpenCode + Spring Boot 4.1.1 benchmark across both runs:

| Metric | LM Studio (Before Basalt) | Basalt v0.7.3 (Single GPU) | Delta |
| :--- | :--- | :--- | :--- |
| **GPUs Used** | 2× (RTX 5060 Ti 16GB + RTX 3060 12GB) | **1× (RTX 5060 Ti 16GB)** | **-1 GPU** |
| **Peak VRAM** | 26.05 GB (of 27.93 GB) | **12.4 GiB** (`10.2 GiB` experts + KV) | **-52% VRAM** |
| **Active Inference Time** | 62.01 min | **33.12 min** (`26.55m` + `6.57m`) | **1.87× faster** |
| **Weighted / Avg Decode** | 38.70 tok/s | **175.67 tok/s** (init) / **172.52** (comb) | **4.54× faster** |
| **Peak Decode** | 47.84 tok/s | **327.4 tok/s** | **6.84× higher** |
| **Median TTFT** | 1.61 s | **0.70 s** | **2.3× faster** |
| **Speculative Acceptance** | 66.69% | **69.93%** (init) / **69.40%** (comb) | **+3.24 pp** |
| **Peak Context** | 178,490 tokens | **229,518 tokens** | **+51K tokens** |
| **Requests / Gen Tokens** | 90 reqs / 111,497 tokens | 168 reqs / 227,044 tokens | **2.04× output** |
| **Tests Passing** | 28 / 28 | **47 / 47** | **+19 tests** |

![Basalt Single-GPU vs LM Studio Dual-GPU Comparison](/assets/img/posts/qwen4-35b-a3b-basalt/slide_05_basalt_vs_lmstudio.png)

---

## 🛠️ What Was Built, The `/jobs/5` Bug & Honest Code Review

### Codebase Delta & Autonomous Debugging
Starting from the 48-file baseline scaffold, OpenCode + Qwen4 delivered **108 total files** (**+60 net new files**, **+4,267 LOC**):
- **Main Java:** `4` → `50` files (`+2,149` LOC)
- **SQL (`schema.sql` / `data.sql`):** `2` files (`12` → `320` LOC, seeding 10+ employers and 40+ jobs across published/draft/closed states)
- **Thymeleaf Templates:** `41` → `48` files (`+815` LOC)
- **Tests:** `1` → `8` files (`+995` LOC) — **47/47 passing** across `AiApplicationTests` (2), `ApplicationFlowTest` (8), `CandidateOwnershipTest` (4), `JobBoardBrowserTests` (5 Playwright E2E), `JobVisibilityTest` (5), `SeedDataTest` (5), `ApplicationFormValidationTest` (9), and `ExperienceCalculatorTest` (9).

Along the way, Qwen4 autonomously resolved a Thymeleaf 3.1 fragment selector signature issue (`fragments/layout :: head(...)`) at `82.7K` post-compaction tokens and fixed Lombok test compilation at `184.6K` context (`159.9 tok/s`, `0.5 s` TTFT, `0.0%` PCIe stalls).

### The Manual QA Turning Point (`/jobs/5`)
Although **45/45** automated tests passed on the initial build, manual browser QA caught a real bug when applying to **DevOps Engineer (`/jobs/5`)** without filling in the optional expected salary: the app falsely rejected the submission with `"You have already applied to this job."`

In a **1-turn, 6.57-minute** fix session (`152.1 tok/s`, `210.1K` median context), Qwen4 traced the root cause cleanly:
1. Browsers submit empty optional form inputs as `""` (`expectedSalaryCurrency=`), not `null`. Form validation treated `""` as absent, but `ApplicationService.apply` persisted `""` — violating the SQL `CHECK` constraint `chk_applications_salary_complete` (since `'' != NULL`).
2. `ApplicationService.java` caught *all* `DataIntegrityViolationException`s and blindly rethrew them as `DuplicateApplicationException`.

Qwen4 normalized blank currency strings to `null` before persistence, narrowed the catch block to actual unique-constraint violations, and added two regression tests (`blankCompensationFieldsAreStoredAsNull` and `candidateCanApplyWithEmptyOptionalFields`) — bringing the suite to **47/47 passing**.

![Zero Quality Loss and 47/47 Tests Passing](/assets/img/posts/qwen4-35b-a3b-basalt/slide_04_zero_quality_loss.png)

### Honest Code Review: What Still Needs Polish
To keep the quality evaluation honest, two minor UI quirks remained in the generated templates:
- **Blank `submittedAt` column:** `applications.html` and `dashboard.html` reference `application.submittedAt` instead of the loop variable `submission.submittedAt`, leaving the timestamp column empty.
- **Low-contrast links:** `link-dark` anchor classes appear on dark cards/tables in `jobs.html`, `applications.html`, `dashboard.html`, and `employer-detail.html`.

On the flip side, unlike the earlier LM Studio Q4_K_M run (which dropped the dark sidebar styling), Basalt's `STQ-3.000bpw` Qwen4 preserved the **CoreUI dark-mode sidebar** out of the box.

| Public Job Board (`browse-jobs.png`) | Candidate Dashboard (`journey-dashboard.png`) |
| :---: | :---: |
| ![Public Job Board](/assets/img/posts/qwen4-35b-a3b-basalt/browse-jobs.png) | ![Candidate Dashboard](/assets/img/posts/qwen4-35b-a3b-basalt/journey-dashboard.png) |

---

## 🧮 The Scorecard

**Wins**
- ✅ **175.67 tok/s weighted decode** (**327.4 tok/s** peak) on a **single 16GB RTX 5060 Ti** — **4.5× faster** than dual-GPU LM Studio on the same workload.
- ✅ **159+ tok/s sustained** all the way to **229.5K context**, with **0.70 s** median TTFT and **98.21%** KV prefix reuse.
- ✅ **89/11 MoE tiering** (`10.2 GiB` VRAM / `1.2 GiB` pinned RAM) with **96.15%** expert cache hit rate and **0.0% PCIe stalls**.
- ✅ **47/47 tests passing** across 8 JUnit 5 + Playwright suites, including a 1-turn root-cause fix for a subtle SQL `CHECK` constraint bug.

**Caveats**
- ❌ **Blackwell-only:** Requires NVIDIA RTX 50-series / DGX Spark (`sm_120`/`sm_121`), CUDA 13, and Driver R580+.
- ❌ **Tight VRAM headroom:** Only `~806 MiB` VRAM remained free at startup (`12.4 GiB` resident on `cuda0`).
- ❌ **Minor template bugs remain:** Two Thymeleaf UI quirks (`application.submittedAt` typo and `link-dark` contrast) survived automated testing.

**Verdict:** Basalt turns a single 16GB RTX 5060 Ti into a workstation-grade agentic coding host for 35B-class MoE models. Dropping from two GPUs to one while jumping from `38.7 tok/s` to `175.7 tok/s` changes local autonomous coding from "wait an hour and check back" to a fast, interactive loop.

---

## 🔗 Related Reading

- [35B Parameters, 3B Active: Benchmarking Qwen4 35B A3B for Agentic Coding on a 28.5 GiB Dual-GPU Rig]({{ '/posts/benchmarking-qwen4-35b-a3b-dual-gpu-agentic-coding/' | relative_url }})
- [Budget 28.5 GiB Dual-GPU Local AI: llama-bench across the same rig]({{ '/posts/dual-gpu-llama-bench-rtx-5060ti-rtx-3060-28gb-vram/' | relative_url }})
- [Can a Local 9B LLM Build a Full-Stack App? Qwen 3.8 9B Distill on RTX 3060]({{ '/posts/benchmarking-qwen38-9b-distill-rtx-3060-agentic-coding/' | relative_url }})

*All figures in this post are verified from `basalt-server.log`, `source-code/basalt-server.log`, and `analysis/telemetry.json` captured on Dec 15–16, 2026.*
