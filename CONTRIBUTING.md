# Contributing to Larkspur

Larkspur is a personal fork. Fixes that would help everyone belong upstream at [larpcity/larp](https://github.com/larpcity/larp); this fork picks them up from there.

If you do send a change here:

1. Keep it to one fix, optimization or feature.
2. Don't break Windows NVIDIA. Gate AMD-only or Wine-only workarounds behind `is_amd()` / `on_wine()`.
3. Say whether it changes the shader cache (anything under `crates/larp-shader/` or `shaders/`), since that makes everyone's shaders translate again.
4. Run `cargo test --workspace` and `cargo check --workspace --features diagnostics`, and say whether you tested in game and on which GPU.
5. No binaries, game files or copyrighted assets. Contributions are licensed GPL-3.0-or-later.

[AGENTS.md](AGENTS.md) lists the code invariants in full.
