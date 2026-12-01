# Lenovo IdeaPad Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-6-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo IdeaPad Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo IdeaPad 15sIML 2020** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-IdeaPad-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-IdeaPad-15sIML-2020-EFI.7z) · [Details](https://ocboot.com/lenovo-ideapad-15siml-2020-efi/) |
| **Lenovo IdeaPad 300-15ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-IdeaPad-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-IdeaPad-300-15ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-ideapad-300-15isk-efi/) |
| **Lenovo IdeaPad 300S-14ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-IdeaPad-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-IdeaPad-300S-14ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-ideapad-300s-14isk-efi/) |
| **Lenovo IdeaPad 310 510 520 IKB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-IdeaPad-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-IdeaPad-310-510-520-IKB-EFI.7z) · [Details](https://ocboot.com/lenovo-ideapad-310-510-520-ikb-efi/) |
| **Lenovo IdeaPad 310S 320S 330S 520S 530S IKB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-IdeaPad-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-IdeaPad-310S-320S-330S-520S-530S-IKB-EFI.7z) · [Details](https://ocboot.com/lenovo-ideapad-310s-320s-330s-520s-530s-ikb-efi/) |
| **Lenovo IdeaPad 510-15ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-IdeaPad-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-IdeaPad-510-15ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-ideapad-510-15isk-efi/) |

## Model Notes & BIOS Settings

### Lenovo IdeaPad 15sIML 2020

Standard Lenovo IdeaPad 2020 Hackintosh—nothing special to watch out for, installation is fairly smooth.

Supported CPUs: i5-10210U, i7-10510U, i3-10110U.

Same as IdeaPad 14sIML 2020.

### Lenovo IdeaPad 300-15ISK

Classic 6th Gen Lenovo laptop; macOS Monterey 12 is the recommended maximum version for 6th Gen platforms.

Same as Tianyi 300-15ISK and Xiaoxin 300-15ISK.

### Lenovo IdeaPad 300S-14ISK

Older 6th Gen laptop; installation is straightforward, though the 1366x768 screen resolution is pretty underwhelming.

Almost everything works.

Bluetooth does not appear to work.

Same as IdeaPad 500S-14ISK.

### Lenovo IdeaPad 310 510 520 IKB

Very classic 7th Gen Lenovo IdeaPad; nothing tricky to note, and installation is fairly easy.

Same as Tianyi 310-15IKB, Tianyi 510-15IKB, and Tianyi 520-15IKB.

### Lenovo IdeaPad 310S 320S 330S 520S 530S IKB

7th Gen ultrabook. DW1820A is a native/OOB Broadcom card with working AirDrop/Handoff.

Fairly complete build overall; this is the international model, corresponding to the Xiaoxin series in China. Wi-Fi card has been replaced with an Intel AX210.

### Lenovo IdeaPad 510-15ISK

6th Gen IdeaPad 510.

Same as Tianyi 510-15ISK.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-IdeaPad-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
