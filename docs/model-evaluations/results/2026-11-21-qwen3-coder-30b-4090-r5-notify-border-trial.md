# Riverview model evaluation — Qwen3-Coder-30B, 2026-11-21 local-coder trial 2 (RTX 4090)

**Recorded:** 2026-11-21 (entered into this registry 2026-12-02 by PT-033)
**Model:** Qwen3-Coder-30B (`qwen3-coder:30b-64k` via Ollama; warmup record shows Q4_K_M, 22,066,432,572 B, context_length 65536)
**Variant / runtime:** Codex CLI 0.170.0 in OSS mode, lean local profile, provider `ollama-dev`, reasoning effort low, zero cloud tokens. Timed run preceded by a separate 42 s warmup
**Hardware:** RTX 4090 (dev machine), 64K context ceiling on that card
**Purpose:** Local-coder trial 2 — build `r5-notify-border` from SPEC + boilerplate + examples (workstream `oss-trial-2` on Camrui), graded mechanically. (Trial 1 the same day built `r5-clock` in a 30 s writing run and also passed.)
**Source record:** Camrui `/home/admin1/r5-workstreams/oss-trial-2/timed.meta` + `timed.log` (read firsthand by PT-033 Step 1); grading summary as recorded in PT-029 `run-metrics.md`

## Results

| Field | Value |
|---|---|
| Codex exit code | 0 (one attempt) |
| Wall time (timed writing run) | 80 s (2026-11-21T15:12:45Z–15:14:05Z) |
| Codex tokens (total) | 9,231 |
| Mechanical grading | **PASS** — hash pin (sha256 plugin.py = abd890f5d14b1f19a853c700a04be2b969594e31895545fd7662276f6737f97e, matching the manifest), registry-style load, and empty/pending/acked fixtures passed, with three recorded non-fatal blemishes (including the plugin_id dot blemish `r5.notify-border` later carried into the PT-029 sealed key, and a wrong newest_id in a re-publish edge case) |
| Live install | None — trial workstream only |

**Task result: PASS** — plugin-sized build completed locally in one attempt for zero cloud tokens.

## Disposition

**RULED: retain** (Pat, PT-033 gate, 2026-12-02) — historical PASS grading supporting the fleet-standard coder disposition. Proposed by PT-033 Step 1; ruled by Pat at the PT-033 gate, 2026-12-02.
