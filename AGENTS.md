# template-haskell-simple initialization

## CI and publication policy

Keep `.github/workflows/ci.yml` and `flakehub-publish-rolling.yml.disabled` unchanged by default. Preserve existing triggers (do not replace `main`-push publication with tag triggers). Change workflows only for an explicit user request or demonstrated project requirement, keep `totto2727-org/monorepo` actions on `@main`, and retain this policy in the generated `AGENTS.md`.

## 1. Establish the project and environment

- Confirm repository name, Cabal package/command name, purpose, license, and publication targets (Hackage / FlakeHub) with the user.
- Enter `nix develop` from the copied repository root and run `cabal update` on first use. Manage GHC, `cabal-install`, `hpack`, Fourmolu, and HLint in Nix only (do not add `ghcup` or a CI compiler matrix). Review `.envrc` before running `direnv allow`.

## 2. Replace metadata and starter files

- Replace `project` and `username/project` in `package.yaml`, `cabal.project`, `Justfile`, `package.nix`, `flake.nix`, and `LICENSE`; rename `src/Project.hs` / `test/ProjectSpec.hs` if needed and replace starter logic and the CLI assertion in `just test`.
- Keep `package.yaml` as the source of truth, run `just generate`, and delete the old `project.cabal` if the package name changed. Keep `test/Spec.hs` limited to `hspec-discover`.
- Retain Nix package/overlay outputs for a distributable CLI (remove unsupported CLI install paths if library-only). Do not create `CLAUDE.md`.

## 3. Promote project documentation

- Customize `README_TEMPLATE.md` for end-user usage, Nix installation alternatives, and public API (add Hackage links only if published there).
- Customize `AGENTS_TEMPLATE.md` keeping it slim (overview, non-obvious constraints, commands, and `specs/*.fsl` / `docs/` pointer for specifications).
- Replace the template docs and remove the `*_TEMPLATE.md` files:

```bash
rm README.md AGENTS.md
mv README_TEMPLATE.md README.md
mv AGENTS_TEMPLATE.md AGENTS.md
```

## 4. Configure optional publication

- **Hackage**: No automated workflow is included. Confirm ownership, review `cabal sdist` and `cabal check` inside `nix develop`, and never publish without explicit user authorization.
- **FlakeHub (`flakehub-publish-rolling.yml.disabled`)**: Keep disabled until explicitly requested (delete if unwanted). Verify public visibility and trusted org binding via [flakehub.com/new](https://flakehub.com/new), pin third-party actions to audited commit SHAs, protect `main`, run `just ci`, then rename to `flakehub-publish-rolling.yml`.

## 5. Validate and hand off

- Run `just generate`, `just ci`, and `nixfmt --check flake.nix package.nix` inside `nix develop`.
- Evaluate shells without IFD: `nix eval .#devShells --apply 'builtins.mapAttrs (_: shells: shells.default.drvPath)' --json --option allow-import-from-derivation false`. Keep `nix build .#project` outside normal CI.
- When adding Hackage dependencies, pick an `index-state` at least 7 days old, run `cabal freeze --enable-tests`, and commit `cabal.project.freeze`. Review final docs for leftover placeholders before committing.
