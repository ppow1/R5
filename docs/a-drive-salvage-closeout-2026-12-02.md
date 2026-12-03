# A: Drive Salvage — Close-Out Record

**Salvage closed:** 2026-12-02, 14:26 EST (Pat's closing ruling).
**Record written:** 2026-12-03, under flagged task PT-048 step 1, before the
A: Summary tile and the Factory Summary salvage line were retired.
**Drive:** Bestoss GM528 2TB, dev-machine volume A: — 2,048,408,248,320 B
("2 TB"). Dying drive; bad-block errors throughout the salvage.

This document is the durable record of the A: drive salvage. Every figure
below traces to a source named in §9. No figure was invented; where two
sources give different values for the same quantity, both are recorded
with their sources.

## 1. Scope

- Filtered delta scope (after the 2026-12-01 audited skip of 46 entries /
  360.1 GB of re-downloadable public weights and deferred images, each
  logged with its public source in skipped.log):
  **10,234,882 files / 1,516,173,773,064 bytes.**
- Salvage destination: OctoMiner1 `/mnt/sas2/dev-a-delta-20261130`
  (delta tree) plus requeue roots, on the SAS drives.
- Salvage elapsed at final feed collection: started
  2026-11-30T20:03:05-05:00, 243,054 s ("67h 30m").

## 2. Main copy result

- Main copy completed 2026-12-02 08:56 EST; driver verification
  2026-12-02 09:13 EST: **ok 10,172,339 files / 1,191,010,777,692 bytes;
  badsize 0; missing 61,364 files / 49,085,104,085 bytes; failed
  (unique) 1,179 files.** A second, independent full enumeration by the
  coordinator reproduced the driver's verify exactly.
- The live feed's cumulative copied counters at retirement
  (collected 2026-12-03T15:33:59-05:00) read: copied
  1,191,070,123,353 B · 10,173,699 files · 78.56% of scope bytes ·
  99.4% of scope files; files remaining 61,183 files /
  325,103,649,711 B (the in-scope remainder was closed by the requeue,
  final pass, and Pat's ruled drops in §3–§5, not by the main copy);
  errors 1,302 entries · 1,179 unique files; estimated time left shown
  as 0.1 h (estimate), eta_hours_at_byte_rate_60m 33.8, measured rates
  435137.1 files/h and 9631113910.2 B/h over the 60 minutes before
  collection.

## 3. Must-get requeue result

- Must-get requeue (ChatGPT archive, EstateRuntime audits, BIOS/EFI):
  **19,324 files landed / 10,447,642,320 B** (2 passes + 7 direct-read
  rescues, per the reconciliation ledger); **160 cache files dropped by ruling**
  (archive tool's Chrome profile cache, 3,029,782,708 B);
  **3 files unreadable (bad sectors)** at requeue time — the first
  three of the eight CRC losses in §6.

## 4. Final pass numbers

- Final pass (Downloads keeps): **8,712 files copied Dec 2 13:48 /
  6,044,856,306 B.** Final pass verify: **8,712 ok · 0 missing ·
  0 bad size**; final-pass record: ok_bytes 6,044,856,306, failed 8,
  complete true.
- Last 8 stragglers closed Dec 2 14:04: **7 rescued and MD5-verified**
  (7 files / 9,987,280 B), the NBMiner zip already extracted by the
  owner (absent by owner's own hand: 1 file / 10,549,483 B), and
  1 live log rotated.

## 5. Final reconciliation

Working pool: 61,364 files missing at main verify + 5 archive files
appended from failures.log = **61,369 files. TOTAL ACCOUNTED 61,369.
UNACCOUNTED 0.**

| Bucket | Files | Bytes |
|---|---|---|
| Landed — must-get requeue | 19,324 | 10,447,642,320 |
| Landed — final pass | 8,712 | 6,044,856,306 |
| Rescued after final pass | 7 | 9,987,280 |
| Dropped by Pat's ruling — archive Chrome profile cache | 160 | 3,029,782,708 |
| Dropped by Pat's ruling — all other ruled drops | 33,162 | 29,548,002,052 |
| Absent by owner's own hand (NBMiner zip; extracted copy saved) | 1 | 10,549,483 |
| CRC-unreadable A: paths (contents verified in duplicates, §6) | 8 | 2,748,201 |

Summary form of the same ledger: 28,043 landed+verified on sas2
(19,324 + 8,712 + 7), 33,322 dropped by Pat's recorded rulings
(160 + 33,162), 1 absent by his own hand, 8 CRC-unreadable paths.

The 1,179 unique main-copy failures also reconcile fully: 1,144
ephemeral pip cache, 4 re-downloadable HuggingFace cache, 8 public
model weights (AI/Models), 7 public downloads, 3 logs/temp,
2 zero-content venv python symlinks, 5 ChatGPT archive files (all
landed/rescued via the must-get set), 5 EstateRuntime CRC losses
(in the failures-log classification; the full CRC set is the 8 in §6),
1 OctoMiner1 image (§7).

## 6. Loss statement

**Net content loss: ZERO.**

8 A: paths were CRC-proven unreadable (direct full read on A:, CRC
data error every time), totalling 2,748,201 B, all in bulk-grabbed
EstateRuntime audit workspaces (`EstateRuntime/workspaces/audit/estate-main/...`):

1. `WP-0118_resident_runtime_pytest_failure_repair_report.json` — 7,373 B
2. `WP-0119_windows_resident_runtime_test_stabilization_report.json` — 6,124 B
3. `tests/test_ai_services_control_plane.py` — 22,098 B
4. `WP-0116_final_exception_closure_report.json` — 6,970 B
5. `Estate_Master_Plan_V2_Concept.png` — 2,577,572 B
6. `office_command_surface.py` — 116,283 B
7. `WP-0126_codex_done.json` — 7,490 B
8. `WP-0139_alfred_resident_chat_and_action_request_repair_report.json` — 4,291 B

All 8 contents were verified present in duplicate copies on
2026-12-02: audit replication (thousands of same-size landed copies
per file on sas2, MD5-sample-verified); all 8 also in the C: backup
under Downloads/4musetree; the 2.6 MB Estate_Master_Plan_V2_Concept.png
also loose in C: Downloads, MD5 bc478f41 identical across 4 checked
copies. The reconciliation ledger's intermediate "REAL LOSS — 3 files /
35,595 B" line counted only the first three CRC paths at ledger time;
the final statement is the 8 files above, with contents verified in
duplicates — net content loss ZERO.

## 7. Bad sectors

- **48,098 bad-block events** — the final displayed total. Source:
  dev-machine Windows System event log, provider 'disk', Event ID 7
  (bad block), Harddisk3 = Disk 3 = Bestoss GM528 = volume A:. No SMART
  reallocated-sector count is exposed by this drive.
- The FINAL_RECONCILIATION statement, written earlier on 2026-12-02,
  recorded 48,557 bad-block events logged at its writing. Both figures
  are preserved here with their sources; 48,098 is the figure the tile
  displayed at retirement and the one the PT-048 card carries.

## 8. Pat's closing ruling

2026-12-02 ~14:26 EST, Pat ruled: **"Leave the image — pull the drive
and send it back."** The 120 GB OctoMiner1 known-good image
(`Octo1-Backup/OCTO1-HIVE-KNOWN-GOOD-2026-09-08.img`,
120,034,123,776 B, dated 2026-09-08) was NOT copied; it stays on the
drive and goes back with it. With that ruling the A: salvage is
COMPLETE, nothing outstanding. Remaining, Pat's hands: pull the
Bestoss drive and UPS drop-off by Dec 8 for the **$269.80** Amazon
refund. (PT-048's card records that the drive has since been pulled
and returned.)

## 9. Sources

- Live feed `data/a-summary.json` (contract r5.a-summary.v1),
  collected_at 2026-12-03T15:33:59-05:00, preserved verbatim under
  PT-048's deliverable folder (`a-summary-preserved.json`, with a
  rendered capture `tile-and-summary-capture.md`): drive identity,
  scope/copied/remaining counters, error counts, elapsed, closeout
  steps, final-pass verify line, bad-sector count and its source note.
- `FINAL_RECONCILIATION_20261202.txt` (coordinator, 2026-12-02; local
  `~/workspace/a-salvage-20261202/` and OctoMiner1
  `/mnt/sas2/dev-a-delta-20261130/copy_state/`, md5
  fc51f04fc28e3db16fb3cbc71842a033 both copies), including its
  2026-12-02 14:26 EST ruling addendum and 14:40 EST duplicates
  addendum: scope, main-copy verify, both ledgers, the 8 named CRC
  paths and sizes, the open-item image, the ruling.
- Coordinator's Dec 2 record (`~/memory/2026-12-02.md`, "A: final
  reconciliation DONE" ~14:23 EST and "Pat ruled on the open item"
  ~14:26 EST entries) and the curated MEMORY.md A: SALVAGE COMPLETE
  entry: bucket byte totals, failures classification, 28,043 /
  33,322 summary form, duplicate-verification detail, ruling wording.

## 10. Retirement (PT-048, 2026-12-03)

The A: Summary tile, its publisher (hook `pt040-a-summary`, formerly
the PT-005 5-minute publisher), the `/api/v1/a-summary` route, and the
Factory Summary's "A: drive salvage" fleet line were retired on
2026-12-03 under PT-048 step 1, after this record was written and
read back verified. The underlying salvage data (landed copies on the
SAS drives, the C: backup) was not touched.
