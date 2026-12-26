# nxnative-fork — plan for nxnative `main` + GreenKid-MV features

This repository is a **planning fork** of [seedds/nxnative](https://github.com/seedds/nxnative) whose goal is a single branch carrying both:

- current upstream nxnative fixes and updates, and
- the GreenKid-MV / kid-with-sword-remake additions that upstream does not have.

Status: **planning only**. No engine source is vendored here yet; these markdown files record the analysis, decisions, work items, estimates and validation gates needed to build the fork branch.

## Baselines inspected

| Repository | Revision | Date | Notes |
|---|---|---|---|
| `seedds/nxnative` | `main` @ `6a16c02` | 2026-12-26 | upstream baseline for the new branch |
| `seedds/nxnative` | `ab41d6a1` | 2026-11-10 | upstream snapshot pinned by GreenKid-MV 0.3.0 |
| `adi0900/GreenKid-MV` | `main` (`greenkid-v2.1-564653c85030`) | pushed 2026-11-14 | downstream builder/fork on top of `ab41d6a1` |

## Verdict in brief

- GreenKid-MV is **downstream of nxnative**, not merged into it. Its own README/CREDITS say the engine is upstream `ab41d6a1` plus GreenKid additions, and it "does not silently track upstream updates."
- Current nxnative `main` (`6a16c02`) contains **no GreenKid code or identifiers** — no builder/launcher, no resolution presets, no damaged-RomFS substitution, no GPU-fence watchdog, no task isolation, no dispatch clamp, no chained-upscaler MetalFX helper.
- Several superficially similar features in upstream are **upstream's own implementations** (MetalFX upscaler / `agl_ndsr_vr`, `DM_WAKE_UNLOCKED`, `obj_is_tex`, `DM_GFX_SCALE`, `romfs_overlay`, and frame generation `DM_FRAMEGEN`). They should not be re-ported from GreenKid.
- Dry-run 3-way merge of GreenKid's tree (reconstructed on `ab41d6a1`) into today's `main`: **24 conflicted files / 106 conflict hunks**. Six files auto-merged cleanly; all new GreenKid files drop in without conflicts. Many hunks are duplicates of upstream work and resolve by taking upstream.

## Estimated effort

| Scope | Effort (developer time) | Unattended build/validation time |
|---|---|---|
| Fast path: base on upstream `main`, port only the clearly unique GreenKid features, skip experimental items, smoke test on Mac | **~15–25 h** (2–3 focused days) | a few hours (shader build + pipeline prebuild) |
| Full fidelity: every GreenKid addition, all unit tests, docs merged, shader chain rebuilt, gameplay validation | **~40–70 h** (5–10 working days) | 1–2 days spread across builds/tests |

## Repository layout

- `plans/01-analysis.md` — what GreenKid-MV is, what is/isn't in nxnative today, feature presence matrix, upstream equivalents.
- `plans/02-merge-strategy.md` — branch model, how to reconstruct the GreenKid snapshot, conflict-resolution map, phased plan.
- `plans/03-port-work-items.md` — per-feature porting checklist with source pointers, notes and estimates.
- `plans/04-validation-and-risks.md` — build/test/run gates and known risks.
- `plans/05-dry-run-and-conflict-inventory.md` — exact dry-run numbers, per-file conflict counts, commands to reproduce.
- `plans/06-upstream-sync.md` — keeping the fork current with nxnative `main` and attribution/licence notes.

## Next action

1. Clone `seedds/nxnative` as the actual code fork (see `plans/02-merge-strategy.md`), attach GreenKid-MV as a second remote, and create the snapshot commit on top of `ab41d6a1`.
2. Open the working branch from `main` and follow `plans/02-merge-strategy.md` and `plans/03-port-work-items.md` phase by phase.
3. Do not use a raw `git merge` as the final branch: GreenKid has no upstream history, and most conflicts should be resolved by taking upstream and porting only the unique GreenKid pieces as separate commits.
