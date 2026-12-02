# Riverview model evaluation — Qwen3-Next-80B-A3B-Instruct, r5-notify-border build (Run A, PT-029)

**Recorded:** 2026-12-02
**Model:** Qwen3-Next-80B-A3B-Instruct, Q4_K_M GGUF (48,410,988,384 B)
**Variant / runtime:** llama-server, -c 65536, --parallel 1, q8_0 KV cache; Codex CLI 0.167.0 harness, SPEC.md verbatim on stdin, reasoning effort low, zero cloud tokens
**Hardware:** 4× P100 (OctoMiner1), tensor-split 1,1,1,1, port 8080
**Purpose:** Local-coder calibration — build the R5 house-standard plugin `r5-notify-border` from SPEC + boilerplate + examples, graded mechanically against a sealed key (sealed 2026-12-02T14:27:44-05:00, before the run)
**Source record:** PT-029 deliverable `run-metrics.md` + independent Step 2 `audit.md` (blind scoring; VERDICT: PASS for the audit, Run A FAILED the job acceptance suite)

## Results

| Field | Value |
|---|---|
| Codex exit code | 0 (attempt 3; attempts 1–2 were 503 "Loading model" launches against a still-loading seat — infrastructure, 0 code repairs) |
| Wall time (successful attempt) | 167 s |
| Codex tokens (total, in+out) | 11,392 |
| Generated (server logs, worker-reported) | 2,168 tokens in 9 requests |
| Generation speed (server, aggregate, worker-reported) | 28.18 tok/s |
| Behaviour fixtures | **6/6 exact**, including newest_id in every case (acked → None; two pending → n3; reply-superseded → n2) |
| Manifest | **FAIL** — 4 ad-hoc fields {name, version, capabilities, artifact_sha256} instead of the house 11-field set |
| Registry-style load | **FAIL** — `create_plugin({})` returns the handler function itself, not an object with a `capabilities` attribute; the registry cannot load it as built |
| JS snippet / sha pin / stdlib-only | PASS / PASS / PASS (datetime, json, os, time) |

**Task result: FAIL — structure.** Flawless status logic in undeployable packaging. The logic needs no rework; the defect is mechanical to fix (emit the standard manifest, wrap the handler in a plugin object — a template-scaffold fix).

## Disposition

**RULED: retain** (Pat, PT-033 gate, 2026-12-02) — residents + semantics lane, format defect noted, template-scaffold fix noted. Proposed by PT-033 Step 1; ruled by Pat at the PT-033 gate, 2026-12-02.
