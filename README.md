# Asus Vivobook 15 (M1502YA) – macOS Tahoe Hackintosh

OpenCore EFI for the **Asus Vivobook 15 M1502YA** (AMD Ryzen 7 7730U, Renoir/Barcelo-class iGPU) running **macOS Tahoe 26.7.x**.

![About This Mac](docs/images/about-this-mac.png)

> The screenshot is from the "About This Mac" window. The serial number has been redacted.

## Hardware

| Component | Model |
|---|---|
| Laptop | Asus Vivobook 15 M1502YA |
| CPU | AMD Ryzen 7 7730U (8 cores / 16 threads) |
| iGPU | AMD Radeon RX Renoir (`pci1002,15e7`, subsystem `1043:1ec2`) |
| RAM | 16 GB DDR4-3200 |
| Storage | 512 GB NVMe SSD |
| Wi-Fi / Bluetooth | MediaTek MT7902 |
| Touchpad / keyboard | I2C (VoodooI2C) and PS/2 (VoodooPS2) |
| Audio | Realtek codec via AppleALC / SimpleHDA |
| Embedded controller | AsusSMC + VirtualSMC |

## Current status

| Feature | Status | Notes |
|---|---|---|
| Boot (OpenCore) | ✅ Working | OpenCore picker, GoldenGate theme |
| CPU / power management | ✅ Working | Spoofed as a MacBookPro16,2 with AMD CPU quirks |
| Graphics (2D / acceleration) | ✅ Working | NootedRed 0.9.0 + Lilu |
| Metal 3 | ❌ Not working | Not functioning yet. Cause not yet investigated |
| Wi-Fi | ⚠️ Partial | MT7902WiFi kext loads, but AWDL is missing |
| Bluetooth | ⚠️ Partial | Controller is detected and can scan; the system freezes when a Bluetooth device disconnects |
| AirDrop / Handoff / Continuity | ❌ Not working | Needs AWDL (`awdl0` interface), which the current Wi-Fi kext does not create |
| Brightness | ❌ Not working | Brightness control does not work with the MacBookPro16,2 SMBIOS; software dimming is a workaround |
| Keyboard | ✅ Working | VoodooPS2 |
| Trackpad | ✅ Working | VoodooI2C (multitouch) |
| Audio | ✅ Working | AppleALC layout + SimpleHDA |
| USB | ✅ Working | USBToolBox map (UTBMap) |
| NVMe | ✅ Working | NVMeFix |
| Battery | ✅ Working | SMCBatteryManager |
| Ambient light sensor | ✅ Working | SMCLightSensor |
| Sleep / wake | ⚠️ Not fully verified | |
| Chrome | ⚠️ Glitches | Graphics artifacts reported in Chrome |
| Lag after boot | ⚠️ Known issue | System lags and freezes for about 10–12 seconds after boot |

## Known issues

1. **Freeze on Bluetooth disconnect.** The whole system freezes every time a Bluetooth device disconnects. The bug is reproducible. A panic log or a test with the Bluetooth kexts removed is needed to find the cause.
2. **No AWDL, so no AirDrop.** `ifconfig | grep awdl` returns nothing. Work on adding AWDL support to the MT7902 kext is in progress.
3. **Metal 3 not active.** Apps that need Metal 3 may fail or fall back to older paths.
4. **Brightness keys.** The MacBookPro16,2 SMBIOS keeps the brightness control dead. Software dimming is the current workaround.
5. **Lag and freezes about 10–12 seconds after boot.** This happens even with the Wi-Fi kext removed.
6. **NootedRedOpt is disabled.** Adding the `nredopt=balanced` boot-arg with NootedRedOpt 1.0.3 prevents macOS from booting. Leave it disabled until this is resolved.

## Boot arguments

Set under `NVRAM > Add > 7C436110-AB2A-4BBB-A880-FE41995C9F82 > boot-args`:

```
keepsyms=1 -lilubetaall revblock=media -mt7902noverify mt7902-cc=SA -btlfxboardid -btlfxallowanyaddr mt7902-rts=2347 -mt7902notxbatch
```

The `mt7902-*` and `-mt7902*` arguments control the MT7902 Wi-Fi kext, and `-btlfx*` controls Bluetooth firmware loading. The remaining arguments (`keepsyms=1`, `-lilubetaall`, `revblock=media`) are general debugging and compatibility options.

Change `mt7902-cc` to your own country code if you are not in Saudi Arabia.

## Configuration summary

- **SMBIOS:** `MacBookPro16,2` (custom generation)
- **Kernel patches:** AMD CPU spoof (`algrey` patches), PAT fix, 10-bit PCI tag disable, non-monotonic time panic removal
- **ACPI:** SSDT-ALS0, SSDT-EC, SSDT-PLUG-ALT, SSDT-PNLF, SSDT-RMNE, SSDT-USBX, SSDT-XOSI
- **Security:** `csr-active-config` is set to `03 0A 00 00` (non-default value, check it before changing it), SecureBootModel `Disabled`
- **Picker:** GoldenGate theme, 5 second timeout, OpenCanopy

## Folder structure

```
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/           # SSDTs
    ├── Drivers/        # HfsPlus, OpenRuntime, OpenCanopy, apfs_aligned, ResetNvramEntry
    ├── Kexts/          # Kernel extensions (see below)
    ├── Resources/      # Picker theme, fonts, labels, icons
    ├── OpenCore.efi
    ├── config.plist
    └── oldConfig.plist (removed)
```

### Kexts

| Kext | Version | Purpose |
|---|---|---|
| Lilu | 1.7.3 | Kext patching framework (required by NootedRed, AppleALC, etc.) |
| VirtualSMC | 1.3.9 | SMC emulation |
| NootedRed | 0.9.0 | AMD Renoir iGPU graphics |
| NootedRedOpt | 1.0.3 | Optional GPU tuning. **Disabled** (see known issues) |
| AppleALC | 1.9.9 | Audio layout injection |
| SimpleHDA | 1.0.3 | HDA audio fallback |
| AsusSMC | 1.4.1 | Asus EC: fan, keyboard backlight, hotkeys |
| BrightnessKeys | – | Brightness key mapping |
| BlueToolFixup | 2.7.3 | Bluetooth fixes |
| SimpleMtkBtFw / SimpleMtkBtPatcher | 1.1.1 | MediaTek Bluetooth firmware and patching |
| MT7902WiFi | 0.7.0 | MediaTek MT7902 Wi-Fi |
| ForgedInvariant | 1.5.0 | Compatibility fix |
| NVMeFix | 1.1.4 | NVMe power management |
| GenericUSBXHCI | 1.3.0b2 | USB 3 controller |
| USBToolBox / UTBMap | – / 1.1 | USB port map |
| VoodooI2C / VoodooI2CHID | 2.9.1 / 1.0 | I2C trackpad |
| VoodooPS2Controller | 2.3.8 | PS/2 keyboard and trackpad fallback |
| SMCBatteryManager | 1.3.9 | Battery reporting |
| SMCLightSensor | 1.3.9 | Ambient light sensor |
| RTCMemoryFixup | 1.0.8 | RTC memory fix |
| RestrictEvents | 1.1.7 | Event restriction fixes |
| AppleMCEReporterDisabler | – | Disables MCE reporter |
| NullEthernet | 1.0.6 | Fake Ethernet (disabled) |
| HoRNDIS | – | USB tethering (disabled) |

## Installation

1. Build or update the EFI using the [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/).
2. Mount your EFI partition and replace `EFI/OC` and `EFI/BOOT` with the contents of this repo's `EFI` folder.
3. Set your own serial number, MLB, and ROM values under `PlatformInfo` in `config.plist`. **Do not use the values from this file.** Generate your own with GenSMBIOS.
4. Reboot and select the macOS installer or your existing macOS volume.

## Troubleshooting

- **Boot hangs or panics:** Remove the most recent change, boot with `-v`, and check the panic log in `/Library/Logs/DiagnosticReports/`.
- **Wi-Fi missing:** Check that `MT7902WiFi.kext` loads with `kmutil showloaded | grep MT7902`.
- **No sound:** Check the layout ID in AppleALC and try `alcid=` with other values.
- **Trackpad not working:** Confirm the `VoodooI2C` kexts load in the order listed in `config.plist`.

## Credits and licenses

This EFI is built on top of many open-source projects. Each keeps its own license:

- [OpenCore](https://github.com/acidanthera/OpenCorePkg) (Acidanthera)
- [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [AppleALC](https://github.com/acidanthera/AppleALC), [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys), [RestrictEvents](https://github.com/acidanthera/RestrictEvents), [GenericUSBXHCI](https://github.com/acidanthera/GenericUSBXHCI), [NVMeFix](https://github.com/acidanthera/NVMeFix), [RTCMemoryFixup](https://github.com/acidanthera/RTCMemoryFixup), [SimpleHDA](https://github.com/acidanthera/SimpleHDA) (Acidanthera)
- [NootedRed](https://github.com/ChefKissInc/NootedRed) (ChefKiss)
- [AsusSMC](https://github.com/Ollarius/AsusSMC) and related Asus EC work
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) and [VoodooPS2](https://github.com/acidanthera/VoodooPS2) projects
- [USBToolBox](https://github.com/USBToolBox/tool) (USBToolBox)
- [MT7902 Wi-Fi](https://github.com/jacksproject/MT7902-WiFi-Kext) and the MT7925/MT7922 reference drivers it draws on
- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)

## License

The original files in this repository (the README, any scripts, and the configuration I wrote) are released under the [MIT License](LICENSE).

Third-party components in `EFI/` keep their upstream licenses. Check each project for its terms before redistributing.

## Disclaimer

This is an unofficial hackintosh configuration. It is not affiliated with Apple or Asus. Running macOS on non-Apple hardware may cause data loss or hardware damage. Use it at your own risk.
