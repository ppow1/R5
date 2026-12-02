# Riverview model evaluation — Qwen3-Coder-30B-A3B-Instruct, r5-notify-border build (Run B, PT-029)

**Recorded:** 2026-12-02
**Model:** Qwen3-Coder-30B-A3B-Instruct, UD-IQ3_XXS GGUF
**Variant / runtime:** llama-server, -c 65536; Codex CLI 0.167.0 harness (factory-coder-8090 standing unit), SPEC.md verbatim on stdin, reasoning effort low, zero cloud tokens
**Hardware:** 1× P100 (OctoMiner2), port 8090
**Purpose:** Local-coder calibration — build the R5 house-standard plugin `r5-notify-border`, graded mechanically against a sealed key (sealed 2026-12-02T14:27:44-05:00, before the run)
**Source record:** PT-029 deliverable `run-metrics.md` + independent Step 2 `audit.md` (blind scoring; Run B FAILED the job acceptance suite)

## Results

| Field | Value |
|---|---|
| Codex exit code | 0 (attempt 1, 0 retries) |
| Wall time | 230 s |
| Codex tokens (total, in+out) | 19,712 |
| Generated (server logs, worker-reported) | 4,960 tokens in 25 requests |
| Generation speed (server, aggregate, worker-reported) | 31.19 tok/s |
| Behaviour fixtures | **3/6** — missing, empty, one pending PASS; acked, two pending, and bad-line + reply-supersede FAIL, all on `newest_id` (returned `n1` where SPEC requires None / `n3` / `n2`). Pending flags and counts were right in all six |
| Manifest | PASS — house format perfect: 11 fields, alphabetical, SPEC values, byte-identical to the sealed key's manifest except its own correct pin |
| Registry-style load | PASS — `create_plugin({})` → object with capabilities exactly {notify_border.status} |
| JS snippet / sha pin / stdlib-only | PASS / PASS / PASS (datetime, json, os, pathlib) |

**Task result: FAIL — behaviour.** Perfect packaging around one silently-wrong logic field: newest_id was computed keyed on a `timestamp` field the records do not carry and ignoring per-id supersede, so the plugin loads, runs, and returns a wrong answer on a SPEC-named field.

## Disposition

**RULED: retain** (Pat, PT-033 gate, 2026-12-02) — fleet standard coder. Proposed by PT-033 Step 1; ruled by Pat at the PT-033 gate, 2026-12-02.
