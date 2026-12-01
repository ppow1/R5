# Data Classification & Storage Organization — Design

**Author:** Muse (design draft for the Steward's ruling)
**Date:** 2026-12-01
**Status:** DRAFT — for Pat to review and rule on. Nothing in this document is implemented. No files have been moved, no running job has been changed.

**Why this exists, in one paragraph:** On 2026-11-30 the 2 TB A: drive on the dev machine began failing. The rescue had to haul ~1.9 TB off it because the drive mixed programs, public model weights, configuration, outputs, and Pat's actual data with no separation — nobody could say which parts were irreplaceable, so everything had to be treated as irreplaceable. This design makes sure that never happens again: every file belongs to a class, the class follows the folder it lives in, and backup work takes classes in priority order. A future rescue should be a targeted capture of what matters, measured in gigabytes, not a 1.9 TB haul measured in days.

**Residency note:** This draft sits in Muse's workspace as scratch. Per the standing rule — work product lives on the Estate, the VM is a workshop, never the archive — the approved version of this document moves to an Estate machine (Camrui or the OctoMiner1 SAS store) once Pat rules on it, and the VM copy is then disposable.

---

## 1. The classes

Six classes. Classification is **by location**: a file's class is the class of the folder tree it lives in. Nobody tags files one by one — a scheme that needs constant manual judgement will fail in a one-person operation. If a file is in the wrong tree, the fix is to move the file, not to annotate it.

| # | Class | What it is | Examples |
|---|-------|-----------|----------|
| R | **Replaceable Runtime** | Anything that can be re-downloaded, re-installed, or rebuilt from a public source. | OS and applications; Python environments; ComfyUI and its custom nodes; public model weights (checkpoints, diffusion models, encoders, LoRAs from public hubs) |
| C | **Configuration & Environment** | Small files that describe how the machines are set up. Cheap to store, expensive to reconstruct from memory. | Config files, `.env`-style settings (values redacted where they are secrets — see Class S), launch scripts, registry exports, workflow JSONs, prompt libraries, manifests of what is installed and where it came from |
| P | **Personal Data / Work Product** | Pat's own created work. Exists nowhere else. This is the data. | Source code and project trees (CueMastery, Riverview), documents, the ChatGPT conversation exports he made with his own tooling, renders and media he commissioned or created, character/roster records, purchase records, correspondence drafts |
| S | **Sensitive Data** | Material whose disclosure causes direct harm. | Banking and financial records, tax material, legal/identity documents, credential-adjacent material (password exports, recovery codes, key files) |
| E | **Ephemeral** | Working residue. Useful for hours or days, a liability forever. | Log files, caches, temp files, intermediate renders/clips, download staging, crash dumps, scratch exports |
| A | **Archives** | Finished, frozen, verified. Rarely touched, never edited in place. | The ChatGPT conversation archive, completed project snapshots, closed-out backup sets, the interposer gerbers and other design records of record |

**Boundary rules (the only judgement calls the scheme allows):**

- **A model weight is Class R only if it can be named to a public source.** A local merge, fine-tune, or anything with no re-pull source is Class P. When in doubt, it is P — the cost of over-protecting a file is disk space; the cost of under-protecting one is losing it.
- **A config file that contains a live secret** (an API key, an access code, a password) is Class S, or is split: the config lives in C with the secret replaced by a reference, and the secret itself lives in S. Configs are never copied into logs or chat transcripts with secrets intact.
- **Output of Pat's own work is Class P; intermediate output is Class E.** A finished render he keeps is P. The 40 candidate frames, contact sheets, and half-renders on the way to it are E until he says keep — then they are promoted to P by his decision alone (see §6).
- **Logs are Class E even when they mention Class P or S things.** That is precisely the problem Pat named: logs accumulate into a historical record that can be mined for passwords, patterns, and codes. Class E retention limits (§2) are the control.

---

## 2. Per-class rules

### Class R — Replaceable Runtime

- **Lives:** Dev machine — a dedicated runtime tree per drive (`T:\Runtime\`, and `A:\Runtime\` while A: survives). Estate Linux machines — standard package locations and `/opt/` service trees.
- **Backup:** **None — manifest only.** Every runtime tree carries a `MANIFEST.md` (or machine-readable equivalent) recording: what is installed, version, source URL or package name, and for model weights the exact file name, byte size, and source page. Backup jobs record the manifest and skip the bytes. (This is already Pat's live ruling on the A: salvage: public weights are being skipped on manifest strength.)
- **Verification:** On restore, byte size against the manifest; hash where the source publishes one.
- **Retention:** Not applicable — it is re-created, not retained.
- **Read access:** Anything and anyone on the Estate. No restrictions.

### Class C — Configuration & Environment

- **Lives:** Dev machine — `T:\Config\` (mirrored from the live config locations by the backup job, not by hand). Estate machines — `/home/<user>/config-vault/` or the existing service config paths, gathered the same way.
- **Backup:** **Second priority, after Class P, copied in full.** It is small — the whole class should stay in the low gigabytes. Versioned: each backup run keeps a dated snapshot, so a bad config change can be rolled back and a machine can be rebuilt to a known state.
- **Verification:** File-list and size reconciliation per snapshot, the standard the salvage already uses (chunk-verified copies).
- **Retention:** Rolling — keep the last 10 snapshots per machine plus one per month. Pruning is automatic, by age/count, not by judgement.
- **Read access:** Pat and his AI agents/residents as their work requires. Secrets inside configs follow Class S handling (redact or split) before a config enters any shared or logged location.

### Class P — Personal Data / Work Product

- **Lives:** Dev machine — `T:\Data\` as the primary working tree (T: is the healthy drive; A: is retired as a data home as it fails). Estate — OctoMiner1 SAS storage (`/mnt/sas*/estate-data/`) as the backup home; Camrui holds only what a live service needs.
- **Backup:** **First priority. Verified copies, two of them, on different machines** (e.g. dev machine working copy + OctoMiner1 SAS copy, with the second SAS copy or the Jetson as the third leg for the most valuable trees). Backup order in any job: P first, then C, then A deltas. Nothing else competes with P for bandwidth or for a dying drive's remaining reads.
- **Verification:** Every copy chunk-verified as it lands (the salvage's standard: an OK line per chunk, failures named and queued for retry, never silently skipped). A backup that has not been verified is reported as *unverified*, never as done.
- **Retention:** Kept until Pat deletes it. No automatic pruning of Class P, ever.
- **Read access:** Pat and his agents acting on his instructions. Class P is never published, uploaded to third-party hosts, or sent anywhere off-Estate without Pat's explicit instruction naming the file and the destination.

### Class S — Sensitive Data

- **Lives:** **One place only, and not in the general trees.** Until the future tier (§4) exists: a single dedicated, encrypted container (an encrypted volume file) in a fixed location on the dev machine — `T:\Sensitive\` holding one container, mounted only while in use. It is **not** synced into `T:\Data\`, not mirrored to the SAS store in plaintext, and not present on any machine it doesn't need to be on.
- **Backup:** **Entirely separate handling.** The encrypted container — still encrypted — may be copied to exactly one Estate location as a sealed blob for disaster recovery. The key/password is never stored with it, never written in a config, a log, or a chat. No plaintext copy exists anywhere. Class S never rides along in a general backup, a salvage, a gallery sync, or a log bundle — a backup job that encounters Class S outside its container treats that as an error to report, not a file to copy.
- **Verification:** Container integrity check on each sealed copy (hash of the blob). Contents are verified only by Pat, with the container mounted.
- **Retention:** Pat's decision per item; the design imposes no schedule on his financial/legal records.
- **Read access:** Pat alone, interactively. AI agents do not open Class S contents as a routine matter; if a task genuinely requires a specific item, Pat mounts the container and supplies that item for that task. Agents may know *that* the container exists and where — never what's in it by default.
- **Anonymity constraint:** Nothing in this class's handling may weaken Pat's stated anonymity/privacy directives for convenience. No cloud backup, no "easier" sync tool, no exceptions proposed by the design.

### Class E — Ephemeral

- **Lives:** Dev machine — `T:\Scratch\` plus wherever applications insist on writing logs/caches (those locations are listed in the Class C manifest so they are known, not hunted). Estate machines — service log dirs and `/tmp`, same treatment.
- **Backup:** **None.** Class E is excluded from every backup and salvage by rule. If a log is needed to diagnose a live problem, it is read where it lies.
- **Verification:** None.
- **Retention — the liability decision, made explicit:**
  - Application/service logs: **14 days rolling**, then deleted automatically.
  - Agent/worker job logs (factory build logs, copy-driver logs, sync logs): **30 days rolling** — long enough to audit recent work and write the daily mistakes log, then gone.
  - Caches and temp: cleared on a weekly sweep; download staging emptied once its contents are promoted or discarded.
  - Crash dumps: 7 days, or until the fault they belong to is diagnosed, whichever is sooner.
  - Any log known to contain a secret (it happens — tools echo configs) is deleted **immediately** on discovery and the event noted in the mistakes log, not preserved "for the record."
- **Read access:** Pat and agents for live troubleshooting. Retention limits exist precisely because this class is readable — the less history it holds, the less there is to mine.

### Class A — Archives

- **Lives:** Estate only — OctoMiner1 SAS storage (`/mnt/sas*/archives/`), two copies on different physical drives. The dev machine holds at most a working excerpt, never the archive of record.
- **Backup:** The archive *is* the backup tier: written once, verified at write time, then read-only. New material is appended as new archive sets (e.g. a monthly ChatGPT-archive export), never merged into an existing set in place.
- **Verification:** Full file-list + hash manifest generated when a set is sealed; a set is re-verified on the rare occasions it is restored from, and one set a quarter is spot-checked on rotation (cheap insurance against silent rot).
- **Retention:** Permanent until Pat rules otherwise.
- **Read access:** Pat and agents on instruction. Archives are cold: nothing in Class A is on a sync, a watch folder, or an always-on service path.

---

## 3. How backups and salvage consume the classification

The classification only pays if the tooling eats it. Three mechanisms:

1. **The manifest carries the class.** Every backup/salvage manifest line is `size · class · path · source (Class R only)`. The current A: salvage list is untagged; tagging it is a mechanical pass — class is decided by which tree the path sits under, which is exactly why classification is location-based. Files found outside every classified tree land in an `UNCLASSIFIED` bucket in the report — visible, counted, and resolved by moving them, never silently assigned.
2. **Jobs take classes in priority order.** A backup or salvage run processes: **P → C → A (new sets) → R (manifest only) → S (sealed container only, by its own job) → E (never)**. If a job is interrupted — a drive dies mid-run, a window closes — what it already has is the most valuable material, in order. This is the direct fix for the A: failure mode.
3. **Replaceable means recorded, not copied.** For Class R, the job writes the manifest entry with its named re-source (URL/package + version + byte size) and moves on. Restoring Class R is a download script run against the manifest, not a copy job. The Qwen model set proved the pattern on 2026-11-30: re-downloaded fresh, byte-exact, in ~15 minutes — faster than reading it off the failing drive, and with zero load on the drive that was dying.

Every job report states, per class: bytes/files done, bytes/files remaining, failures named. "Done" without per-class verified numbers is not a state this scheme recognises.

---

## 4. Future tier: the sensitive-data drive (noted, not built)

**Pat's stated end-state:** when funds allow — not now; the separate drive is not affordable yet and this design does not propose buying anything — Sensitive Data moves to a **dedicated self-encrypting SSD (SED) with instant secure erase**: flip the flag, the drive destroys its own encryption keys, and the entire contents are unrecoverable within seconds. His "self-destruct button."

**Requirements captured for that tier:**

- Hardware full-disk encryption on the drive itself (SED, Opal-class), so erase is key destruction — instant and total — not an overwrite pass that takes hours and can be interrupted.
- The drive holds Class S and nothing else. It is not a general-purpose volume that happens to contain some sensitive files; mixing is the disease this whole document exists to cure.
- It is mounted only while in use, and its sealed-blob backup (§2, Class S) continues — crypto-erase is for the live drive, not a reason to have no recovery copy of the container.
- Erase is a deliberate, physical, Pat-only act. No agent, script, schedule, or remote command can trigger it.

**Migration path to that tier (so today's layout is already pointed at it):** because Class S already lives in exactly one encrypted container in exactly one place (§2), the future move is a single step: copy the container onto the SED, verify, securely delete the old container, done. No hunting through trees for sensitive files — the classification does the hunting in advance. This is the concrete reason to organise now, before the drive exists.

---

## 5. Migration sketch — from A:/C:/T: as they are, no flag day

Incremental, in an order where every step leaves the machines working:

1. **Tag what exists (no moves).** Run the mechanical tagging pass over the current salvage manifest and the live A:/C:/T: trees: every path assigned a class by location rules, an `UNCLASSIFIED` report produced. This alone makes every future backup priority-ordered, before a single file moves.
2. **Stand up the target trees on T:.** Create `T:\Data\`, `T:\Config\`, `T:\Runtime\`, `T:\Scratch\`, and the Class S container location. Empty structure costs nothing.
3. **Move Class S first.** Smallest, highest-consequence: gather the known sensitive material into the encrypted container, verify with Pat, then delete the scattered originals. (Deletion of originals happens only after Pat confirms the container holds what it should.)
4. **Redirect the flows, not the history.** New work lands in the new trees from the day they're stood up: new projects in `T:\Data\`, new downloads staged in `T:\Scratch\`, new runtime installs in `T:\Runtime\` with manifest entries. Old trees are drained opportunistically — when a project is next touched, it moves — rather than in one giant reorganisation weekend.
5. **Re-point the backup jobs.** The gallery sync, mirror sync, and backup tooling learn the class order (§3) and the Class E exclusions. The A: salvage, still running under its own chat's direction, is not disturbed by this design; its completed output lands in the classified layout on the SAS store.
6. **Retire A: as a home.** As the salvage completes and the Dec 8 return window governs the physical drive, A: stops being a place anything new is written. C: remains the Windows/system drive with user-profile residue — its data-class contents are gathered by the Class C/P backup sweeps rather than by re-organising Windows' own layout.
7. **Estate side, same pattern.** Camrui and the OctoMiners already roughly separate service trees from data; the work there is naming: an `estate-data/` tree (Class P), an `archives/` tree (Class A), log retention limits applied to service and job logs (Class E), and the one sealed Class S blob location.

Each step is independently useful and independently reversible (except step 3's deletion of scattered originals, which is gated on Pat's confirmation). There is no point in the sequence where the dev machine is unusable.

---

## 6. Ephemeral work — chats and projects

Pat's existing concept: some chats and projects are **ephemeral** — they exist to think, test, or try something, and they are not meant to become part of the permanent record. Under this scheme they map to Class E with three refinements:

- **What evaporates:** the working material of an ephemeral chat/project — scratch files, intermediate outputs, exploratory logs, the chat's own working notes — lives in the Ephemeral tree and dies on the retention schedule (30 days, aligned with job logs, or at the project's close, whichever Pat set when he opened it). No backup job touches it.
- **What is kept while it lives:** enough for the work to function — the scratch tree is real storage while the project is active, just un-backed-up and time-boxed. Ephemeral does not mean flimsy; it means *unpromoted*.
- **What may be promoted, and by whom:** any artefact of ephemeral work may be promoted into Class P (or C, if it's a config/pattern worth keeping) — **by Pat's decision alone**. An agent may *propose* a promotion ("this workflow JSON is worth keeping") and may stage the candidate where Pat can see it, but the move into the permanent trees is his call. This mirrors his standing review practice: agents prepare, Pat rules.
- **The record of the decision survives; the work doesn't have to.** When an ephemeral project closes, a one-paragraph note — what it was, what was decided, what (if anything) was promoted — goes to Class P. The note is the memory; the scratch is not. This keeps the institutional record Pat relies on without keeping the mine-able residue he is concerned about.

---

## 7. Open questions for Pat

Decisions only the Steward can make. The design stands without them, but each one sharpens it:

1. **Class S container, now:** the interim encrypted container on T: — do you want it created as part of migration step 3, or does sensitive material stay where it is until the SED tier is affordable? (Creating it now is what makes the future move a one-step copy.)
2. **Log retention numbers:** 14 days for service logs / 30 for job logs — right, or do you want them shorter? Shorter is safer against mining; longer is easier on troubleshooting. Your call on where the line sits.
3. **Class P's third copy:** two verified copies is the design's floor. Is there any Class P tree (CueMastery? the conversation archive?) you want at three copies as a named exception?
4. **Ephemeral default lifetime:** should an ephemeral project evaporate at 30 days by default unless you extend it, or stay until you close it explicitly? Default-expiry is safer; explicit-close is harder to lose work to.
5. **UNCLASSIFIED handling in future salvages:** when a backup meets a file outside every classified tree, should it copy it anyway (safe, slow — the old failure mode in miniature) or skip-and-report it for you to place (fast, and forces the trees to stay honest)?

---

*End of design draft. Awaiting the Steward's rulings; on approval, this document's home is an Estate machine, and implementation — if any — is separate work under separate instructions.*
