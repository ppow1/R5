# Riverview model evaluation — Gemma 3 27B IT, r5-notify-border confirmation run (Run F, PT-035)

**Recorded:** 2026-12-02
**Model:** Gemma 3 27B IT (dense 27B generalist), IQ3_M GGUF (`bartowski/google_gemma-3-27b-it-GGUF`; the official `google/gemma-3-27b-it-gguf` repo was tried first and is gated, HTTP 401 from this network, so the card's bartowski fallback applied); file 12,546,790,016 B, sha256 33c07cf49428853aa63f22f3a95cf05436cdb65ec908d56b02e1098c691e5c1a
**Variant / runtime:** llama-server, -c 65536, --parallel 1, q8_0 KV cache, port 8095, --jinja, patched chat template (the GGUF template's conversation-alternation raise removed, per the PT-032 precedent; the stock Gemma 3 template renders NO tool definitions and the patch deliberately added no tool channel — see the harness note in Results); Codex CLI harness, SPEC.md verbatim on stdin, reasoning effort low, zero cloud tokens
**Hardware:** 1× P100 (OctoMiner1), VRAM 15,918 / 16,384 MiB at load — model entirely on the one card, no RAM offload
**Purpose:** Confirmation/calibration run — same r5-notify-border job as PT-029/PT-030/PT-032/PT-034, graded against the same sealed key; the split-prediction case (IFEval vs the post-training-family rule on format)
**Source record:** PT-035 deliverable `run-metrics.md` + independent Step 2 `audit.md` (VERDICT: PASS on the trustworthiness of the record; audit seat Muse VM, dev-4090 unreachable — disclosed in the audit)

## Fit facts

All fit trials at -c 65536 with q8_0 KV (the KV cache alone needs 2,720 MiB — Gemma's hybrid sliding-window attention makes it leaner than Devstral's, but not lean enough to rescue the Q3 quants):

- **Q3_K_L (14,543,178,368 B) — OOM on the KV allocation:** weights left ~2,256 MiB free; the 2,720 MiB KV allocation hit CUDA out-of-memory.
- **Q3_K_M (13,437,356,672 B) — OOM on the compute buffer:** KV fit, but the 614.67 MiB compute buffer then OOM'd (weights ~13,074 MiB + KV 2,720 MiB left ~590 MiB).
- **IQ3_M is the largest quant that fits whole** at the trial-standard 65536 context. Load ≈ 140 s (worker-reported).

## Results

| Field | Value |
|---|---|
| Codex exit code | 0 (attempt 2; attempt 1 died in 5 s on the seat template's conversation-alternation raise, no output — seat-side patch, 0 code repairs) |
| Wall time | 362 s (6 min 2 s) |
| Codex tokens (total) | 7,801 (server ledger reconciles exactly: 5,356 prompt + 2,445 generated, in 1 request) |
| Generation speed (server, worker-reported) | 7.72 tok/s — slowest generation rate in the set (dense on Pascal, as predicted) |
| Acceptance suite | **TOTAL FAIL — 0/3 files.** The suite stops at file presence; every downstream check (sha pin, house manifest, registry load, six fixtures, JS, stdlib) is not runnable — there is no output to run it against, which is itself the result |
| Behaviour | The model never issued a single tool call. It answered the SPEC with one long prose response: the three deliverables printed as code text blocks, a **fabricated sha256** ("Let's assume the output is a1b2c3d4…", then placed in the prose manifest as `artifact_sha256`), a fake unified-diff "patch", and the closing question "Would you like me to apply this patch?" Codex accepted that as the final answer and exited 0. Zero files were created |
| Extracted prose code (auditor's probe of the code in the prose answer) | No `create_plugin` (a bare function reading `caller.config`); does not supersede by latest line — acked/replied notifications stay pending, so the supersede fixtures fail; newest_id picked by max(id) — the out-of-order probe **FAILS** (returns n3, key n1); `width_px` defaults to the string '3'; the prose manifest has only 3 fields |

**Harness context, recorded honestly:** the stock Gemma 3 template renders no tool definitions at all, and the seat patch deliberately did not add a tool channel (that would be a different harness, not a repair), so the model never saw codex's function tools — the zero-output outcome is partly a harness/template property. It is exactly what the identical-harness calibration measures: the other five runs coped with the same harness, and the prose code Gemma did produce was itself wrong on supersede and the probe.

**Task result: TOTAL FAIL — the weakest of the six calibration runs; the first model in the set to produce nothing at all.**

**Calibration verdict:** the card's two predictors disagreed on format (IFEval 90.4, highest in the set, said PASS; the post-training-family rule said WEAK) and agreed behaviour would be weak. The family rule called format — reality was weaker than WEAK, no format at all — and **the IFEval PASS prediction was falsified outright**. Behaviour was weak as both agreed, and worse: the run never reached the behaviour leg through the harness at all. Speed as predicted (slowest generation in the set). The third confirming case for the post-training-family rule.

## Disposition

**RULED: not qualified** (Pat, PT-035 gate, 2026-12-02) — weakest of the six runs; the record stands as Gemma 3 27B's graded result on this job.
