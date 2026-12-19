# username/project

Replace this line with a one-sentence summary of what the Haskell CLI provides.

## Scope and commands

- Run commands from the repository root inside `nix develop` (manages GHC, `cabal-install`, `hpack`, Fourmolu, and HLint; never use `ghcup`). Run `cabal update` on first use.
- `just generate`: Regenerate the Cabal manifest from `package.yaml` via `hpack`.
- `just fix`: Format Haskell source in place with Fourmolu.
- `just check`: Run `check-hpack`, `check-cabal`, `check-fourmolu`, and `check-hlint`.
- `just build` / `just test` / `just run`: Generate manifest, then build, run Hspec tests + starter CLI check, or run from source.
- `just ci`: Run `check`, `build`, and `test` without Nix package builds.
- Standalone Nix commands (outside `just ci`): `nix build .#project`, `nix run .`, `nixfmt --check flake.nix package.nix`.

## Principles and constraints

- Keep requirements, state transitions, invariants, and protocol specifications in `specs/*.fsl` (FSL) or `docs/`, not in `AGENTS.md`.
- Keep `AGENTS.md` canonical; do not create `CLAUDE.md`.
- Edit `package.yaml` (never the generated `.cabal` file) and commit both after `just generate`.
- Keep command I/O in `app/`, pure logic in `src/`, and `test/Spec.hs` limited to `hspec-discover` (`*Spec.hs` modules export `spec :: Spec`).
- Keep `package.nix` source inputs explicit via `lib.fileset` and retain flake package/overlay outputs while distributed as a CLI.
- When adding Hackage dependencies, use an `index-state` at least 7 days old, run `cabal freeze --enable-tests`, and keep `cabal.project.freeze` compatible with the Nix GHC package set (do not use `allow-newer`).
- Keep CI and publication workflows unchanged unless explicitly requested; publication runs on pushes to `main`. Keep `flakehub-publish-rolling.yml.disabled` disabled until configured and third-party actions are pinned to audited commit SHAs.
