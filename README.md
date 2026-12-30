# LineageOS 15.1 for NVIDIA Tegra 4i (`s9321` / Wiko Highway 4G)

**Unofficial LineageOS 15.1 (Android 8.1.0 Oreo) for the Wiko Highway 4G (`s9321` / board `ceres`, NVIDIA Tegra 4i `T148` / `SL460N`) running on Linux `3.4.65-twistlickdip`.**

This repository is the central hub and release archive for running modern **Android 8.1.0 Oreo** on NVIDIA Tegra 4i — preserving 1080x1920 @ 60 Hz 3D/HWC graphics, 1080p HW video decode/encode, 16 MP / 8 MP Camera ISP (stills + 1080p HW video), MAX98090 audio + WhatsApp/VoIP calls, Vibration/Haptics, Wi-Fi, Bluetooth, GPS, Icera i500 LTE modem/RIL, Dialer, WebView `100.0.4896.127`, microG signature spoofing, and custom gesture/power features using untouched KitKat vendor blobs via `LD_SHIM_LIBS` and targeted Linux `3.4.65` kernel backports.

---

## Latest Release

- **Download:** [lineage-15.1-20261230-UNOFFICIAL-s9321](https://github.com/momochisoundpost/lineage-15.1-s9321/releases/tag/lineage-15.1-20261230-UNOFFICIAL-s9321)

| File | Size | SHA-256 |
|---|---|---|
| `lineage-15.1-20261230-UNOFFICIAL-s9321.zip` | 326.85 MiB (`342,725,334` B) | `c3a2733ce3909dea015bedbf0d6a53dcf05e8d6a92f3e4871d9b4f4eb6457cca` |
| `boot.img` | 5.38 MiB (`5,638,144` B) | `d87d9a4b5be1792ead9eee27be3de17b32c4849ea1020b7780c80ee07461b15d` |
| `SHA256SUMS.txt` | — | Release checksums |

---

## Key Engineering Highlights (`3.4.65-twistlickdip` + Android 8.1.0 Oreo)

1. **Linux `3.4.65-twistlickdip` Oreo Kernel Backports:**
   - `CONFIG_SECCOMP` + `CONFIG_SECCOMP_FILTER` (`TSYNC` + ARM `SIGSYS` ABI fix)
   - `__NR_getrandom` (`384` on ARM32) and `CONFIG_ARCH_MMAP_RND_BITS` (`/proc/sys/vm/mmap_rnd_bits`)
   - 3-node Android Binder (`/dev/binder`, `/dev/hwbinder`, `/dev/vndbinder`), `BINDER_TYPE_FDA` FD-leak fix, and dead `node->proc->context` NULL-deref fix
   - SELinux v30 `POLICYDB_VERSION_XPERMS_IOCTL` wire format + Dirty COW (`CVE-2016-5195`) fix
   - `CONFIG_NETFILTER_XT_MATCH_QTAGUID=y` (`/proc/net/xt_qtaguid`)
   - Toggleable no-permanent-wakelock doze-mode Double-Tap-to-Wake (`dt2w_enable`) on Synaptics DSX I2C (`1-0039`)
2. **Graphics, Display & Performance (60 FPS HWC2On1Adapter):**
   - `composer@2.1` (`HWC2On1Adapter`) + 32-bit passthrough `allocator@2.0` + `Gralloc0Mapper` Tegra `NvNativeHandle` owner reset (eliminates `nvmap` `BAD_BUFFER` crashes)
   - `persist.tegra.composite.policy=composite-always` + `1ms/1ms` DispSync offsets (cuts HWC1 prepare time by 210x)
   - `interactive` governor, `tegra_cpuquiet`, `noop` I/O + 512 KB read-ahead, and `nvpowerhal` `POWER_HINT_LAUNCH` / `POWER_HINT_INTERACTION` boosting
3. **Untouched KitKat Vendor Blobs via `LD_SHIM_LIBS`:**
   - Zero `patchelf` modifications; Oreo-updated shims (`libshim_{hwc,gralloc,nvwinsys,omx,icu51,camera,ril,gps}.so`) bridge all vendor HALs cleanly.
   - Audio VoIP fix: disables KitKat ULP AVP offload (`ulp=0` + `avp_audio_set_ulp` shim) and sets `/dev/ttySHM2` permissions so WhatsApp/VoIP calls work with zero `audio@2.0-service` crashes.
4. **Internet-First & UX Features:**
   - **WebView `100.0.4896.127`** (newest GLES 2.0-compatible ARM32 Chromium WebView on Tegra 4i)
   - **202 modern root CA certificates** (`system/ca-certificates`)
   - **microG Signature Spoofing** (`FAKE_PACKAGE_SIGNATURE` permission built in)
   - **Noto Color Emoji v2.047** (`NotoColorEmoji.ttf`)
   - **Capacitive Keys & Virtual NavBar:** Menu short-press = Recents, long-press = Menu, plus toggleable on-screen navigation bar in **Settings → System → Buttons**
   - **Gestures:** Toggleable **Tap to Wake (DT2W)**, Status Bar & Lockscreen **Double-Tap to Sleep (DT2S)**, **Volume-Up Wake**, and **MIUI-style Bottom-2/3 Three-Finger Swipe-Down Screenshot** (with `InputDispatcher::pilferMonitorPointers` touch cancellation so apps underneath never scroll or click)
   - **PowerPlanSettings:** NVIDIA Shield-style **Power Plan** (Performance / Balanced / Battery / Custom) integrated in **Settings → Battery**
5. **Opt-In Tegra 4i/4 GLES 3.0 Wrapper ([`tegra4i_gles3_wrap`](https://github.com/momochisoundpost/tegra4i_gles3_wrap)) & Gaming Mode (`GamingModeSettings` + `GameBoostService`):**
   - **Per-App Driver Selector:** Ships zero-`TEXTREL` C99 EGL/GLES wrapper libraries (`libEGL_t4i.so`, `libGLESv2_t4i.so`, `libGLESv1_CM_t4i.so`) in `/vendor/lib/egl/` with native passthrough by default (stock Tegra blobs & `egl.cfg` untouched) and opt-in GLES 3.0 translation + ETC2 software decode per app via **Settings → Display → Gaming Mode**.
   - **Per-App Resolution Scaling (`540p` / `720p` / `1080p`):** Portrait/landscape-aware surface downscaling (`SCALE_TO_WINDOW` + FBO-0 `glViewport`/`glScissor` scaling) to relieve Tegra 4i fillrate bottlenecks while keeping full-screen centered rendering.
   - **Built-In Game Presets:** Ships `/system/etc/tegra_gles3.conf` (layered with user overrides in `/data/misc/t4i_gaming/tegra_gles3.conf`) with verified presets for **Free Fire** (`720p`, `gles3`), **Mobile Legends**, and **Minecraft PE** (`540p`).
   - **Auto Game Boost (`GameBoostService`):** Event-driven (`IProcessObserver`, `0.0%` idle CPU, `0` wakelocks) background RAM trim, elevated game process priority, `nvpowerhal` Max Performance profile, and multi-process **Auto-DND** — automatically triggered for games detected via Android `CATEGORY_GAME`/`FLAG_IS_GAME` (or explicitly registered), with per-app `game = off` override and instant restore on exit.

---

## Hardware Status

| Subsystem | Status | Details |
|---|---|---|
| Display / 3D GPU / HWC | **Working (60 Hz)** | `composer@2.1` (`HWC2On1Adapter`), `composite-always`, `1ms/1ms` DispSync |
| HW Video Decode & Encode | **Working (1080p)** | `OMX.Nvidia.h264.{decode,encoder}` (NvMMLite / MSENC) |
| Camera & Flash/Torch | **Working (16 MP / 8 MP)** | `camera.provider@2.4` — still JPEG capture + 1080p HW H.264/AAC video recording |
| Audio & WhatsApp / VoIP | **Working** | MAX98090 (`audio@2.0`), FAST output, mic & voice-call VoIP verified |
| Vibration / Haptics | **Working** | `vibrator@1.0` (`vibrator.tegra` on `max77660-vibrator`) |
| Wi-Fi & Signal Reporting | **Working** | BCM43341 (`wifi@1.0`), `wificond` Linux 3.4 MAC & 16-bit bitrate fallbacks |
| Bluetooth | **Working** | `bluetooth@1.0` + `libbt-vendor`, auto-enables cleanly on cold boot |
| GPS | **Working** | Broadcom BCM4752 (`gnss@1.0` + `glgps_nvidiaTegra2android`) |
| Dialer & Cellular / RIL | **Working** | Icera i500 BBC (`libril` v9 legacy compat), AOSP Dialer + `*#06#` IMEI verified |
| WebView & TLS | **Working** | Chromium WebView `100.0.4896.127` (GLES 2.0), 202 updated root CAs |
| Gestures & Input | **Working** | DT2W (doze-mode, toggleable), DT2S, Volume-Up wake, MIUI-style 3-finger screenshot, Menu→Recents & Virtual NavBar |
| Power Plan & ZRAM | **Working** | `PowerPlanSettings` (`nvpowerhal`), 768 MB LZO ZRAM swap |
| Gaming Mode & GLES 3.0 Wrapper | **Working (Opt-In)** | `tegra4i_gles3_wrap` (`540p`/`720p`/`1080p` scaling, Free Fire / Mobile Legends / Minecraft PE presets) + `GamingModeSettings` & `GameBoostService` (RAM trim, Max Perf, Auto-DND) |
| microG & Emojis | **Working** | Built-in `FAKE_PACKAGE_SIGNATURE` spoofing, `NotoColorEmoji` v2.047 |
| SELinux | **Permissive (Known Status)** | Currently boots in `Permissive` mode; `Enforcing` policy rules are planned for a follow-up release |

---

## Source Repositories (`lineage-15.1`)

All 4 device/kernel/vendor/HAL repositories live on the **`lineage-15.1`** branch (`main` remains the untouched LineageOS 13.0 / Android 6.0.1 baseline):

| Repository | Branch | Description |
|---|---|---|
| [lineage-15.1-s9321](https://github.com/momochisoundpost/lineage-15.1-s9321) | `main` | Central hub, TWRP-flashable releases, and checksums |
| [android_kernel_wiko_s9321](https://github.com/momochisoundpost/android_kernel_wiko_s9321/tree/lineage-15.1) | `lineage-15.1` | Linux `3.4.65-twistlickdip` kernel with Oreo backports & DT2W |
| [android_device_wiko_s9321](https://github.com/momochisoundpost/android_device_wiko_s9321/tree/lineage-15.1) | `lineage-15.1` | Device tree, HIDL manifests, `LD_SHIM_LIBS` shims, `tegra4i_gles3_wrap`, `GamingModeSettings`, `PowerPlanSettings`, tuning |
| [proprietary_vendor_wiko_s9321](https://github.com/momochisoundpost/proprietary_vendor_wiko_s9321/tree/lineage-15.1) | `lineage-15.1` | Unmodified proprietary vendor blobs (`s9321` / `ceres`) |
| [android_hardware_nvidia_power](https://github.com/momochisoundpost/android_hardware_nvidia_power/tree/lineage-15.1) | `lineage-15.1` | Tegra 4i Power HAL (`power@1.0`, launch/interaction/GPU boost, PowerPlan, DT2W) |
| [s9321-los151-patches](https://github.com/momochisoundpost/s9321-los151-patches) | `main` | 34 AOSP/LineageOS patches across 15 repos, local manifest, and Docker build setup |
| [tegra4i_gles3_wrap](https://github.com/momochisoundpost/tegra4i_gles3_wrap) | `main` | Standalone pure-C99, 0-`TEXTREL` opt-in GLES 2.0 → 3.0 wrapper, driver bugfix layer, and per-app resolution scaler for NVIDIA Tegra 4i (`T148`) & Tegra 4 (`T114`) |

---

## Installation (TWRP)

> **CRITICAL WARNING:** **NEVER wipe, format, or overwrite the `MDM` partition (`mmcblk0p8`).** It holds your device's modem calibration/NVRAM. This flashable zip only writes `/system` (`APP`) and `/boot` (`LNX`) — it never touches `MDM`, `SOS` (TWRP), or `/data`.

1. Ensure TWRP recovery is installed on `SOS` (the zip includes a self-contained static 32-bit ARM `update-binary` with built-in Brotli support and accepts both `s9321` and `ceres` device asserts).
2. Boot into TWRP and make a backup of your current ROM if desired.
3. For a clean flash: wipe **System**, **Cache**, **Dalvik / ART Cache**, and **Data** (leave `MDM` untouched).
4. Flash `lineage-15.1-20261230-UNOFFICIAL-s9321.zip`.
5. Reboot to system (first boot takes ~1–2 minutes for ART optimization).

---

## License

- Kernel source & modifications (`android_kernel_wiko_s9321`): **GPLv2**
- Device tree, Power HAL, shims, and framework patches: **Apache License 2.0**
- Proprietary vendor blobs (`proprietary_vendor_wiko_s9321`): Copyright respective owners (NVIDIA / Wiko / Tinno / Broadcom / Icera)
