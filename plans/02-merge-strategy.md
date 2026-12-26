# 02 — Merge strategy and branch plan

## Goal

A branch `greenkid-merge` based on current `seedds/nxnative` `main` (`6a16c02`, 2026-12-26) that also carries the GreenKid-MV additions that upstream lacks. Upstream main is the base because it is ~6 weeks newer (Ocarina 1.1.3, HDR, frame generation, hang fixes, etc.); GreenKid 0.3.0 is pinned to `ab41d6a1` (2026-11-10).

Principles:

1. **Start from upstream main**, never from GreenKid's snapshot.
2. **Take upstream for anything it already implements** (see skip list below).
3. **Port each unique GreenKid feature as its own small commit** so it can be tested, reverted or dropped when upstream lands equivalents.
4. **Do not trust the raw merge**: 106 textual conflict hunks is only a lower bound on effort; semantic adaptation to upstream's changed internals is the real work.

## Branch / remote model

```text
upstream  -> https://github.com/seedds/nxnative.git          (read-only reference)
origin    -> <your GitHub fork of seedds/nxnative>           (optional, own remote)
main      -> tracks upstream/main (never commit feature work here)
greenkid-snapshot -> detached helper branch: ab41d6a1 + GreenKid tree (for diff/merge reference)
greenkid-merge    -> working branch: main + selected GreenKid features (rebased onto main)
```

No push access to `seedds/nxnative` is needed or expected; the fork lives under your own account/repo if published.

## Step 0 — Reconstruct GreenKid's base (required before any diff/merge)

GreenKid has no upstream history, so create a synthetic parent commit:

```sh
# 1. Clone upstream and get the pinned base
git clone https://github.com/seedds/nxnative.git nxnative-fork
cd nxnative-fork
git remote add greenkid https://github.com/adi0900/GreenKid-MV.git
git fetch greenkid main
git fetch --depth 1 origin ab41d6a177819559c76d8e4381791550ababa097

# 2. Worktree at the pinned base + overlay GreenKid tree (keep upstream workflows/images)
git worktree add --detach ../gk-base ab41d6a177819559c76d8e4381791550ababa097
rsync -a --exclude=.git ../GreenKid-MV/ ../gk-base/
cd ../gk-base && git checkout -b greenkid-snapshot && git add -A
git commit -m "GreenKid-MV snapshot on ab41d6a1"
```

Notes:
- Do **not** use `rsync --delete`: GreenKid's publication snapshot omits upstream `.github/workflows/*` (except `publication.yml`) and `docs/images/`; deleting them would be a regression.
- This snapshot commit is a reference, not something to merge as-is into the final branch.

## Step 1 — Dry-run merge inventory (done)

Merging `greenkid-snapshot` into `main` gave:

- **24 conflicted files, 106 conflict hunks** (`@@ <<<<<<<` markers).
- **Auto-merged cleanly**: `dm/gfx/msl/ixc.metal`, `dm/gfx/tools/dmsh_reflect.py`, `dm/gfx/tools/dmsh_rewrite.py`, `dm/host/tests/t_fs.c`, `docs/reference/shaders.md`, `scripts/build_ipa_from_nsp.py`.
- All GreenKid-only new files land without conflict.

Per-file conflict counts are in `05-dry-run-and-conflict-inventory.md`.

## Step 2 — Conflict resolution map

Resolve conflicts by file, preferring upstream where the feature is superseded and hand-porting only the unique pieces.

| File (conflicts) | Action |
|---|---|
| `dm/host/hle_thread.c` (28) | **Take upstream.** PR #1466 already implements wake-after-unlock (`g_lock`/`g_unlock`/`g_cond_wait`, `sig_pend`, `DM_WAKE_UNLOCKED`). Verify GreenKid has no extra unique hunk before discarding. |
| `dm/gfx/nvn/nvn_mtl.m` (25) | **Partial.** Take upstream for `obj_is_tex`, `ubd_conflict`, upscaler (`up_mfx` / NDSR), and other superseded hunks. Port GK-only: GPU watchdog + `wk_note`/`wk_dump`, `mtl_fence_report` (if not already upstream), dispatch-clamp hooks, `ixc_range_disjoint`/`ixc_mesh_written`, `ubdc` cache, attachment-read fast path — each as its own commit. |
| `dm/games/game.py` (3) | **Partial.** Keep upstream `UPSCALER_SOURCE`/`upscaler_keys`; add only `res_presets`, `romfs_substitute` parsing and `DM_GAME_RES_PRESETS` / `DM_GAME_ROMFS_SUBST` defines. Drop GK `UPSCALER_CHAIN_SOURCE` / `DM_GAME_UPSCALER_*_CHAIN_*`. |
| `dm/games/settings.tsv` (1) | Add `DM_RES_PRESET` row only (if keeping presets); keep all upstream rows (frame gen, HDR, etc.). |
| `dm/games/0400486024DEC000/game.tsv` (1) | Keep upstream rows (incl. `v0` 1.1.3, `mem_alias`, etc.). Optionally add `res_presets on`, `op_mode handheld`, `fps_hold off`; do **not** re-add `draw_barriers game` (upstream ignores `draw_barriers` now). |
| `dm/games/0400486024DEC000/README.md` (2) | Keep upstream README; append a short fork-notes section at the end. |
| `dm/gfx/nvn/nvn_geometry.inc` (2) | **Partial.** Port `isolate_keys`/`isolate_cut` + `mesh_tasks_draw` hooks + `ixc_mesh_written` call after checking upstream's newer geometry/mesh code. |
| `dm/gfx/nvn/hle_nvn.c` (1) | Add long-SyncWait `mtl_fence_report` call if the GK watchdog is kept. |
| `dm/host/hle_fs.c` (2) | **Partial.** Upstream rewrote overlays (`rom_overlay_path`, AOC overlays, ARH overlays). Re-implement GK's `rom_overlay_set` (mode + potato subfolder) on top of the new structure, and port `img_subst`/`img_serve` (damaged `.zs` substitution) separately. |
| `dm/host/hle_oe.c` (1) | Take upstream tier-0 + `DM_GFX_SCALE`; layer only the `DM_RES_PRESET=1 → tier 2` branch of GK's `gfx_scale`. |
| `dm/gfx/nvn/dmsh_chain.h` (1) | **Do not hand-merge.** Regenerate with `dmsh_chain.py --header` after deciding whether `fetch_clamp` (and any chain tool change) is kept; commit the new hash with the tool change. |
| `dm/gfx/tools/dmsh_build.py` (3) | Resolve to keep GK `fetch_clamp` call sites (only if P7 is accepted); upstream moved some `res` loading — follow upstream structure. |
| `dm/gfx/tools/dmsh_reflect.py` (3) | Keep GK `fetch1d_names` only if P7 accepted; reconcile with upstream's own `fetch1d` reflection data from `Program.cs`. |
| `dm/gfx/tests/Makefile` (4) | Take upstream; add only the new GK test targets. |
| `dm/gfx/tests/t_pso_archive.m` (1), `dm/tools/tests/test_game_profile.py` (2) | Keep upstream tests; add GK assertions for the new profile keys/payload only. |
| `dm/mac/launcher.c` (2), `dm/mac/pack_app.py` (3), `scripts/build_ipa_from_nsp.py` (auto-merged) | Prefer upstream's generic `--romfs-overlay` path. Adapt GK's `oot_res_overlay.py` / builder to pass overlays through upstream flags rather than porting GK's separate `romfs_overlay_mac` plumbing. |
| `.gitignore` (1), `LICENSE` (1), `README.md` (12) | Keep upstream files; append GreenKid publication rules/credits/README pointer; combine MIT notices. |
| `docs/env_switches.tsv` (5), `docs/agents/symptoms.md` (3), `docs/reference/{rendering,nvn-objects}.md` (1 each) | Merge docs: keep upstream entries, add only entries for features actually kept. Run doc consistency tests. |

## Step 3 — Suggested commit sequence

1. `fork: add plans` (this planning repo) and `fork: branch scaffolding docs` on the real fork.
2. `builder: import GreenKid launcher/packaging` (new files; adapt to upstream build script).
3. `profile: add res_presets, op_mode, fps_hold` (+ `DM_RES_PRESET` settings row, `game.py` parsing).
4. `fs: mode/potato romfs overlay selection` (`hle_fs.c` `rom_overlay_set`, `hle_oe.c` tier mapping).
5. `fs: damaged .zs substitution` (`romfs_substitute`, `img_serve`).
6. `nvn: GPU fence watchdog and failed-submission shader ring` (`nvn_mtl.m`, `hle_nvn.c`).
7. `nvn: indirect dispatch clamp` (`ixc.metal` + `nvn_mtl.m`).
8. `nvn: task isolation for mesh draws` (optional; `nvn_geometry.inc`).
9. `shaders: fetch_clamp rewrite + chain bump` (optional; `dmsh_*`, tests, regenerate chain, rebuild).
10. `nvn: CPU cache ports` (optional: `ubdc`, `ixc_range_disjoint`, attachment fast path — only if still beneficial vs upstream).
11. `tests: add GreenKid tests and doc rows`.
12. `docs: merge notes/credits`.

## Skip list (already upstream; do not port)

- `DM_WAKE_UNLOCKED` / `hle_thread.c` wake changes (PR #1466).
- `obj_is_tex` cache (PR #1467).
- `DM_GFX_SCALE` tier-0 fix in `hle_oe.c` (upstream).
- `up_mfx` / NDSR / `agl_ndsr_vr` upscaler selection (upstream unified implementation) and GK `up_chain_dispatch` / `UPSCALER_CHAIN_SOURCE` / `DM_GAME_UPSCALER_CHAIN_KEYS`.
- `romfs_overlay` generic support (upstream; only GK's subfolder/potato logic is new).
- Frame generation: not in GreenKid; upstream `DM_FRAMEGEN` (`55d32282b6`).
- `draw_barriers game` game.tsv key (ignored upstream).
- Anything else that upstream main has implemented independently and equivalently; drop it after comparing behavior.

## Phases and gates

| Phase | Content | Exit gate |
|---|---|---|
| 0 | Fork/repo setup, `greenkid-snapshot` commit, dry-run merge inventory | Snapshot commit builds cleanly? (skip build if only reference) |
| 1 | Merge resolution with take-upstream defaults + compile fixes | `dmhost` builds; upstream tests still pass |
| 2 | P1–P3 (builder, presets, damaged files) | unit tests + profile tests + Mac app builds |
| 3 | P4–P5 (watchdog, dispatch clamp) | unit tests; no behavior change by default on healthy frames |
| 4 | P6–P8 (task isolation, fetch_clamp, CPU caches) — optional | shader chain rebuild + targeted tests + A/B measurements |
| 5 | Tests/docs merge, docs consistency tests, full regression/gameplay | `regress.py check`, smoke run in Ocarina |

Estimates: see `03-port-work-items.md`.

## Actual branch and outcome (2026-12-26)

- Fork: `tylerhipke/nxnative`; remotes `origin` = `https://github.com/tylerhipke/nxnative`, `upstream` = `https://github.com/seedds/nxnative`, `greenkid` = `https://github.com/adi0900/GreenKid-MV` (reference only).
- Branch: `greenkid-merge` from upstream `main` `6a16c02bae6e`, pushed to `origin`; PR link: <https://github.com/tylerhipke/nxnative/pull/new/greenkid-merge>.
- Commits: `b02c111e` plans, `c52ee07d` profile/presets, `9527617e` fs overlays + damaged `.zs`, `f2614479` nvn watchdog/dispatch clamp/task isolation, `36e60824` fetch_clamp + chain bump, `6ddf5692` builder/publication/attribution, `cef17b01` docs.
- Deviations from the plan: `fetch_clamp` (P2) and task isolation (P2) were ported; CPU caches (P2) were skipped; the GreenKid publication workflow is stored at `tools/publication-workflow.yml` because pushing `.github/workflows/` needs the `workflow` scope; the builder uses upstream's `--romfs-overlay` flag instead of GreenKid's auto-detect patch in `mac_app()`; the watchdog uses upstream's `cbs_fly_report` instead of a new `wk_note`/`wk_dump` ring; `DM_TEX_RELEASE` was dropped from the builder env (removed upstream).
- Phase gates: phases 0–3 and the code part of phase 4–5 are done; the full chain `95a76cfd8245` shader rebuild, pipeline prebuild, gameplay smoke test and task-isolation validation remain for a machine with a game dump and Metal Toolchain.
