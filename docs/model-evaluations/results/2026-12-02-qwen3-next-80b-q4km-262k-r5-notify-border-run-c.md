# Riverview model evaluation — Qwen3-Next-80B-A3B-Instruct @ 262K, r5-notify-border rerun (Run C, PT-030)

**Recorded:** 2026-12-02
**Model:** Qwen3-Next-80B-A3B-Instruct, Q4_K_M GGUF
**Variant / runtime:** llama-server, -c 262144, --parallel 1, q8_0 KV cache; Codex CLI 0.167.0 harness, SPEC.md verbatim on stdin, reasoning effort low, zero cloud tokens. Only variable vs Run A: context 65536 → 262144
**Hardware:** 4× P100 (OctoMiner1), tensor-split 1,1,1,1, port 8080
**Purpose:** Test whether 262K context changes the 80B's result on the PT-029 job (r5-notify-border), graded against the same sealed key (not resealed)
**Source record:** PT-030 deliverable `run-metrics.md` + independent Step 2 `audit.md`

## Results

| Field | Value |
|---|---|
| Codex exit code | 0 (attempt 1, no retries) |
| Wall time | 174 s |
| Codex tokens (total, in+out) | 11,574 |
| Generated (server logs, worker-reported) | 2,276 tokens in 10 requests |
| Generation speed (server, aggregate, worker-reported) | 28.27 tok/s |
| Behaviour fixtures | **6/6 exact** (run via the bare handler directly, since no registry path exists) |
| Manifest | **FAIL** — 5 ad-hoc fields {name, version, capabilities, artifact_sha256, files} instead of the house 11-field set |
| Registry-style load | **FAIL** — plugin.py has no `create_plugin` at all; only a bare module-level handler. The registry cannot load it as built (a stronger form of Run A's defect) |
| JS snippet / sha pin / stdlib-only | PASS (initial-border blemish, same class as Run A) / PASS / PASS |

**Task result: FAIL — structure.** 262K context changed neither the 80B's defects nor its performance on this job (within run-to-run noise vs Run A). 262K was loadable and stable for this run's duration; long-duration / parallel-load stability unproven.

## Disposition

**RULED: retain** (Pat, PT-033 gate, 2026-12-02) — residents + semantics lane, format defect noted, template-scaffold fix noted. Proposed by PT-033 Step 1; ruled by Pat at the PT-033 gate, 2026-12-02.
