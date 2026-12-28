# HUANANZHI X99-BD4 + Xeon E5-2696 v3 + RTX 3070 Ti — OpenCore EFI (macOS Sequoia 15.8.5)

Working OpenCore EFI configuration for:
- **Motherboard:** HUANANZHI X99-BD4 (Intel Q87 LPC `8086:8c4e`, no Resizable BAR)
- **CPU:** Intel Xeon E5-2696 v3 (Haswell-EP, 18C/36T)
- **RAM:** 16 GB DDR4
- **GPU:** NVIDIA GeForce RTX 3070 Ti (`10DE:2482`, `GA104-A`, 8 GB VRAM, **256 MB BAR1**) — **NullMoth `v3.4.1`** + patched kexts
- **Monitors:** `3440×1440 @ 180 Hz` (DP) + `1920×1080 @ 165 Hz` (DP)
- **Bluetooth:** Mercusys MA550H USB (`2c4e:0115`, Realtek RTL8761BUV/CU)
- **Ethernet:** Realtek RTL8168H/8111H (1 Gbps)
- **Audio:** Onboard Realtek (`alcid=11`) + DisplayPort/HDMI audio (`NMHDA.kext`)
- **macOS:** Sequoia `15.8.5` (`24H350`)

> **REQUIRED BEFORE BOOTING:** `PlatformInfo.Generic` (`MLB`, `ROM`, `SystemSerialNumber`, `SystemUUID`) in `EFI/OC/config.plist` has been sanitized with placeholders. Generate your own **`MacPro7,1`** SMBIOS with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before booting or signing in to Apple services.

## What Works
- Full Metal 3 acceleration on RTX 3070 Ti (`256 MB BAR1`, no ReBAR, zero-copy `iop_flip=1` via [nullmoth-256mb-bar1-patch](https://github.com/o0hhs/nullmoth-256mb-bar1-patch))
- Dual monitors: `3440×1440 @ 180 Hz` + `1920×1080 @ 165 Hz`
- Fast boot (~25 s instead of ~3+ min thanks to `nvrmsettle=5000` + `Misc.Debug.Target=0`)
- USB Bluetooth (`Mercusys MA550H` via `RealtekBluetoothFirmware` + `BlueToolFixup` + patched `RealtekBTPatcher` with `OSBundleRequired=Root`)
- Onboard audio (`AppleALC 1.9.8`, `alcid=11`) & monitor DP/HDMI audio (`NMHDA.kext`, `10DE:228b`)
- Gigabit Ethernet (`RealtekRTL8111 2.4.2`)
- S3 Sleep & Wake (`SSDT-GPRW.aml` + `GPRW → XPRW` rename fixing instant wake on `GPE 0x0D`; wake with power button + keypress to light monitors)

## Required Companion Patch for `256 MB BAR1`
This `config.plist` uses `nvfbnobar1=3 nvnodirty=3 nvrmsettle=5000`, which requires the patched `NVAccel.kext` + `NVRMFB.kext` (NullMoth `v3.4.1`):
- **Patch & installer repo:** https://github.com/o0hhs/nullmoth-256mb-bar1-patch

*(If you run stock NullMoth without the patch, change `nvfbnobar1=3 nvnodirty=3` back to stock defaults first.)*

## Boot Arguments
```text
-v debug=0x100 npci=0x2000 keepsyms=1 nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0 alcid=11 nvfbnobar1=3 nvnodirty=3 nvrmsettle=5000
```

## BIOS Settings
- **Above 4G Decoding:** Enabled
- **CSM:** Disabled
- **ACPI Sleep State:** S3

## Post-Install Sleep Tweaks
```sh
sudo pmset -a powernap 0 tcpkeepalive 0 proximitywake 0 womp 0 autopoweroff 0 standby 0
```

## Included ACPI Tables
- `SSDT-EC.aml`, `SSDT-HPET.aml`, `SSDT-PLUG.aml`, `SSDT-RTC0-RANGE.aml`, `SSDT-SBUS.aml`, `SSDT-UNC.aml`, `SSDT-USBX.aml`
- `SSDT-GPRW.aml` + `DSDT` patch `4750525702 → 5850525702` (`GPRW → XPRW`) — fixes X99 instant wake on `GPE 0x0D` / `0x6D` (macOS only via `_OSI("Darwin")`; Windows untouched)

## Included Kexts (highlights)
- `Lilu`, `VirtualSMC`, `SMCProcessor`, `SMCSuperIO`, `AMFIPass`, `CpuTscSync`, `NVMeFix`, `RestrictEvents`, `AppleMCEReporterDisabler`
- `RealtekRTL8111`, `AppleALC`, `NMHDA` (enabled), `USBToolBox` + `UTBMap`
- `RealtekBluetoothFirmware`, `BlueToolFixup`, `RealtekBTPatcher` (`OSBundleRequired=Root`)

## Known Caveats
- **Apple Continuity (AirDrop / Handoff / Watch Unlock):** not supported on USB Bluetooth-only dongles; requires a native Broadcom card (e.g. `Fenvi T919`) + OCLP root patches.
- **Screen recording (`VTEncoderXPCService`):** NullMoth `v3.4.1` auto-registers `VTDecoderXPCService` but not `VTEncoderXPCService`, so macOS built-in screen recording uses CPU encoding.
- **S3 Wake:** press power button to exit S3 (`GPE 0x0D` USB wake suppressed), then tap a key/mouse to wake the displays.
- **Kext/OpenCore note:** `EFI/` contains third-party OpenCore/Acidanthera/Realtek/NullMoth binaries under their respective open/noncommercial licenses.
