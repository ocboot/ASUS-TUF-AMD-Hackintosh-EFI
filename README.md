# ASUS TUF AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS TUF AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS TUF Gaming 1&2 A15 FA506II QM** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-TUF-AMD-Hackintosh-EFI/releases/download/latest/ASUS-TUF-Gaming-1-2-A15-FA506II-QM-EFI.7z) · [Details](https://ocboot.com/asus-tuf-a15-fa506ii-qm-efi/) |
| **ASUS TUF Gaming AMD FX505DD FX95DD** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-TUF-AMD-Hackintosh-EFI/releases/download/latest/ASUS-TUF-Gaming-AMD-FX505DD-FX95DD-EFI.7z) · [Details](https://ocboot.com/asus-tuf-amd-fx505dd-fx95dd-efi/) |

## Model Notes & BIOS Settings

### ASUS TUF Gaming 1&2 A15 FA506II QM

Compatibility: ASUS TUF Gaming A15 Gen 1 (FA506II, AMD Renoir R7-4800H + GTX 1650 Ti, supports Sonoma) and Gen 2 (FA506QM, AMD Cezanne R7-5800H, supports Ventura).

Notes:
- In BIOS, switch the graphics mode to iGPU-only mode (iGPU / MSHybrid, disable dGPU direct mode);
- The ALC256 audio codec may have no sound after warm-rebooting from Windows into macOS; shut down and cold-boot directly into macOS to restore normal audio.

### ASUS TUF Gaming AMD FX505DD FX95DD

ASUS TUF Gaming FX505DD (AMD Picasso platform, R7-3750H + GTX 1050) Hackintosh, Ventura 13.7.7.

Notes: The stock Realtek wireless card now has an experimental Hackintosh kext available (untested, try at your own risk, 2026-09), or you can replace it with an Intel wireless card. The GTX 1050 dGPU is not supported under macOS; graphics run on the AMD iGPU.

Compatible models:

TUF Gaming 7 / FX505DD / FX95DD / FX505DT / FX95DT (GTX 1650)

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-TUF-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
