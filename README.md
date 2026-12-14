Hi ![](https://user-images.githubusercontent.com/18350557/176309783-0785949b-9127-417c-8b55-ab5a4333674e.gif)My name is Tun Theerut
===================================================================================================================================

Software Engineer · Tech Lead & System Architect [@T4 Labs](https://github.com/Slow-Inc) · AI Engineer + AI Research Engineer · Self Learning
-------------------------------------------------------

Full-stack, Backend & ML Systems, Inference Engine, Local LLM · **Architecture scope**

> **Supported by [ThaiSC, the NSTDA Supercomputer Center](https://thaisc.io/)** (สวทช.) on the **LANTA supercomputer**, POC R&D project **`pc701123` (MIPDKV)** (*2026-12-14 to 2027-02-11*). Results recorded before 2026-12-14 were run on local GPUs and Google Colab.
>
> I'm building two complementary inference-engine research projects — **MIP (Model Integrated Protocol)** and **DKV (Dynamic KVCache)**:
> - **MIP** sits *inside* the decode loop — computing exact math, ending loops, running sandboxed code, guarding tool livelocks, and steering retrieved facts in the model's own voice while an LLM is still thinking. **No training, no weight changes, no second model.** On Qwen3.5-4B NVFP4, `stack` scores **118 / 120** by rule (**120 / 120** by API reader) vs **108 / 109** plain on 60 unseen questions (**+11 / −0**, p = 0.0005); **MIP-Tools** confirms **474 / 480** vs **464 / 480** on a fresh 240-question set (p = 0.0065); **MIP-Search** confirms **28 vs 9 / 200** (**32 vs 10** reader, p = 3.0e-5) on a fresh 100-question set (oracle facts); **MIP-Sandbox** confirms **80 / 80** vs **54 / 80** (p = 1.5e-8); and software has put **0 wrong values** in **80,000+** checked insertions.
> - **DKV** is a **Dynamic Precision Attention** KV cache engine architecture for consumer PCs (`SFA16`: 3-bit KVarN VRAM shadow + nested `+4`-bit pinned Host RAM refinement, `0%` SSD in Phase 1). Phase 0–3 CUDA kernels and `llama.cpp` integration are **built and verified on dual GPUs** — hitting **38.64 tok/s** @ 262K (**+22%** vs `f16`, **+14%** vs `q4_0`) at **5,640 MiB** peak VRAM (1.05 GiB below `q4_0`, 6.0 GiB below `f16`) on RTX 5060 Ti, with **100% (96/96)** RULER free-running accuracy and **3/3** Needle passes (24K/65K/131K).

### Current research: MIP — Model Integrated Protocol ([mip-research](https://github.com/xenodeve/mip-research))

**The idea.** Most LLM research treats the model as a monolith, waiting for a new training idea to fix every weakness. MIP turns that research bottleneck into an engineering problem by treating the LLM as one component on a central bus: **the LLM reasons; software computes and handles the rest.** The name echoes MCP on purpose, because the two put software beside a model from opposite sides:

| | MCP (Model Context Protocol) | MIP (Model Integrated Protocol) |
|---|---|---|
| Where the software sits | outside the engine, behind a tool server | inside the inference engine, beside the decode loop |
| Who starts it | the model, by writing a tool call | the engine, handing MIP every token as it is decoded; the model calls nothing |
| How a result arrives | a tool result after a round trip, then the model goes on | steered straight into the token stream in the model's own voice, mid-thought |

**How it works.** The engine exposes one token channel (tokens and optional logits in; force, ban, bias, or close out). MIP's core collects the state, arbitrates through a trust gate, and routes to modular software components (**MIP Hub**):

```mermaid
flowchart LR
    R["Model reasoning<br/>(token stream)"] --> C["Token Channel & Arbiter<br/>collect · trust gate · voice rule"]
    C --> M["MIP-Math<br/>387 exact ops"]
    C --> L["MIP-Antiloop<br/>loop closers & rewind"]
    C --> S["MIP-Sandbox<br/>AppContainer Python box"]
    C --> K["MIP-Search<br/>hesitation · fact steering"]
    C --> T["MIP-Tools / MCP<br/>livelock guard · call steering"]
    C --> G["MIP-Syntax (parked)<br/>dynamic grammar ban"]
    M -->|"steered value"| R
    L -->|"close / rewind"| R
    S -->|"output / false-value ban"| R
    K -->|"steered fact"| R
    T -->|"guarded call / result"| R
    G -->|"ban invalid tokens"| R
```

- **MIP-Math & MIP-Antiloop (confirmed best config `stack`):** computes exact rational arithmetic (387 ops) at `=` and steers values in the thinking only; ends runaway loops and rewinds repeated answers without touching right ones.
- **MIP-Tools / MCP Adapter:** guards against repeated tool-call livelocks (`TL-gap`) with MIP-Antiloop, now confirmed on a **fresh unseen 240-question set (`B1F`)**; call opening and fixed-part steering are built and awaiting a bed with room.
- **MIP-Search:** detects decoding-time hesitation from token probabilities, steps back before a guessed entity, and steers a fact sentence into `<think>` in the model's own voice — confirmed on both the final half and a **fresh unseen 100-question set** with an oracle fact source; live retriever is in development.
- **MIP-Sandbox (Python mini-sandbox):** runs deterministic programs in a Windows AppContainer `--box` (verified twice across hash seeds), answering fixed program-output computations directly (`80 / 80` confirmed). The proven-false reply ban (`PY4e`) stopped under its own rule on the final half's fork stage (2 tuple-spelling escapes); **`PY4f`** (scorer-aligned membership test) is built with replay gates met and read rules committed, awaiting live measurement.
- **MIP-Syntax (parked, 2026-12-06):** dynamic grammar ban (`Ruling 14`) stays built for models that emit unparseable calls, but is closed for now after 15 measured sets (BFCL + JSONSchemaBench) left at most 3 questions with a parse break per set.
- **Engine-agnostic by design:** one token-channel protocol targeting llama.cpp, vLLM and [Strata-xeno](https://github.com/xenodeve/Strata-xeno), with no fine-tuning and no hidden-state access.

**What it buys, measured against the same model without MIP:**

| Test | Without MIP | With MIP |
|---|---|---|
| **Fresh unseen set (`fresh-1127`)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), 60 q × 2 = 120 pairs | 108 / 109 right (rule / reader) | **118 / 120 right** (**+11 / −0** reader, p = 0.0005) |
| **Final half (MATH-500 L3–4 + DeepMind)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), 60 q × 2 = 120 pairs | 91 / 97 right (rule / reader) | **111 / 117 right** (**+20 / −0** reader, p < 0.0001) |
| **Frozen set (`frozen9`)**, Qwen3.5-4B (NVFP4 · llama.cpp), 240 paired answers (DeepMind + MATH-500 L5) | 161 right | **215 right** (+54; API reader **216**, p = 9e-13) |
| **MIP-Tools + MIP-Antiloop (fresh set `B1F`)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), 240 q × 2 = 480 pairs | 464 / 480 right · 14 stuck | **474 / 480 right · 0 stuck** (**+12 / −2** rule & reader, p = 0.0065; 0 right → wrong in trade-off) |
| **MIP-Search (fresh unseen set, oracle facts)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), 100 q × 2 = 200 pairs vs MIP-Antiloop | 9 / 200 right (10 reader) | **28 / 200 right** (**+24 / −5** rule, p = 2.7e-4; **32 / 200** reader, **+26 / −4**, p = 3.0e-5; final half 27 vs 9 / 166) |
| **MIP-Antiloop on Search bed (PopQA + SimpleQA)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), 240 q × 2 = 480 runs | 33 right (36 reader) · 412 stuck | **69 / 480 right · 0 stuck** (same token budget: 2.087M vs 2.095M) |
| **MIP-Sandbox (`--code-answer`)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), final half (40 q × 2) | 54 / 80 right (15 stuck) | **80 / 80 right** (**+26 / −0**, p = 1.5e-8; every answer written by software, 0 wrong) |
| **Arithmetic**, Qwen3.5-4B (bf16 GGUF · llama.cpp), DeepMind 160 | 120 / 160 · 261,731 tokens | **157 / 160 · 12,062 tokens (−95 %)** · 85 % faster |
| **Loop-prone questions**, Qwen3.5-4B (bf16 · vLLM · A100), 48 runs | 27 / 48 right · 21 with no answer | **37 / 48 right · 1 with no answer** (MATH L5 right median −40 % tokens) |
| **Native decode-loop execution**, Qwen3.8-Flash-Next (IQ2_XS · Strata-xeno) | 491 tok · 6.25 s (5-digit ×) | **137 tok (−72 %) · 2.80 s (−56 %)**; hard reasoning tool route **0.71x–0.81x tokens** |

| Safety & engineering check | Result |
|---|---|
| Every value MIP wrote, re-checked exactly | **0 wrong** in **41,176** frozen + **39,046** live insertions; MathBackend **0 disagreements** in 31,064 cases |
| Held-out H3: 1,526 traces from 4 other model families (rules frozen before reading) | **94.4 %** of arithmetic caught |
| Non-intrusive guardrails on right answers | Replay **0 of 1,078** (`cover-cap`) & **0 of 915** (`V7`) touched; `MIP-Tools` trade-off **0 right → wrong in 320/320** vs 316/320; `PY4e` stopped cleanly on 2 spelling-gap closes (`PY4f` built & gated) |
| Model trust & licensing | Model doubts MIP values **4.1 %** vs **15.2 %** for its own · MIT licensed |

<sub>Every result names its model, build and machine, is paired against a control from the same setup, uses a hash split fixed before reading, and is scored by both a rule and an API reader with disagreements read by hand. Pre-2026-12-14 results were built on RTX 5060 Ti + RTX 4070 SUPER and tested on NVIDIA A100 / L4; next scale-up runs on NSTDA ThaiSC LANTA (`pc701123`).</sub>

Catalog of every mechanism, plan and benchmark: [mip-research](https://github.com/xenodeve/mip-research) · [docs/INDEX](https://github.com/xenodeve/mip-research/blob/main/docs/INDEX.md) · [modules master plan](https://github.com/xenodeve/mip-research/blob/main/docs/plans/2026-12-02-modules-master-plan.md) · [ERRATA](https://github.com/xenodeve/mip-research/blob/main/docs/ERRATA.md)

### Current research: DKV — Dynamic KVCache ([dynamic-kvcache](https://github.com/xenodeve/dynamic-kvcache))

**The idea.** VRAM on consumer PCs should be reserved for model **weights** (and hot experts) — especially on **Dense models**, where weight offloading is impractical. Instead of crushing long-context KV onto lossy `q4_0` or keeping a full-precision copy in RAM/SSD, DKV's confirmed **`SFA16`** design splits a **7-bit nested KVarN** representation across **VRAM** (`3-bit` resident shadow for every token + `bf16` sink/tail + `C=64` Delta-Page Ring Buffer) and **pinned Host RAM** (`+4-bit` refinement only, `0%` SSD in Phase 1). DKV is an **engine-level** Dynamic Precision Attention feature (separate from `mip-research`; MIP benefits from it as a user of the engine).

**How it works.** On every decode step, the current query scores all `T` tokens in VRAM via the `bf16` sink/tail + 3-bit KVarN shadow, selects the top 128 16-token units per KV head, fetches only ring-cache misses' `+4`-bit refinement from pinned Host RAM via a zero-copy GPU gather kernel (in-step, `0.391 ms` p50 over chipset-routed PCIe 4.0 x4), and runs one dense softmax over all `T` tokens. Nothing is evicted or dropped.

**Status (2026-12-14):** **Phase 0–3 engine & CUDA kernels are built and verified on dual GPUs** (RTX 4070 SUPER 12 GB + RTX 5060 Ti 16 GB) in `llama.cpp` (`-ngl 99 -fa 1`) + standalone `dkv_core/` (PR `#165`). Phase -1A offline replay and free-running RULER validation passed on held-out, confirming `SFA16`. **Next:** **Phase 4 scale-up** (multi-slot `-np 8..13`, Pure Transformers 14B–32B+, NVMe Tier 2 / 512K–1M+, state restore) and clean paper-grade re-measurement (`#182`) on LANTA (`pc701123`).

| Benchmark / Check | Baseline / Reference | DKV (`SFA16`) |
|---|---|---|
| **`llama.cpp` @ 262K** (Qwen3.5-4B-Q4_K_M, CUDA Graph ON · RTX 5060 Ti 16 GB) | `f16` 11,774 MiB · `q4_0` 6,714 MiB | **38.64 tok/s** (**+22%** vs `f16`, **+14%** vs `q4_0`, **+9.5%** vs `q8_0`) · Peak VRAM **5,640 MiB** (−1.05 GiB vs `q4_0`, −6.0 GiB vs `f16`) |
| **`llama.cpp` @ 131K** (RTX 5060 Ti 16 GB / RTX 4070 SUPER 12 GB) | `f16` 49.4 / 53.1 tok/s · `q4_0` 4,922 / 6,996 MiB | **51.28 / 54.75 tok/s** · Peak VRAM **4,790 / 6,755 MiB** (below `q4_0` on both cards) |
| **`dkv_core` CUDA kernel @ 131K** (`sm_89` + `sm_120`, 0 spills) | Naive 4,658 ms | Tensor-Core MMA K2 **5.50–5.88 ms** · 8-layer decode **6.58–7.02 ms** (**up to 707×**) · `O(1)` Epoch-Stamped Rollback **`0.000e+00`** |
| **Zero-copy RAM miss-fetch (`#132`)**, RTX 5060 Ti over PCIe 4.0 x4 PCH (`T = 131K`) | ~486 unit misses, 1.99 MB/token | **0.391 ms** p50 / **0.473 ms** p99 (~3–4% of a 12.2 ms decode step, `0%` SSD) |
| **Engine correctness** (PR `#165`) | Dense `f32`-KV reference | Smoke & 220-tok cross-encode **byte-identical** (Graph ON == OFF == dense); 24K / 65K / 131K Needles **3/3 PASS** |
| **Free-running RULER (`#137`)**, Qwen3.5-4B `bf16` HF (`65–68K` & `≈ 136K`, 96 items) | `bf16` / `q8_0` / `q4_0` 100.0% | **`SFA16` 100.0% (96/96)** · 0 discordant items |
| **Offline HF quality & memory (`#147`, weak/archive — see caveat)**, LongBench v2 `75–130K` | `q4_0` VRAM 0.28125× · `q8_0` total 0.53125× | Median KL **1.016×** `q8_0` / **0.126×** `q4_0` (18/18 wins vs `q4_0`); KV VRAM max **0.2456×** `bf16`, VRAM + RAM max **0.4920×** |

<sub>**Honesty & errata notes:** `#147` re-read the 18 LongBench v2 rows from `#121` and is archive-only (`DKV-26`); paper-grade numbers await `#182`. On the `llama.cpp` engine itself, `SFA16` has not yet reproduced the offline HF KL ratio: a clean-path diagnostic run (4B F16 weights, 12 PG-19 books) measures **2.18×** `[1.67, 2.83]` plain `q8_0` at 16K and **4.93×** `[3.87, 6.26]` at 64K (`DKV-33`). Docs: [dynamic-kvcache](https://github.com/xenodeve/dynamic-kvcache) · [dynamic-precision-attention](https://github.com/xenodeve/dynamic-kvcache/blob/main/docs/dynamic-precision-attention.md) · [benchmarks](https://github.com/xenodeve/dynamic-kvcache/blob/main/docs/benchmarks.md) · [ERRATA](https://github.com/xenodeve/dynamic-kvcache/blob/main/docs/ERRATA.md).</sub>

### MangaDock: AI manga translation platform

[MangaDock](https://github.com/Slow-Inc/MangaDock) is my **Senior Project** at KMUTNB. It lets people read manga that has no Thai edition. It translates the text inside each page with AI and sets the Thai back into the speech bubbles, alongside a community forum, a creator studio, a coin wallet and an Android app. At [T4 Labs](https://github.com/Slow-Inc) I'm Tech Lead and architecture owner across its three services: Next.js, NestJS and a Python GPU inference server. **Live at [hayateotsu.space](https://hayateotsu.space).**

**Detect** (DBNet, YOLOv8-seg) → **OCR** (vision-LLM fallback) → **Translate** (LLM, one request per page, glossary for names) → **Inpaint** (LaMa; FLUX only on complex backgrounds) → **Render** (Thai word-aware line breaks) → only the changed patches are sent to the reader

| what | measured |
|---|---|
| Translation server, multi-GPU | 22 s → **4.36 s per page** (5 workers, −80 %) |
| A whole episode, translated async | first page readable at **~14 s** instead of ~43 s for 14 pages |
| Where a page's time goes | **83 %** is the LLM call; GPU work is only ~17 % |
| Thai layout match | **40–50 % → 90–95 %** with word-aware line breaking |
| Cache leader crash | stuck queue **38 s → 17 s** |
| Tests passing | 1,014 backend · 235 mobile · 169 cache |

<sub>Measured on an RTX 4070 SUPER 12 GB + RTX 5060 Ti 16 GB.</sub>

![MangaDock system architecture: clients through a Cloudflare tunnel to Next.js, a multi-node NestJS backend with a Redis-elected leader, the MIT GPU translation server with five workers, and the L1/L2/L3 cache with Supabase and R2](assets/mangadock-architecture.png)

### Systems engineering focus

- **Resilient multi-tier state:** designed MangaDock's L1 in-process cache, shared L2 Redis cache and disk-backed L3 recovery layer as a write-behind system rather than a simple buffer
- **Failure recovery:** leader election, dirty queues, batch persistence, retry/dead-letter handling and recovery paths across Redis, local persistence and Supabase
- **Atomic payments:** coin unlocks run in one SQL function, so a double click charges once; top-ups are HMAC-checked and idempotent
- **Engineering enablement:** a docs portal of 369 documents, 42 ADRs and 25 interactive system simulations, so a small team can build and hand off safely
- **AI-assisted engineering:** use coding agents as adversarial reviewers to surface edge cases while retaining architectural ownership and final implementation decisions
- **Measurement discipline:** every mechanism is reported as *caught / should have caught*, rules are frozen before a fresh held-out set is read, and every disagreement is read by hand

### Core stack

| Layer | Technologies |
|---|---|
| **Inference & ML systems** | Python, C++, CUDA, llama.cpp, vLLM, PyTorch, Hugging Face, ONNX / TensorRT |
| **Backend & distributed state** | TypeScript, Node.js, NestJS, C# / .NET, Redis, PostgreSQL / Supabase, MongoDB, MySQL |
| **Frontend & product** | React, Next.js, Vite, Tailwind CSS |
| **Infrastructure & tooling** | Linux, Git, Docker, Cloudflare, Google Cloud, Windows AppContainer sandboxing |

### Background & contact

- **Location:** Bangkok, Thailand
- **Education:** B.Sc. Mathematics with Computer Science, KMUTNB (Year 4)
- **Active projects:** [mip-research](https://github.com/xenodeve/mip-research) (Model Integrated Protocol), [dynamic-kvcache](https://github.com/xenodeve/dynamic-kvcache) (Dynamic KVCache), [Strata-xeno](https://github.com/xenodeve/Strata-xeno) (local inference engine), and [MangaDock](https://github.com/Slow-Inc/MangaDock) (Senior Project, live at [hayateotsu.space](https://hayateotsu.space))
- **Links:** [Portfolio](https://sites.google.com/email.kmutnb.ac.th/xeno/work) · [xenodev2004@gmail.com](mailto:xenodev2004@gmail.com)

<a href="https://www.github.com/xenodeve" target="_blank" rel="noreferrer"><img src="https://img.shields.io/github/followers/xenodeve?logo=github&style=for-the-badge&color=0891b2&labelColor=1c1917" /></a>

### Socials

<p align="left"> <a href="https://discord.com/users/xeno.2004" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/discord-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/discord.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/discord.svg" width="32" height="32" /> </picture> </a> <a href="https://www.facebook.com/dgg.alpha" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/facebook-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/facebook.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/facebook.svg" width="32" height="32" /> </picture> </a> <a href="https://www.github.com/xenodeve" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github.svg" width="32" height="32" /> </picture> </a> <a href="http://www.instagram.com/alpha.tun" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/instagram-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/instagram.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/instagram.svg" width="32" height="32" /> </picture> </a> <a href="https://www.linkedin.com/in/xeno-undefined-b2441a2a7/" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/linkedin-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/linkedin.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/linkedin.svg" width="32" height="32" /> </picture> </a> <a href="https://www.youtube.com/@xeno.2004" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/youtube-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/youtube.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/youtube.svg" width="32" height="32" /> </picture> </a> <a href="https://www.twitch.tv/momoexia__" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/twitch-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/twitch.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/twitch.svg" width="32" height="32" /> </picture> </a></p>

### Languages

<a href="https://github.com/xenodeve" align="left"><img src="assets/top-langs.svg" alt="Top Languages" /></a>
