# AGENTS.md: rules for contributors and AI agents in Larkspur

Larkspur is a personal fork of `larpcity/larp`. It follows upstream `main` and carries upstream pull requests that are not merged there yet.

## Hard invariants
- **PSO blob scoping (`crates/larp-gpu/src/pipeline/blobs.rs`):** never weaken native Windows per-adapter, per-driver and per-PIX scoping. `legacy_windows_blobs_are_ignored_and_incomplete_identity_reuses_only_memory` must pass.
- **Shader cache keys:** any setting that changes how a shader is translated must be hashed in both `crates/larp-gpu/src/shader_cache.rs` (`build`) and `crates/larp-gpu/src/pipeline/manifest.rs`, so stale translations are never reused. A new `crates/larp-shader/src/` module outside `emit/by_hash/*.rs` and `emit/sites/table.rs` must be registered in `larp_shader::sources()` (`crates/larp-shader/src/lib.rs`).
- **Platform gating:** AMD-only and Wine-only workarounds stay behind `is_amd()` / `on_wine()`. Never break Windows NVIDIA.
- **No binaries or copyrighted assets:** never commit `.exe`, `.dll`, `.pdb`, `.zip`, game dumps, proprietary SDKs, or trademarked game titles.
- **Line endings:** every `linux/*.sh` and `linux/*.env` file is pure LF and passes `bash -n`.
- **Locales:** every `locales/*.json` parses as UTF-8 JSON.

## Bringing in upstream work
- Bring in upstream `main` with a merge commit (Larkspur's `main` carries its own commits; never rebase or force-push it).
- Apply each upstream pull request as **one commit**, authored by its original author, with `(larpcity/larp#N)` at the end of the subject. This keeps `git revert` and `git bisect` clean.
- When two pull requests implement the same thing, keep one and say which in the commit message.
- If an applied pull request causes a regression, revert it first instead of stacking fixes on top.

## Releasing
1. Add a `## larkspur-vX.Y.Z (date)` section at the top of `CHANGELOG.md`: the upstream commit the release is on, and what it carries.
2. Make sure CI passed on `main`, then either push a `larkspur-vX.Y.Z` tag on that commit, or run the **Release** workflow from the Actions tab on `main` with the version (`vX.Y.Z`), which makes the tag.
3. `.github/workflows/release.yml` tests, builds (the window title names the version), packages `bin\larp.exe`, `bin\shader-replace\` and `LarpLauncher.exe` as `larkspur-vX.Y.Z-windows-UPDATE.zip` with its SHA-256, and publishes the release with that changelog section as its notes.

## Before pushing
```pwsh
cargo test --workspace
cargo check --workspace --features diagnostics
cargo build --release -p larp
```
Only claim what you actually ran: say whether a change was tested in game (and on which GPU) or only compiled and unit-tested.
