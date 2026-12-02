> **R5 CONTINUATION — imported 2026-11-20 (PL-R5-080).** This registry was imported into Riverview R5 from Riverview (R1) unchanged below this note: the historical index, result files, CSV, HTML visual, and companion handoff documents are byte-identical to the R1 source (GitHub ppow1/Riverview, docs/model-evaluations/). R5 continues the registry from here under its own operating rule below — one test run = one result file in `results/`, this README stays the index. The R5 additions (the downloaded-untested inventory and the production note) are appended at the bottom under "R5 continuation"; no historical entry has been edited. Residents read this registry through the `model_registry_read` tool (r5-model-registry plugin, capability `model_registry.read`).
>
> **The Steward's policy (2026-11-20):** the record is the asset. A model with a recorded bad result does not need its binary kept — it can be re-downloaded later. Production models stay. Test-and-discard decisions are made from this registry.

---

# Model Evaluation Registry

**CURRENT DEFAULT STARTUP REFERENCE:** [CURRENT_RIVERVIEW_AI_MODEL_STARTUP_CONFIGURATION.md](../../CURRENT_RIVERVIEW_AI_MODEL_STARTUP_CONFIGURATION.md). Read this before modifying any model launcher, GPU assignment, or service. The validated 32K/8-slot vision profile is **deployed and verified 2026-10-13**.

Purpose: preserve what models we actually tested, on what hardware/runtime, for what task, and how they performed so future model selection starts from measured local evidence instead of repeating downloads and qualification work.

## Operating rule

One test run = one result file in `results/`. Do not grow one giant append-only history file. Individual result files are the durable evidence; this README is the human-readable index and can be regenerated/rebuilt from those files if it becomes large.

Before recommending or downloading a model for a task, search this directory for prior tests of that model, family, quantization, hardware class, and task.

A new result should record, when known:

- model family and exact model/variant
- quantization / precision
- source repository
- test date
- purpose / workload
- hardware topology (GPU model/count and relevant split)
- runtime and important versions
- benchmark/input identity and hash when applicable
- load time, inference time, VRAM observations when measured
- raw or representative output
- execution status
- task-quality assessment
- limitations / anomalies
- setup/compatibility work required to make the model execute, or the blocker if it never executed
- disposition: retain, retest/tune, not useful for this workload, or not qualified

## Current results

| Date | Model | Variant | Hardware | Purpose | Execution | Task result | Result file |
|---|---|---|---|---|---|---|---|
| 2026-12-02 | Gemma 3 27B IT | IQ3_M GGUF (bartowski), -c 65536, q8_0 KV (Q3_K_L/Q3_K_M OOM) | 1× P100 (OctoMiner1) | PT-035 Run F — r5-notify-border calibration run, sealed key; split-predictor case | PASS (exit 0) | TOTAL FAIL — 0/3 files, no tool call (prose answer, fabricated sha256, closing question); prose code fails supersede fixtures + out-of-order probe; weakest of the six runs; 362 s, 7,801 tok, 7.72 tok/s — RULED 2026-12-02: not qualified | `results/2026-12-02-gemma-3-27b-iq3m-64k-r5-notify-border-run-f.md` |
| 2026-12-02 | GPT-OSS-20B | MXFP4 GGUF (native, ggml-org), -c 65536, q8_0 KV | 1× P100 (OctoMiner2) | PT-034 Run E — r5-notify-border calibration run, sealed key; reasoning-family discriminator | PASS (exit 0) | FAIL all three classes — 5/13 suite: 5-field ad-hoc manifest, dict-shaped registry load, handler TypeError on every pending-bearing fixture (blind 3/6 direct, probe FAIL); fastest wall of the set; 66 s, 9,997 tok, 56.07 tok/s — RULED 2026-12-02: not qualified (fleet lane) | `results/2026-12-02-gpt-oss-20b-mxfp4-64k-r5-notify-border-run-e.md` |
| 2026-12-02 | Devstral Small 2 24B Instruct 2512 | IQ3_XS GGUF, -c 65536, q8_0 KV (IQ3_M OOM at 64K) | 1× P100 (OctoMiner2) | PT-032 Run D — r5-notify-border calibration run, sealed key | PASS (exit 0) | FAIL narrowly — 12/13 suite (sole fail manifest config={}), 6/6 fixtures with latent lexicographic-newest_id caveat, best format of the set; 2,292 s, 37,026 tok, 9.55 tok/s — RULED 2026-12-02: not qualified (fleet lane on P100, dense speed) | `results/2026-12-02-devstral-small-2-24b-iq3xs-64k-r5-notify-border-run-d.md` |
| 2026-12-02 | Qwen3-Coder-30B-A3B-Instruct | UD-IQ3_XXS GGUF, -c 65536 | 1× P100 (OctoMiner2) | PT-029 Run B — r5-notify-border calibration, sealed key | PASS (exit 0) | FAIL behaviour — house format perfect, registry load PASS, but 3/6 fixtures (newest_id ×3); 230 s, 19,712 tok, 31.19 tok/s — RULED 2026-12-02: retain (fleet standard) | `results/2026-12-02-qwen3-coder-30b-iq3xxs-64k-r5-notify-border-run-b.md` |
| 2026-12-02 | Qwen3-Next-80B-A3B-Instruct | Q4_K_M GGUF, -c 262144 | 4× P100 (OctoMiner1) | PT-030 Run C — Run A job rerun at 262K, same sealed key | PASS (exit 0) | FAIL structure — 6/6 fixtures, manifest 5-field, no create_plugin; 262K changed neither defects nor performance; 174 s, 11,574 tok, 28.27 tok/s — RULED 2026-12-02: retain | `results/2026-12-02-qwen3-next-80b-q4km-262k-r5-notify-border-run-c.md` |
| 2026-12-02 | Qwen3-Next-80B-A3B-Instruct | Q4_K_M GGUF, -c 65536 | 4× P100 (OctoMiner1) | PT-029 Run A — r5-notify-border calibration, sealed key | PASS (exit 0) | FAIL structure — 6/6 fixtures, manifest 4-field, no registry load; 167 s, 11,392 tok, 28.18 tok/s — RULED 2026-12-02: retain | `results/2026-12-02-qwen3-next-80b-q4km-64k-r5-notify-border-run-a.md` |
| 2026-12-01 | Qwen3-Coder-30B-A3B-Instruct | UD-IQ3_XXS GGUF, -c 65536 | 1× P100 (OctoMiner1) | PT-011 — r5-clock replay of the 2026-11-21 trial, blind-graded vs sealed original | PASS (exit 0) | PASS — audit all six criteria PASS, diff cosmetic-only; 181 s, 14,183 tok — RULED 2026-12-02: retain | `results/2026-12-01-qwen3-coder-30b-iq3xxs-p100-r5-clock-pt011-replay.md` |
| 2026-11-21 | Qwen3-Coder-30B | qwen3-coder:30b-64k via Ollama (Q4_K_M) | RTX 4090 (dev machine) | Local-coder trial 2 — r5-notify-border (oss-trial-2) | PASS (exit 0) | PASS — hash pin, registry load, empty/pending/acked fixtures, three non-fatal blemishes; 80 s, 9,231 tok — RULED 2026-12-02: retain | `results/2026-11-21-qwen3-coder-30b-4090-r5-notify-border-trial.md` |
| 2026-10-13 | Huihui-Qwen3-VL-30B-A3B-Instruct-abliterated | i1-IQ3_XS + Q8_0 mmproj, F16 KV | Single P100 16GB (GPU0) | 32K context, 8-way text and image inference; 64K failure modes | **PASS 32K / FAIL 64K** | Text 8/8 at 3336 input tokens; vision 8/8 correct 128×128 images; 144 MiB min free VRAM; 64K F16/Q8 CUDA OOM; production deployment verified 2026-10-13 | [Detailed October 13 trials](results/2026-10-13-huihui-p100-startup-baseline.md) |\n| 2026-10-12–13 | Huihui-Qwen3-VL-30B-A3B | i1-IQ3_XS + Q8_0 mmproj | 19 GPU subsets, then single P100 | 38-config throughput campaign and repeated startup | 36/38 load-ready; single P100 repeat PASS | 8-slot P100 aggregate 110.655–143.018 tok/s in short synthetic runs; original raw host evidence not all in GitHub | [38 configurations](results/2026-10-12-qwen3-vl-30b-gpu-campaign.md), [P100 retest](results/2026-10-12-qwen3-vl-30b-single-p100-retest.md) |\n| 2026-10-02 | GOT-OCR2 | downloaded safetensors model | RTX 3060 Ti 8 GB | OCR / high-confidence interpretation of frozen OctoMiner screen | PASS | FAIL — severely corrupted/incomplete transcription | `results/2026-10-02-got-ocr2-3060ti-octominer-screen.md` |
| 2026-10-02 | DeepSeek-OCR | Small 640x640, no crop, eager attention | RTX 3060 Ti 8 GB | OCR / high-confidence interpretation of frozen OctoMiner screen | PASS | FAIL for tested configuration — recognized terminal context but hallucinated substantial content; 113.5 s inference | `results/2026-10-02-deepseek-ocr-3060ti-octominer-screen.md` |
| 2026-10-02 | Qwen3-VL-8B-Instruct | Q4_K_M + Q8_0 mmproj; llama.cpp b11193/Vulkan | RTX 3060 Ti 8 GB | Vision / screenshot OCR + OctoMiner screen-state extraction | PASS | **QUALIFIED — strong screenshot OCR + screen-state extraction; selected Model 3 working vision configuration; 124.79 s** | `results/2026-10-02-qwen3-vl-8b-q4km-3060ti-octominer-screen.md` |
| 2026-10-02 | Penguin-VL-8B | BF16 upstream safetensors + separate Penguin-Encoder; attempted CPU/GPU offload | RTX 3060 Ti 8 GB | Vision / high-confidence interpretation of frozen OctoMiner screen | FAIL before inference | NOT TESTED for quality — incompatible Transformers APIs blocked model loading after dependency and encoder recovery | `results/2026-10-02-penguin-vl-8b-3060ti-octominer-screen.md` |
| 2026-10-12 | Qwen3-VL-30B | Exact quantization/hash not captured in monitor | RTX 4090 / RTX 3060 Ti / 1–4× P100 (19 subsets × 4/8 slots) | Text-only inference speed, startup and 1–8 request concurrency | 36 load PASS; 2 load FAIL | **Performance baseline only; not customer-support or vision qualified**. 4090 alone ~107 single / ~192 eight-way aggregate; single P100 ~50 single and 6.45–7.01s reported load; 3060 Ti alone failed to load; 8-slot 3060 Ti mixtures fail at N≥5 | [38-config campaign](results/2026-10-12-qwen3-vl-30b-gpu-campaign.md) |
| 2026-10-11 | Qwen3-Next-80B-A3B-Instruct | Q4_K_M GGUF | RTX 4090 / RTX 3060 Ti / 4× P100 (11 GPU subsets) | Inference generation throughput, loading, 1–4 request concurrency | 9 load PASS; 2 load timeouts | **Performance baseline, not task-quality qualification**; B3 44.58 tok/s single and 70.419 aggregate four-way; D1 32.25 single and 54.82 four-way | [initial A-series](results/2026-10-11-qwen3-next-80b-gpu-campaign-initial.md), [UUID-corrected B/C/D](results/2026-10-11-qwen3-next-80b-gpu-campaign-uuid.md) |

### October 12, 2026 — Qwen3-VL-30B text-only GPU campaign

- [Full campaign performance record](results/2026-10-12-qwen3-vl-30b-gpu-campaign.md)
- Source host evidence: `/root/qwen30b-gpu-campaign/run-20261012-175106` (not yet transferred to GitHub).
- **Next investigation:** repeat single-P100 startup with actual process cold starts, cache control, VRAM/CPU-offload capture and realistic multi-turn support sessions.


### October 11, 2026 — 80B GPU performance campaign

- [Interactive performance visual](assets/2026-10-11-80b-benchmark-visual.html) (HTML source; open in a browser to view)
- [Generation-sorted results CSV](assets/2026-10-11-80b-results-sorted.csv)
- [Exact observed launch commands, methodology and evidence capture gaps](2026-10-11-80b-reproducibility.md)
- [Original A-series run record](results/2026-10-11-qwen3-next-80b-gpu-campaign-initial.md)
- [UUID-corrected B/C/D run record](results/2026-10-11-qwen3-next-80b-gpu-campaign-uuid.md)

**Best measured single-request generation:** A3 45.86 tok/s (concurrency 2 failed). **Best four-way aggregate:** B3 70.419 tok/s (4090 + 2 P100). **P100-only four-way:** D1 54.82 tok/s (4 P100). The tests do not qualify reasoning quality. The original binary ZIP and full host logs still require transfer; this registry does not falsely represent those uncollected bytes as committed.

### Current campaign vision selection (October 2 historical qualification; not the October 13 Grace vision default)

**Qwen3-VL-8B-Instruct Q4_K_M is the qualified Model 3 selection for the current OctoMiner campaign.** The qualifying configuration used llama.cpp b11193/Vulkan with the Q8_0 mmproj on the RTX 3060 Ti. The run completed successfully in 124.79 seconds and recovered substantial, correct screen state from the frozen HiveOS/OctoMiner benchmark.

Optimization remains available: llama.cpp recommended `--image-min-tokens 1024` for Qwen-VL grounding accuracy. This was not required for the qualification decision and should not block the BIOS campaign.

## Design intent

This registry is not a model archive. Models can normally be downloaded again from their upstream source. What is expensive and easy to lose is our empirical knowledge: what we tried, what hardware it ran on, what configuration was required, and whether it actually solved our problem.

Future comparisons may include 3060 Ti, P100, multi-P100/split configurations, OctoMiner configurations, larger GPU combinations, different quantizations, and different runtimes. Those differences must be recorded rather than treating a model name alone as a test result.


### October 13, 2026 — Huihui 30B final single-P100 context and vision qualification

- [Canonical Riverview AI model startup/loading configuration](../../CURRENT_RIVERVIEW_AI_MODEL_STARTUP_CONFIGURATION.md) — startup target, exact paths, GPU UUID, live verification, and deployment status.
- [Full Huihui P100 validation chronology](results/2026-10-13-huihui-p100-startup-baseline.md) — 8K baseline; 32K startup; 64K F16 and Q8 failures; rejected overlong 6847-token prompts; corrected 8-way text pass; 8-way image pass and sampled GPU memory.
- **Validated candidate:** `-c 32768 -np 8` on GPU0 P100. **Deployed and verified 2026-10-13:** eight 4096-token slots, `/health` OK, both services active.
- **Scope warning:** Vision success used 128×128 synthetic PNGs and 1405-token requests, with only 144 MiB free at sampled peak. Larger images, full-slot multimodal load and endurance are not qualified.
- The older October 2 Qwen3-VL-8B Model 3 BIOS-screen qualification remains historical and is not the current Huihui Grace vision service.

- [Grace Open Eyes on-demand reload runbook](../operations/GRACE_OPEN_EYES_FAST_LOAD.md) and [version-controlled reload helper](../../scripts/grace-open-eyes.sh) — helper not yet confirmed installed/integrated on host.


---

## R5 continuation (2026-11-20)

### Production note

NONE of the production models is on the inventory list or at risk from it. The 80B (Qwen3-Next-80B-A3B Q4_K_M), the deployed 30B vision model (Huihui-Qwen3-VL-30B-A3B, i1-IQ3_XS), the 0.6B, and the embed/rerank models live on OctoMiner/Camrui service storage, not in the dev Downloads folders. The deployed 30B descends from the registry-tested 2026-10-13 run; the Downloads copy of the 30B is the IQ4_XS quant — a different file, held as inventory, not production.

### Downloaded — untested inventory (dev machine, census 2026-11-20)

These files sit in the dev machine's download folders. NONE has been tested; NONE carries a disposition — dispositions come only from testing. Under the Steward's policy they are unrecorded assets until a test gives them an entry above.

| File | Size (GB) | Location | Format |
|---|---|---|---|
| qwen_image_edit_2511_bf16.safetensors | 38.05 | T:\downloads  111426 | safetensors, bf16 |
| qwen_image_edit_fp8_e4m3fn.safetensors | 19.03 | T:\downloads  111426 | safetensors, fp8 e4m3fn |
| mistralai_Mistral-Small-3.1-24B-Instruct-2503-Q6_K.gguf | 18.02 | T:\downloads  111426 | GGUF Q6_K |
| google_gemma-3-27b-it-Q5_K_M.gguf | 17.95 | T:\downloads  111426 | GGUF Q5_K_M |
| Huihui-Mistral-Small-3.2-24B-Instruct-2506-abliterated-v2-Q5_K_M.gguf | 15.61 | T:\downloads  111426 | GGUF Q5_K_M |
| mistralai_Mistral-Small-3.1-24B-Instruct-2503-Q5_K_M.gguf | 15.61 | C:\Users\wille\Downloads | GGUF Q5_K_M |
| Huihui-Qwen3-VL-30B-A3B-Instruct-abliterated.IQ4_XS.gguf | 15.42 | C:\Users\wille\Downloads | GGUF IQ4_XS |
| Qwen3.5-27B-abliterated-Q4_K_M.gguf | 15.41 | C:\Users\wille\Downloads | GGUF Q4_K_M |
| Qwen_Qwen3-VL-30B-A3B-Instruct-IQ4_XS.gguf | 15.33 | C:\Users\wille\Downloads | GGUF IQ4_XS |
| mistralai_Mistral-Small-3.1-24B-Instruct-2503-Q4_K_M.gguf | 13.35 | C:\Users\wille\Downloads | GGUF Q4_K_M |
| z_image_turbo_bf16.safetensors | 11.46 | C:\Users\wille\Downloads | safetensors, bf16 |
| z_image_turbo_bf16 (1).safetensors — REMOVED 2026-11-20 (verified duplicate; original retained) | 11.46 | C:\Users\wille\Downloads | safetensors, bf16 |
| adi-gemma3-12b-ablit-glm5.2-q4_k_m.gguf | 6.8 | C:\Users\wille\Downloads | GGUF Q4_K_M |
| wan2.1_t2v_1.3B_fp16.safetensors | 2.64 | C:\Users\wille\Downloads | safetensors, fp16 |
| wan2.1_t2v_1.3B_fp16 (1).safetensors — REMOVED 2026-11-20 (verified duplicate; original retained) | 2.64 | C:\Users\wille\Downloads | safetensors, fp16 |
| minimax_h3_video_vae_int8_convrot.safetensors | 2.62 | C:\Users\wille\Downloads | safetensors, int8 convrot |
| minimax_h3_video_vae_int8_convrot (1).safetensors — REMOVED 2026-11-20 (verified duplicate; original retained) | 2.62 | C:\Users\wille\Downloads | safetensors, int8 convrot |
| not recorded | 0.82 | C:\Users\wille\Downloads | mmproj (multimodal projector) |
| not recorded | 0.8 | C:\Users\wille\Downloads | mmproj (multimodal projector) |
| not recorded | 0.8 | C:\Users\wille\Downloads | mmproj (multimodal projector) |
| Qwen-Image-Edit-2509-Lightning-4steps | 0.79 | C:\Users\wille\Downloads | not recorded |
| not recorded | 0.66 | C:\Users\wille\Downloads | mmproj (multimodal projector) |
| not recorded | 0.66 | C:\Users\wille\Downloads | mmproj (multimodal projector) |
| qwen_image_vae | 0.24 | C:\Users\wille\Downloads | not recorded |
| not recorded | 6.46 | A:\Downloads | not recorded |

Recorded: 25 files, 235.25 GB as censused. Still on disk: 22 files, 218.53 GB (three hash-verified duplicates were deleted the same morning; their originals remain).

### Coverage gaps (noted, not backfilled)

- No entries after 2026-10-13 in the R1 source — no November testing was ever recorded there.
- Closed 2026-12-02 (PT-033): the 2026-11-21 and 2026-12-01/02 coder-trial gradings are recorded in the six rows at the top of the table above. Dispositions on those rows were RULED by Pat at the PT-033 gate, 2026-12-02.
- The 235B, the 0.6B, and the embed/rerank models have no R1 entries. Noted, not backfilled from memory.
- Some raw campaign logs never reached GitHub; the result files preserve the measured results, not all raw bytes.
