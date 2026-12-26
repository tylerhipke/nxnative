# 01 — Analysis: GreenKid-MV vs. nxnative main

Checked on 2026-12-26 against `seedds/nxnative` `main` @ `6a16c02` and `adi0900/GreenKid-MV` `main`.

## What GreenKid-MV is

- GreenKid-MV README: "Since 0.3.0 the engine is upstream nxnative's code as of 10 Nov 2026 (`seedds/nxnative` main `ab41d6a1`) plus GreenKid-MV's additions, pinned as `greenkid-v2.1-564653c85030`; it does not silently track upstream updates."
- `UPSTREAM-REVISION` contains exactly `greenkid-v2.1-564653c85030`.
- `CREDITS.md`: "The local builder UI, public-content checks and release packaging are GreenKid-MV additions. They do not make the upstream shader or runtime fixes original GreenKid-MV work."
- Built on `cheemu21/kid-with-sword-remake` (Ocarina-specific integration, presets, upscaling work, Mac/iPhone experiments); 0.3.0 re-based that work onto upstream `ab41d6a1`.
- Repository has no upstream git history ("This snapshot starts without upstream Git history"), so a merge has to reconstruct the base first (see `02-merge-strategy.md`).

## Verdict

**GreenKid-MV's code is not merged into nxnative.** The flow is the other direction: GreenKid pins a copy of nxnative and adds its own layer. As of nxnative `main` `6a16c02` (2026-12-26):

- zero occurrences of `GreenKid` in the nxnative tree;
- no GreenKid-specific files/identifiers (`DM_RES_PRESET`, `res_presets`, `rom_overlay_set`, `potato-*`, `romfs_substitute`, `DM_ROMFS_SUBST`, `img_subst`, `img_serve`, `ROMFS_ZSTD_CHECK`, `UPSCALER_CHAIN_SOURCE`, `DM_GAME_UPSCALER_CHAIN_KEYS`, `DM_NVN_GPU_WATCHDOG`, `gpu_watchdog_main`, `wk_note`, `wk_dump`, `DM_NVN_ISOLATE_TASK`, `DM_NVN_DISPATCH_CLAMP`, `dpc_clamp`, `ixc_mesh_written`, `mtl_fence_report`, `greenkid_build.sh`, `oot_res_overlay.py`, `launcher/mac`, `tools/package_builder.py`, `tools/check_content.py`).

## Feature presence matrix

| Feature (GreenKid-MV) | GreenKid files / symbols | In nxnative `main` @ `6a16c02`? | Notes |
|---|---|---|---|
| Game-free builder launcher & packaging | `launcher/mac/main.swift`, `tools/package_builder.py`, `tools/check_content.py`, `scripts/greenkid_build.sh`, `scripts/oot_res_overlay.py`, `tests/`, `requirements-builder.txt`, `.github/workflows/publication.yml` | No | nxnative has its own `gui/` SwiftUI app, `dm/mac/Launcher.swift`, `build_ipa_from_nsp.py --platform mac-app` |
| Resolution presets (`Normal` / `Potato`) | `game.tsv` `res_presets on`, `op_mode handheld`, `fps_hold off`; `game.py` `rsp` / `DM_GAME_RES_PRESETS`; `settings.tsv` `DM_RES_PRESET`; `hle_fs.c` `rom_overlay_set`; `hle_oe.c` `gfx_scale` mapping `DM_RES_PRESET=1` → tier 2 | No (`DM_RENDER_SCALE` exists, presets do not) | Upstream supports generic `DM_ROMFS_OVERLAY` / `--romfs-overlay` and `DM_GFX_SCALE` (0/1/2), but no mode/potato subfolder selection or `DM_RES_PRESET` |
| Mode-specific RomFS overlay folders (`docked/`, `handheld/`, `potato-<mode>/`) | `hle_fs.c` `rom_overlay_set` | No | Base `ab41d6a1` had plain `DM_ROMFS_OVERLAY` copy; upstream later rewrote overlay handling and added AOC/ARH overlays |
| Damaged `.zs` substitution | `game.tsv` `romfs_substitute`, `game.py` validation + `DM_GAME_ROMFS_SUBST`; `hle_fs.c` `img_subst`, `img_serve`, `IMG_ENT_ZCHECKED`, `IMG_ENT_BADZSTD`, `DM_ROMFS_ZSTD_CHECK` | No | Upstream has `--allow-damaged` / NCA hash-failure reporting only; it does not serve substitutes |
| GPU fence watchdog + shader ring | `nvn_mtl.m` `DM_NVN_GPU_WATCHDOG`, `gpu_watchdog_main`, `gpu_watchdog_note`, `wk_note`, `wk_dump`; `hle_nvn.c` `mtl_fence_report` call on long timed-out SyncWait | No | Upstream has a 24 GB memory watchdog, `DM_STALL_LOG` freeze logging (does not exit), and exit-on-GPU-access-revoked (PR #1332), not a per-fence watchdog |
| Task isolation for GPU-hang-prone mesh draws | `nvn_geometry.inc` `isolate_keys`, `isolate_cut`, hooks in `mesh_tasks_draw`; env `DM_NVN_ISOLATE_TASK` | No | Only referenced in nxnative's Ocarina README as experimental PR #1842; no code on `main` |
| Indirect-dispatch clamp | `ixc.metal` `dpc_clamp`; `nvn_mtl.m` `DPC_MAXTOTAL`, `dpc_on`, `dpc_clamp_enc`, dispatch hooks; env `DM_NVN_DISPATCH_CLAMP` | No | nxnative's Ocarina README explicitly labels `DM_NVN_DISPATCH_CLAMP` a non-upstream switch seen in a fork log |
| Chained-upscaler MetalFX path (`agl_ndsr_vr*`) | `game.py` `UPSCALER_CHAIN_SOURCE`; `nvn_mtl.m` `up_chain_named`, `up_chain_dispatch`, `g_upc_*`, `mtl_up_chain_stats` | No (as written) | Upstream has its own `up_mfx` implementation and recognises `#NDSR@0x...` shader records, including `agl_ndsr_vr*` (upstream PRs #1459, #1911, #1951, #2559) — treat as superseded |
| `fetch_clamp` shader rewrite | `dmsh_rewrite.py` `fetch_clamp`, `dmsh_reflect.py` `fetch1d_names`, `dmsh_build.py` call sites, `t_fetch_clamp.m`, `test_dmsh_fetch_clamp.py` | No | `dmsh_rewrite.py` auto-merges; `dmsh_build.py` / `dmsh_reflect.py` conflict. Changing it changes `DMSH_CHAIN` → full shader rebuild |
| CPU micro-caches | `nvn_mtl.m` `ubdc` (`ubd_conflict_sh` result cache), `ixc_range_disjoint` / `ixc_mesh_written`, attachment-read fast path, `g_ubgen`, `g_wr_epoch`/`g_gw_ver`; `t_ubdc.m`, `t_ixc_ranges.m` | Partly superseded | Upstream already has `obj_is_tex` (PR #1467), `ubd_conflict`, argument-generation caches, `treg_t` packing, etc. Audit before porting |
| Ocarina profile tweaks | `game.tsv`: `fps_hold off`, `op_mode handheld`, `res_presets on`, `draw_barriers game` | No (`main` only has `fps_target 60` among these) | `draw_barriers` is ignored upstream now; `fps_hold`/`op_mode`/`res_presets` absent |
| Tests | `dm/gfx/tests/{t_dispatch_clamp.m,t_fetch_clamp.m,t_ixc_ranges.m,t_ubdc.m,test_dmsh_fetch_clamp.py}`, edits to `Makefile`, `t_pso_archive.m`, `t_fs.c`, `test_game_profile.py` | n/a | New files drop in clean; edits conflict |

## Features in nxnative `main` that look like GreenKid work but are upstream's own

These are already upstream and should be taken from upstream, not re-ported from GreenKid:

- **MetalFX for the game's own upscaler / `agl_ndsr_vr`**: upstream `up_mfx_color`, `up_mfx_encode` (`nvn_mtl.m`), `UPSCALER_SOURCE = #NDSR@0x...` (`game.py`), `shader_split.py` NDSR handling; documented in upstream README (PRs #1459, #1911, #1951, #2559). GreenKid's `up_chain_dispatch` is a different implementation of the same goal.
- **`DM_WAKE_UNLOCKED` / `sig_pend` / `g_unlock`**: upstream commit `409be94163` (2026-11-15, PR #1466, co-authored by Xipzer — GreenKid credits Xipzer in `AUTHORS.md`). GreenKid's `hle_thread.c` changes (83 added lines, 28 merge conflicts) are the same feature; take upstream's file.
- **`obj_is_tex` per-class texture check cache**: upstream PR #1467 (referenced in issue #1815 and present in `main` as `static BOOL obj_is_tex(id object)` with the same 8-entry thread-local cache).
- **`DM_GFX_SCALE`**: upstream `hle_oe.c` now answers tier 0 in both modes and accepts `DM_GFX_SCALE=1|2`; tests in `dm/host/tests/t_oe.c`. Only GreenKid's `DM_RES_PRESET → tier 2` mapping is unique.
- **Generic `romfs_overlay` support**: upstream `build_ipa_from_nsp.py` (`--romfs-overlay`, `resolve_romfs_overlays`), `dm/mac/pack_app.py`, `dm/mac/launcher.c`, `hle_fs.c` (`DM_ROMFS_OVERLAY`, `DM_AOC_OVERLAY_<index>`, ARH archive member overlay). GreenKid's addition is the docked/handheld/potato subfolder selection.
- **Frame generation (`DM_FRAMEGEN`)**: upstream commit `55d32282b6` (2026-12-02, seedds) "gfx/nvn: add opt-in host frame generation for 30 fps NVN", followed by fixes (`a7c714a9e3`, `d70a4b723c`, `5b285ee7db`, etc.). It is a pure Metal 4 compute synthesizer (`dm/gfx/nvn/nvn_fg.inc`, `dm/gfx/msl/fgwarp.metal`), and the commit says it supersedes the fork-port PRs **#2241** (Mars-Mah3r), **#2530**, **#2582** and **#2967** (Pedro Haubert, port of kid-with-sword-remake L6.6) — all closed unmerged. **GreenKid-MV's repo does not contain frame generation at all.**
- Everything upstream added after 2026-11-10 and before 2026-12-26 — e.g. Ocarina 1.1.3 support (`v0` 1.1.3 build row), HDR, 40 fps / 120 Hz frame stepping, Metal 4 mesh pipeline fixes, offline pipeline bundle, many GPU-hang fixes — is absent from GreenKid 0.3.0 and should be kept from upstream.

## Size of GreenKid's delta vs. its pinned base `ab41d6a1`

Added lines per file where GreenKid differs from `ab41d6a1` (from `diff -u`):

| File | +lines |
|---|---:|
| `dm/gfx/nvn/nvn_mtl.m` | 256 |
| `README.md` | 155 |
| `dm/host/hle_thread.c` | 83 |
| `dm/host/hle_fs.c` | 78 |
| `.gitignore` | 44 |
| `dm/gfx/tools/dmsh_rewrite.py` | 32 |
| `dm/host/tests/t_fs.c` | 22 |
| `dm/gfx/nvn/nvn_geometry.inc` | 19 |
| `dm/games/game.py` | 14 |
| `dm/gfx/tests/Makefile` | 12 |
| `dm/host/hle_oe.c` | 12 |
| `docs/env_switches.tsv` | 10 |
| `docs/reference/nvn-objects.md` | 10 |
| `dm/games/0400486024DEC000/game.tsv` | 8 |
| `dm/games/0400486024DEC000/README.md` | 7 |
| `dm/gfx/tools/dmsh_build.py` | 6 |
| `docs/reference/rendering.md` | 6 |
| `docs/reference/shaders.md` | 6 |
| `dm/gfx/tools/dmsh_reflect.py` | 4 |
| `scripts/build_ipa_from_nsp.py` | 4 |
| `dm/mac/pack_app.py` | 3 |
| `docs/agents/symptoms.md` | 3 |
| `dm/gfx/msl/ixc.metal` | 9 |
| `dm/gfx/nvn/hle_nvn.c` | 1 |
| `dm/gfx/nvn/dmsh_chain.h` | 1 |
| `dm/games/settings.tsv` | 1 |
| `dm/gfx/tests/t_pso_archive.m` | 2 |
| `dm/mac/launcher.c` | 2 |
| `dm/tools/tests/test_game_profile.py` | 9 |
| `LICENSE` | 1 |

GreenKid-only files (drop in without conflicts on upstream `main`):

- `.github/workflows/publication.yml`
- `dm/gfx/tests/t_dispatch_clamp.m`, `t_fetch_clamp.m`, `t_ixc_ranges.m`, `t_ubdc.m`, `test_dmsh_fetch_clamp.py`
- `scripts/greenkid_build.sh`, `scripts/oot_res_overlay.py`
- root: `AUTHORS.md`, `CREDITS.md`, `LICENSES/`, `THIRD_PARTY_NOTICES.md`, `UPSTREAM-REVISION`, `UPSTREAM_README.md`, `VERSION`, `requirements-builder.txt`
- `launcher/`, `tests/`, `tools/`

Files nxnative `main` has that GreenKid's publication snapshot excluded (keep upstream's): `.github/workflows/*` (other workflows), `docs/images/`.

## Post-port status (2026-12-26)

This analysis was made against upstream `6a16c02`. Branch `greenkid-merge` on `tylerhipke/nxnative` now carries the named additions: builder/publication files, resolution presets, mode/potato overlays, damaged `.zs` substitution, GPU watchdog, dispatch clamp, `fetch_clamp` and task isolation (off by default). CPU caches (`ubdc`, `ixc_range_disjoint`/`ixc_mesh_written`) were not ported; see [03](03-port-work-items.md#status-2026-12-26) for the per-item status.
