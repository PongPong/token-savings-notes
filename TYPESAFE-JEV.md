# TypeSafe Jev (System One) — for token-aware agents

Short companion to `NOTES.md`. Keep the main playbook thin; put detail here.

**What it is:** Jev is TypeSafe AI’s **System One** model. It does **not** write prose or code. You send **state** (text or JSON) plus typed **questions**. It returns choices, scores, or yes/no probabilities — in parallel, usually in tens to hundreds of milliseconds.

**Official:** [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) (15 Sep 2026) · [typesafe.ai](https://typesafe.ai) · skill: [typesafe-ai/skills](https://github.com/typesafe-ai/skills)

**API shape:** `POST /v1/systemone` with `model` (e.g. `jev-latest`), `state`, and `questions` (`noul` / `choice` / `score`). Also via Vercel AI Gateway as `typesafe-ai/jev`.

**Landscape:** [Jev vs djev vs Laya vs OpenJev vs SemIf](#alternatives-landscape-decision-backends) — Hugging Face blog, 23 Sep 2026. [Nimble](#nimble) sits in that section as a later open recipe (outside the JevBench snapshot). [Local scoring with SGLang](#local-scoring-sglang) is a tutorial for that scoring path on a stock open LLM. [StartLux-Decision](#startlux-decision) is a later open model family (0.8B–27B; weights non-commercial). Operating-model choice. **Not** a token-%.

## Why it matters for token spend

Coding agents and chat LLMs burn tokens on **every** routing, guardrail, and “is this urgent?” step. Jev is meant to be a **cheap decision primitive** so the frontier LLM only runs when you need generation or deep reasoning.

| Claim | Source | How to treat it |
| --- | --- | --- |
| Input **$0.042 / MTok**; output **free** | TypeSafe launch blog | Price list — verify live |
| End-to-end **~70–500 ms** (often ~100 ms) | TypeSafe launch blog | Latency from their region; measure yours |
| Up to **~193.6× faster / ~444.6× cheaper** on workflow evals | TypeSafe homepage / blog | **Author ceiling**; they say high end of real-world |
| Batching many questions in one call can be **~12× cheaper / ~10× faster** than one-question-per-call | Flavio / TypeSafe cookbook pattern (speculative fan-out) | Depends on long shared state |
| Doom bot ~**10 queries/s** ≈ **~$7/hour** | TypeSafe fun demos | Demo cost, not your bill |

**House rule:** Jev cuts the **decision** slice of the bill. If most spend is long coding context, savings stay small. Measure cost **per solved task**, not only per token (same lesson as NOTES metering + bisonbear2).


## Open-weights alternative: Laya

**Repo:** [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) (~4.0k★, **Apache 2.0**) · PyPI `laya` · HF [convaiinnovations/laya](https://huggingface.co/convaiinnovations/laya).

**What it is:** Self-hostable **non-autoregressive System 1** decision engine — same primitive family as TypeSafe Jev (`choice` / `score` / `noul` over a state) in **one forward pass**, no text generation. Multilingual Router picks a checkpoint per request. Position it as an **open-weights / $0 self-hosted** alternative when you cannot or will not call TypeSafe’s closed API.

| | TypeSafe Jev (NOTES default) | Laya (open weights) |
| --- | --- | --- |
| Weights / license | Closed API | **Apache 2.0** checkpoints |
| Cost shape | ~$0.042/MTok input (verify live) | **Self-host** (GPU/CPU your bill) |
| API shape | `state` + typed questions | Same idea: `predict(state, questions)` |
| Latency (author / 3P) | Blog ~70–500 ms; 3P p50 often cited ~236–276 ms | README T4: ~**33–40 ms** / 1 q; multilingual ~**7.2 ms/q** batched |
| Languages | Product focus EN (check live docs) | English + **100+** via `laya-multilingual` + `Router` |
| High-cardinality Choice | Strong (README: Jev up to ~255 options) | Weaker at default head budget (Banking77); raise `head_max_len` or hierarchical Choice |

### Checkpoints + Router

| Checkpoint | Encoder | Params | Context | Use |
| --- | --- | --- | --- | --- |
| `laya` | ModernBERT-large | 421M | 512 | English |
| `laya-multilingual` | mmBERT-base | 322M | 1024 | 100+ languages (faster) |
| `laya-typed-decisions` | ModernBERT-large | 421M | 1024 | Typed-decisions workflows |
| **`Router(preload=True)`** | — | — | — | Detects script/language (&lt;1 ms) → dispatches checkpoint |

**Presets (map to NOTES / Jev use cases):** `laya.router_questions()` (cheap vs frontier), `guard_questions()`, `moderation_questions()`, `triage_questions()`.

### How it maps onto Jev use cases here

Same patterns as §1–§9 and fast-jev-compaction: swap the decision backend when self-hosting is required. Keep **code-listed** Choice options (minecraft-agent style). For compaction / keep-drop tools, you’d reimplement the asker against `agent.predict` / `Router` — Laya is not a drop-in Claude Code plugin.

### Honest limits (from Laya README — do not oversell)

- **Base checkpoints ≈ chance** on typed-decisions zero-shot; fine-tune for domain (typed-decisions FT **0.766** vs published Jev **0.727** — **author table**, different sample/prompt setup; Jev numbers “never measured here”).
- **&gt;~20–50 Choice options:** default token budget per label is tiny; raise `head_max_len` / `max_len` or split coarse→fine. Jev currently easier out-of-the-box for 50+ options.
- English checkpoint **collapses** on non-Latin (e.g. Khmer 0.000 @ high confidence) — **always route**; don’t trust raw confidence alone.
- Fit **temperature** for calibration before gating on confidence (ECE improves a lot after fit).
- Soft distribution matching and raw ECE: places where published Jev still leads — see their [BENCHMARKS.md](https://github.com/NandhaKishorM/laya/blob/main/BENCHMARKS.md).

**House rule:** Prefer TypeSafe Jev when you want a managed API and high-cardinality Choice without tuning. Prefer **Laya** when you need open weights, offline/VPC, multilingual routing, or $0 inference at the model layer. Measure your own latency and accuracy; don’t put either side’s leaderboard Δ on the Savings cheat sheet as a token-%.

**Bench note:** [Alternatives landscape](#alternatives-landscape-decision-backends) records the Sep 2026 zero-shot JevBench rank for Laya. Fine-tune for production still stands. That rank is **not** a token-%.

```bash
pip install laya
# Router(preload=True) for production; or laya.load("convaiinnovations/laya")
```

### Apple Silicon: laya-mlx

**Repo:** [mizorewww/laya-mlx](https://github.com/mizorewww/laya-mlx) (~3.8k★ as of ~2026-09-22, **Apache-2.0**, Python) · PyPI `laya-mlx` · HF `aac6fef/laya-mlx`, `aac6fef/laya-multilingual-mlx`, `aac6fef/laya-typed-decisions-mlx` · [README.zh-CN.md](https://github.com/mizorewww/laya-mlx/blob/main/README.zh-CN.md) (CN-audience note).

**What it is:** Independent **native MLX** runtime for the same Laya `choice` / `score` / `noul` shape on **Apple Silicon**. No text generation. No PyTorch or Transformers runtime. No cloud API for inference. **Not** official Convai Innovations. This repo is inference + conversion; RLCD and fine-tuning stay upstream.

**Requires:** Apple Silicon, Python 3.11+, macOS 14+.

**Author latency** (M3 Max, FP16, [BENCHMARKS.md](https://github.com/mizorewww/laya-mlx/blob/main/BENCHMARKS.md) — attribute; **not** a token-%):

- One short EN question: P50 **13.42 ms** / P95 **13.92 ms**. Multilingual: P50 **7.39 ms** / P95 **7.79 ms**.
- 50-question throughput: EN **146.8 q/s**, multilingual **395.0 q/s** (`batch_size=64` for that measurement; API default is 16).
- Peak MLX alloc, one short question: **943.6 MiB** EN / **687.6 MiB** multilingual.
- **0 output tokens** (decision heads, not autoregressive).
- Port fidelity: **63/63** validation questions matched the upstream selected answer in FP32 and FP16 (**378/378** comparisons). Fixture fidelity, not universal accuracy.
- Snake demo exists. Figures above are the one-question API bench, not Snake frame time. Optional optimize path (author): **75.40 moves/s** on a paired M3 Max test — gameplay latency, not a token-%.

```bash
pip install laya-mlx
# laya.load("aac6fef/laya-mlx"); CLI: laya-mlx predict
```

**House rule:** Keep upstream Laya for weights, Router, and fine-tune. Use **laya-mlx** on a Mac for local MLX inference. Do **not** put these ms / q/s figures on the Savings cheat sheet as a session token-%.

## Alternatives landscape (decision backends)

Five **System One** stacks from the HF comparison, plus [Nimble](#nimble) (open recipe; outside that JevBench snapshot), a [local SGLang scoring tutorial](#local-scoring-sglang), [StartLux-Decision](#startlux-decision) (open models; outside that snapshot), and [raven-1](#raven-1) (trajectory evaluation; outside that snapshot). The stacks, Nimble and StartLux-Decision return a typed decision (`choice` / `score` / `noul`, or Nimble’s flat enum / boolean / ordered score). The tutorial scores single-token labels on a stock open LLM. raven-1 answers questions about an agent log and returns evidence spans. None of these paths writes prose or code.

**Source:** [Jev ai vs djev vs Laya vs OpenJev vs SemIf: Which Decision Model Should You Use?](https://huggingface.co/blog/sora-2/jev-ai-vs-djev-vs-laya-vs-openjev-vs-semif-which-d) — Hugging Face, **23 Sep 2026**. Blog account: alchemication-pfpt. The article author (sora-2) posted the repo links in the comments. Those links are the ones used below.

The post uses a published **JevBench v1.3.0** snapshot (September 2026). Shared method: **52** systems, **534** decisions (**72** easy / **96** standard / **146** judge / **220** hard). Composite = intelligence + calibration + speed + cost. Treat it as a dated decision aid. It is **not** a product guarantee and **not** a session token-%.

| System | Operating model | Best fit | JevBench composite |
| --- | --- | --- | --- |
| **Jev 1.13.0** | Hosted production API. Typed decisions. Calibrated probabilities. Text and JSON. | Managed routing, scoring, guardrails. No GPU to run. | **#1 · 74.4** |
| **SemIf** | Self-hosted logit reader. Bench config cites Qwen3.5-4B. MIT code. Weights keep their own licences. | Data stays in-network. You own the GPU and the calibration. | **#2 · 73.1** |
| **djev** | Hosted API. Speed plus native image and camera. Probabilities documented as experimental. | Fast visual prototypes. Confirm preview terms live. | **#3 · 73.0** |
| **OpenJev** | Self-hosted Jev-compatible `/v1/systemone`. Images. Thinking mode. GPU or Apple Silicon. | Familiar request shape inside your network. | **#11 · 66.4** |
| **Laya** | Open weights. Self-host. Fine-tune. Detail stays in the [Laya](#open-weights-alternative-laya) section above. | Offline or multilingual **after** you fine-tune. | **#33 · 54.4** |

**Laya rank:** **#33 / 54.4** is the blog’s **zero-shot** aggregate. Hard tier in that comparison: Jev **74.1%** vs Laya **34.1%**. Intelligence **85.7** vs **45.8**. Context: Jev up to **64k** vs Laya **512**. Read #33 as that zero-shot setup. Fine-tuned production use is a different sample — see Honest limits in [Open-weights alternative: Laya](#open-weights-alternative-laya).

What the composite hides (same snapshot; attribute to the HF blog / JevBench):

| Split | Figure | How to read it |
| --- | --- | --- |
| Calibration | Jev **82.7** · SemIf **72.6** · djev **65.4** · OpenJev **64.8** | Matters when code routes on a probability |
| Hard tier, default vs default | Jev **74.1%** · djev **69.5%** · OpenJev **65.5%** · SemIf **59.5%** | Default configs only |
| OpenJev thinking | **78.2%** hard · **88.0** intelligence | Separate operating point. Do not mix into the default row |
| Speed axis | djev **91.4** · SemIf **83.7** · Jev **83.3** · OpenJev **83.2** | Latency score, **not** a token-% |
| Judge tier | SemIf **95.2%** · Jev **94.5%** | SemIf leads this slice |

### djev

**What:** Hosted decision API. Native images, image options, and live camera frames. Typed shapes match the Jev family. [Repo](https://github.com/Davipar/djev-dev). Jev docs from the author comment: [docs.typesafe.ai/introduction](https://docs.typesafe.ai/introduction).

**When:** Speed or visual input is the constraint. You can treat the probability output as experimental until your own set says otherwise.

**Caveats:** Calibration and hard-tier sit below Jev on the snapshot above. Speed axis leads. The blog calls djev a **free preview with announced pricing**. Preview terms change. **Verify live.** This pack does not record a price.

### OpenJev

**What:** Self-hosted server. Compatible `/v1/systemone` request shape. The comparison page: up to **eight** images per request; a **24GB** NVIDIA GPU or Apple Silicon; a thinking mode with its own quality/latency point. [Repo](https://github.com/razorback16/openjev).

**When:** You want images or a Jev-shaped API inside your network, and you will operate the runtime.

**Caveats:** On the **default** comparison, calibration and hard-tier sit below Jev. Speed is close (83.2 vs 83.3). Thinking mode (**78.2%** hard, **88.0** intelligence) is a different setup. Keep it out of default-vs-default claims.

### SemIf

**What:** Open-model logit reader. Primary bench config cites **Qwen3.5-4B**. Code is **MIT**. Upstream weights keep their own licences. Inference stays in your environment. [Repo](https://github.com/TheoLeeCJ/SemIf-OpenJev).

**When:** Data must stay in-network, a GPU is already busy, and the team will fit thresholds per workload.

**Caveats:** Composite is close to Jev (#2, 73.1 vs 74.4). The gap is uneven: SemIf leads the judge tier; Jev leads hard tier (**74.1%** vs **59.5%**) and calibration (**82.7** vs **72.6**). You own the GPU, the serving stack, and calibration.

### Nimble

**Repo:** [bespokelabsai/nimble](https://github.com/bespokelabsai/nimble) (**1,852★ as of 2026-09-27**) · model [bespokelabs/Bespoke-Nimble-9B](https://huggingface.co/bespokelabs/Bespoke-Nimble-9B) (also [Bespoke-Nimble-9B-v2](https://huggingface.co/bespokelabs/Bespoke-Nimble-9B-v2); HF model card: Apache 2.0). README tagline: **Data, Model, Recipe for an open Jev**. Outside the JevBench snapshot above.

**What:** Local typed decisions from a flat schema: enum **Choice**, boolean **Noul**, ordered **Score**. The scorer reads candidate **answer-token logits** (no generated JSON, no chain-of-thought). Base is **Qwen3.5-9B + LoRA**. Mac Apple Silicon uses MLX `ParallelScorer` (shared context once). NVIDIA uses BF16 CUDA (each field is scored with the full prompt). Local inference needs no TypeSafe API key. Text only. Inspiration: TypeSafe Jev System One, and the serving method in [Niels Rogge’s note on Jev decoding](https://x.com/NielsRogge/status/2100239244501430438). The README says training uses **hard reference labels** and did not distill from Jev.

**When:** You want a published data, train, and serve recipe on your own machine. README: the 9B weights alone are about **18 GB** before runtime headroom. The project was built in one day; expect rough edges. Measure it on your tasks.

**Contrastive recipe:** Flip one focus fact so the label flips; keep the pair, and its source family, in the same split. Published training set **2,676** / held-out **324**. Labels are synthetic.

**Held-out 324** (author README — synthetic labels, **162** contrastive pairs, **six** source families; a narrow test). Agreement with those reference labels:

| Model | Agreement |
| --- | --- |
| Bespoke-Nimble-9B | **90.12%** (292/324) |
| Jev 1.13.0 | **93.21%** (302/324) |
| Qwen3.5-9B untuned | **66.36%** (215/324) |
| Qwen3.8-27B untuned | **84.88%** (275/324) |

**Author latency** (ms per example, one question — timing, **not** a token-%): Nimble on H100 (n=120) median **106 ms**; Nimble on M5 Pro 64GB (n=324) median **444 ms**; Jev API (n=324) median **246.7 ms**.

**Checkpoint:** The 24 Sep 2026 release uses an **8,192**-token context, up to **255** choices, and default **T=1.0** (no separate temperature fit on this checkpoint). Fitted **T=2.179** belongs to original revision `93ec5d6ff1a9cd31d6cc0e0c58d312465d36de7c`; v2 keeps its own transferred default. Leave 2.179 off the latest checkpoint.

**Guides:** [scoring](https://github.com/bespokelabsai/nimble/blob/main/docs/PARALLEL_SCORING.md) · [public benchmarks](https://github.com/bespokelabsai/nimble/blob/main/docs/PUBLIC_BENCHMARKS.md) · [contrastive curation](https://github.com/bespokelabsai/nimble/blob/main/docs/TRAINING_EVAL_CURATION.md) · [Modal serving](https://github.com/bespokelabsai/nimble/blob/main/docs/MODAL_SERVING.md).

**House rule:** Use **Nimble** for the self-hosted open recipe. Use managed **Jev** for a hosted API when you are not running the GPU. Measure your tasks. Leave the agreement percentages and the millisecond figures off the NOTES Savings cheat sheet. They are decision quality and latency, **not** a token-%.

<a id="local-scoring-sglang"></a>

### Local scoring with SGLang (tutorial)

**Source:** [Build your own Jev (100% local)](https://blog.dailydoseofds.com/p/build-your-own-jev-100-local) — Avi Chawla, Daily Dose of DS, **22 Sep 2026**.

**What:** A tutorial for the **scoring inference path**. It is not the full Jev system. There are no Jev weights, no RLCD, and no calibration stack. Many agent steps only need a pick among answers the application already knows (support team, route, and similar). The walkthrough does that on a stock open LLM through SGLang.

**Peers:** [SemIf](#semif) is a logit-reader product. [Nimble](#nimble) is a trained open recipe. [Laya](#open-weights-alternative-laya) uses non-autoregressive heads. This subsection is DIY next-token label scoring. The model stays a normal causal LLM.

**How:** The prompt ends at `Label:`. Map each choice to a **single-token** label (`A` / `B` / `C`). Call `/tokenize` and reject a label that is not exactly one token. Multi-word phrases need sequence scoring, and length then affects the comparison. Call `/v1/score` and read the next-token logits for those IDs. A restricted softmax over those logits is the distribution. Application code maps the labels back to the semantic choices. Callers send meanings such as billing. They do not send token IDs, and they do not receive `A` / `B` / `C`. The article’s local server is SGLang. The worked example uses Qwen 2.5. The deployed demo also lists Qwen 3, SmolLM2, TinyLlama, and a DeepSeek-R1 distill. Link out for the script. Do not paste it here.

**Vs structured JSON:** A schema such as `{"team": "billing"}` still emits tokens one by one (braces, field name, value). Scoring reads the first next-token vector and stops. Generate when the text is unknown before inference. Score when the choice set is already known and a label plus a distribution is enough.

**Calibration:** In the article’s illustration, **0.91** means that choice took 91 percent of the probability **mass among the three listed labels**. It does not mean the model is correct 91 percent of the time. Measure correctness on labeled examples. Thresholds (top score, gap to second) live in application code, where you can test them.

**Escape:** If the list may be incomplete, add **OTHER** or **ESCALATE**. Restricted softmax otherwise assigns all mass to the named choices, including when none of them is right.

**Author latency demo:** The same SGLang server runs two lanes. The scoring lane calls `/v1/score` and returns no generated tokens. The generate lane calls `/v1/chat/completions` with up to **32** tokens. The side-by-side uses **Qwen/Qwen3-4B-Instruct-2507**. Treat this as **author demo / timing**. It is **not** a session token-%. Leave it off the NOTES Savings cheat sheet.

**Related infra:** The post also links [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter), a unified harness protocol that includes System One by Jev. That repo is not this scoring recipe. No savings figure is recorded for it.

**House rule (Pong L / PongPong):** Use this when you want the scoring path on a model you already serve, and you will own thresholds and the escape label. It does not replace Jev’s weights or calibration. Do not turn the author demo into a token-%.

<a id="startlux-decision"></a>

### StartLux-Decision

**Repo:** [StartLuxLabs/StartLux-Decision](https://github.com/StartLuxLabs/StartLux-Decision) (code **Apache-2.0**) · HF org [startlux-models](https://huggingface.co/startlux-models) · report [arXiv 2610.17309](https://arxiv.org/abs/2610.17309) · blog [decision.startlux.com](https://decision.startlux.com/). Outside the JevBench snapshot above. CN pointer: [@NFT_Chen](https://x.com/NFT_Chen/status/2111402847590051984) (17 Oct 2026). Facts below come from the README, the HF model cards, and the arXiv abstract.

**What:** Open decision models. v1.1 sizes: **0.8B / 2B / 4B / 9B / 27B**. v1 also has a **35B-A3B** mixture of experts. You send a state (text, JSON, or images) and typed questions (`choice` / `noul` / `score`). The model returns a probability for every option. The HTTP server is compatible with System One `/v1/systemone`.

**Two variants:**

- **Instant:** one forward pass. Bidirectional attention over the prompt.
- **AutoThink:** one pass when the top probability reaches the gate (**0.6** default). Below the gate, it writes a short reasoning trace and reads the answer again. RLCD² (reinforcement learning for calibrated deliberative decisions) trains this reasoning.

**Engines:** vLLM (default, with the package plugin), llama.cpp (GGUF), MLX (Apple Silicon), transformers (reference). Builds: GGUF, MLX 4-bit and 8-bit. A `none_probability` field reports the chance that no listed option fits.

**Author timing** (README — attribute; **not** a token-%): one H200, vLLM, one request in flight. Instant median **25–52 ms** per request (0.8B to 27B). AutoThink needs one read-out of **38–59 ms** when it is sure. A thought adds time.

**Author eval** (README and arXiv report — a different bench from JevBench; do **not** mix):

- **Decision Index 0.3** public subset: v1.1 27B AutoThink **73.37** (arXiv abstract: 73.4). Instant models exceed the strongest evaluated comparable-size open decision models by **7.4–16.9** points.
- **DecisionPivot** (contrast pairs; one detail flips the answer): AutoThink adds **11.5–18.4** points of pair accuracy over Instant. Published AutoThink results use gate **0.9**, not the 0.6 default.
- Release note, 2026-10-16: v1.1 27B Instant ranks **#1 of 174** on the Decision Index 0.3.2 HF leaderboard (Full **69.12**).
- RLCD² (arXiv abstract): it raises the share of reasoning traces that end within the generation limit by **up to 48 percentage points**. It cuts average reasoning length by **up to 65%**. The authors say decision accuracy is largely preserved. This is **author-eval reasoning length**, not a session token-%.

**Caveat:** Weights are **CC BY-NC 4.0** (HF model cards and README). Non-commercial use only. Commercial use needs a licence from StartLux. The code licence (Apache-2.0) does not cover the weights.

**House rule (Pong L / PongPong):** Use StartLux-Decision for self-hosted, Jev-shaped decisions in non-commercial work, or after you get a commercial licence. Measure on your tasks. Keep the Decision Index, DecisionPivot, and RLCD² figures in this subsection. Do not put them in the JevBench table or on the NOTES Savings cheat sheet. They are author eval and timing, **not** a token-%.

<a id="raven-1"></a>

### raven-1

**Source:** [How we built raven-1](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories) — Nick Hollon and Eugene Yurtsev, LangChain, **16 Dec 2026**, late catch. Pointer [@kenz4788](https://x.com/kenz4788/status/2133738334996557878). Outside the JevBench snapshot above.

**What:** A trajectory evaluation model on the System One API. It reads agent logs of up to 5M tokens.

**How:** Two stages. A 70M-parameter projection model scores 128-token chunks against the questions. A pruned Qwen3.6-35B-A3B decision model answers and returns evidence spans. It keeps 32 of 40 layers. It uses 4 active experts on the trajectory and 8 on the questions. The trajectory's KV cache is shared across questions.

**Internal benchmark** (6 internal agents, 23,767 Q/A pairs, median 72K tokens): raven-1 scored 77.3 at $1.14 modeled cost per 1,000 trajectories. Launch pricing is $0.00075 per request plus $0.0025 per million input tokens. 20% of tokens above 200K are billed. Opus 5.5 scored 85.3 at $497 per 1,000 trajectories. LangChain states 90% of Opus 5.5 accuracy at 450× lower cost. Standard Jev 1.14 scored 4.9 points lower at nearly the same cost. Its long-context variant scored higher at higher cost. **Vendor-measured** (evaluation backend; off the cheat sheet; not a session token-%).

### Choose by constraint

Start with the constraint that is expensive to change later. Then measure.

| Constraint | First systems to evaluate |
| --- | --- |
| Managed production API | **Jev**. Add **djev** when you need images and can accept experimental probabilities. |
| Native image or camera | **djev**, **OpenJev** |
| Data stays in your network | **Laya**, **OpenJev**, **SemIf** |
| Calibrated probabilities for routing | **Jev** first, then **SemIf**. Measure thresholds on your hard cases. |
| Fine-tune and open weights | **Laya** first (section above). **OpenJev** and **SemIf** when you will run the runtime. |
| Jev-compatible request shape | **Jev**, **OpenJev** |
| Published open recipe, local answer-token scoring (text) | **Nimble** ([subsection](#nimble)) |
| DIY local scoring on a stock open LLM via SGLang | [Local scoring with SGLang](#local-scoring-sglang) |
| Open decision models, 0.8B–27B, one pass or gated short reasoning, `/v1/systemone` shape (non-commercial weights) | [StartLux-Decision](#startlux-decision) |

**House rule (Pong L / PongPong):** Pick by constraint. Measure thresholds on your hard cases. The composite is a dated decision aid (JevBench v1.3.0, September 2026), not a product guarantee, and **not** a session token-%. Leave these scores off the NOTES Savings cheat sheet. Nimble’s 324-example agreement and author latency stay in [Nimble](#nimble) — decision quality and timing, **not** a token-%. The SGLang tutorial’s author latency demo stays in [Local scoring with SGLang](#local-scoring-sglang) — timing, **not** a token-%. StartLux-Decision’s Decision Index, DecisionPivot, and RLCD² figures stay in [StartLux-Decision](#startlux-decision) — author eval, **not** a token-%. raven-1’s score and modeled cost stay in [raven-1](#raven-1) — **Vendor-measured**, not a session token-%.

## Real-world use cases (agents + products)

### 1. Model / task routing (agent middleware)

**Scenario:** Some user asks need a cheap/fast model; others need a strong reasoner.  
**Pattern:** Jev Choice (+ optional Score for ambiguity) picks `fast` vs `powerful` (or `deterministic_script` / `human`). Code starts the right agent.  
**Why it fits:** Avoids a full LLM call just to choose a model. Matches NOTES “cheap orch / cold-boundary routing” without mid-session `/model` cache busts.  
**Source:** [LangChain — Building a Harness with Jev](https://www.langchain.com/blog/building-a-harness-with-jev) (`ModelRouterMiddleware`).

### 2. Tool / shell guardrails (“Auto Mode”)

**Scenario:** Agent wants to run `bash` / delete / deploy.  
**Pattern:** Before the tool runs, Jev scores `read_only` / `reversible` / `irreversible` (and related Nouls). Low confidence → ask a human.  
**Why it fits:** Same idea as closed harness safety classifiers, but cheap enough to run on every tool call.  
**Source:** LangChain `AutoModeMiddleware`; Flavio early shadow test of ambiguous `rm -rf` (log first, then automate).

### 3. Support / inbox triage

**Scenario:** Tickets or emails pile up; not every message needs a frontier LLM.  
**Pattern:** One call with many questions: department Choice, urgency Noul, severity Score, refund Noul, etc. Code routes to billing, eng, product, or human.  
**Why it fits:** Speculative fan-out — ask everything once; ignore unused answers. Order-status lookups can skip the LLM entirely.  
**Sources:** TypeSafe quickstart / support examples; Flavio intent-routing walkthrough; LangChain support-ticket urgency example.

### 4. Verify LLM output (claim / citation checks)

**Scenario:** An LLM wrote a summary, PR comment, or podcast notes.  
**Pattern:** For each claim, a Noul: “Does the source support this?” Flag low probability for review.  
**Why it fits:** Keeps the generative model for writing; uses Jev for cheap checks (NOTES: verify before trust).  
**Sources:** Flavio “verification” section; TypeSafe cookbooks (citation / injection scoring).

### 5. PR / code risk prefilter

**Scenario:** Large PR; you do not want Opus on every hunk.  
**Pattern:** Chunk diffs → Jev Scores/Nouls for security, complexity, bad practices → rank → send only hot chunks to a coding model.  
**Why it fits:** Same “filter then frontier” pattern as blog maintenance / log triage.  
**Source:** Flavio “semantic linter” / PR risk matrix pattern.

### 6. Browser / tool-pick loops

**Scenario:** Agent must click one of many page elements, or pick one tool from a list.  
**Pattern:** Planner LLM sets the goal; Jev Choice over **candidates code already listed** (never invent a DOM node).  
**Why it fits:** High-cardinality Choice without hallucinated options; TypeSafe Wikiracing demo stress-tests this.  
**Sources:** TypeSafe Wikiracing / Doom demos; Flavio browser-automation and tool-picker demos (Browserbase cited in LangChain post). **Live web loop:** [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) — indexed element table + one Jev request for operation + target (§11).

### 7. Bulk labeling / map-reduce

**Scenario:** Label thousands of rows (papers, listings, events).  
**Pattern:** One Jev call per row (or batched questions); classical code aggregates.  
**Early reports (treat as anecdotes):** ~1k papers labeled for ~$0.08 (plus LLM summary prep cost); large listing batches in minutes — Flavio “What people are building.”  
**Why it fits:** TypeSafe’s “map-reducing over big data” pitch; cheap input price dominates.

### 8. Real-time UX judgments

**Scenario:** Score tone / urgency / “looks AI-written” while the user types.  
**Pattern:** Call Jev on debounce; update UI from Scores.  
**Why it fits:** Sub-second latency makes per-keystroke AI feasible where a frontier LLM would not.  
**Source:** Flavio editor / feed-filter demos; TypeSafe real-time use-case list.



### 9. Minecraft agent — Astra plans, Jev picks the next action

**Repo:** [rmalde/minecraft-agent](https://github.com/rmalde/minecraft-agent) (~259★). Astra/Sol plans sparsely; Jev (`typesafe/jev-1.13`) selects one **code-listed** Mineflayer action each step. OpenRouter via local relay; model IDs in README.

**Latest verified result (author README, `nether-final-08`):** empty inventory → Nether → six bed explosions → exit, full health, no deaths; **8m 43.3s** (~**40%** shorter than prior video — **self-reported**). **131 Jev decisions** / **35 Astra calls**. Peaceful surveyed seed; recordings local/out of git.

#### How the prompts and I/O are designed (`models.mjs`)

**Role split (hard rule in both prompts):** Astra/Sol = high-level **plan only**. Jev = **every** player action. Planner must not emit keypresses or invent observations.

**1) Planner input / output (Astra or Sol)**

| Piece | Design |
| --- | --- |
| **Endpoint** | `/api/v1/chat/completions` · `PLANNER_MODEL` default `openai/gpt-6-astra` |
| **System prompt** | Long, seed-specific. Three variants keyed off `knownSeed.requiresEyes` / `requiresNether` / default. States difficulty (Peaceful vs Easy), kit targets, surveyed coords, “no cheats/teleports”, camera limits, and that **Jev chooses all actions**. |
| **User message** | `JSON.stringify(compactObservation(state))` — same compacted game state Jev sees (plus plan-trigger fields when calling `plan`). |
| **Constraints** | `reasoning.effort: 'low'`, `max_tokens: 1800`, `response_format: json_object` |
| **Required JSON out** | `{ objective: string, targets: { [item]: minCount }, waypoint: {x,y,z}\|null, notes: string }` — validated (`objective` must be string). |
| **Cadence** | Not every tick — milestones, stage change, failures, arrival, or periodic async refresh (`async-planner` / `planTrigger`). Plans refresh **while Jev keeps acting**. |

Prompt themes (paraphrase of source, not FB): keep objectives short; one kit objective not per-recipe spam; follow `kitNeeds` deficits; travel uses surveyed `travelRoute.next`; End = beds from cover; never invent observations.

**2) Jev input (state + Choice question)**

Code builds a candidate list `options[]` (`{ key, description, fn }`) — only **legal** moves for this tick (travel, mine one block, loot, craft, boat, escape breath, bed attack, wait, …). Then:

```text
POST /api/alpha/decisions
model: typesafe/jev-1.13
state: JSON.stringify(compactObservation(gameState))   # stringified structured state
questions.action:
  type: choice
  instructions: <fixed controller brief — see below>
  criteria: { "a0": "<desc>", "a1": "<desc>", ... }   # from options[i].description
```

**`compactObservation` (shrink state before both models):** keep recent actions to last **5** (`action/result/position` only); trim mobs to **16** within 48 blocks; drops within 24 blocks; strip `hotbar`, `equipment`, `xp`, recording flags, raw `looted` list noise; compress bastion loot counts. Goal: small relevant state (TypeSafe “context rot” rule).

**State typically includes:** `position`, `dimension`, `health`, `food`, `inventory`, `kitNeeds`, `stage`, `plan` (current Astra JSON), `knownSeed` / route, `battle` / dragon observations, `recent` action results, `difficulty`, run counters — **structured Mineflayer/sensor data, not screenshots**.

**Fixed Choice `instructions` (controller brief):** advance planner objective; **FIRST** take offered escape if breath cloud threatens (respect `safeAtCurrentHeight`); never eat/wait inside cloud; after safety, eat if health &lt; 16 until food bar full; survival &gt; item reserves; prefer boat for long water; don’t craft/collect past target; avoid failed/needless waits; movement/mining may use pathfinding but **Jev owns the choice**.

**3) Jev output → game**

| Field | Meaning |
| --- | --- |
| `answers.action.choice` | Key like `a3` |
| Harness | `options[Number(choice.slice(1))]` → run that option’s `fn` |
| Reject | Missing/invalid choice → throw `Invalid JEV action` (no free-form action inventing) |

**Design takeaway for agents:** (1) **Code enumerates** the action set each step — Jev only ranks. (2) **Stringify one shared state** for plan + decide after compaction. (3) **Planner prompt = JSON contract + world rules**; **Jev prompt = short Choice instructions + criteria map**. (4) Sparse frontier calls, dense Jev calls → token/cost shape of cheap leaf / tool-pick (§6) and the live-web loop in §11.

**Caveats:** Seed/route surveyed; Peaceful for that recording. Related demos cited by author: [typesafe-minecraft-demo](https://github.com/ellistev/typesafe-minecraft-demo), [typesafe-mario](https://github.com/fhshaik/typesafe-mario), [tsai-sc](https://github.com/phyous/tsai-sc).



### 10. Computer use — specialist System One for local GUI decisions (CUA-S1)

**Problem:** Computer-use agents are token-hungry. A common loop is: screenshot (or huge a11y dump) → frontier LLM thinks → one click → repeat. Most steps are **local** decisions (“put this value in this box”, CHECK / CLICK / SKIP), not novel planning.

**Pattern ([trycua/cua](https://github.com/trycua/cua) · Show HN [CUA-S1](https://news.ycombinator.com/item?id=49767564)):** Keep a **System 2** frontier model for plan / explore / recover. Hand **narrow, recurring** decisions to a **System One** scorer that only ranks options you already listed — no token-by-token generation, no inventing field values, no screenshot in the specialist path.

**CUA-S1-FORMS (first release, author claims):**
- ~**706k** params · ~**2.8 MB** checkpoint · MIT under `libs/cua-s1`
- Input: structured form elements + candidate values from a document (not screenshots)
- Output: per-element scores → USE value / CHECK / CLICK / SKIP; your code orders actions; Cua Driver executes
- vs hosted Jev on their form task (**author eval, specialist fine-tuned for this convention**): whole set **99.7%** vs **83.6%**; action steps **100%** vs **96%**; leave-filled-alone **100%** vs **74%**
- Latency (**author**): **7–9 ms** local score vs **260–280 ms** hosted Jev call (network included; not end-to-end form time)

**Token-savings fit (computer use generally):**

| Lever | Why it cuts spend |
| --- | --- |
| **Frontier only for plan / stuck** | Don’t re-pay Astra/Opus for every checkbox |
| **Code-listed actions + S1 Choice** | Same as minecraft-agent / Jev tool-pick — model cannot invent DOM nodes |
| **Structured state ≫ full screenshots** | Accessibility / DOM / form schema beats pixels for fill loops |
| **Skip already-filled** | Cheap SKIP policy beats another LLM turn |
| **Prefer connector/API over GUI** | When a form has an API, skip computer-use entirely |
| **Crop / lower res / one focused window** | If you must send pixels, shrink the image tax |

**Design takeaway:** Space between brittle scripts and full agent loops — layout varies enough that scripts hurt, but the **decision set stays narrow**. General agent hits novelty → specialists (forms, later other apps) score local steps.

**Caveats:** Forms-only today; specialist beat Jev after **task-specific** training — not a free general Jev replacement. No universal token-% in the Show HN. Measure your own frontier-call count per form completion.

Related in this pack: §6 browser/tool-pick · §9 minecraft Astra+Jev · **§11 Jev Ultrafast** (live web, indexed DOM) · [Laya](#open-weights-alternative-laya) for self-hosted S1 · NOTES Patterns 3 / 8 / 10.

### 11. Browser Use Jev Ultrafast — indexed DOM + Jev op/target

**Repo:** [browser-use/jev-ultrafast](https://github.com/browser-use/jev-ultrafast) (~14.5k★ as of 2026-09-21, **MIT**, Python). Browser Use × TypeSafe.

**Problem:** The usual browser-agent loop is screenshot (or a huge a11y dump) → frontier LLM thinks → one click → repeat. Most steps are **pick an operation and a visible control**, not novel planning. Text is needed only when a field must be filled.

**Pattern:** Page → **indexed element table** (`[1] button …`). TypeSafe **Jev** picks **operation + element in one request** (speculative target heads; only the matching target executes). A **small LLM writes text only when the operation is `TYPE_TEXT`**. Default loop: **no screenshots** (structured DOM/ARIA snapshot). Ops offered: `CLICK`, `TYPE_TEXT`, `SELECT`, `SCROLL_UP`, `SCROLL_DOWN`, `WAIT`, `DONE`, `BLOCKED`. Code lists only supported ops and targets — same **code-listed Choice** shape as §6 and §9. Sibling of §10 CUA-S1 (forms specialist on local GUI); this one is a **live web** loop.

**Author evidence** ([docs/performance.md](https://github.com/browser-use/jev-ultrafast/blob/main/docs/performance.md) — attribute; do **not** invent a token-%):

- Demo: Zürich→London Google Flights **7.073 s** (1×) from one natural-language goal (timing after initial homepage observation; includes text gen, model calls, browser work, loading).
- Matched comparison (**n=3 pairs**, same Mercury text helper, TypeSafe `jev-1.13.0`): median **9.450 s → 7.092 s** (~**25%** lower **runtime**); median TypeSafe requests **22 → 17**; median browser protocol calls **1,092 → 101**. Optimized arm faster in all three pairs. **Small-n caveat:** two-sided sign-test **p=0.25** — author: not a broad agent benchmark.
- Recording of that demo: **17** Jev requests; median Jev latency ~**178 ms**; TypeSafe **90,558** input / **6,325** output tokens reported for that run; **no billed $ for TypeSafe** in their note; OpenRouter text-helper **$0.00006272** for two calls. That is the helper charge, not total task cost.

**House rule:** Cite runtime and request/protocol counts as **author eval**. Do **not** put a universal session token-% on the Savings cheat sheet from this repo.

**Limits (author):** common HTML/ARIA only; no full accessible-name algorithm; no shadow roots / frames / canvas / uploads / new tabs / nested scrolling / arbitrary keyboard widgets. `DONE` is not independent proof of success.

Related in this pack: §6 · §9 · §10 CUA-S1 · NOTES [Computer-use token hygiene](./NOTES.md#computer-use-token-hygiene).

## Use case: Verbatim context compaction (fast-jev-compaction)

**Problem:** Built-in `/compact` asks an LLM to **summarize** old turns. Summaries are lossy — file paths, exact errors, constraints, and commands can disappear even when still needed.

**Pattern:** [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) (`tamaratran/fast-jev-compaction`) — npm library + Claude Code plugin. Jev scores each historical **tool call** and **tool result** (`noul` keep-call / keep-result). Then: keep both, keep call + truncate result, or drop both. **User and assistant text stay verbatim and in order.** Newest `preserveRecentMessages` (default 6) and the first message are pinned. Claude Code hook swaps in the pruned transcript for `/compact` / auto-compact when reduction is enough; otherwise falls back to the built-in summary.

**Also:** LiteLLM documents a TypeSafe Jev compaction guardrail that can replace stale tool results with a short notice before the model call ([blog](https://docs.litellm.ai/blog/typesafe-jev-compaction)).

**Why it fits NOTES:** Same family as Pattern 7 (prune tool exhaust first) and a safer alternative to Pattern 6’s summary-only compact. Uses Jev as the cheap decision layer instead of a frontier summarize pass.

**Measure:** Library reports character `reductionRatio` and stats — **no universal token-% in the README**. Include Jev request cost when comparing on/off. Do not invent deck percentages.

**Install (Claude Code plugin, from README):**
```bash
# needs Claude Code 2.1.274+ function hooks
# ~/.claude/settings.json env: CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1, TYPESAFE_API_KEY=...
claude plugin marketplace add tamaratran/fast-jev-compaction
claude plugin install fast-jev-compaction@fast-jev-compaction
```
Or `npm install fast-jev-compaction` and call `compactMessages(...)` from your own harness.

## How it maps onto this playbook

| NOTES idea | Jev angle |
| --- | --- |
| Cheap-model routing | Route with Jev **or open-weights [Laya](https://github.com/NandhaKishorM/laya)**, then run Luna/Haiku vs Opus/Astra |
| Cheap orch + strong leaf | [minecraft-agent](https://github.com/rmalde/minecraft-agent): Astra JSON plan sparsely; Jev Choice over code-built `a0…an` actions |
| Computer-use GUI loops | [CUA-S1](https://github.com/trycua/cua) forms specialist (+ Jev/Laya-shaped S1): frontier plans; S1 scores local fill/check/skip — avoid screenshot→LLM every field. Live web: [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) indexed DOM + one Jev op/target request (§11) |
| MCP / tool hygiene | Jev is **not** another fat MCP schema dump — call it from code/middleware with thin state |
| Subagents | Prefer Jev for tiny judgments; reserve subagents for real isolation / parallelism |
| Context prune / `/compact` | Prefer [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) (keep/drop tools, verbatim text) over lossy LLM summary when tool exhaust dominates |
| Metering | Log `usage.input_tokens` from System One responses in the same weekly `ccusage` habit |
| Open-weights / offline decisions | [Laya](https://github.com/NandhaKishorM/laya) (`choice`/`score`/`noul`, Apache 2.0) as Jev-shaped alternative — fine-tune; route multilingual. On Mac: [laya-mlx](#apple-silicon-laya-mlx) native MLX (inference + conversion; independent port) |
| Decision-backend chooser | [Alternatives landscape](#alternatives-landscape-decision-backends): Jev, djev, Laya, OpenJev, SemIf, plus [Nimble](#nimble), the [SGLang scoring tutorial](#local-scoring-sglang), and [StartLux-Decision](#startlux-decision). Pick by constraint. Bench scores, Nimble agreement/latency, the tutorial’s author demo, and StartLux author eval stay in that section — **not** a token-% |
| STE100 / Concise | Orthogonal — Jev returns no narration to trim |

## Limits (do not ignore)

- No text generation, summarization, or free-form SQL/code inventing.
- Weak at math, counting, and date arithmetic — do that in code.
- State should be **small and relevant** (context rot still applies).
- Early access / waitlist; pin versioned model IDs when you tune thresholds.
- For an **open-weights** path, see [Laya](#open-weights-alternative-laya) — not a managed API; plan for GPU preload and fine-tuning. Apple Silicon inference: [laya-mlx](#apple-silicon-laya-mlx).
- Hosted and self-hosted peers (**djev**, **OpenJev**, **SemIf**): [Alternatives landscape](#alternatives-landscape-decision-backends). Composites are a dated bench, **not** a token-%.
- Self-hosted open recipe: [Nimble](#nimble) (text, Qwen3.5-9B LoRA). Author agreement and latency stay in that subsection — **not** a token-%.
- DIY next-token label scoring on a stock open LLM: [Local scoring with SGLang](#local-scoring-sglang). Recreates the inference path only. Author latency demo is timing — **not** a token-%.
- Open decision models with gated short reasoning: [StartLux-Decision](#startlux-decision). Weights are CC BY-NC 4.0 (non-commercial). Author eval stays in that subsection — **not** a token-%.
- Author speed/cost multiples are **ceilings** — measure your pipeline.

## Install pointers (agents)

```bash
# Claude Code plugin
claude plugin marketplace add typesafe-ai/skills
claude plugin install typesafe@typesafe-ai

# Other agents
npx skills add typesafe-ai/skills --skill typesafe-ai
```

Suggested explore prompt (TypeSafe): ask the agent, with the skill loaded, where intelligent judgment can replace fragile parsing — then review questions/thresholds in one file before shipping.

## Weekly refresh

Re-check pricing, model aliases, LangChain middleware APIs, [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction), [rmalde/minecraft-agent](https://github.com/rmalde/minecraft-agent), [Laya](https://github.com/NandhaKishorM/laya), [laya-mlx](https://github.com/mizorewww/laya-mlx), [Nimble](https://github.com/bespokelabsai/nimble) ([Bespoke-Nimble-9B](https://huggingface.co/bespokelabs/Bespoke-Nimble-9B)), LiteLLM Jev compaction, and new cookbooks each Monday with the rest of the token-savings notes. Also [CUA-S1 / trycua](https://github.com/trycua/cua) computer-use specialists and [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) (indexed DOM + Jev). Re-check the [decision-backend landscape](#alternatives-landscape-decision-backends): [HF comparison](https://huggingface.co/blog/sora-2/jev-ai-vs-djev-vs-laya-vs-openjev-vs-semif-which-d) (23 Sep 2026), [djev](https://github.com/Davipar/djev-dev) preview terms (**verify live**), [OpenJev](https://github.com/razorback16/openjev), [SemIf](https://github.com/TheoLeeCJ/SemIf-OpenJev), [Nimble](#nimble), the [SGLang scoring tutorial](#local-scoring-sglang) ([Build your own Jev (100% local)](https://blog.dailydoseofds.com/p/build-your-own-jev-100-local), 22 Sep 2026), and [StartLux-Decision](#startlux-decision) (weights licence and release notes). JevBench composites stay a dated decision aid — **not** a token-%. Nimble holdout agreement and author latency stay decision quality and timing — **not** a token-%. The tutorial’s author latency demo stays timing — **not** a token-%. StartLux author eval stays author eval — **not** a token-%.

