# Changelog

## [v1.0.9] - 2026-12-12
### Changed
- **Silver `policy0` `schedutil` `down_rate_limit_us` Calibration (`kernel/sched/cpufreq_schedutil.c`):**
  - Tuned Silver (`policy0`) `down_rate_limit_us` from `20000` µs to **`8000` µs** while keeping `sched_util_clamp_min_rt_default = 384` and `cpuidle C2` ON after pure-kernel (`Flow Engine OFF`) A/B testing (`14` runs across `T6` & `T4`) showed `4.7×` faster post-burst frequency decay (`5.2s → 1.1s`), `-24.5 mW` avg / `-84.5 mW` p90 screen-on idle savings, `SystemUI >50ms` at `0.23%` (`vs 1.87%` at `0 ms`), and `T4` best `App >50ms = 3.00%` / `jank = 5.72%` / `18/18 HOT` (`vs 3.51%` at `12 ms`).
- **Thermal Deadband Fix & Silver UI Protection (`arch/arm64/boot/dts/qcom/atoll-thermal.dtsi`):**
  - Tightened `quiet-therm-step` hysteresis from `2000` mC to **`1000` mC** on `skin_gold_trip0` (`45°C`), `skin_gpu_trip0` (`46°C`), and `skin_gold_trip1` (`47°C`), and raised `skin_silver_trip` from `47000 / 2000` to **`48000 / 1000` mC** (preserving ROM `dtbo`, charging trips `chg_trip0..7`, and `50°C`/`54°C` emergency limits). Pure-kernel `T3` fanless validation raised `Avg GIPS` (`133.82 → 137.51`), lifted `Min GIPS` `+13.7%` (`111.07 → 126.33`), cut hot Quick Settings `>34ms` by `10×` (`66.52% → 6.44%`) & `>50ms` (`3.64% → 1.12%`), and sped cooldown release by `36%` (`67.8s → 43.1s`).
- **UFS 2.1 Storage Stack Verified & Preserved (`block/`, `mm/page-writeback.c`):**
  - Kept validated `deadline` + `BLK_WBT 2000` µs + `nr_requests = 128` + `dirty 32 / 128 MiB` defaults unchanged after `4` isolated pure-kernel `T2` experiments (`10` runs) proved both looser (`wbt 15 ms`, `cfq`, `dirty 64/256 MiB`) and tighter (`nr_requests 32`, `dirty 16/64 MiB`) alternatives regressed UI smoothness or `PSI_IO`.
- **Dead-Code Removal, Branch-Hint Fix, & Preserved Hardening (`kernel/sched/`, `miatoll_defconfig`):**
  - Disabled dead `CONFIG_NOMOUNT` (0 VFS call sites wired outside `fs/nomount/`) in `miatoll_defconfig` and flipped all `8` inverted `likely(sched_bore)` branch hints to `unlikely(sched_bore)` across `kernel/sched/core.c` and `kernel/sched/fair.c` (matching default `sched_bore = 0`).
  - Kept all security/audit hardening intact (`AUDITSYSCALL=y`, `SLAB_FREELIST_HARDENED/RANDOM=y`, `HARDENED_USERCOPY=y`, `HARDEN_BRANCH_PREDICTOR=y`, `BUG_ON_DATA_CORRUPTION=y`, `VMAP_STACK=y`).

## [v1.0.8] - 2026-12-05
### Changed
- **A/B-Validated Scheduler Restoration (`kernel/sched/fair.c`, `kernel/sched/cpufreq_schedutil.c`):**
  - Restored WALT cluster migration margins from `95% / 85%` (`1077 / 1204`) to **`55% / 45%` (`1861 / 2275`)** and Silver (`policy0`) `schedutil/down_rate_limit_us` from `8000` µs to **`20000` µs** (`> 16.67 ms` 60 Hz frame period) after multi-suite fanless `FlowBench` A/B confirmation showed `-35%` to `-50%` UI & Quick Settings stutter reduction while keeping `Gold = 30000` µs and `sched_util_clamp_min_rt_default = 384` intact.
  - Kept **`sched_bore = 0`** by default (with `sched_bore_exempt_kswapd = 1` and runtime toggle retained) after balanced ABBA `t2,t4` validation at `55/45 + 20ms` confirmed lower `T4` stutter and higher `T4` score with BORE disabled.
- **Balanced `5 GiB` zRAM & Async Reclaim Runway (`drivers/block/zram/zram_drv.c`, `mm/page_alloc.c`, `mm/vmscan.c`):**
  - Raised `zram0` floor from `4 GiB` to **`5 GiB`** LZ4 on `>= 5 GiB` RAM devices (`4 GiB` variants untouched), paired with `DEFAULT_WATERMARK_SCALE_FACTOR = 200` (`~112 MiB` `kswapd` async runway with lean `~31 MiB` `WMARK_LOW`), `vm_swappiness = 100`, and `lru_gen_min_ttl_ms = 2000` to eliminate `low_watermark_and_swap` `lmkd` background kills under heavy multitasking without excessive physical `zsmalloc` pinning.
- **CI Guards & Preserved `v1.0.7` Baseline (`.github/workflows/build-kernel.yml`):**
  - Updated CI source assertions for `5ULL << 30` `zram0`, `20000 : 30000` Silver down-rate, `vm_swappiness = 100`, `DEFAULT_WATERMARK_SCALE_FACTOR 200`, `lru_gen_min_ttl_ms = 2000`, `sched_bore = 0` (`exempt_kswapd = 1`), and `55/45` WALT margins (`1861/2275`).
  - Kept all `v1.0.7` stability, deep-sleep, GPU/GMU, banking hardening, and cross-ROM `dtbo` protections intact (`alloc_uclamp_sched_group` child fix, proactive `order-3` compaction cursors & `WMARK_HIGH` yield, bounded `zs_shrinker_scan`, `CONFIG_VMAP_STACK=y`, `qcom,no-nap`, `AWAKE_BIT` clear, `smb1398` resume guard, and dual-flavor `BakaSU`/`Vanilla` packaging).

## [v1.0.7] - 2026-12-04
### Fixed
- **Task-Group Uclamp Child Initialization (`kernel/sched/core.c`):**
  - Fixed `alloc_uclamp_sched_group()` inheriting `parent->uclamp[UCLAMP_MIN]` (`1024`) onto newly created child cgroups while `uclamp_req[UCLAMP_MIN]` stayed `0` (printing `0.00` in `/dev/cpuctl/*/cpu.uclamp.min` while silently returning `1024` inside `uclamp_tg_restrict()` for any unwritten cgroup once `sched_uclamp_used` activates). New child cgroups now initialize `tg->uclamp[clamp_id]` to `min(uclamp_req, parent->uclamp)`.
- **Proactive Compaction Cursor Persistence & `kswapd` Yield (`mm/compaction.c`):**
  - Saved `cc->migrate_pfn` and `cc->free_pfn` back to `zone->compact_cached_migrate_pfn[0]` and `zone->compact_cached_free_pfn` on budgeted proactive compaction exits before `release_freepages()`, preventing repeated tail-PFN scans across `2000 ms` intervals.
  - Required `WMARK_HIGH` before launching optional proactive compaction and aborted mid-run at the `WMARK_LOW`/`WMARK_HIGH` midpoint, while preserving exponential backoff (`2000 -> 32000 ms`) across reactive `kcompactd` wakeups.
- **Bounded `zsmalloc` Shrinker (`mm/zsmalloc.c`):**
  - Bounded `zs_shrinker_scan()` with `sc->nr_to_scan` via `__zs_compact_pool(pool, nr_to_scan)` and lockless `zs_can_compact()` pre-checks instead of running an unbounded full-pool `zs_compact()` across all size classes under `kswapd` or direct reclaim. Unbounded manual compaction via `zs_compact(pool)` is preserved.
- **Stock GMU Adreno 618 `qcom,no-nap` Restoration (`arch/arm64/boot/dts/qcom/atoll.dtsi`):**
  - Removed `/delete-property/ qcom,no-nap;` from `&msm_gpu` so GMU-managed Adreno 618 inherits Qualcomm's stock `qcom,no-nap;` from `sdmmagpie-gpu.dtsi` (`kgsl_pwrctrl_clk()` is already a no-op under GMU; hardware IFPC handles inter-frame collapse), restoring immediate `kgsl_pwrscale_update()` and avoiding pointless `ACTIVE <-> NAP` state churn.

### Changed
- **Virtually Mapped Kernel Stacks (`miatoll_defconfig`):**
  - Re-enabled `CONFIG_VMAP_STACK=y` (`HAVE_ARCH_VMAP_STACK=y`, `KASAN=n`) so thread fork stacks use guard-paged `vmalloc` order-0 pages instead of physically contiguous `order-2` (`16 KiB`) unmovable allocations, reducing unmovable fallback fragmentation into `MIGRATE_MOVABLE` `order-3` pageblocks.
- **Watermark Hysteresis & MGLRU Protection Calibration (`mm/page_alloc.c`, `mm/vmscan.c`):**
  - Calibrated `DEFAULT_WATERMARK_SCALE_FACTOR` from `200` to **`150`** (`~84 MiB` async `kswapd` band / `~114 MiB` `WMARK_HIGH` on `5.6 GiB` RAM) so `WMARK_HIGH` remains reachable under sustained `zRAM` residency instead of keeping `kswapd` continuously awake.
  - Tuned MGLRU `lru_gen_min_ttl_ms` from `2000` ms to **`1000`** ms (matching upstream Android MGLRU defaults) to react smoothly to rapid burst allocations before hitting direct-reclaim stalls.
- **CI Guards & Preserved Baseline (`.github/workflows/build-kernel.yml`):**
  - Added config and source assertions for `CONFIG_VMAP_STACK`, child uclamp initialization, proactive compaction cursor/watermark guards, bounded `zs_shrinker_scan`, `DEFAULT_WATERMARK_SCALE_FACTOR 150`, `lru_gen_min_ttl_ms 1000`, and `qcom,no-nap` preservation.
  - Kept `v1.0.6` cross-ROM dual-flavor `BakaSU`/`Vanilla` packaging + untouched ROM `dtbo`, and `v1.0.5` Harmony baseline (`4 GiB` `zram0`, `vm_swappiness = 80`, `order-3` proactive compaction, Silver `8000` µs down-rate, `95/85` WALT migration, `sched_util_clamp_min_rt_default = 384`, `AWAKE_BIT` clear) intact.

## [v1.0.6] - 2026-12-02
### Added
- **Dual-Flavor Builds & CI Matrix (`BakaSU` & `Vanilla`):**
  - Added `vendor/xiaomi/flow_vanilla.config` fragment and `FLOW_FLAVOR=Vanilla` (`Non-KSU` — disables `CONFIG_KSU`, `CONFIG_KSU_SUSFS`, and `CONFIG_NOMOUNT`) alongside the default `BakaSU` flavor, allowing clean Magisk or unrooted installs across AOSP ROMs.
  - Updated `.github/workflows/build-kernel.yml` with a parallel `BakaSU` / `Vanilla` matrix, flavor-specific config/symbol verification, and a unified `release` job.
- **Expanded AOSP 14–17 Compatibility (`miatoll_defconfig`):**
  - Enabled `CONFIG_RD_XZ=y` and `CONFIG_RD_LZO=y` ramdisk decompressors, `CONFIG_F2FS_FS_COMPRESSION=y` (`LZO` / `LZ4` / `ZSTD`), `CONFIG_CRYPTO_ZSTD=y`, and `CONFIG_ZRAM_WRITEBACK=y` while keeping the A/B-validated LZ4 default intact.

### Fixed / Changed
- **Non-Destructive ROM `dtbo` Preservation (`build.sh`, `AnyKernel3/anykernel.sh`):**
  - Stopped packaging and overwriting the ROM's `dtbo` partition by default (100% of Flow-X DTS changes remain in base `cust-atoll-ab.dtb`), preserving ROM-specific thermal, charging, panel, and `fstab` DTBO updates (e.g., Infinity-X 4.2+). Still compiles `dtbo.img` to validate DTS builds (`PACK_DTBO=1` opt-in retained).
- **AnyKernel3 Cross-ROM Hardening:**
  - Switched `BLOCK=/dev/block/sde51` to `BLOCK=boot`, relaxed `supported.versions` to avoid recovery `/system` prop aborts, added `curtana_in_rf`, switched kernel packaging to compressed `Image.gz`, updated appended `kernel_dtb` explicitly on boot header v0/v1 ROMs, checked pre-flash backup exit codes accurately, and added a Magisk dual-root bootloop guard before flashing the `BakaSU` flavor.
- **Preserved v1.0.5 Baseline:**
  - Kept all v1.0.5 Harmony MM/CPU/GPU/Deep-Sleep tunings (`4 GiB zram0`, `vm_swappiness=80`, `order-3` proactive compaction, Silver `8000` µs down-rate, `AWAKE_BIT` clear) untouched.

## [v1.0.5] - 2026-11-29
### Fixed
- **Proactive Compaction Pageblock Mismatch (`mm/compaction.c`):**
  - Restored `PROACTIVE_COMPACT_ORDER` to `pageblock_order` (`order-3` / `32 KiB` on non-HUGETLB Android ARM64) instead of `4` (`64 KiB`), fixing wasted `kcompactd` scans across `32 KiB` pageblocks that inflated `compact_stall` and left `Buddy order-3` movable blocks starved after long uptimes.

### Changed
- **Harmony MM & CPU Efficiency Tuning (A/B Validated):**
  - Calibrated `zram0` floor from `6 GiB` to **`4 GiB`** (`drivers/block/zram/zram_drv.c`, `>= 5 GiB` RAM devices; `4 GiB` variants untouched) to eliminate the `>= 3.5 GiB` zRAM physical RAM pinning / fragmentation stall cliff and pair cleanly with Flow Engine `ro.lmk.swap_free_low_percentage = 15`.
  - Tuned MGLRU default `vm_swappiness` from `100` to **`80`** (`mm/vmscan.c`, runtime tunable `0..200` preserved) after balanced ABBA A/B multitasking tests confirmed consistent low launch latency and lower PSI I/O without inducing the direct-reclaim stalls seen at `60`.
  - Tuned Silver (`policy0`) `schedutil` `down_rate_limit_us` from `20000` to **`8000` µs** (`kernel/sched/cpufreq_schedutil.c`) while leaving Gold (`30000` µs) and `sched_util_clamp_min_rt_default = 384` untouched — nearly halving idle `1804 MHz` residency (`42.5% -> 24.0%`), reducing active scroll power draw, and keeping UI jank lowest with zero Gold risk.
- **CI Guards (`.github/workflows/build-kernel.yml`):**
  - Added source assertions locking `PROACTIVE_COMPACT_ORDER=pageblock_order`, `4 GiB` `zram0` floor, `vm_swappiness=80`, and Silver `8000` µs `down_rate_limit_us`.

## [v1.0.4] - 2026-11-28
### Fixed
- **Deep Sleep `s2idle` ADSP Non-Wakeup Sensor Wake Storm (`kernel/power/suspend.c`):**
  - Restored `qcom_smem_state_update_bits(smem_state, AWAKE_BIT, 0)` before `enter_state()` (guarded with `!IS_ERR_OR_NULL(smem_state)` on both suspend entry and resume exit), aligning with Qualcomm KBA-180725024109 and `LineageOS sm6250`.
  - Fixes an inherited upstream merge mistake where `AWAKE_BIT` remained permanently asserted `1`, causing ADSP/SEE to keep streaming non-wakeup sensors (`lsm6ds3c` accelerometer/gyroscope at `~10.5 Hz`) over `IRQ 500 (glink-native)` during `s2idle` and collapsing deep sleep from `~95%` down to `23–31%`.
- **CI Guard (`.github/workflows/build-kernel.yml`):**
  - Added config assertion for `CONFIG_QCOM_SMP2P_SLEEPSTATE=y` and source guard ensuring `AWAKE_BIT` clear remains active in `kernel/power/suspend.c`.

## [v1.0.3] - 2026-11-28
### Fixed
- **Adreno 618 GPU Power & Idle Residency (`governor_msm_adreno_tz.c`, `atoll.dtsi`):**
  - Fixed the `msm-adreno-tz` `MIN_BUSY` idle-latch bug in `tz_get_target_freq()` so ultra-light `<2%` (`<1 ms` busy across `>=50 ms`) screen-on periods cleanly reset TZ DCVS and drop back to `267 MHz` while leaving scrolling and heavy 3D loads untouched.
  - Deleted `qcom,no-nap` from `&msm_gpu` in `atoll.dtsi` (`force_no_nap=0` at boot) so KGSL enters `NAP` power collapse cleanly between light frames.
  - Lowered `750 MHz` (`TURBO`) default `qcom,bus-freq` from `12` (`DDR 2133 MHz`) to `11` (`DDR 1804 MHz`) while preserving `qcom,bus-max = <12>` so `gpubw_mon` unlocks `DDR 2133 MHz` strictly on demand under heavy gaming bandwidth demand.
- **Deep Sleep `s2idle` Charge-Pump Resume Loop (`smb1398-charger.c`):**
  - Tracked deferred `in_suspend` votes via `resume_rerun_needed` and guarded `smb1398_resume()` and `power_supply_changed(div2_cp_master_psy)` so `charge_pump_master` no longer spams vote reruns and `power_supply` uevents on brief `s2idle` wakeups when no USB charger or switcher is active.
- **Banking & Allocator Security Restoration (`miatoll_defconfig`):**
  - Restored `CONFIG_AUDITSYSCALL=y`, `CONFIG_SLAB_FREELIST_HARDENED=y`, `CONFIG_SLAB_FREELIST_RANDOM=y`, `CONFIG_HARDENED_USERCOPY=y`, `CONFIG_HARDEN_BRANCH_PREDICTOR=y`, `CONFIG_BUG_ON_DATA_CORRUPTION=y` (selecting `DEBUG_LIST`), and `CONFIG_DEBUG_KERNEL=y` while keeping `CONFIG_ARM64_LSE_ATOMICS=y` active.

### Changed
- **Scheduler Defaults (`kernel/sched/fair.c`, `kernel/sched/autogroup.c`):**
  - Set `sched_bore = 0` (`CONFIG_SCHED_BORE=y` retained for runtime toggle), `sysctl_sched_autogroup_enabled = 0`, and WALT migration thresholds to **`95% / 85%`** (`1077 / 1204`) after A/B benchmarks showed higher multi-core throughput and lower Gold/idle residency with zero UI scroll regression (keeping `sched_util_clamp_min_rt_default = 384` intact).

## [v1.0.2] - 2026-11-27
### Changed
- **Scheduler (`BORE 5.1.0`)**: Exempt `PF_KSWAPD` (`kswapd0`) from BORE burst penalty (`update_burst_score()`, `enqueue_task_fair()`, and `set_load_weight()`) so background page reclaim retains its configured scheduling priority instead of being pushed down to `nice +19`.
- **Runtime A/B Toggle**: Added `/proc/sys/kernel/sched_bore_exempt_kswapd` (`0/1`, default `1`) to allow same-boot A/B validation of `kswapd` BORE exemption.

## [v1.0.1] - 2026-11-27
### Fixed
- **Order-4 Proactive Compaction (`mm/compaction.c`):** Fixed `PROACTIVE_COMPACT_ORDER` from `pageblock_order` (`order-10` / `4 MiB` on 4K ARM64) down to **`4`** (`64 KiB`), with `sysctl_compaction_proactiveness = 25`, `COMPACT_PROACTIVE_BASE_MS = 2000U`, and scan budgets `4096 / 16384`. Keeps Buddy `order-3` (`32 KiB`) free blocks available during fast-scrolling and Quickstep Recents transitions without wasting `kcompactd` cycles chasing unreachable `4 MiB` blocks.

### Preserved (Validated on Live Telemetry)
- Kept **`sched_util_clamp_min_rt_default = 384`**, **`watermark_scale_factor = 200`**, and **`vm_swappiness = 100`** untouched after live A/B/C testing confirmed lowering them regressed `SurfaceFlinger`/Launcher smoothness and triggered direct reclaim stalls.
- Kept all `v1.0.0` winners (`ARMv8.2 LSE`, `BORE 5.1.0`, `6 GiB zram0`, `MGLRU`, `Adreno 618 750 MHz + DDR 2133 MHz`).

## [v1.0.0] - 2026-11-25
### Added & Locked (All Verified Winners from Stages 1–4)
- **Stage 1 (Arch & Stripping):** Hardware ARMv8.2 LSE atomics (`CONFIG_ARM64_LSE_ATOMICS=y`, ThinLTO-safe `DISABLE_LTO` on `atomic_ll_sc.o`) + hotpath overhead stripping (`AUDITSYSCALL=n`, `HARDEN_BRANCH_PREDICTOR=n`, `SLAB_FREELIST_HARDENED=n`, `SLAB_FREELIST_RANDOM=n`, `HARDENED_USERCOPY=n`, `BUG_ON_DATA_CORRUPTION=n`, `DEBUG_LIST=n`, `DEBUG_KERNEL=n`) while retaining `AUDIT=y`, `FTRACE=y`, and `BPF_EVENTS=y`.
- **Stage 2 (Scheduler & Hardware Telemetry):** Fixed `BORE 5.1.0` scheduler (`CONFIG_SCHED_BORE=y`, 5 port fixes, runtime `0/1` toggle via `/proc/sys/kernel/sched_bore`) + persistent read-only `/sys/class/kgsl/kgsl-3d0/flowx_arc` sysfs attribute.
- **Stage 3 (Memory & Multitasking Architecture):** Pure-kernel `6 GiB` LZ4 `zram0` floor (`>= 5 GiB` RAM), unlocked MGLRU `vm_swappiness = 100` (`0..200`), `lru_gen/min_ttl_ms = 2000`, `watermark_scale_factor = 200` (`~112 MiB` async `kswapd` runway with lean `~31 MiB` `WMARK_LOW`), faster budgeted proactive compaction (`base 1000ms`, `8192/32768` scan budget, `proactiveness = 40`), and `vfs_cache_pressure = 60`.
- **Stage 4 (GPU & DDR 2133 MHz):** Locked stock-safe `750 MHz` Adreno 618 clock + unlocked **`DDR 2133 MHz` (`bus-max = 12`, `8137 MiB/s`)** on `750 / 650 MHz` (`speed-bin 159`).

### Changed / Removed
- Pruned silicon/GMU-rejected `800 / 825 MHz` GPU overclock from `qcom,gpu-pwrlevels-5` (`bin 159`) after live hardware probe confirmed GMU/GX faults at `>= 800 MHz`.
- Removed temporary `/sys/class/kgsl/kgsl-3d0/flowx_oc_unlock` safe-boot probe gate from `drivers/gpu/msm/kgsl_pwrctrl.c` while keeping `flowx_arc` intact.
- Synced `AnyKernel3/banner`, `AnyKernel3/anykernel.sh`, `README.md`, and `CONFIG_LOCALVERSION` to **`-Flow-X-v1.0.0`**.

## [v0.5.1-s4] - 2026-11-25
### Fixed / Changed
- **Stage 4 Safe-Boot Probe (`800 MHz` `TURBO` + `DDR 2133 MHz` + Anti-Bootloop Gate):**
  - Dropped `825 MHz` (`TURBO_L1`, `gfx.lvl 416` > `mx.lvl 384`) and duplicate `750 MHz` (`384` VLVL) after `v0.5.0-s4` white-screen lockscreen reset; aligned `qcom,gpu-pwrlevels-5` (`speed-bin 159`) cleanly to Qualcomm's 7-level `qcom,gpu-pwrlevels-2` layout (`800 / 650 / 565 / 430 / 355 / 267 / XO`, matching `/vendor/etc/powerhint.json` `0..5` indices) with **`DDR 2133 MHz` (`bus-max=12`, `8137 MiB/s`)** unlocked on `800 / 650 MHz`.
  - Added `/sys/class/kgsl/kgsl-3d0/flowx_oc_unlock` (`0` = Safe-Boot cap at `pwrlevel 1 = 650 MHz` in `_adjust_pwrlevel()`, immune to PowerHAL `max_pwrlevel=0` overrides; `1` = unlock `800 MHz` at runtime for stress testing).
- Bumped `CONFIG_LOCALVERSION` to `-Flow-X-v0.5.1-s4`.

## [v0.5.0-s4] - 2026-11-25
### Added
- **Stage 4 (Adreno 618 GPU Overclock + DDR 2133 MHz Unlock):**
  - **Adreno 618 `800 / 825 MHz` (`arch/arm64/boot/dts/qcom/atoll.dtsi`):** Unlocked `825 MHz` (`TURBO_L1`, RPMh ARC `gfx.lvl = 416` verified via `flowx_arc`) and `800 MHz` (`TURBO`, `gfx.lvl = 384`) in `qcom,gpu-pwrlevels-5` (`speed-bin 159`), while retaining the stock `750 MHz` step for smooth thermal/devfreq step-down and single-boot `750 / 800 / 825 MHz` A/B/C testing. Updated `qcom,initial-pwrlevel = <7>` (`267 MHz`) and `qcom,ca-target-pwrlevel = <6>` (`355 MHz`) for the 9-level table (`8 active + XO <= pri_rail->num = 9`), keeping `atoll-thermal.dtsi` relative cooling floor indices (`650 / 565 / 430 MHz`) intact.
  - **DDR `2133 MHz` (`bus-max=12`, `8137 MiB/s`) Unlock:** Raised `qcom,bus-freq = <12>` and `qcom,bus-max = <12>` on `825 / 800 / 750 MHz` levels (and `bus-max = <12>` on `650 MHz`), lifting the stock `1804 MHz` (`6881 MiB/s`) GPU memory bandwidth ceiling.
- Bumped `CONFIG_LOCALVERSION` to `-Flow-X-v0.5.0-s4`.

## [v0.4.0-s3] - 2026-11-25
### Added
- **Stage 3 (Memory & Multitasking Architecture):**
  - **6 GiB `zram0` floor (`drivers/block/zram/zram_drv.c`):** Raised pure-kernel `zram0` `disksize_store` floor from `4 GiB` to `6 GiB` on `>= 5 GiB` RAM `miatoll` devices (zero physical RAM consumed until swapped; eliminates `>86%` zRAM saturation & early `lmkd` swap-low kills while leaving `4 GiB` devices untouched).
  - **Unlocked MGLRU `vm_swappiness = 100` (`mm/vmscan.c`, `kernel/sysctl.c`):** Raised `vm_swappiness` default from `60` to `100` and lifted `MAX_VM_SWAPPINESS` clamp from `60` to `200`, allowing vendor post-boot (`100`) and full `0..200` runtime MGLRU A/B tuning while protecting active `.odex`/`.so` file pages from excessive refaults.
  - **MGLRU working-set TTL (`mm/vmscan.c`):** Increased `lru_gen_min_ttl_ms` default from `1000` to `2000` ms (with `sc->priority <= DEF_PRIORITY - 3` burst bypass preserved and runtime-tunable via `/sys/kernel/mm/lru_gen/min_ttl_ms`).
  - **Deeper async `kswapd` runway (`mm/page_alloc.c`):** Raised default `watermark_scale_factor` to `200` (`~112 MB` `LOW..HIGH` runway), intercepted only vendor post-boot's disable write (`< 10`) while allowing `10..1000` runtime A/B writes, and tightened `WMARK_LOW` formula (`min + low * 5/10 + min >> 4`, `~31 MB`) so `lmkd` does not kill early.
  - **Faster budgeted proactive compaction (`mm/compaction.c`):** Set `COMPACT_PROACTIVE_BASE_MS = 1000` ms (`1s..32s` backoff), doubled scan budgets (`8192` migrate / `32768` free pages), and raised `sysctl_compaction_proactiveness = 40` while keeping `PROACTIVE_COMPACT_ORDER = pageblock_order`, `GFP_HIGHUSER_MOVABLE`, zero `psi_memstall`, and freezable Deep Sleep behavior intact.
  - **Hot VFS cache retention (`fs/dcache.c`):** Lowered default `sysctl_vfs_cache_pressure` from `100` to `60`.
- Bumped `CONFIG_LOCALVERSION` to `-Flow-X-v0.4.0-s3`.

## [v0.3.0-s2] - 2026-11-25
### Added
- **Stage 2 (BORE 5.1.0 Scheduler + Persistent `flowx_arc` Sysfs):**
  - Enabled **`CONFIG_SCHED_BORE=y`** (BORE 5.1.0) with all 5 port bug fixes and clean runtime toggle support via `/proc/sys/kernel/sched_bore` (`0` = stock CFS weight behavior, `1` = BORE active):
    - Moved misplaced `DEQUEUE_SLEEP` `restart_burst()` hook out of `enqueue_task_fair()` into `dequeue_task_fair()`.
    - Added `idle_policy()` guard in `update_burst_score()` and runtime weight restoration when `sched_bore == 0`.
    - Preserved `burst_score` in `set_load_weight()` and applied inherited child burst score/weight in `sched_post_fork_bore()`.
    - Clamped `rq->misfit_task_load >= 1` in `update_misfit_status()` so heavy tasks on Silver cores cannot stall WALT/EAS upmigration under BORE + 8ms PELT.
    - Enabled runtime `0/1` range (`.extra1 = &zero`) for `sched_bore` sysctl.
  - Exposed persistent read-only `/sys/class/kgsl/kgsl-3d0/flowx_arc` sysfs attribute (`flowx_arc_read`) showing RPMh cmd-db `gfx.lvl`, `cx.lvl`, and `mx.lvl` VLVL tables cleanly without `dmesg` ring-buffer wrap loss.
- Bumped `CONFIG_LOCALVERSION` to `-Flow-X-v0.3.0-s2`.

## [v0.2.0-s1] - 2026-11-25
### Added
- **Stage 1 (Arch & Stripping):**
  - Enabled hardware ARMv8.1/8.2 LSE atomic instructions (`CONFIG_ARM64_LSE_ATOMICS=y`) with `CFLAGS_atomic_ll_sc.o += $(DISABLE_LTO)` for safe ThinLTO out-of-line `__ll_sc_*` ABI handling.
  - Added read-only `flowx_arc` boot probe in `drivers/gpu/msm/kgsl_gmu.c` (`rpmh_arc_cmds`) to inspect exact `gfx.lvl`, `cx.lvl`, and `mx.lvl` RPMh cmd-db VLVL corners in `dmesg`.
  - Added Flow X Stage 1 config guardrails in `.github/workflows/build-kernel.yml`.

### Changed
- Stripped hot-path syscall/allocator/debug overhead for sustained hot-path throughput while preserving `CONFIG_AUDIT=y` (SELinux AVC), `CONFIG_FTRACE=y`, and `CONFIG_BPF_EVENTS=y`:
  - `# CONFIG_AUDITSYSCALL is not set`
  - `# CONFIG_HARDEN_BRANCH_PREDICTOR is not set` (also disables Spectre BHB mitigation)
  - `# CONFIG_SLAB_FREELIST_RANDOM is not set` & `# CONFIG_SLAB_FREELIST_HARDENED is not set`
  - `# CONFIG_HARDENED_USERCOPY is not set`
  - `# CONFIG_BUG_ON_DATA_CORRUPTION is not set` & `# CONFIG_DEBUG_LIST is not set`
  - `# CONFIG_DEBUG_KERNEL is not set`
- Bumped `CONFIG_LOCALVERSION` to `-Flow-X-v0.2.0-s1`.

## [v0.1.0] - 2026-11-25
### Added
- Bootstrapped **Flow X** as a standalone repository (`bagaasadit/Flow-X`).
- Rebranded kernel UTS (`-Flow-X-v0.1.0`), AnyKernel3 banner/installer/backup paths (`/sdcard/backup_*_pre_flowx.img`), `build.sh` output zip (`Flow-X-*.zip`), and `Flow X CI` (`workflow_dispatch` only).
- Relaxed CI scheduler config guardrails for `CONFIG_SCHED_BORE` and `CONFIG_SCHED_CASS` so Flow X can enable and validate them cleanly.
