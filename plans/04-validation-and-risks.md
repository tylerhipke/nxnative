# 04 — Validation and risks

## Validation gates

### 1. Compile gates (after every merge/port commit)

- Host build: `make -C dm/host GAME=0400486024DEC000 dmhost` (upstream host build; use the profile matching the Ocarina version you build).
- Graphics test targets (example from upstream PRs): `make -C dm/gfx/tests GAME=0400486024DEC000 <target>`.
- Python tool tests: run `dm/tools/tests` (e.g. `test_game_profile`, `test_docs`, `test_env_switches`, `test_launcher_settings`, `test_settings`) — exact runner per upstream docs (`python3 -m unittest ...` or the repo's test driver).
- Docs consistency: `python3 dm/tools/docs_symptoms.py` when doc entries change (per upstream PR checklist).

### 2. Feature unit tests

| Feature | Test target / file |
|---|---|
| Resolution presets / profile keys | updated `dm/tools/tests/test_game_profile.py`, `dm/host/tests/t_oe.c` (gfx scale), `t_fs` for overlay selection |
| Damaged `.zs` substitution | `dm/host/tests/t_fs.c` additions (`GreenKid` +22 lines) |
| GPU watchdog / shader ring | synthetic stuck-fence test or targeted host test; verify default off/on behavior |
| Dispatch clamp | `dm/gfx/tests/t_dispatch_clamp.m` |
| Task isolation | existing geometry tests; hang-repro route if available |
| `fetch_clamp` | `dm/gfx/tests/test_dmsh_fetch_clamp.py`, `dm/gfx/tests/t_fetch_clamp.m` |
| CPU caches | `dm/gfx/tests/t_ubdc.m`, `dm/gfx/tests/t_ixc_ranges.m` (if ported) |
| Builder / launcher | `python3 tools/check_content.py`, `python3 -m unittest discover -s tests -v`, `bash scripts/greenkid_build.sh --doctor` |

### 3. Shader chain and pipeline gates

Any change to `dmsh_rewrite.py`, `dmsh_build.py`, `dmsh_reflect.py`, or `dmsh_chain.h` changes the shader chain:

1. Run `dmsh_chain.py --header` and commit the new `DMSH_CHAIN` with the tool change.
2. Full shader library rebuild (upstream: 42,847 shaders; on a fast Mac ~30–60 min, cold/longer; per GreenKid README first build is "an hour or more").
3. Pipeline archive / prebuild / prebake (`pso_offline.py` / Mac app prewarm) — upstream README quotes ~691 s for 33,190 shader pairs on one Mac with a window, and longer for full 40k+ prewarm lists; budget 15–60+ min depending on cache.
4. Re-run shader regression checks if available (`shader_regressions` / `regress.py` tooling per upstream docs).

### 4. Gameplay gates

- Kokiri Forest autosave: boot to gameplay, 5–10 min walk, check log has no `[RED]` lines, GPU/CPU behavior similar to upstream baseline; compare screenshots.
- Town/heavy scene (Castle Town / Kakariko) for preset (Potato vs Normal) resolution behavior; verify resolution overlays actually load (models/textures correct).
- Damaged-file fixture: NUP with zero-headed `.zs` files → served substitute, no loader spin (CPU ~180% vs 412% in GreenKid note).
- Optional: hang-repro route on M1/M2 for task isolation; dispatch clamp no-op check; watchdog can be tested by temporarily lowering timeout / synthetic stuck fence.
- A/B measurements with `DM_AB` / `scripts/bench.py` for CPU cache ports; `scripts/regress.py check` across available games when feasible.

### 5. Packaging gates

- Mac app build via current upstream `build_ipa_from_nsp.py --platform mac-app` (plus `--romfs-overlay` if using presets); app starts to title screen; settings window shows Resolution row.
- GreenKid builder: `--doctor`, build from own dump, `dist/` publication checks; no game files in repo/archives.

## Risks

1. **Semantic conflicts in `nvn_mtl.m`**: upstream added ~41k lines since `ab41d6a1`; 25 textual conflict hunks understate risk. Auto-merged GK changes (`ixc.metal`, `dmsh_rewrite.py`) may still not match upstream APIs/semantics. Budget 1–3 h compile fixing per engine phase, more if upstream restructured the relevant code.
2. **Upstream moving target**: nxnative main changes daily; pin a specific upstream commit for the first merge (e.g. `6a16c02` or later), record it, and rebase feature commits onto newer main periodically.
3. **Duplicate work / obsolete features**: `hle_thread.c` (PR #1466), `obj_is_tex` (#1467), upscaler chain (`up_mfx`), `DM_GFX_SCALE`, generic `romfs_overlay`, frame generation are already upstream. Re-porting could regress upstream behavior; always compare before keeping.
4. **Shader chain rebuild cost**: `fetch_clamp` forces rebuilding 42,847 shaders + pipeline archives; schedule it in one batch and keep the chain bump isolated in one commit so it can be dropped independently.
5. **GPU-hang testing is slow/unreliable**: task isolation validation needs an M1/M2 repro and long runs; the feature may be obsolete after upstream's newer hang fixes. Mark as experimental/opt-in and default off.
6. **Ocarina profile conflicts**: upstream `game.tsv` now supports 1.1.3 (`v0` 1.1.3 build row), larger memory settings, etc. Do not overwrite upstream's Ocarina profile with GreenKid's Nov 10 version; apply only the fork's extra keys.
7. **Damaged-file feature scope**: GreenKid's substitution is tailored to three known damaged `.zs` files using a dummy normal map; verify it does not mask genuine read errors or leak game-specific paths into generic code (profile-key driven).
8. **Attribution/licence**: keep MIT notices and credit seedds/nxnative, cheemu21/kid-with-sword-remake, and imported contributors (AUTHORS/CREDITS/THIRD_PARTY_NOTICES). Do not commit game files, dumps, translated shader libraries, saves or personal logs.
9. **Builder compatibility**: GreenKid's scripts expect Nov 10 build script flags; upstream's `build_ipa_from_nsp.py` changed significantly. Adapt scripts rather than reverting upstream.
10. **Test harness drift**: upstream test Makefiles/helpers changed; take upstream's harness and add GK test files as small increments.

## Rollback plan

- Keep each ported feature as one commit on `greenkid-merge` (no giant "merge fork" commit).
- Tag checkpoints: `gk-merge-p0`, `gk-merge-p1`, `gk-merge-p2-engine`, `gk-merge-shader-chain`.
- If a port causes regressions, revert that commit only; upstream base remains intact.

## Validation log (2026-12-26, branch `greenkid-merge`)

Executed on this machine (macOS, Apple silicon; no game dump, no Metal Toolchain component):

- `python3 dm/tools/tests/test_game_profile.py` — 17 tests OK (after `game.py` additions).
- `python3 dm/tools/tests/test_settings.py` — 6 OK; `test_launcher_settings.py` — 29 OK; `test_env_switches.py` — 1 OK.
- `python3 dm/tools/tests/test_docs.py` — 11 OK; `dm/tools/docs_symptoms.py --check` current; `docs/patches.py` regenerated with `res_presets` and `romfs_substitute` classified.
- `python3 tools/check_content.py` and `--staged` — passed (3 pinned synthetic fixtures).
- `python3 -m unittest discover -s tests -v` — 4 publication tests OK.
- `python3 tools/package_builder.py` — built `dist/GreenKid-MV-0.3.0-preview-macOS-arm64.zip` (116 MB), source ZIP, `SHA256SUMS.txt`, `CONTENT-CHECK.json`; bundled launcher `--self-check` and `codesign --verify --strict` passed.
- `make -C dm/host/tests GAME=0400486024DEC000 build/t_fs && (cd dm/host/tests && ./build/t_fs)` — 344 checks, 0 failed (includes mode/potato overlay and damaged `.zs` cases).
- `make -C dm/host GAME=0400486024DEC000 dmhost` → links; `./dm/host/gen/0400486024DEC000/dmhost --check-tables` OK (743 names, 597 implemented).
- `make -C dm/gfx/tests GAME=0400486024DEC000 t_fetch_clamp` and `t_dispatch_clamp`; run with `MTL_DEBUG_LAYER=1` — 23/23 and 30/30 checks.
- `python3 dm/gfx/tests/test_dmsh_fetch_clamp.py` — assertions pass; 3 MSL compile subtests fail only because `xcrun metal` lacks the Metal Toolchain component.

Blocked / not run here: full shader library rebuild for chain `95a76cfd8245` and pipeline prebuild, complete `dm/gfx/tests` and `dm/host/tests` suites, Mac app/gameplay smoke test, builder `--doctor` (needs the Metal Toolchain plus `xcodegen`/`glslang`), opening the packaged builder window and building a game from a dump, and task-isolation hang-repro validation.

Push caveat: adding `.github/workflows/publication.yml` was rejected by GitHub (`workflow` scope missing on the credential); the file is kept at `tools/publication-workflow.yml` and the same checks run locally.
