# Credits and provenance

## Direct lineage

- **seedds**, creator/maintainer of [nxnative](https://github.com/seedds/nxnative). The original MIT notice remains in `LICENSE`.
- **cheemu21**, maintainer of [kid-with-sword-remake](https://github.com/cheemu21/kid-with-sword-remake), whose Ocarina of Time work and experiments GreenKid-MV carries forward.
- **adi0900 / GreenKid-MV** ([repository](https://github.com/adi0900/GreenKid-MV)), the downstream builder/fork whose additions are merged on this branch: Normal/Potato resolution presets, mode and `potato-<mode>` RomFS overlays, damaged `.zs` substitution, the GPU-fence watchdog, indirect dispatch clamp, `fetch_clamp` shader rewrite, task isolation, the local Mac builder and the publication/content checks.
- This branch is nxnative `main` at `6a16c02bae6ed80b56216d55cbdeb17ff922bc9e` plus those GreenKid-MV additions; [`plans/`](plans/README.md) records what was ported and what was deliberately left out.
- Shader chain on this branch: `95a76cfd8245` (after `fetch_clamp`; full shader and pipeline rebuilds are required when switching to it).
- Native-execution foundation: [jhaizhou-ops/d2r-mobile](https://github.com/jhaizhou-ops/d2r-mobile), as acknowledged upstream.

## People

[AUTHORS.md](AUTHORS.md) lists every recorded author and co-author trailer credit in the imported kid-with-sword-remake history, with commit counts and a representative commit. It preserves recorded names rather than guessing real identities from usernames. In particular, **Xipzer** and **Pedro Nascimento** have imported performance and graphics work; **nanotchec** and the other contributors are retained in that list. Upstream PR acknowledgements remain in [dm/games/README.md](dm/games/README.md) and [`docs/reference/`](docs/reference/README.md).

## Libraries and reference projects

The full upstream notes are in [dm/third_party/README.md](dm/third_party/README.md). Ryujinx, LibHac, SPIRV-Cross, glslang, Atmosphère, MacNativeGames, dav1d, libvpx, stb_vorbis, Vulkan-Headers, FLIP and their contributors retain their respective credits and licences. Existing third-party licence files are preserved in the source and in the builder’s bundled engine. Licence notices for the translator’s historical .NET supporting packages are under [LICENSES/translator-packages](LICENSES/translator-packages/README.md).

## GreenKid-MV additions

The local builder UI, public-content checks and release packaging are GreenKid-MV additions. They do not make the upstream shader or runtime fixes original GreenKid-MV work.

## README reference

[tangerineturtle1/NX2navi](https://github.com/tangerineturtle1/NX2navi) was a reference for a concise README with status, features, installation, limitations and licence information. No code or game assets were taken from it, and no claim is made to its separately restricted additions.

## Publication boundary

This fork keeps nxnative's upstream documentation, images and workflows. Private game material (NUP, NSP, extracted modules, keys, saves, overlays, compiled shader libraries and pipeline archives) never belongs in the repository; `tools/check_content.py` and `.gitignore` enforce that boundary. Three tiny synthetic parser fixtures are retained by exact hash; they are manufactured headers, not commercial executable modules. This branch carries no personal logs or runtime settings.
