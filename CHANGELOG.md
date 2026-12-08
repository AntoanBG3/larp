# Changelog

Each Larkspur release is LarpCity's `main` at the commit named, plus the upstream pull requests listed (each one commit, so it can be reverted on its own). Numbers link to [larpcity/larp](https://github.com/larpcity/larp/pulls).

## larkspur-v1.0.0 (2026-12-08)

The first Larkspur release: LarpCity `main` at `9b3d8db` (2026-12-08) with 96 upstream pull requests that upstream has not merged, open or parked there.

**Install:** extract `larkspur-v1.0.0-windows-UPDATE.zip` into the `Larp\` folder of a [LarpCity FULL package](https://github.com/larpcity/larp/releases) (the folder holding `configure.cmd`), replacing `bin\larp.exe` and `bin\shader-replace\` and adding `LarpLauncher.exe`. Saves, settings and caches stay. The first launch translates shaders again, so expect it to take longer. Check the zip against its `.sha256` file.

**Tested:** the Windows build and unit tests in CI. Not yet played: report anything odd with `.\bin\larp.exe zip-logs`, and name the release.

### Frame rate
- Narrower GPU sync points instead of whole-GPU flushes: [#3569](https://github.com/larpcity/larp/pull/3569), [#1485](https://github.com/larpcity/larp/pull/1485)
- A hand-tuned replacement for the volumetric fog and cloud shader: [#3511](https://github.com/larpcity/larp/pull/3511)
- Background memory copies on their own GPU queue: [#2456](https://github.com/larpcity/larp/pull/2456)
- Cheaper constant and view reads in translated shaders: [#3458](https://github.com/larpcity/larp/pull/3458), [#2692](https://github.com/larpcity/larp/pull/2692)
- Shader optimizer passes ([#3145](https://github.com/larpcity/larp/pull/3145); `LARP_SHADER_OPT=0` turns them off) and exact math folds: [#1967](https://github.com/larpcity/larp/pull/1967), [#3459](https://github.com/larpcity/larp/pull/3459), [#3482](https://github.com/larpcity/larp/pull/3482)
- Less CPU work per draw and submission: [#3570](https://github.com/larpcity/larp/pull/3570), [#3072](https://github.com/larpcity/larp/pull/3072), [#2416](https://github.com/larpcity/larp/pull/2416), [#1459](https://github.com/larpcity/larp/pull/1459), [#1025](https://github.com/larpcity/larp/pull/1025), [#1803](https://github.com/larpcity/larp/pull/1803), [#1799](https://github.com/larpcity/larp/pull/1799), [#1787](https://github.com/larpcity/larp/pull/1787), [#1798](https://github.com/larpcity/larp/pull/1798), [#1780](https://github.com/larpcity/larp/pull/1780), [#1766](https://github.com/larpcity/larp/pull/1766), [#1796](https://github.com/larpcity/larp/pull/1796)
- Console-only CPU instructions rewritten at load (Intel and older AMD CPUs): [#1386](https://github.com/larpcity/larp/pull/1386)
- Frame rates above 60, or uncapped with `LARP_FRAME_RATE=uncap`: [#3480](https://github.com/larpcity/larp/pull/3480)
- AMD cards no longer fill the driver's shader cache with unused pipelines: [#3349](https://github.com/larpcity/larp/pull/3349)
- Cheaper ray-traced shadow rays: [#3765](https://github.com/larpcity/larp/pull/3765); less work per draw, submission and heap copy: [#3726](https://github.com/larpcity/larp/pull/3726), [#3753](https://github.com/larpcity/larp/pull/3753), [#3756](https://github.com/larpcity/larp/pull/3756), [#3774](https://github.com/larpcity/larp/pull/3774), [#3746](https://github.com/larpcity/larp/pull/3746)
- The title's list-recording threads on the better cores ([#3713](https://github.com/larpcity/larp/pull/3713)), and opt-in at the highest priority with `LARP_OPT_RECORD_PRIORITY=1` ([#3751](https://github.com/larpcity/larp/pull/3751))

### Smoothness and loading
- Upload memory made ahead and small copies placed, for fewer big hitches: [#3662](https://github.com/larpcity/larp/pull/3662)
- No stalls opening the map or phone: [#2411](https://github.com/larpcity/larp/pull/2411)
- Faster first-launch shader translation: [#3426](https://github.com/larpcity/larp/pull/3426)
- Crash-safe pipeline cache storage: [#2884](https://github.com/larpcity/larp/pull/2884); with `LARP_BLOB_WRITER=1`, every compiled pipeline is saved before exit: [#3671](https://github.com/larpcity/larp/pull/3671)
- Three swap-chain buffers when Reflex is off: [#1962](https://github.com/larpcity/larp/pull/1962)
- Pipeline waits no longer escalate within one frame: [#1642](https://github.com/larpcity/larp/pull/1642); idle pipelines released safely: [#3770](https://github.com/larpcity/larp/pull/3770); compile workers wake reliably: [#3740](https://github.com/larpcity/larp/pull/3740)
- The start-up pipeline list is keyed by the sources that shape pipelines, and survives diagnostic switches: [#3699](https://github.com/larpcity/larp/pull/3699), [#3772](https://github.com/larpcity/larp/pull/3772)
- BCPack textures decode 4.5 times faster with the `fast-bcpack` crate: [#3784](https://github.com/larpcity/larp/pull/3784)
- Memory: texture releases during reads keep the queue's count right ([#3732](https://github.com/larpcity/larp/pull/3732)), WDDM residency priorities follow dedicated VRAM ([#3764](https://github.com/larpcity/larp/pull/3764)), a smaller ray-tracing pool on cards of 8 GB or less ([#3781](https://github.com/larpcity/larp/pull/3781)), streaming budgets on integrated GPUs ([#3727](https://github.com/larpcity/larp/pull/3727))
- Audio decoding over several threads with `LARP_XMA_THREADS=2` or more: [#1307](https://github.com/larpcity/larp/pull/1307)
- Shader cache pruned on upgrade, `larp.exe clean-cache`: [#578](https://github.com/larpcity/larp/pull/578); shader recordings shared and precompiled with `larp.exe shaders`: [#530](https://github.com/larpcity/larp/pull/530)

### Picture
- Screen-space reflections no longer resolve in 4x4 blocks on water, boats and glass (upstream #3251, in LarpCity `main`)
- The water tile generator shader with proper barriers: [#3785](https://github.com/larpcity/larp/pull/3785)
- Fast camera turns no longer smear or double under upscaling and frame generation: [#3362](https://github.com/larpcity/larp/pull/3362)
- Lit interiors on cards without DXR 1.1, such as the GTX 1660: [#3083](https://github.com/larpcity/larp/pull/3083)
- No stair-step edges on see-through shadows on NVIDIA: [#2549](https://github.com/larpcity/larp/pull/2549)
- Textures stay sharp when you drive back into an area: [#3438](https://github.com/larpcity/larp/pull/3438)
- DLSS frame generation: the HUD no longer smears under Streamline ([#3369](https://github.com/larpcity/larp/pull/3369)), and NGX gets the right camera jitter ([#3366](https://github.com/larpcity/larp/pull/3366))
- DittoSR frame generation up to 5x: [#2340](https://github.com/larpcity/larp/pull/2340); Intel XeSS frame generation, experimental: [#3472](https://github.com/larpcity/larp/pull/3472)

### Game and input
- Photo mode saves its photos to `Pictures\larp photos`: [#1010](https://github.com/larpcity/larp/pull/1010)
- The pause menu's Exit Game quits to the desktop: [#613](https://github.com/larpcity/larp/pull/613)
- Smoother first-person view: [#2767](https://github.com/larpcity/larp/pull/2767)
- Button prompts follow the last device used: [#2038](https://github.com/larpcity/larp/pull/2038)
- Quick key taps and scroll-wheel notches are no longer lost: [#3596](https://github.com/larpcity/larp/pull/3596)
- DualSense HD haptics over Bluetooth: [#3351](https://github.com/larpcity/larp/pull/3351)
- Achievement progress kept offline in `achievements.txt`: [#3313](https://github.com/larpcity/larp/pull/3313)
- Discord Rich Presence, off unless `LARP_DISCORD_APP_ID` is set: [#1822](https://github.com/larpcity/larp/pull/1822)
- A GUI launcher, `LarpLauncher.exe` (built from `apps/larp-launcher`): [#3773](https://github.com/larpcity/larp/pull/3773)
- Dynamic weather no longer gets stuck on one preset (on by default, `LARP_WEATHER_FIX=0` turns it off): [#3715](https://github.com/larpcity/larp/pull/3715); opt-in seasons that follow the story chapters: [#3744](https://github.com/larpcity/larp/pull/3744)
- Opt-in mouse-wheel throttle for vehicles: [#3703](https://github.com/larpcity/larp/pull/3703); lower FPS caps in F10: [#3731](https://github.com/larpcity/larp/pull/3731); mouse motion after a hitch is handed out evenly: [#3706](https://github.com/larpcity/larp/pull/3706)

### Stability
- A crash on game objects with an empty child slot is skipped: [#1475](https://github.com/larpcity/larp/pull/1475)
- A GPU device removal ends the run at once with a full log: [#1956](https://github.com/larpcity/larp/pull/1956)
- With intro movies skipped, a looping movie no longer spins a thread holding a game lock: [#3684](https://github.com/larpcity/larp/pull/3684)
- A warning when the DLSS and DLSS frame generation DLLs do not match: [#3782](https://github.com/larpcity/larp/pull/3782); guards in XG tiling, media paths and log collection: [#3702](https://github.com/larpcity/larp/pull/3702), [#3695](https://github.com/larpcity/larp/pull/3695), [#3747](https://github.com/larpcity/larp/pull/3747)

### Also carried
Translations and docs ([#3736](https://github.com/larpcity/larp/pull/3736), [#3752](https://github.com/larpcity/larp/pull/3752), [#3783](https://github.com/larpcity/larp/pull/3783)), build and test upkeep ([#3690](https://github.com/larpcity/larp/pull/3690), [#3700](https://github.com/larpcity/larp/pull/3700), [#3755](https://github.com/larpcity/larp/pull/3755)), AMD RADV sparse buffers under Wine ([#3767](https://github.com/larpcity/larp/pull/3767)) and a Linux memory sampler ([#3730](https://github.com/larpcity/larp/pull/3730)).

### Opt-in experiments
- Exact wave64 shaders on NVIDIA: `LARP_WAVE_FOLDED=1` ([#3329](https://github.com/larpcity/larp/pull/3329)), `LARP_SHADER_NV_WAVE64=1` ([#3672](https://github.com/larpcity/larp/pull/3672)), `LARP_SHADER_BARRIER_LOOPS=1` ([#3673](https://github.com/larpcity/larp/pull/3673))
- Native half-precision math: [#3600](https://github.com/larpcity/larp/pull/3600), [#1512](https://github.com/larpcity/larp/pull/1512)
- Faster ray-tracing structure builds, `LARP_RT_FAST_BUILD_TLAS=1`: [#2814](https://github.com/larpcity/larp/pull/2814)

### Fixed in Larkspur
- Shaders whose only cross-lane code is `v_permlane16` / `v_permlanex16` get the console's lane order (an upstream gap that [#3329](https://github.com/larpcity/larp/pull/3329)'s tests exposed). Shaders translate again because of it.
- Fence signals skip their lock only when no blocking waiter sleeps, keeping upstream's blocking fence waits alongside [#1803](https://github.com/larpcity/larp/pull/1803)'s fast paths.
- The translation cache key and the start-up pipeline list hash every translation setting the carried pull requests add, and [#578](https://github.com/larpcity/larp/pull/578)'s cleanup uses that same key; the start-up list's source lists name the fork's own modules.
- Every worded setting choice the fork adds (`uncap`, `xess`) has a menu label, `uncap` in all 11 languages.

### Left out on purpose
[#3571](https://github.com/larpcity/larp/pull/3571) (replaced by #3662), [#1509](https://github.com/larpcity/larp/pull/1509) (in #3145), [#1511](https://github.com/larpcity/larp/pull/1511) (same as #1967), and [#3462](https://github.com/larpcity/larp/pull/3462), [#1959](https://github.com/larpcity/larp/pull/1959), [#1232](https://github.com/larpcity/larp/pull/1232), [#615](https://github.com/larpcity/larp/pull/615) (written against older code), [#3720](https://github.com/larpcity/larp/pull/3720) (its new instruction-word type is reverted while the Windows shader tests crash with an access violation), [#3728](https://github.com/larpcity/larp/pull/3728) (its new buffer-slot tests crashed the Windows test run with an access violation; reverted until it is fixed upstream), and three that would need their authors: [#3758](https://github.com/larpcity/larp/pull/3758) (a control-flow pass for the shader optimizer that does not yet fit #3145's passes), [#3769](https://github.com/larpcity/larp/pull/3769) (texture heap packing that changes the allocator shim incompatibly with #3662), [#3775](https://github.com/larpcity/larp/pull/3775) (a native keyboard and mouse system parallel to the input and prompt changes carried here).
