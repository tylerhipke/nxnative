# 03 — Porting work items

Each item: what it does, where it lives in GreenKid, upstream status, port notes, expected conflicts, acceptance checks, estimate. Estimates are focused developer time; build/test wall-clock is separate.

Priority key: **P0** required; **P1** high value/low risk; **P2** optional/experimental.

---

## P0 — Fork setup and snapshot (0.5–1 day)

- Create actual code fork from `seedds/nxnative` main (`6a16c02` or newer).
- Add `greenkid` remote, fetch `adi0900/GreenKid-MV` main.
- Create `greenkid-snapshot` commit on top of `ab41d6a1` (see `02-merge-strategy.md`).
- Run dry-run merge into `main`; save conflict inventory (already recorded in `05-dry-run-and-conflict-inventory.md`).
- Acceptance: repo has `upstream`, `origin` (optional), `greenkid` remotes; `greenkid-snapshot` exists; branch `greenkid-merge` created from main.

## P1 — Builder / launcher / packaging (2–4 h)

**GreenKid files:**
- `launcher/mac/main.swift` (9.5 KB AppKit builder window)
- `tools/package_builder.py`, `tools/check_content.py`
- `scripts/greenkid_build.sh` (4.3 KB)
- `scripts/oot_res_overlay.py` (4.9 KB)
- `requirements-builder.txt`, `tests/`, `LICENSES/`, `THIRD_PARTY_NOTICES.md`, `AUTHORS.md`, `CREDITS.md`, `VERSION`, `UPSTREAM-README.md`, `UPSTREAM-REVISION`
- `.github/workflows/publication.yml`

**Upstream status:** nxnative has `gui/` (SwiftUI), `dm/mac/Launcher.swift`, `build_ipa_from_nsp.py --platform mac-app`. No conflicts for new files, but GreenKid's scripts call build-script flags from Nov 10; upstream's `build_ipa_from_nsp.py` gained ~2.7k lines since.

**Port notes:**
- Keep upstream build script as the engine; adapt `greenkid_build.sh` and `package_builder.py` to current flags (e.g. `--romfs-overlay`, `--platform mac-app`, etc.).
- `oot_res_overlay.py` generates resolution-table overlays from the user's own dump; check how it is invoked from `greenkid_build.sh` and adapt.
- Keep GreenKid publication checks (`check_content.py`) as-is or optional.

**Conflicts:** none for new files; only if copying GreenKid root docs/.gitignore.  
**Acceptance:** `package_builder.py` creates a launchable builder app; `greenkid_build.sh --doctor` works; no game files in repo.  
**Estimate:** 2–4 h.

## P1 — Resolution presets (`Normal` / `Potato`) and profile values (3–6 h)

**GreenKid pieces:**
- `dm/games/0400486024DEC000/game.tsv`: `op_mode handheld`, `res_presets on`, `fps_hold off` (+ comment about `draw_barriers game`, obsolete).
- `dm/games/game.py`: parse `res_presets` (`off|on`) and emit `DM_GAME_RES_PRESETS`.
- `dm/games/settings.tsv`: `DM_RES_PRESET` row (`0=Normal,1=Potato`, shown when `DM_GAME_RES_PRESETS!=0`).
- `dm/host/hle_fs.c`: `rom_overlay_set()` — picks `<root>/<docked|handheld>` and swaps to `potato-<mode>` when `DM_RES_PRESET` is 1.
- `dm/host/hle_oe.c`: `gfx_scale()` — `DM_GFX_SCALE` if set, else `DM_RES_PRESET=1` → tier 2, else 0.
- `scripts/oot_res_overlay.py`: builds the overlay folders (`docked/`, `handheld/`, `potato-*`) from the game's own files.

**Upstream status:** generic `DM_ROMFS_OVERLAY`/`--romfs-overlay`, AOC/ARH overlays exist; `DM_GFX_SCALE` + tier-0 default exist; **mode/potato selection and `DM_RES_PRESET` do not**.

**Port notes:**
- Upstream `hle_fs.c` overlay code changed (`rom_overlay_path`, list of overlay roots). Re-implement `rom_overlay_set` (e.g. resolve each root to `<root>/<mode>` or `<root>/potato-<mode>` at mount, preserving priority order) on top of the new code rather than replaying the GK patch.
- Keep upstream `gfx_scale` base; add only the `DM_RES_PRESET` branch (and ensure `DM_GFX_SCALE` still overrides).
- Keep upstream `game.tsv` rows for 1.1.3 etc.; choose whether `op_mode handheld` / `fps_hold off` should be fork defaults (upstream Ocarina profile uses `fps_target 60` only among those, and exposes `DM_FPS_HOLD` in settings).
- Do not re-add `draw_barriers game`.

**Conflicts:** `game.py` (3), `settings.tsv` (1), `game.tsv` (1), `hle_fs.c` (2), `hle_oe.c` (1).  
**Acceptance:** Normal default: no overlay change; Potato selects `potato-<mode>` and tiers; `test_game_profile`, `test_settings`, `test_launcher_settings`, `test_env_switches`; unit tests in `hle_oe.c`/`t_oe` updated; Mac app shows the Resolution row.  
**Estimate:** 3–6 h.

## P1 — Damaged RomFS `.zs` substitution (3–6 h)

**GreenKid pieces:**
- `game.tsv` key `romfs_substitute` (`<damaged path>=<substitute path>` pairs) for Ocarina.
- `game.py`: validation + `DM_GAME_ROMFS_SUBST` define.
- `hle_fs.c`: `img_subst`, `img_serve`, `IMG_ENT_ZCHECKED`, `IMG_ENT_BADZSTD`, `DM_ROMFS_ZSTD_CHECK`; checks first 4 bytes for zstd magic (`28 B5 2F FD` / skippable `50 2A 4D 18`) and serves substitute (e.g. `Tex/Dummy_Flat_Normal_CmnTex_Chara_DetailMap_Nrm.bntx.zs`) instead of failing repeatedly.
- `dm/host/tests/t_fs.c` additions (22 lines).

**Upstream status:** no substitution; upstream has `--allow-damaged` and NCA-hash-failure `damaged` flags only; its Ocarina README notes the same three zero-headed `.zs` files in some NUPs.

**Port notes:** upstream `hle_fs.c` image lookup/open paths changed; place the zstd check + substitute in the current open/read/entry-type path. Ensure logging once per entry, not per read. Test with synthetic image fixture (do not commit game files).

**Conflicts:** `hle_fs.c` (2), `t_fs.c` auto-merged.  
**Acceptance:** `t_fs` (updated) passes; damaged fixture served as substitute; `DM_ROMFS_ZSTD_CHECK=0` restores old behavior; valid `.zs` unaffected.  
**Estimate:** 3–6 h.

## P1 — GPU fence watchdog and failed-submission shader ring (2–4 h)

**GreenKid pieces:**
- `nvn_mtl.m`: `DM_NVN_GPU_WATCHDOG` (default 4 s, 0 off), `g_commit_ns[256]`, `gpu_watchdog_main`, `gpu_watchdog_note` (called at commit), `wk_note` / `wk_dump` (ring of recent shader keys per fence), `[RED] GPU watchdog: ...` + `_exit(70)`.
- `hle_nvn.c`: on a `SyncWait` timeout ≥ 1 s call `mtl_fence_report(fence)`.
- docs/env_switches row for `DM_NVN_GPU_WATCHDOG`.

**Upstream status:** no equivalent GPU-fence watchdog. Upstream has `gpu_lost_check`/exit-on-revoked-access (PR #1332), `DM_STALL_LOG` freeze logging (`crash_watch_frame`), memory cap watchdog (`DM_MEM_CAP_GB`). `mtl_fence_report` absent in upstream.

**Port notes:** place the watchdog hook in upstream's commit path (submission/commit function changed a lot in Metal 4 work); integrate with upstream's failed-shader logging (`gpu_err_only_victim`, "Naming the shaders of a GPU fault") instead of duplicating key naming if better. Keep default behavior safe: only exits on stuck fence > limit.

**Conflicts:** `nvn_mtl.m` (25), `hle_nvn.c` (1).  
**Acceptance:** unit test or synthetic stuck-fence exercise; default run unaffected; `DM_NVN_GPU_WATCHDOG=0` disables.  
**Estimate:** 2–4 h.

## P1 — Indirect dispatch clamp (2–4 h)

**GreenKid pieces:**
- `dm/gfx/msl/ixc.metal`: `dpc_clamp` kernel + `djob` struct (auto-merges cleanly).
- `nvn_mtl.m`: `DPC_MAXTOTAL (1u << 22)`, `dpc_on`, `dpc_clamp_enc`, hooks in indirect dispatch path; env `DM_NVN_DISPATCH_CLAMP` (default on, `=0` off).
- `dm/gfx/tests/t_dispatch_clamp.m`.

**Upstream status:** absent; upstream Ocarina README calls `DM_NVN_DISPATCH_CLAMP` a non-upstream switch seen in a fork log.

**Port notes:** adapt to upstream's current indirect dispatch path (changed since Nov 10); ensure clamp runs in the same command encoder/barrier ordering; keep "no dimension cut individually" semantics (total > `DPC_MAXTOTAL` → dispatch nothing).

**Conflicts:** `ixc.metal` auto-merged; `nvn_mtl.m` dispatch hunks conflict.  
**Acceptance:** `t_dispatch_clamp` passes; direct/indirect dispatch behavior unchanged for valid records; `=0` disables.  
**Estimate:** 2–4 h.

## P2 — Task isolation `DM_NVN_ISOLATE_TASK` (1–3 h port + 0.5–1 day test)

**GreenKid pieces:**
- `nvn_geometry.inc`: `isolate_keys()` (default key `a5288d0a6c4971fd`), `isolate_cut()` (`defer_fallback`, `lc_land`, `rp_flush`, `rp_end`, `ubd_land`, forced cut via `g_cut_copy`/`sub_cut`), hooks in `mesh_tasks_draw`, counters/logs.
- `nvn_mtl.m`: related `g_wr_epoch` / `ixc_mesh_written` hook.

**Upstream status:** absent; only Ocarina README mentions PR #1842 experimental branch. Upstream has since changed mesh/task pipeline handling and fixed multiple M1/M2 hangs, so the switch may be obsolete or risky.

**Port notes:** port only if you still hit the hang; validate with an actual hang-repro route (M1/M2 Saria/Bolero saves). Keep default off. If upstream's mesh changes conflict with `isolate_cut`, skip this item.

**Conflicts:** `nvn_geometry.inc` (2).  
**Acceptance:** off by default; no effect on normal runs; on a repro route, isolation reduces/eliminates hangs without crashes; GPU time delta measured.  
**Estimate:** 1–3 h port, 0.5–1 day testing (or skip).

## P2 — `fetch_clamp` shader rewrite + shader chain bump (2–4 h + rebuild)

**GreenKid pieces:**
- `dmsh_rewrite.py`: `fetch_clamp(src, names)` (clamps texel fetches past sampled 2D texture edges) + `dmsh_reflect.fetch1d_names` (excludes 1D-as-2D-row slots).
- `dmsh_build.py`: call `fetch_clamp` in both geometry and main finish paths.
- `dmsh_reflect.py`: `fetch1d_names` helper.
- Tests: `dm/gfx/tests/test_dmsh_fetch_clamp.py`, `dm/gfx/tests/t_fetch_clamp.m`.
- `dmsh_chain.h`: hash bump (`36a8686f2ebe` in GK vs `cb2e91c138e3` in ab41).

**Upstream status:** absent (upstream has its own `fetch1d` translation/host handling for buffer-as-2D, but not the clamp rewrite).

**Port notes:** `dmsh_rewrite.py` auto-merges; `dmsh_build.py` / `dmsh_reflect.py` need conflict resolution, especially reconciling GreenKid's `fetch1d_names` with upstream's `fetch1d` reflection records. Do not hand-edit `dmsh_chain.h`; run `dmsh_chain.py --header` after the tool change. This changes the shader chain → full 42,847-shader rebuild and pipeline archive rebuild.

**Conflicts:** `dmsh_build.py` (3), `dmsh_reflect.py` (3), `dmsh_chain.h` (1).  
**Acceptance:** `test_dmsh_fetch_clamp.py` passes; `t_fetch_clamp` passes; full shader build succeeds (42,847); gameplay check; measure if visual artifact fixed.  
**Estimate:** 2–4 h coding + full rebuild.

## P2 — CPU micro-cache audit and ports (4–8 h)

**GreenKid pieces:**
- `ubdc`: `ubd_conflict_sh` result cache in `nvn_mtl.m` (`ubdc_ent g_ubdc[6]`, `DM_NVN_UBDC`, `DM_NVN_UBDC_CHECK`), test `t_ubdc.m`.
- `ixc_range_disjoint` / `ixc_mesh_written` + `g_ixc_epoch` for indirect-record cache invalidation, test `t_ixc_ranges.m`.
- Attachment-read fast path for fragment bindings (GK comment "GreenKid-MV: handle-read shaders ... full plan" around `fb_prepare`), `g_ubgen` / `g_wr_epoch` / `g_gw_ver`.
- Other `nvn_mtl.m` hunks: `obj_is_tex` (already upstream), per-draw binding lookup, etc.

**Upstream status:** upstream has independently added several caches (`obj_is_tex`, `ubd_conflict`, arg-gen serial reuse, `treg_t` packing, etc. — PRs #3554, etc.). Some GK caches may be redundant or conflict semantically.

**Port notes:** for each cache, first check upstream's current behavior; port only if still a measurable win on the Ocarina Kokiri/Castle Town routes (use `DM_AB`/`bench.py` style A/B). Port with its unit test (`t_ubdc`, `t_ixc_ranges`).

**Conflicts:** `nvn_mtl.m` (25).  
**Acceptance:** unit tests pass; measured A/B shows no regression and some gain; defaults documented.  
**Estimate:** 4–8 h (can be dropped if upstream already covers it).

## P1 — Tests and docs merge (3–6 h)

- Add GreenKid-only tests: `t_dispatch_clamp.m`, `t_fetch_clamp.m`, `t_ixc_ranges.m`, `t_ubdc.m`, `test_dmsh_fetch_clamp.py` (only those matching kept features).
- Resolve `dm/gfx/tests/Makefile` (4 conflicts), `t_pso_archive.m` (1), `test_game_profile.py` (2); keep upstream tests and add only needed cases.
- Merge `docs/env_switches.tsv` (5), `docs/agents/symptoms.md` (3), `docs/reference/nvn-objects.md` (1), `docs/reference/rendering.md` (1); run doc/table tests (`test_docs`, `test_env_switches`, `test_launcher_settings`, `test_settings`, `test_game_profile`).
- Keep upstream README; add a short fork section pointing to plans/credits; combine LICENSE notice; keep upstream `.gitignore` + publication rules.

**Estimate:** 3–6 h.

---

## Effort summary

| Work item | Priority | Estimate |
|---|---|---:|
| P0 fork setup + snapshot + dry run | required | 4–8 h |
| P1 builder/launcher/packaging | required | 2–4 h |
| P1 resolution presets + profile values | required | 3–6 h |
| P1 damaged `.zs` substitution | required | 3–6 h |
| P1 GPU watchdog + shader ring | required | 2–4 h |
| P1 indirect dispatch clamp | required | 2–4 h |
| P1 tests/docs merge | required | 3–6 h |
| Port compile fixes + test pass | required | 4–8 h |
| **Fast path subtotal** | | **~23–46 h** (realistic ~15–25 h if upstream drops reduce code) |
| P2 task isolation | optional | 1–3 h port + 4–8 h test |
| P2 fetch_clamp + chain bump | optional | 2–4 h + full rebuild |
| P2 CPU cache audit/ports | optional | 4–8 h |
| **Full fidelity subtotal** | | **~40–70 h** |

Unattended time: full shader rebuild (~30–60 min+) and pipeline archive/prebuild (~15–60 min with caches; longer cold) if `fetch_clamp`/chain tools change; Mac builds for builder packaging add minutes.

---

## Status (2026-12-26)

Branch `greenkid-merge` on `tylerhipke/nxnative`, based on upstream `main` `6a16c02bae6e`.

| Item | Status | Commit / note |
|---|---|---|
| P0 fork setup + snapshot + dry run | Done | Fork created (`tylerhipke/nxnative`); dry-run inventory kept in [05](05-dry-run-and-conflict-inventory.md); plans in `b02c111e` |
| P1 builder/launcher/packaging | Done | `6ddf5692`: launcher, `tools/package_builder.py`, `check_content.py`, `copy_engine.py`, `tests/test_publication.py`, `scripts/greenkid_build.sh`, `scripts/oot_res_overlay.py`, attribution files. `greenkid_build.sh` adapted to upstream flags (`--romfs-overlay`, current profile line, no `DM_TEX_RELEASE`); workflow kept inactive at `tools/publication-workflow.yml` (push token lacks `workflow` scope) |
| P1 resolution presets + profile values | Done | `c52ee07d`: `res_presets`, `op_mode handheld`, `fps_hold off`, `DM_RES_PRESET` settings row, `game.py` defines, `gfx_scale()` tier mapping |
| P1 damaged `.zs` substitution | Done | `9527617e`: `romfs_substitute` parsing, `DM_GAME_ROMFS_SUBST`, `img_subst`/`img_serve`, `DM_ROMFS_ZSTD_CHECK`, `t_fs` cases |
| P1 GPU watchdog + shader ring | Done (adapted) | `f2614479`: `DM_NVN_GPU_WATCHDOG` (default 4 s, exit 70), `mtl_fence_report` on long SyncWait expiry; uses upstream `cbs_fly_report` for the stuck submission's shaders instead of GreenKid's `wk_note`/`wk_dump` ring |
| P1 indirect dispatch clamp | Done | `f2614479`: `dpc_clamp` in `ixc.metal`, `dpc_clamp_enc` in `nvn_mtl.m`, `DM_NVN_DISPATCH_CLAMP=0` off, `t_dispatch_clamp` 30 checks |
| P1 tests/docs merge | Done (workflow exception) | `36e60824`, `cef17b01`: tests wired, `env_switches.tsv`/`player_env.h` regenerated, `docs/reference` + `symptoms.md` + `game-patches.md` regenerated via tools. `.github/workflows/publication.yml` not committed (stored at `tools/publication-workflow.yml`) |
| P2 task isolation | Ported, untested in play | `f2614479`: `isolate_keys`/`isolate_cut` in `nvn_geometry.inc` adapted to upstream's mesh/task path; `DM_NVN_ISOLATE_TASK` off by default; no hang-repro route available here |
| P2 `fetch_clamp` + chain bump | Done; rebuild pending | `36e60824`: `fetch_clamp` in `dmsh_rewrite.py` called from `dmsh_build.py`, `fetch1d_names` in `dmsh_reflect.py`, chain regenerated to `95a76cfd8245`, tests `t_fetch_clamp` (23) and `test_dmsh_fetch_clamp.py` |
| P2 CPU cache audit/ports | Skipped | `ubdc`/`DM_NVN_UBDC`, `ixc_range_disjoint`/`ixc_mesh_written`, attachment-read fast path and their tests (`t_ubdc.m`, `t_ixc_ranges.m`) not ported: upstream has its own `obj_is_tex`, `ubd_conflict` and mesh-write tracking; port only after an A/B win. `docs/reference/rendering.md` "Disjoint mesh writes…" and the game README "Indirect cache range extraction" notes were therefore not added |

Other deliberate drops: `hle_thread.c` `DM_WAKE_UNLOCKED`/`sig_pend` (upstream PR #1466), chained-upscaler MetalFX (`UPSCALER_CHAIN_SOURCE`/`up_chain_dispatch`; upstream has its own `up_mfx` + `#NDSR@0x…`), GK `dm/mac/launcher.c`/`pack_app.py` `romfs_overlay_mac` plumbing (upstream `--romfs-overlay`), `draw_barriers game`, and GreenKid's older tests for dropped features.
