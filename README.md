# ThinkPad T14 Gen 3 (AMD) Opencore EFI
Opencore EFI Folder for Lenovo Thinkpad T14 Gen 3 AMD

# Tested only with macOS Tahoe 26.7.3

> **After installing**: Please generate your own serial number, board serial (MLB), UUID and put it in `EFI/OC/config.plist`

## Hardware
- CPU: AMD Ryzen 5 PRO 6650U (6 Cores, 12 Threads) Zen 3+ (Rembrandt)
- iGPU: AMD Radeon 660M (1002:1681 - 17AA:50B6)
- Display: 14" 2240x1400 16:10
- SMBIOS: MacBookPro16,4

## What works
- Everything except things I listed in what doesn't work and untested :)

## What doesn't work
- Functioning sleep: since AMD 4000-5000 series OEM and manufacturer have been phasing out S3 sleep states inplace of S0ix (Modern Standby) which isn't supported by macOS at all, so if you are an expert in XNU/AMD PM reading this. I beg you please make a kext that add real s0ix sleep to macOS :)
- HDMI and USB-C: display out due to radeonized not supporting it yet?
- Random graphical glitches which you have to experience by yourself. I have no way of explaining it
- Fingerprint: because it requires Secure Enclave
- DRM: just use Firefox or Chrome that has Widevine

## Not tested
- Airdrop: I do not have an iPhone so I cannot test this
- iMessage: Haven't tried

## Repo layout

| Path | What is that |
|---|---|
| `EFI/` | OpenCore 1.0.6 RELEASE EFI folder (serials removed) |

and thats it hope you enjoy this!