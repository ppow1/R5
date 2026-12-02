# Riverview model evaluation — Qwen3-Coder-30B-A3B-Instruct, PT-011 r5-clock replay (P100)

**Recorded:** 2026-12-01 (entered into this registry 2026-12-02 by PT-033)
**Model:** Qwen3-Coder-30B-A3B-Instruct, UD-IQ3_XXS GGUF
**Variant / runtime:** llama-server factory lane (`factory-octo1-1`, port 8091); Codex CLI factory-lane profile, SPEC.md verbatim on stdin, zero cloud tokens
**Hardware:** 1× P100 (OctoMiner1)
**Purpose:** Controlled replay of the 2026-11-21 trial through the flagged-task system: identical SPEC, boilerplate, and examples for the `r5-clock` plugin, graded blind against the sealed 2026-11-21 original, then diffed
**Source record:** PT-011 deliverable `run-log.md` + independent Step 2 `audit.md` (VERDICT: PASS — all six criteria PASS)

## Results

| Field | Value |
|---|---|
| Codex exit code | 0 |
| Wall time | 181 s (2026-12-01T22:58:24-05:00 – 23:01:25-05:00) |
| Codex tokens (total) | 14,183 |
| Grading criteria | **6/6 PASS** — sha256 pin matches manifest; manifest SPEC fields/values in house key order and formatting; registry-style load (capabilities exactly {clock.now, clock.status}, correct return shapes); stdlib only; diff vs sealed original cosmetic-only (not byte-identical; house-standard equivalent); run-log confirms local coder run with no-eviction preflight |
| Live install | None — trial workstream only |

**Task result: PASS** — replay deliverable meets every original-trial criterion.

## Disposition

**RULED: retain** (Pat, PT-033 gate, 2026-12-02) — historical PASS grading supporting the fleet-standard coder disposition. Proposed by PT-033 Step 1; ruled by Pat at the PT-033 gate, 2026-12-02.
