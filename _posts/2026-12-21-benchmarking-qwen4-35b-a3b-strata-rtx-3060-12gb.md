---
layout: post
title: "53.9 tok/s on a 12GB RTX 3060: Benchmarking Qwen4 35B A3B with Strata"
date: 2026-12-21 17:45:00 +0800
categories: [AI, Benchmarks]
tags: [local-llm, qwen4, moe, strata, rtx-3060, 12gb-vram, agentic-coding, speculative-decoding, opencode, benchmarks]
description: "Running Qwen4-35B-A3B-Compact on an older 12GB NVIDIA RTX 3060 with Strata v0.2.34: 53.87 tok/s weighted decode, 108.1 tok/s peak, 49.52 tok/s at 150K+ context, 80.0% MTP acceptance, and an honest breakdown of why a 1h 55m Spring Boot build stretched to 2.5 hours."
toc: true
mermaid: true
---

[![GitHub](https://img.shields.io/badge/GitHub-@allensandiego-181717?style=for-the-badge&logo=github)](https://github.com/allensandiego){:target="_blank" rel="noopener noreferrer"}
[![YouTube](https://img.shields.io/badge/YouTube-@aenlesan-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@aenlesan){:target="_blank" rel="noopener noreferrer"}

---

## ⚡ Can a 12GB RTX 3060 Run a 35B MoE Coding Agent?

In my [previous Qwen4 35B A3B benchmark]({{ '/posts/benchmarking-qwen4-35b-a3b-basalt-single-gpu-16gb/' | relative_url }}), **Basalt** hit **175.67 tok/s** on a single **RTX 5060 Ti 16GB**—but Basalt is strictly **Blackwell-only** (`sm_120` / `sm_121`). Older RTX 30-series and 40-series cards are unsupported.

So I pointed **OpenCode** at the **exact same Spring Boot 4.1.1 + Thymeleaf + Playwright Job Board MVP specification**, this time running on an older **12GB NVIDIA GeForce RTX 3060 (Ampere)** using the open-source **[Strata](https://github.com/Niko1221/Strata)** engine (`v0.2.34`, MIT) and `Qwen4-35B-A3B-Compact`.

The headline numbers across **192 requests**:
- **53.87 tok/s** weighted average decode (**108.1 tok/s** peak)
- **49.52 tok/s** weighted decode even above **150K+ context** (up to **179,652 tokens**)
- **1.52 s** median TTFT with **94.4%** prompt cache reuse (`17.28M / 18.30M` input tokens)
- **80.0%** MTP speculative-decoding acceptance (`224,103 / 280,091` draft tokens)
- **80.5%** of all generated tokens (`326,405 / 405,555`) went into hidden reasoning, explaining why a core build that passed `14/14` smoke checks at `~1h 55m` stretched to **2h 28m** before I stopped the session.

> **Uncut RAW Session:** If you want to watch the full 2.5-hour OpenCode run unedited, it's up on YouTube: [Full 2.5-Hour Uncut RAW OpenCode Session](https://youtu.be/gLBijCD2FHU){:target="_blank" rel="noopener noreferrer"}.

```mermaid
flowchart TD
    A["OpenCode: Spring Boot 4.1.1 Job Board MVP"] --> B["0:00-1:38 Explore, Plan & Core App Build (110 reqs)"]
    B --> C["1:38-1:55 Smoke Test & Fixes (49 reqs, 14/14 checks)"]
    C --> D["1:55-2:05 MockMvc Test Probe (16 reqs, AuthProbeTest)"]
    D --> E["2:05-2:28 3x 24K-tok Reasoning Loops (17 reqs)"]
    E --> F["Stopped manually at 147.99 min (192 reqs, 405.6K gen tok)"]
```

---

## 🧩 How Strata Fits 35B on 12GB VRAM

Unlike pure-VRAM engines, Strata (`Niko1221/Strata`) is designed for **12–24 GB consumer GPUs** by splitting work across **VRAM, system RAM, and SSD**:

![Strata MoE Memory Tiering](/assets/img/posts/qwen4-35b-a3b-strata-12gb/strata_moe_tiers_3d.jpg)

- **GPU (VRAM):** Keeps attention and DeltaNet mixers, gated-residual weights, routers, shared experts, output head, MTP draft layer, hot KV cache (streaming older KV from RAM past 64K), and an adaptive hot-expert cache.
- **System RAM:** Pins all experts in host memory and computes cold experts concurrently on the CPU (`AVX-512` / `AVX2` / `ggml`), plus holds the `11.52 GB` `Qwen4-35B-A3B-PLE-Q4.gguf` lookup table.
- **SSD:** Reads an n-gram lookup table through OS page cache.
- **Hardware reach:** Supports NVIDIA RTX 20/30/40/50 series, AMD Radeon, Intel Arc, and Apple Silicon.

### Test Setup

| Component | Specification | Notes |
| :--- | :--- | :--- |
| **Inference GPU** | **NVIDIA GeForce RTX 3060 12GB** (Ampere) | Single 12GB GPU |
| **Server Host** | AMD Ryzen 5 5600 • 32 GB DDR4-3200 | Windows 11 inference host |
| **Client** | MacBook Air M4 24GB | Running OpenCode over LAN |
| **Engine** | **Strata `v0.2.34`** (MIT) | OpenAI/Anthropic-compatible local server |
| **Model Pack** | `Qwen4-35B-A3B-Compact.strata` (`11.49 GB`) | ~2.13 bits/expert avg; `PLE-Q4.gguf` (`11.52 GB`) + `MTP.strata` (`0.38 GB`) |
| **App Stack** | Java 21 • Spring Boot 4.1.1 • Thymeleaf • Spring Security • JPA • H2 • CoreUI | Same baseline & PRD as the Basalt benchmark |

![Test Case: Spring Boot 4.1.1 Job Board PRD](/assets/img/posts/qwen4-35b-a3b-strata-12gb/slide_01_test_case_prd.png)

---

## 📊 Telemetry: Speed, Context Scaling & 80% MTP Acceptance

Across **192 requests** (`191` completed, `1` disconnected when stopped) over **147.99 minutes** (`141.89 min` / `95.9%` active LLM time), Strata processed **18,302,366 prompt tokens** (`94.4%` cached) and generated **405,555 completion tokens**.

![Strata Speed & MTP Telemetry](/assets/img/posts/qwen4-35b-a3b-strata-12gb/slide_03_telemetry_speed.png)

| Metric | Value |
| :--- | :--- |
| **Weighted Avg Decode** | **53.87 tok/s** |
| **Peak Decode** | **108.1 tok/s** |
| **Weighted Prefill (Peak)** | **1,162.21 tok/s** (`1,464.4 tok/s` peak) |
| **Median TTFT** | **1.52 s** |
| **Prompt Cache Hit Rate** | **94.4%** (`17,279,699 / 18,302,366` input tokens) |
| **MTP Speculative Acceptance** | **80.0%** (`224,103 / 280,091` draft tokens) |
| **Max Context Reached** | **179,652 tokens** |
| **Reasoning vs. Visible Tokens** | **80.5%** reasoning (`326,405`) / **19.5%** visible (`79,150`) |

### Context Scaling

Decode throughput stayed remarkably flat as the context window filled up:

| Context Bucket | Requests | Generated Tokens | Weighted Decode |
| :--- | ---: | ---: | ---: |
| **0–50K** | 46 | 24,597 | **54.98 tok/s** |
| **50–100K** | 61 | 132,692 | **53.34 tok/s** |
| **100–150K** | 42 | 140,145 | **58.15 tok/s** |
| **150K+** | 43 | 108,121 | **49.52 tok/s** |

Even past **150K tokens**, the RTX 3060 12GB held **49.52 tok/s**—plenty fast for an autonomous coding loop.

---

## ⏱️ Why Did a 1h 55m Build Stretch to 2.5 Hours?

Looking at the phase breakdown in `telemetry.json` answers the biggest question from the session: **did it actually take 2.5 hours to build the app?**

![Strata 2.5-Hour Timeline Breakdown](/assets/img/posts/qwen4-35b-a3b-strata-12gb/slide_04_telemetry_timeline.png)

| Phase | Time Window | Requests | Duration | Gen Tokens | Weighted Decode |
| :--- | :--- | ---: | ---: | ---: | ---: |
| **Explore & Plan** | `0:00 – 0:20` | 21 | 19.60 min | 50,968 | 48.20 tok/s |
| **Core App Build** | `0:20 – 1:38` | 89 | 78.48 min | 196,179 | 47.63 tok/s |
| **Smoke Test & Fixes** | `1:38 – 1:55` | 49 | 16.82 min | 39,457 | 51.17 tok/s |
| **MockMvc Test Probe** | `1:55 – 2:05` | 16 | 10.40 min | 30,129 | 54.31 tok/s |
| **Reasoning Loops & Disconnect** | `2:05 – 2:28` | 17 | 22.66 min | 88,822 | 86.49 tok/s |

- **The app itself was built and smoke-tested by `1:55`** (`14/14` smoke checks passing).
- The last **~33 minutes** were spent setting up `AuthProbeTest` and getting stuck in **3 consecutive ~24K-token hidden reasoning loops** (`80.5%` of all generated tokens across the run were hidden reasoning, likely amplified by `Compact`'s aggressive 2.13 bpw quantization).

---

## 🆚 Strata (12GB RTX 3060) vs. Basalt (16GB RTX 5060 Ti)

| Metric | Strata `v0.2.34` (RTX 3060 12GB) | Basalt `v0.7.3` (RTX 5060 Ti 16GB) |
| :--- | :--- | :--- |
| **GPU Requirement** | **RTX 20/30/40/50, AMD, Intel, Apple** | Blackwell only (`sm_120` / `sm_121`) |
| **Quantization / Pack** | `Compact` (~2.13 bpw, `11.49 GB`) | `STQ-3.000bpw` (`14.1 GiB`) |
| **Weighted Avg Decode** | **53.87 tok/s** | **175.67 tok/s** (init) / **172.52** (comb) |
| **Peak Decode** | **108.1 tok/s** | **327.4 tok/s** |
| **Median TTFT** | **1.52 s** | **0.70 s** |
| **Speculative Acceptance** | **80.0%** (MTP) | **69.40%** (`dflash2`) |
| **Max Context Tested** | **179,652 tokens** (`49.52 tok/s` at 150K+) | **229,518 tokens** (`178.09 tok/s` at 200K+) |
| **Active Inference Time** | 141.89 min (`192` reqs) | 33.12 min (`168` reqs) |
| **Automated Tests** | **4 / 4** (`AiApplicationTests` + `AuthProbeTest`) | **47 / 47** (JUnit 5 + Playwright E2E) |

![Strata vs Basalt Comparison](/assets/img/posts/qwen4-35b-a3b-strata-12gb/slide_05_strata_vs_basalt.png)

---

## 🛠️ Honest Code Review: What `Compact` Delivered

Comparing `completed` vs `baseline` across `src/` and `pom.xml`:
- **Codebase delta:** **64 added files**, **8 modified files**, **`+3,339` / `-36` LOC** (`pom.xml` unchanged; `16` model classes/enums, `9` repositories, `8` services, `9` controllers, `14` Thymeleaf templates, `schema.sql` + `data.sql` with `10` employers and `40` seeded jobs: `30` published, `5` draft, `5` closed).
- **`mvn -q -o compile`:** Exited `0`.
- **`mvn -o test`:** Passed **4/4** (`AiApplicationTests` 2/2 + `AuthProbeTest` 2/2) in `9.792 s`.

![Honest Code Review Summary](/assets/img/posts/qwen4-35b-a3b-strata-12gb/slide_02_code_review.png)

### What Worked Well
- ✅ **Solid security & ownership boundaries:** Server-side `CurrentUser.account()` resolution, `ROLE_CANDIDATE` enforcement, `requireOwned(...)` IDOR checks, and `404` filtering on `DRAFT`/`CLOSED` jobs.
- ✅ **Clean schema & `ExperienceCalculator`:** Interval-merging work experience math, foreign keys, `CHECK` constraints, and single-primary address enforcement.

### Where `Compact` Fell Short
- ❌ **Severe automated test gap:** Only `4` tests exist (`AiApplicationTests` unchanged from baseline + `AuthProbeTest`), skipping the full MockMvc authorization, IDOR, validation, and Playwright E2E suites required by the PRD.
- ❌ **Non-idempotent `schema.sql` / `data.sql`:** Bare `CREATE TABLE` statements forced `AuthProbeTest` to use a separate H2 database URL (`jobboarddb`).
- ❌ **Form & edge-case bugs:** Partial compensation validation errors redirect to `/applications` instead of re-rendering the form; concurrent duplicate applications can throw an unhandled HTTP 500; a future `startDate` on a current role crashes `/dashboard` and `/profile/work-history` with HTTP 500; and `register.html` lacks password validation.

---

## 🧮 Verdict: Worth It on 12GB?

- **For 12GB RTX 3060 owners:** **Yes, with caveats.** Getting **53.9 tok/s** (and **49.5 tok/s at 150K+ context**) from a **35B MoE** on an older 12GB card is genuinely impressive—especially since Strata is MIT-licensed and doesn't lock you into Blackwell hardware.
- **The trade-off:** `Qwen4-35B-A3B-Compact` compresses experts down to ~2.13 bits/expert (`89.29%` next-word match vs BF16), which showed up as **80.5% hidden reasoning overhead**, late-session reasoning loops, and missing test coverage compared to Basalt's `3.000bpw` 16GB run.

---

## 🔗 Related Reading

- [175+ tok/s on One 16GB GPU: Benchmarking Qwen4 35B A3B with Basalt on an RTX 5060 Ti]({{ '/posts/benchmarking-qwen4-35b-a3b-basalt-single-gpu-16gb/' | relative_url }})
- [35B Parameters, 3B Active: Benchmarking Qwen4 35B A3B for Agentic Coding on a 28.5 GiB Dual-GPU Rig]({{ '/posts/benchmarking-qwen4-35b-a3b-dual-gpu-agentic-coding/' | relative_url }})
- [Full 2.5-Hour Uncut RAW OpenCode Session (YouTube)](https://youtu.be/gLBijCD2FHU){:target="_blank" rel="noopener noreferrer"}

*All figures in this post are verified from `analysis/telemetry.json`, `analysis/code_review.md`, and `analysis/strata_facts.md`.*
