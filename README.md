# Larkspur

Larkspur is a personal fork of [LarpCity](https://github.com/larpcity/larp), a compatibility layer that runs an Xbox Series title natively on Windows from files you supply. It follows upstream `main` and adds pull requests that upstream has not merged yet: mostly performance work, plus a handful of fixes and features.

**This repository contains no game files, code or assets.** You need your own copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

The program keeps upstream's names (`larp.exe`, the `Larp\` folder, `settings.ini`, every `LARP_*` variable), so existing setups, saves and guides work unchanged. A Larkspur build names itself in the window title and the log.

## Getting started

1. Download the **FULL** package from [LarpCity's releases](https://github.com/larpcity/larp/releases/latest). It carries the runtime files this repository cannot ship (DLSS, FSR, the D3D12 Agility SDK).
2. Download the latest `larkspur-...-windows-UPDATE.zip` from [this fork's releases](../../releases/latest) and extract it into that `Larp\` folder, replacing `bin\larp.exe` and `bin\shader-replace\`. (Or build them yourself, below.)
3. Run `configure.cmd` once and point it at your game folder.
4. NVIDIA only, once, from an Administrator PowerShell in the `Larp\` folder: `.\bin\larp.exe nv-profile --mb 2048` (`--mb 1024` on 8 to 10 GB cards).
5. Start `series-s.cmd` (8 to 12 GB of VRAM) or `series-x.cmd` (16 GB and up), and wait for the shader counter at the top to reach 100%. Input is held until it does.

More detail: [setup guide](docs/setup-and-quickstart.md), [troubleshooting](docs/troubleshooting-and-crashes.md), [controls](docs/controls-and-input.md), [FAQ](docs/faq.md), [every switch](docs/environment-variables.md).

For a bug report, run `.\bin\larp.exe zip-logs` and keep the archive it makes in `Larp\logs\`.

## What Larkspur adds

Each item is an upstream pull request, open or parked there, applied as one commit so it can be reverted on its own. [CHANGELOG.md](CHANGELOG.md) lists what each release carries.

**Frame rate**
- Narrower GPU sync points instead of whole-GPU flushes ([#3569](https://github.com/larpcity/larp/pull/3569), [#1485](https://github.com/larpcity/larp/pull/1485))
- Hand-tuned replacement for the volumetric fog and cloud shader ([#3511](https://github.com/larpcity/larp/pull/3511))
- Background memory copies on their own GPU queue ([#2456](https://github.com/larpcity/larp/pull/2456))
- Cheaper constant and view reads in every translated shader ([#3458](https://github.com/larpcity/larp/pull/3458), [#2692](https://github.com/larpcity/larp/pull/2692))
- Shader optimizer: load merging, loop hoisting, wave tricks ([#3145](https://github.com/larpcity/larp/pull/3145); `LARP_SHADER_OPT=0` turns it off), plus smaller exact math folds ([#1967](https://github.com/larpcity/larp/pull/1967), [#3459](https://github.com/larpcity/larp/pull/3459), [#3482](https://github.com/larpcity/larp/pull/3482))
- Less CPU work per draw and per submission ([#3570](https://github.com/larpcity/larp/pull/3570), [#3072](https://github.com/larpcity/larp/pull/3072), [#2416](https://github.com/larpcity/larp/pull/2416), [#1459](https://github.com/larpcity/larp/pull/1459), [#1025](https://github.com/larpcity/larp/pull/1025))
- Console-only CPU instructions rewritten at load, a big help on Intel CPUs ([#1386](https://github.com/larpcity/larp/pull/1386))
- Frame rates above 60, or uncapped: `LARP_FRAME_RATE=uncap` ([#3480](https://github.com/larpcity/larp/pull/3480))

**Smoothness**
- Fewer big hitches while streaming: upload memory made ahead and small copies placed ([#3662](https://github.com/larpcity/larp/pull/3662); `LARP_UPLOAD_AHEAD`, `LARP_UPLOAD_SINGLEFLIGHT`, `LARP_COPIES_PLACED` set to `0` turn each off)
- No stalls opening the map or phone ([#2411](https://github.com/larpcity/larp/pull/2411))
- Faster first-launch shader translation ([#3426](https://github.com/larpcity/larp/pull/3426))
- Crash-safe pipeline cache storage ([#2884](https://github.com/larpcity/larp/pull/2884)); `LARP_BLOB_WRITER=1` saves every compiled pipeline before exit, so they are not built again next start ([#3671](https://github.com/larpcity/larp/pull/3671))
- Three swap-chain buffers when Reflex is off ([#1962](https://github.com/larpcity/larp/pull/1962))
- Lighter CPU paths for fences, descriptors, shadow copies, memory tracking and ray tracing ([#1803](https://github.com/larpcity/larp/pull/1803), [#1799](https://github.com/larpcity/larp/pull/1799), [#1787](https://github.com/larpcity/larp/pull/1787), [#1798](https://github.com/larpcity/larp/pull/1798), [#1780](https://github.com/larpcity/larp/pull/1780), [#1766](https://github.com/larpcity/larp/pull/1766), [#1796](https://github.com/larpcity/larp/pull/1796))
- Audio decoding over several threads when one falls behind: `LARP_XMA_THREADS=2` or more ([#1307](https://github.com/larpcity/larp/pull/1307))

**Picture**
- Fast camera turns no longer smear or double under DLSS, FSR and frame generation ([#3362](https://github.com/larpcity/larp/pull/3362))
- Screen-space reflections no longer show as 4x4 blocks on water, boats and glass; the water tile shader gets proper barriers ([#3785](https://github.com/larpcity/larp/pull/3785))
- Lit interiors on cards without DXR 1.1, such as the GTX 1660 ([#3083](https://github.com/larpcity/larp/pull/3083))
- No more stair-step edges on see-through shadows on NVIDIA ([#2549](https://github.com/larpcity/larp/pull/2549))
- Textures stay sharp when you drive back into an area ([#3438](https://github.com/larpcity/larp/pull/3438))
- DLSS frame generation: the HUD no longer smears under Streamline ([#3369](https://github.com/larpcity/larp/pull/3369)), and NGX gets the right camera jitter ([#3366](https://github.com/larpcity/larp/pull/3366))
- DittoSR frame generation up to 5x ([#2340](https://github.com/larpcity/larp/pull/2340)); Intel XeSS frame generation, experimental ([#3472](https://github.com/larpcity/larp/pull/3472))

**Game and input**
- Photo mode saves its photos, to `Pictures\larp photos` ([#1010](https://github.com/larpcity/larp/pull/1010))
- Button prompts follow the last device you touched ([#2038](https://github.com/larpcity/larp/pull/2038))
- Quick key taps and scroll-wheel notches are no longer lost ([#3596](https://github.com/larpcity/larp/pull/3596))
- DualSense HD haptics over Bluetooth ([#3351](https://github.com/larpcity/larp/pull/3351))
- Smoother first-person view using the game's own transitions ([#2767](https://github.com/larpcity/larp/pull/2767))
- Achievement progress kept offline in `achievements.txt` ([#3313](https://github.com/larpcity/larp/pull/3313))
- The pause menu's Exit Game quits to the desktop ([#613](https://github.com/larpcity/larp/pull/613))
- A GUI launcher, `LarpLauncher.exe` ([#3773](https://github.com/larpcity/larp/pull/3773))
- Dynamic weather no longer sticks on one preset (`LARP_WEATHER_FIX=0` turns the fix off) ([#3715](https://github.com/larpcity/larp/pull/3715))
- Discord Rich Presence, off unless `LARP_DISCORD_APP_ID` is set ([#1822](https://github.com/larpcity/larp/pull/1822))

**Stability and cache**
- A crash on game objects with an empty child slot is skipped over ([#1475](https://github.com/larpcity/larp/pull/1475))
- With intro movies skipped, a looping movie no longer spins a thread that holds a game lock ([#3684](https://github.com/larpcity/larp/pull/3684))
- A GPU device removal ends the run at once with a full log instead of hanging ([#1956](https://github.com/larpcity/larp/pull/1956))
- Shader caches from older builds are pruned on upgrade; `larp.exe clean-cache` clears them by hand ([#578](https://github.com/larpcity/larp/pull/578))
- Share shader recordings and precompile them ahead of play: `larp.exe shaders export`, `import`, `precompile` ([#530](https://github.com/larpcity/larp/pull/530))

**Opt-in experiments:** exact wave64 shaders on NVIDIA (`LARP_WAVE_FOLDED=1`, [#3329](https://github.com/larpcity/larp/pull/3329)), native half-precision math ([#3600](https://github.com/larpcity/larp/pull/3600), [#1512](https://github.com/larpcity/larp/pull/1512)), faster ray-tracing structure builds (`LARP_RT_FAST_BUILD_TLAS=1`, [#2814](https://github.com/larpcity/larp/pull/2814)), two more wave64 forms for NVIDIA that restore missing fog and cloud tiles (`LARP_SHADER_NV_WAVE64=1`, [#3672](https://github.com/larpcity/larp/pull/3672); `LARP_SHADER_BARRIER_LOOPS=1`, [#3673](https://github.com/larpcity/larp/pull/3673)).

After updating, expect one slower launch while shaders translate again.

## Building from source

Requirements: Windows 10 or 11 x64, Rust (the version in `rust-toolchain.toml`), Visual Studio 2022 C++ Build Tools, and a Windows 10 or 11 SDK (for `dxc.exe`).

```powershell
cargo test --workspace
cargo build --release -p larp
```

Copy `target\release\larp.exe` into `Larp\bin\`, and `target\shader-replace\` over `Larp\bin\shader-replace\`. To run it in place instead, see [running a source build](docs/setup-and-quickstart.md#6-running-a-source-build-in-place) and the `LARP_DLSS_PATH` / `LARP_FSR_PATH` switches. `larp.exe` needs the [Visual C++ 2015-2022 x64 Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

## Credits and license

Larkspur is built on the work of everyone behind [LarpCity](https://github.com/larpcity/larp) and its contributors, and the projects it builds on: CNF's original `larp`, [VIctory](https://github.com/Marvisak/VIctory) by Marvisak, [Darner](https://github.com/tyr0nsur/Darner), and [XCL](https://github.com/ivall/xcl) as a behavioral reference. Each commit here names the upstream pull request and author it came from.

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
