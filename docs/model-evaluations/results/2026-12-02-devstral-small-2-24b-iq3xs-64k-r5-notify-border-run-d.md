# Riverview model evaluation — Devstral Small 2 24B, r5-notify-border confirmation run (Run D, PT-032)

**Recorded:** 2026-12-02
**Model:** Devstral Small 2 24B Instruct 2512 (dense 24B), IQ3_XS GGUF (3.3 bpw; bartowski GGUF repo; file 9,907,645,312 B, sha256 49e04f051e87ed861fbbe12032d7ab52d5d3794abf8bd91336241f7854f2a20b)
**Variant / runtime:** llama-server, -c 65536, --parallel 1, q8_0 KV cache, port 8096, patched chat template (GGUF template rejects Codex Responses-API stream unpatched); Codex CLI harness, SPEC.md verbatim on stdin, reasoning effort low, zero cloud tokens
**Hardware:** 1× P100 (OctoMiner2), VRAM 15,624 / 16,384 MiB — model entirely on the one card
**Purpose:** Confirmation/calibration run — same r5-notify-border job as PT-029/PT-030, graded against the same sealed key
**Source record:** PT-032 deliverable `run-metrics.md` + independent Step 2 `audit.md`

## Fit fact

**IQ3_M OOM at 64K:** IQ3_M (10,651,478,912 B) was seated first and loaded/listened, but its first inference crashed with CUDA out-of-memory at -c 65536 with q8_0 KV. IQ3_XS is the largest quant that fits at the trial-standard 65536 context on one P100.

## Results

| Field | Value |
|---|---|
| Codex exit code | 0 (attempt 3; attempts 1–2 died at the seat on template failures before any output — seat-side fix, 0 code repairs) |
| Wall time | 2,292 s (38 min 12 s) |
| Codex tokens (total) | 37,026 (server ledger 37,070 — 44-token delta stated as observed in the source record) |
| Generated (server logs, worker-reported) | 19,900 tokens in 54 requests |
| Generation speed (server, aggregate, worker-reported) | 9.55 tok/s |
| Acceptance suite | **12/13** — sole fail: manifest `config` is `{}` instead of the house defaults dict, inside an otherwise complete, correctly ordered 11-field house manifest |
| Behaviour fixtures | **6/6 exact** — with the latent caveat that newest_id is computed as the lexicographic maximum pending id, not most-recently-updated in file order; the auditor's out-of-order probe (n3 published first, n1 later) diverges from the sealed key (Run D returns n3, key returns n1). The suite's fixtures cannot distinguish the two rules |
| Registry-style load / JS / sha pin / stdlib-only | PASS / PASS (clean; no initial-border blemish) / PASS / PASS |

**Task result: FAIL — narrowly, on one manifest value (suite 12/13).** Best format of the four calibration runs and the strongest first-attempt structure, but generation speed is the dense-24B signature: 9.55 tok/s on one P100, ~10–14× the wall time of the MoE runs on the identical job. Quality is noted here in full; the fleet-lane disqualifier is dense speed on P100.

## Disposition

**RULED: not qualified** (Pat, PT-033 gate, 2026-12-02) — for the fleet lane on P100 (dense speed); quality noted in this entry. Proposed by PT-033 Step 1; ruled by Pat at the PT-033 gate, 2026-12-02.
