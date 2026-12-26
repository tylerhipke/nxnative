# GreenKid-MV in this fork

This branch takes upstream [seedds/nxnative](https://github.com/seedds/nxnative) as its base and carries the additions from [adi0900/GreenKid-MV](https://github.com/adi0900/GreenKid-MV) that upstream does not have: the local Mac builder and publication boundary, Normal/Potato resolution presets with mode RomFS overlays, damaged `.zs` substitution, the GPU-fence watchdog, indirect dispatch clamp, `fetch_clamp` and task isolation.

The port inventory, conflict analysis, estimates and what was deliberately left out are in [`plans/`](../plans/README.md). Attribution and licence notes are in [`CREDITS.md`](../CREDITS.md), [`AUTHORS.md`](../AUTHORS.md) and [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md).

Upstream nxnative remains the primary build path (`scripts/build_ipa_from_nsp.py`, `gui/`). Everything documented in the upstream [README](../README.md) and [development guide](development.md) still applies.

## What GreenKid-MV adds to this branch

| Addition | Where | Switch / default | Notes |
|---|---|---|---|
| Local Mac builder (`GreenKid-MV.app`) | `launcher/mac/main.swift`, `tools/package_builder.py`, `tools/copy_engine.py`, `tools/check_content.py`, `scripts/greenkid_build.sh` | — | Game-free builder; keeps private outputs under `<game folder>/GreenKid-MV-local/` |
| Normal / Potato resolution presets | `dm/games/0400486024DEC000/game.tsv` (`res_presets on`, `op_mode handheld`), `dm/games/settings.tsv` (`DM_RES_PRESET`), `dm/host/hle_oe.c`, `dm/host/hle_fs.c` | `DM_RES_PRESET=0` (Normal); `=1` or `potato` | Launcher **Resolution** row; see [Resolution presets](../dm/games/0400486024DEC000/README.md#resolution-presets) |
| Mode and potato RomFS overlays | `dm/host/hle_fs.c` `rom_overlay_set`, `scripts/oot_res_overlay.py` | Served when `<root>/docked/` or `<root>/handheld/` exists | Built from the player's own dump; passed with `--romfs-overlay` |
| Frame hold off by default | `dm/games/0400486024DEC000/game.tsv` (`fps_hold off`) | `DM_FPS_HOLD=off` | Launcher **Hold frames when late** can turn it back on |
| Damaged `.zs` substitution | `dm/games/game.py` (`romfs_substitute`, `DM_GAME_ROMFS_SUBST`), `dm/host/hle_fs.c` | `DM_ROMFS_ZSTD_CHECK` (on by default; `=0` off) | Ocarina's three zero-headed `.zs` files are served a substitute from the dump's own files |
| GPU-fence watchdog | `dm/gfx/nvn/nvn_mtl.m`, `dm/gfx/nvn/hle_nvn.c` | `DM_NVN_GPU_WATCHDOG` seconds (default 4; `=0` off) | Exits 70 before a stuck command buffer queues more GPU work; reports the stuck submission's shaders via `cbs_fly_report` |
| Indirect dispatch clamp | `dm/gfx/msl/ixc.metal` (`dpc_clamp`), `dm/gfx/nvn/nvn_mtl.m` | `DM_NVN_DISPATCH_CLAMP=0` turns it off | A GPU-written group count over 2^22 threadgroups dispatches nothing |
| `fetch_clamp` shader rewrite | `dm/gfx/tools/dmsh_rewrite.py`, `dmsh_reflect.py`, `dmsh_build.py` | Always on in the translation | Fixes reads past a sampled 2D texture edge (Ocarina's ground mist); bumps the shader chain to `95a76cfd8245` |
| Task isolation | `dm/gfx/nvn/nvn_geometry.inc` | `DM_NVN_ISOLATE_TASK=1` (off by default) | Experimental hang workaround ported from GreenKid; see [nvn objects](reference/nvn-objects.md#the-gpu-watchdog-and-gpu-written-dispatch-counts) |

See [environment switches](env_switches.tsv) for every switch, and the [Ocarina of Time notes](../dm/games/0400486024DEC000/README.md) for measurements.

## Using the builder

Requirements: Apple silicon Mac, macOS 26.6 or later, Xcode 27.2 with its Metal Toolchain (`xcodebuild -downloadComponent MetalToolchain`), Homebrew, `uv`, `xcodegen`, `zstd`, `glslang`, and about 100 GB of free disk space for a full Ocarina build.

```sh
bash scripts/greenkid_build.sh --doctor
bash scripts/greenkid_build.sh --build /path/to/your/game-folder performance
```

- The game folder must be outside any Git repository and outside the source checkout; it should hold your own Ocarina of Time (Switch 2) update `v131072` dump (`.nup`, `.nsp` or dump folder).
- `performance` selects Potato (`DM_RES_PRESET=1`, 960x540 upscaled); `normal` selects Normal (`DM_RES_PRESET=0`, 1280x720 handheld). The default is `normal`.
- The script copies the publication files into `~/Library/Application Support/GreenKid-MV/engine/<UPSTREAM-REVISION>/`, makes a private Python 3.14 venv from `requirements-builder.txt`, runs two passes of `scripts/build_ipa_from_nsp.py` (`--platform mac` then `--platform mac-app`) against the game's work folder, writes the resolution overlays with `scripts/oot_res_overlay.py`, and passes the overlay root and `runtime.env` to the Mac app build.
- Outputs stay under `<game folder>/GreenKid-MV-local/`: `Game.app`, `build.log` and `runtime.env`. Keep them private; they contain game material.

To package the game-free builder app itself:

```sh
python3 tools/check_content.py
python3 -m unittest discover -s tests -v
python3 tools/package_builder.py
```

`dist/` receives the `GreenKid-MV-<VERSION>-macOS-arm64.zip` launcher, a source ZIP, `SHA256SUMS.txt` and `CONTENT-CHECK.json`. `dist/` is ignored by Git. The builder opens a window that runs `scripts/greenkid_build.sh --build <game folder> [normal|performance]` and streams the build log. The private Python environment is installed with `uv`; no game files or keys are downloaded.

GreenKid's GitHub CI definition is kept at [`tools/publication-workflow.yml`](../tools/publication-workflow.yml). It is not active on this branch because the pushing credential cannot modify `.github/workflows/` without GitHub's `workflow` scope; copy it to `.github/workflows/publication.yml` with a workflow-scoped token, or run the same two commands locally.

The direct upstream CLI also works unchanged:

```sh
python3 scripts/build_ipa_from_nsp.py /path/to/game-folder --platform mac-app --romfs-overlay /path/to/overlay/root -o /path/to/Game.app
```

## Validation status on this branch

Run on this machine while porting:

- `python3 dm/tools/tests/test_game_profile.py`, `test_settings.py`, `test_launcher_settings.py`, `test_env_switches.py`.
- `make -C dm/host/tests GAME=0400486024DEC000 build/t_fs && (cd dm/host/tests && ./build/t_fs)` — includes the mode/potato overlay and damaged `.zs` substitution cases.
- `make -C dm/host GAME=0400486024DEC000 dmhost` and `dmhost --check-tables`.
- `make -C dm/gfx/tests GAME=0400486024DEC000 t_fetch_clamp` and `t_dispatch_clamp` with `MTL_DEBUG_LAYER=1` (23 and 30 checks).
- `python3 dm/gfx/tests/test_dmsh_fetch_clamp.py` assertions pass; its three MSL compile subtests need the Metal Toolchain component (`xcrun metal`), which is not installed on this machine.
- `python3 tools/check_content.py` and the publication unit tests.
- `python3 tools/package_builder.py` built `dist/GreenKid-MV-0.3.0-preview-macOS-arm64.zip` (116 MB), the source ZIP, `SHA256SUMS.txt` and `CONTENT-CHECK.json`; the bundled launcher's `--self-check` and `codesign --verify --strict` passed.

Not run here (no game dump and no Metal Toolchain): a full build or gameplay smoke test, the 42,847-shader rebuild required by the chain bump, and the experimental `DM_NVN_ISOLATE_TASK` route validation. Build with a real dump and re-test before treating the fork as release-ready.

## Publication boundary

Never commit game material or build outputs: NUP/NSP/NSZ/XCI/XCZ, extracted modules, RomFS images, keys, saves, overlays, translated shaders, shader libraries or pipeline archives. `.gitignore` covers these names and `tools/check_content.py` checks staged files and release packages. Run it before staging:

```sh
python3 tools/check_content.py --staged
```

## Known limitations

- This is a builder, not a prebuilt copy of Zelda; every player builds from their own files.
- The first full build takes an hour or more and needs the Metal compiler cache to warm; later builds reuse what is still valid.
- `fetch_clamp` changes the shader chain (`95a76cfd8245`): old shader libraries and pipeline archives are stale and must be rebuilt.
- The GPU watchdog, dispatch clamp and task isolation were ported without gameplay validation on this branch; use `0` to turn them off.
- Upstream's own GUI (`gui/`) is a separate, more complete front end; the GreenKid-MV builder is the small single-window alternative and is Apple silicon only.
- No licence grants rights to Nintendo's game content; removing game data from a release is a technical distribution boundary, not legal clearance.
