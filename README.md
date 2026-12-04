Hi ![](https://user-images.githubusercontent.com/18350557/176309783-0785949b-9127-417c-8b55-ab5a4333674e.gif)My name is Tun Theerut
===================================================================================================================================

Software Engineer · Tech Lead & System Architect [@T4 Labs](https://github.com/Slow-Inc) · AI Engineer + AI Research Engineer · Self Learning
-------------------------------------------------------

Full-stack, Backend & ML Systems, Inference Engine, Local LLM · **Architecture scope**

> I'm building **MIP (Model Integrated Protocol)**: a decoding-time protocol and software hub that sits *inside* the inference engine — computing exact math, ending loops, running sandboxed code, guarding tool calls, and steering retrieved facts in the model's own voice while an LLM is still thinking. **No training, no weight changes, no second model.**
> On a 4B model (Qwen3.5-4B NVFP4), the best config `stack` scores **118 / 120** by rule (**120 / 120** by API reader) vs **108 / 109** plain on 60 unseen questions (**+11 / −0**, p = 0.0005), **MIP-Sandbox** confirms **80 / 80** vs **54 / 80** on held-out Python program-output tasks (p = 1.5e-8), and software has put **0 wrong values** in **80,000+** checked insertions.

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
    C --> K["MIP-Search + DKS<br/>hesitation · 251M-atom store"]
    C --> T["MIP-Tools / MCP<br/>livelock guard · call steering"]
    C --> G["MIP-Syntax<br/>dynamic grammar ban"]
    M -->|"steered value"| R
    L -->|"close / rewind"| R
    S -->|"output / false-value ban"| R
    K -->|"steered fact"| R
    T -->|"guarded call / result"| R
    G -->|"ban invalid tokens"| R
```

- **MIP-Math & MIP-Antiloop (confirmed best config `stack`):** computes exact rational arithmetic (387 ops) at `=` and steers values in the thinking only; ends runaway loops and rewinds repeated answers without touching right ones.
- **MIP-Sandbox (Python mini-sandbox):** runs deterministic programs in a Windows AppContainer `--box` (verified twice across hash seeds), answering fixed program-output computations directly or banning proven-false values after `</think>` (`--code-ban`).
- **MIP-Tools / MCP Adapter & MIP-Syntax:** guards against repeated tool-call livelocks (`TL-gap`), steers tool slots/results, and applies dynamic grammar constraints (`llguidance`, 0.035 ms/step median) that ban only unparseable structure.
- **MIP-Search + DKS (Dynamic Knowledge System):** detects decoding-time hesitation from token probabilities (`SE1`), steps back before a guessed entity, and steers an extractive fact sentence from an offline SSD store (`DK1`: 251.5M Wikipedia atoms) into `<think>` in the model's own voice.
- **Engine-agnostic by design:** one token-channel protocol targeting llama.cpp, vLLM and [Strata-xeno](https://github.com/xenodeve/Strata-xeno), with no fine-tuning and no hidden-state access.

**What it buys, measured against the same model without MIP:**

| Test | Without MIP | With MIP |
|---|---|---|
| **Fresh unseen set (`fresh-1127`)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), 60 q × 2 = 120 pairs | 108 / 109 right (rule / reader) | **118 / 120 right** (**+11 / −0** reader, p = 0.0005) |
| **Final half (MATH-500 L3–4 + DeepMind)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), 60 q × 2 = 120 pairs | 91 / 97 right (rule / reader) | **111 / 117 right** (**+20 / −0** reader, p < 0.0001) |
| **Frozen set (`frozen9`)**, Qwen3.5-4B (NVFP4 · llama.cpp), 240 paired answers (DeepMind + MATH-500 L5) | 161 right | **215 right** (+54; API reader **216**, p = 9e-13) |
| **MIP-Sandbox (`PY4 (c)` `--code-answer`)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), held-out `py2gen` final half (40 q × 2) | 54 / 80 right | **80 / 80 right** (+26 / −0, p = 1.5e-8; arm half 320 / 320 vs 226 / 320 at **320 vs 2.67M tokens**, written by software) |
| **MIP-Tools (`TL-gap` livelock guard)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), final-half misses (18 q × 8 = 144 pairs) | 79 / 144 right · 55 stuck | **104 / 144 right · 0 stuck** (reader 20 vs 1 on samples 2–7, p = 1.0e-5) |
| **MIP-Search (`SE2` antiloop + `SE3 (a)` steered fact)**, Qwen3.5-4B (NVFP4 W4A8 · llama.cpp+MIP), PopQA + SimpleQA | 412 / 480 stuck · 36 right (`F`); oracle fork 1–2 right | **`SE2` 0 / 480 stuck · 69 right**; **`SE3 (a)` held-out check (oracle facts, 74 pairs): 17 vs 1** rule (p = 7.2e-5), **14 vs 2** reader (p = 0.0021) |
| **Arithmetic**, Qwen3.5-4B (bf16 GGUF · llama.cpp), DeepMind 160 | 120 / 160 · 261,731 tokens | **157 / 160 · 12,062 tokens (−95 %)** · 85 % faster |
| **Loop-prone questions**, Qwen3.5-4B (bf16 · vLLM · A100), 48 runs | 24 / 48 right · 21 with no answer | **37 / 48 right · 1 with no answer** (MATH L5 right median −40 % tokens) |
| **Native decode-loop execution**, Qwen3.8-Flash-Next (IQ2_XS · Strata-xeno) | 491 tok · 6.25 s (5-digit ×); 684K tok (LCB hard 20) | **137 tok (−72 %) · 2.80 s (−56 %)**; LCB **18 vs 17 at −60 % tokens**; hard reasoning tool route **0.71x–0.81x tokens** |

| Safety & engineering check | Result |
|---|---|
| Every value MIP wrote, re-checked exactly | **0 wrong** in **41,176** frozen + **39,046** live insertions; MathBackend **0 disagreements** in 31,064 cases |
| Held-out H3: 1,526 traces from 4 other model families (rules frozen before reading) | **94.4 %** of arithmetic caught |
| Non-intrusive guardrails on right answers | Replay **0 of 1,078** touched (`cover-cap`); `TL-gap` safety **0 right → wrong in 400 arm answers** (320 / 320 vs 316 / 320); `PY4e` `--code-ban` safety **22 / 22 vs 22 / 22** |
| Verification & integration gate | **2,451 unit tests** + **76 integration flag sets** passing · MIT licensed |

<sub>Every result names its model, build and machine, is paired against a control from the same setup, uses a hash split fixed before reading, and is scored by both a rule and an API reader with disagreements read by hand. Built on RTX 5060 Ti + RTX 4070 SUPER, tested on NVIDIA A100 / L4.</sub>

Catalog of every mechanism, plan and benchmark: [mip-research](https://github.com/xenodeve/mip-research) · [docs/INDEX](https://github.com/xenodeve/mip-research/blob/main/docs/INDEX.md) · [modules master plan](https://github.com/xenodeve/mip-research/blob/main/docs/plans/2026-12-02-modules-master-plan.md)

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

* 🌍  I'm based in Bangkok, Thailand
* 🎓  B.Sc. Mathematics with Computer Science, KMUTNB (Year 4)
* 🖥️  See my portfolio at [My Profile Website](https://sites.google.com/email.kmutnb.ac.th/xeno/work)
* ✉️  You can contact me at [xenodev2004@gmail.com](mailto:xenodev2004@gmail.com)
* 🚀  I'm currently building [mip-research](https://github.com/xenodeve/mip-research), [Strata-xeno](https://github.com/xenodeve/Strata-xeno) and [MangaDock](https://github.com/Slow-Inc/MangaDock) (my Senior Project)
* 🧠  I'm learning UX/UI

<a href="https://www.github.com/xenodeve" target="_blank" rel="noreferrer"><img
src="https://img.shields.io/github/followers/xenodeve?logo=github&style=for-the-badge&color=0891b2&labelColor=1c1917" /></a><a href="https://www.twitch.tv/momoexia__" target="_blank" rel="noreferrer"><img
src="https://img.shields.io/twitch/status/momoexia__?logo=twitchsx&style=for-the-badge&color=0891b2&labelColor=1c1917&label=TWITCH+STATUS" /></a>

### Skills


<p align="left">
<a href="https://docs.microsoft.com/en-us/dotnet/csharp/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/csharp-colored.svg" width="36" height="36" alt="C#" /></a><a href="https://git-scm.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/git-colored.svg" width="36" height="36" alt="Git" /></a><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/javascript-colored.svg" width="36" height="36" alt="JavaScript" /></a><a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/typescript-colored.svg" width="36" height="36" alt="TypeScript" /></a><a href="https://www.python.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/python-colored.svg" width="36" height="36" alt="Python" /></a><a href="https://code.visualstudio.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/visualstudiocode.svg" width="36" height="36" alt="VS Code" /></a><a href="https://developer.mozilla.org/en-US/docs/Glossary/HTML5" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/html5-colored.svg" width="36" height="36" alt="HTML5" /></a><a href="https://www.w3.org/TR/CSS/#css" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/css3-colored.svg" width="36" height="36" alt="CSS3" /></a><a href="https://tailwindcss.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/tailwindcss-colored.svg" width="36" height="36" alt="TailwindCSS" /></a><a href="https://reactjs.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/react-colored.svg" width="36" height="36" alt="React" /></a><a href="https://vitejs.dev/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/vite-colored.svg" width="36" height="36" alt="Vite" /></a><a href="https://nodejs.org/en/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/nodejs-colored.svg" width="36" height="36" alt="NodeJS" /></a><a href="https://www.mongodb.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/mongodb-colored.svg" width="36" height="36" alt="MongoDB" /></a><a href="https://www.mysql.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/mysql-colored.svg" width="36" height="36" alt="MySQL" /></a><a href="https://www.adobe.com/uk/products/photoshop.html" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/photoshop-colored.svg" width="36" height="36" alt="Photoshop" /></a><a href="https://www.adobe.com/uk/products/aftereffects.html" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/aftereffects-colored.svg" width="36" height="36" alt="After Effects" /></a><a href="https://www.adobe.com/uk/products/premiere.html" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/premierepro-colored.svg" width="36" height="36" alt="Premiere Pro" /></a><a href="https://metamask.io/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/metamask-colored.svg" width="36" height="36" alt="MetaMask" /></a><a href="https://cloud.google.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/googlecloud-colored.svg" width="36" height="36" alt="Google Cloud" /></a><a href="https://dotnet.microsoft.com/en-us/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/dot-net-colored.svg" width="36" height="36" alt=".NET" /></a><a href="https://www.linux.org" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/linux-colored.svg" width="36" height="36" alt="Linux" /></a>
</p>


### Socials

<p align="left"> <a href="https://discord.com/users/xeno.2004" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/discord-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/discord.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/discord.svg" width="32" height="32" /> </picture> </a> <a href="https://www.facebook.com/dgg.alpha" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/facebook-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/facebook.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/facebook.svg" width="32" height="32" /> </picture> </a> <a href="https://www.github.com/xenodeve" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github.svg" width="32" height="32" /> </picture> </a> <a href="http://www.instagram.com/alpha.tun" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/instagram-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/instagram.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/instagram.svg" width="32" height="32" /> </picture> </a> <a href="https://www.linkedin.com/in/xeno-undefined-b2441a2a7/" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/linkedin-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/linkedin.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/linkedin.svg" width="32" height="32" /> </picture> </a> <a href="https://www.youtube.com/@xeno.2004" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/youtube-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/youtube.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/youtube.svg" width="32" height="32" /> </picture> </a> <a href="https://www.twitch.tv/momoexia__" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/twitch-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/twitch.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/twitch.svg" width="32" height="32" /> </picture> </a></p>

### Badges

<a href="https://github.com/xenodeve" align="left"><img src="assets/top-langs.svg" alt="Top Languages" /></a>
