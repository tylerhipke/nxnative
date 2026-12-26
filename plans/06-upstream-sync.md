# 06 — Keeping the fork in sync with upstream nxnative

## Remotes and branches

Suggested layout once the code fork exists (replace `<you>` with your GitHub account if publishing):

```sh
git remote add upstream https://github.com/seedds/nxnative.git
git remote add greenkid https://github.com/adi0900/GreenKid-MV.git   # reference only
git remote add origin https://github.com/<you>/nxnative.git         # your fork
git fetch upstream
git checkout -b greenkid-merge upstream/main
```

- `main` stays a clean mirror of `upstream/main` (fast-forward only).
- `greenkid-merge` carries feature commits (one per ported GreenKid feature).
- Optional long-lived branches: `greenkid-presets`, `greenkid-fs`, `greenkid-nvn`, `greenkid-tests`.
- Keep the plans in this repo updated as decisions change; if you publish the engine fork, copy `plans/` into it (e.g. `docs/plans/`) or keep this planning repo separate and reference it.

## Sync cadence

- nxnative main moves daily; pin the merge target to a known-good upstream commit and record it in `plans/` (e.g. "rebased onto upstream `6a16c02`").
- Periodic re-sync:

```sh
git fetch upstream
git checkout main && git merge --ff-only upstream/main
git checkout greenkid-merge
git rebase main
# resolve conflicts by the map in plans/02-merge-strategy.md
```

- Before rebasing, check whether upstream has landed any feature currently ported from GreenKid:
  - if upstream has an equivalent, **drop the fork commit** and keep upstream's implementation;
  - if upstream improved the shared code, re-evaluate whether the fork feature is still needed.
- Re-run the validation gates in `plans/04-validation-and-risks.md` after every rebase; feature commits should stay independent enough to drop one at a time.

## When upstream changes break a ported feature

1. Check the upstream commit/docs/reference for a replacement (e.g. newer upscaler, hang fixes, cache rework).
2. If the feature is obsolete (e.g. task isolation after upstream hang fixes, or CPU caches superseded by upstream), delete the fork commit instead of resolving conflicts.
3. If still wanted, re-port against the new code and update `plans/03-port-work-items.md` and the validation notes.

## Attribution and licence

- nxnative is MIT (seedds); kid-with-sword-remake is MIT (cheemu21); GreenKid-MV is MIT (adi0900) with credits to imported contributors (Xipzer, Pedro Nascimento, etc.).
- Keep `LICENSE`, `AUTHORS.md`, `CREDITS.md`, `THIRD_PARTY_NOTICES.md`, `LICENSES/` and per-file notices intact when combining trees.
- Never commit game dumps, keys, translated game shader libraries, pipeline archives from a real dump, saves or personal logs; keep the publishable/private boundary from both projects (see GreenKid `tools/check_content.py` and nxnative `.gitignore`).
- GreenKid's `CREDITS.md` is explicit that the builder UI/publication checks/packaging are GreenKid additions and that upstream fixes remain upstream's work; preserve that honesty in the fork's README.
