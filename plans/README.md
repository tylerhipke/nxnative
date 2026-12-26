# nxnative-fork — plan for nxnative `main` + GreenKid-MV features

This fork of [seedds/nxnative](https://github.com/seedds/nxnative) carries one branch, `greenkid-merge`, combining:

- current upstream nxnative fixes and updates, and
- the GreenKid-MV / kid-with-sword-remake additions that upstream does not have.

Status (2026-12-26): **ported and pushed** on fork `tylerhipke/nxnative`, branch `greenkid-merge`, based on upstream `main` `6a16c02bae6e`. The engine, shader, builder and doc ports are committed; the full 42,847-shader rebuild, gameplay smoke tests and optional CPU-cache ports remain. See [Current state](#current-state-2026-12-26) below.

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

## Current state (2026-12-26)

Remote layout in the working clone (`/Users/tylerhipke/Resources/git/nxnative-fork`): `origin` = `tylerhipke/nxnative`, `upstream` = `seedds/nxnative`, `greenkid` = `adi0900/GreenKid-MV` (reference only).

Commits on `greenkid-merge` (all pushed to `origin`):

| Commit | Subject |
|---|---|
| `b02c111e` | Add GreenKid-MV + nxnative merge plans |
| `c52ee07d` | profile: add GreenKid-MV resolution presets and Ocarina profile defaults |
| `9527617e` | fs: add GreenKid-MV mode/potato RomFS overlays and damaged .zs substitution |
| `f2614479` | nvn: port GreenKid-MV GPU watchdog, indirect dispatch clamp and task isolation |
| `36e60824` | shaders: port GreenKid-MV fetch_clamp rewrite and chain bump |
| `6ddf5692` | builder: port GreenKid-MV local builder, publication checks and credits |
| `cef17b01` | docs: merge GreenKid-MV notes, symptoms, reference entries and builder guide |

Validation run on this branch:

- Python: `dm/tools/tests/test_game_profile.py` (17), `test_settings.py` (6), `test_launcher_settings.py` (29), `test_env_switches.py` (1), `test_docs.py` (11), `tests/test_publication.py` (4) all pass.
- Host: `make -C dm/host/tests GAME=0400486024DEC000 build/t_fs` → `t_fs` 344 checks, 0 failed; `make -C dm/host GAME=0400486024DEC000 dmhost` builds and `dmhost --check-tables` reports 743 names, 597 implemented.
- GPU: `t_fetch_clamp` 23/23 and `t_dispatch_clamp` 30/30 with `MTL_DEBUG_LAYER=1`; `test_dmsh_fetch_clamp.py` assertions pass, 3 MSL compile subtests need the missing Metal Toolchain component (`xcrun metal`).
- Content/packaging: `python3 tools/check_content.py` (6276 files, 3 pinned synthetic fixtures) and `--staged` pass; `python3 tools/package_builder.py` built `dist/GreenKid-MV-0.3.0-preview-macOS-arm64.zip` and the source ZIP, with the bundled launcher `--self-check` and signature verification passing.

Not run (no game dump, no Metal Toolchain): full 42,847-shader rebuild and pipeline archive/prebuild for chain `95a76cfd8245`, gameplay smoke tests, task-isolation hang route. The GreenKid GitHub workflow is kept at `tools/publication-workflow.yml` because the pushing token lacks GitHub's `workflow` scope for `.github/workflows/`.

Not ported (see [03](03-port-work-items.md#status-2026-12-26)): CPU caches (`ubdc`, `ixc_range_disjoint`/`ixc_mesh_written`), chained-upscaler MetalFX (upstream has its own), `hle_thread.c` (`DM_WAKE_UNLOCKED`, already upstream), GK `romfs_overlay_mac` plumbing (upstream's `--romfs-overlay` is used).

## Next action

1. With a real Ocarina dump and the Metal Toolchain installed: run `bash scripts/greenkid_build.sh --doctor`, rebuild the shader library and pipeline archive for chain `95a76cfd8245`, and smoke-test on the Mac.
2. Validate the experimental `DM_NVN_ISOLATE_TASK` on an M1/M2 hang-repro route if still needed; leave it off by default otherwise.
3. Optional: audit and port the GreenKid CPU caches only if A/B measurement on upstream still shows a win.
4. Periodically rebase `greenkid-merge` onto `upstream/main` per [06](06-upstream-sync.md); update `UPSTREAM-REVISION` and drop any port whose feature upstream has landed.
