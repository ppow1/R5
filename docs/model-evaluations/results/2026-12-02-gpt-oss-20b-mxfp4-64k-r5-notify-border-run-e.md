# Riverview model evaluation — GPT-OSS-20B, r5-notify-border confirmation run (Run E, PT-034)

**Recorded:** 2026-12-02
**Model:** GPT-OSS-20B (OpenAI open-weight, 21B MoE, ~3.6B active; reasoning family, not coder post-trained), MXFP4 GGUF — the model's native quant, ggml-org build (`ggml-org/gpt-oss-20b-GGUF`; `openai/gpt-oss-20b` publishes no GGUF); file 12,109,566,624 B, sha256 27cd6c432c7672cb812a92f611cf3ba7bbc35928262bb1e1253ff4ee6ae35901 (matches the repo's published LFS oid)
**Variant / runtime:** llama-server, -c 65536, --parallel 1, q8_0 KV cache, port 8096, --jinja; NO template patch needed — the harmony / Responses-API handling passed both chat and responses smokes unpatched (unlike Run D's Devstral); Codex CLI harness, SPEC.md verbatim on stdin, reasoning effort low, zero cloud tokens
**Hardware:** 1× P100 (OctoMiner2), VRAM 12,288 / 16,384 MiB at load — model entirely on the one card, no RAM offload, no quant step-down
**Purpose:** Confirmation/calibration run — same r5-notify-border job as PT-029/PT-030/PT-032, graded against the same sealed key; the discriminating case for the calibration (reasoning family vs coder post-training)
**Source record:** PT-034 deliverable `run-metrics.md` + independent Step 2 `audit.md` (VERDICT: PASS on the trustworthiness of the record; audit seat Muse VM, dev-4090 unreachable — disclosed in the audit)

## Results

| Field | Value |
|---|---|
| Codex exit code | 0 (one attempt — the seat was health-ok and smoke-verified before launch, so there were no failed attempts) |
| Wall time | 66 s — fastest of the five calibration runs by far |
| Codex tokens (total) | 9,997 (server ledger reconciles exactly: 7,904 prompt + 2,093 generated) |
| Generated (server logs, worker-reported) | 2,093 tokens in 6 requests |
| Generation speed (server, aggregate, worker-reported) | 56.07 tok/s |
| Acceptance suite | **5/13** — files present, sha pin, JS requirements 8/8 + `node --check`, stdlib-only pass; manifest, registry load, and all six fixtures fail |
| Manifest | **FAIL** — only 5 fields {artifact_sha256, capabilities, config_defaults, name, version}: ad-hoc key names (the defaults appear under `config_defaults`, the capability list under `capabilities`), not the house 11-field set, not alphabetical. The generalist pattern of both 80B runs |
| Registry-style load | **FAIL** — `create_plugin({})` returns a plain dict {notify_border.status: handler}, not an object carrying `.capabilities`; the suite's fixture extraction cascades to 0/6 |
| Behaviour fixtures (auditor's blind call, handler invoked directly) | **3/6** — missing, empty, and acked (all zero-pending cases) return the exact expected dict; every pending-bearing case (one pending, two pending, bad-line + reply-supersede) **raises `TypeError: 'set' object is not reversible`** — `next(reversed(pending_ids))` on a set, sitting in the try/except's `else:` block so the handler's own never-raises guard misses it (deterministic, reproduced in 3 fresh processes). The pending-state tracking (parse, per-id latest state, ackedBy/replyText supersede) is correct up to that line; the crash is in the newest_id computation alone |
| Out-of-order newest_id probe | **FAIL** — raises the same TypeError; no newest_id is returned at all. Worse than Run D's latent lexicographic divergence (Run D at least returned n3): Run E's newest rule never executes. Sealed key on the same probe: n1 |
| JS / sha pin / stdlib-only | PASS (clean; the 80B runs' initial-border blemish absent) / PASS / PASS |

**Task result: FAIL — on all three defect classes (manifest, registry packaging, behaviour); the weakest first-attempt result of the five calibration runs, and the fastest.** Every other run passed at least one of {manifest, registry load, fixtures}; Run E passed none. As built, the plugin would crash in production on the first real pending notification — the exact event it exists to report.

**Calibration verdict:** the advance prediction (fast wall; semantics decent-to-strong; format obedience WEAK if the post-training-family rule holds, STRONG only if reasoning training transfers like coder training) resolves: fast wall borne out emphatically; **the family rule holds and reasoning-transfer does not** — reasoning training did not produce house-format obedience; the semantics leg of the prediction was optimistic.

## Disposition

**RULED: not qualified** (Pat, PT-034 gate, 2026-12-02) — for the fleet lane: fastest wall of the set but fails the job on all three classes. The record stands as GPT-OSS-20B's graded result.
