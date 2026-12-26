# 05 — Dry-run merge and conflict inventory

Date of dry run: 2026-12-26. Repositories: `seedds/nxnative` `main` @ `6a16c02` and `ab41d6a1` (GreenKid's pinned base), `adi0900/GreenKid-MV` `main`.

## Method

1. Blobless clone of nxnative; fetch `ab41d6a177819559c76d8e4381791550ababa097`.
2. Worktree at `ab411...`; overlay GreenKid `main` tree (excluding `.git`, without deleting upstream-only files); commit as `greenkid-snapshot` (parent = `ab41d6a1`).
3. Branch `merge-test` at `main`; `git merge --no-commit --no-ff gk-snapshot`.
4. Count conflicted files (`git diff --name-only --diff-filter=U`) and per-file `^<<<<<<<` markers.

## Result

- Merge exit: 1 (conflicts)
- **Conflicted files: 24**
- **Total conflict hunks: 106**
- **Auto-merged cleanly (no conflicts):**
  - `dm/gfx/msl/ixc.metal`
  - `dm/gfx/tools/dmsh_reflect.py`
  - `dm/gfx/tools/dmsh_rewrite.py`
  - `dm/host/tests/t_fs.c`
  - `docs/reference/shaders.md`
  - `scripts/build_ipa_from_nsp.py`
- All new GreenKid files (`launcher/`, `tools/`, `scripts/greenkid_build.sh`, `scripts/oot_res_overlay.py`, `tests/`, `dm/gfx/tests/t_*.m` new files, `LICENSES/`, docs root files, etc.) applied with no conflict.

## Conflict hunks per file

| File | Hunks |
|---|---:|
| `dm/host/hle_thread.c` | 28 |
| `dm/gfx/nvn/nvn_mtl.m` | 25 |
| `README.md` | 12 |
| `docs/env_switches.tsv` | 5 |
| `dm/gfx/tests/Makefile` | 4 |
| `docs/agents/symptoms.md` | 3 |
| `dm/mac/pack_app.py` | 3 |
| `dm/gfx/tools/dmsh_build.py` | 3 |
| `dm/games/game.py` | 3 |
| `dm/tools/tests/test_game_profile.py` | 2 |
| `dm/mac/launcher.c` | 2 |
| `dm/host/hle_fs.c` | 2 |
| `dm/gfx/nvn/nvn_geometry.inc` | 2 |
| `dm/games/0400486024DEC000/README.md` | 2 |
| `docs/reference/rendering.md` | 1 |
| `docs/reference/nvn-objects.md` | 1 |
| `dm/host/hle_oe.c` | 1 |
| `dm/gfx/tests/t_pso_archive.m` | 1 |
| `dm/gfx/nvn/hle_nvn.c` | 1 |
| `dm/gfx/nvn/dmsh_chain.h` | 1 |
| `dm/games/settings.tsv` | 1 |
| `dm/games/0400486024DEC000/game.tsv` | 1 |
| `LICENSE` | 1 |
| `.gitignore` | 1 |
| **Total** | **106** |

## Reproduction commands

```sh
mkdir -p /tmp/gkmerge && cd /tmp/gkmerge
git clone --filter=blob:none --no-checkout https://github.com/seedds/nxnative.git nx
git clone --depth 1 https://github.com/adi0900/GreenKid-MV.git gk

cd nx
git fetch --depth 1 origin ab41d6a177819559c76d8e4381791550ababa097
git checkout main
git worktree add --detach /tmp/gkmerge/base ab41d6a177819559c76d8e4381791550ababa097

cd /tmp/gkmerge/base
rsync -a --exclude=.git /tmp/gkmerge/gk/ ./
git checkout -b gk-snapshot
git add -A
git -c user.email=t@t -c user.name=t commit -m "GreenKid-MV snapshot on ab41d6a1"

cd /tmp/gkmerge/nx
git checkout -b merge-test main
GIT_EDITOR=true git merge --no-commit --no-ff gk-snapshot

git diff --name-only --diff-filter=U
for f in $(git diff --name-only --diff-filter=U); do
  printf '%4d %s\n' "$(grep -c '^<<<<<<<' "$f")" "$f"
done | sort -rn
```

Clean up afterwards: `rm -rf /tmp/gkmerge`.

## Interpretation

- Most conflicts are duplicates of upstream changes landed after 2026-11-10 (e.g. `hle_thread.c` vs PR #1466; `nvn_mtl.m` upscaler/`obj_is_tex`/`ubd_conflict`; `README`/docs prose). Resolve by taking upstream for those.
- Only a minority of hunks correspond to unique GreenKid features (watchdog, dispatch clamp, task isolation, damaged-file substitution, presets, `fetch_clamp`, CPU caches).
- The 106 hunk count is a textual lower bound, not a workload estimate: semantic/compile adaptation after the textual merge is the larger uncertainty.

## Outcome (2026-12-26)

The raw merge was not used to build the branch. The dry-run list was resolved by hand on `greenkid-merge` as small commits (see [README](README.md#current-state-2026-12-26)):

- Upstream kept for `hle_thread.c`, the upscaler chain, `romfs_overlay` plumbing, `game.tsv` build rows and `draw_barriers`, and all upstream docs/tests.
- Hand-ported: profile keys (`res_presets`, `romfs_substitute`), `hle_fs.c` overlay selection and `.zs` substitution, `hle_oe.c` `gfx_scale`, `nvn_mtl.m` watchdog/dispatch clamp, `nvn_geometry.inc` task isolation, `dmsh_*` `fetch_clamp`, `dm/gfx/tests` targets, `env_switches.tsv`/`player_env.h`, builder files and docs.
- Dropped: CPU caches (`t_ubdc.m`, `t_ixc_ranges.m`) and GreenKid's `dm/mac` overlay plumbing.
- New test wiring found while porting: `dm/tools/docs_patches.py` had to classify the new profile keys (`res_presets`, `romfs_substitute`) or `dm/tools/tests/test_docs.py` fails; `docs/agents/game-patches.md` is regenerated.
