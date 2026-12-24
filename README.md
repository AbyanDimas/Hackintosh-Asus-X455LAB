# ASUS X455LA / X455LAB — OpenCore Hackintosh (macOS Ventura 13.7.8)

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue?style=flat)](https://github.com/acidanthera/OpenCorePkg/releases)
[![macOS](https://img.shields.io/badge/macOS-Ventura%2013.7.8%20(22H730)-black?style=flat&logo=apple)](https://www.apple.com/macos/ventura/)
[![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro14%2C1-lightgrey?style=flat)](https://dortania.github.io/OpenCore-Install-Guide/)
[![Upstream](https://img.shields.io/badge/Forked%20from-JaemanPratama-informational?style=flat&logo=github)](https://github.com/JaemanPratama/Hackintosh-Asus-X455LAB)

Konfigurasi **OpenCore 1.0.8** yang sudah disinkronkan langsung dari perangkat **ASUS X455LA / X455LAB** yang berjalan stabil di **macOS Ventura 13.7.8 (22H730)** dengan akselerasi grafis Intel HD 5500 (Metal 2 via OCLP), **ELAN PS/2 Touchpad (`ETD0108`) + native multi-touch gestures**, **Fn Keys tanpa `AsusSMC`**, **Intel Wi-Fi + Bluetooth**, Audio, Baterai, dan S3 Sleep/Wake.

> **PERINGATAN & KEAMANAN (WAJIB DIBACA):**
> - Repository ini adalah **dokumentasi & referensi** untuk perangkat ASUS X455LA/X455LAB ini — **bukan** paket plug-and-play universal. Pelajari [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) sebelum memakai EFI ini.
> - **Semua data sensitif sudah di-redact:**
>   - `EFI/OC/config.plist` → `PlatformInfo -> Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, dan `ROM`) diganti placeholder (`W00000000001`, `M0000000000000001`, `00000000-0000-0000-0000-000000000000`, `000000000000`). **Wajib generate ulang** identitas unik `MacBookPro14,1` menggunakan [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) sebelum booting!
>   - `EFI/OC/Kexts/itlwm.kext/Contents/Info.plist` → seluruh kredensial `WiFiConfig` (SSID & password) sudah dikosongkan. Koneksi Wi-Fi dikelola melalui aplikasi **HeliPort**.
> - Folder `EFI/APPLE/` dan file `.DS_Store` tidak disertakan.
> - Gunakan dengan risiko Anda sendiri.

---

## Navigasi Cepat

| Folder / Dokumen | Isi |
| --- | --- |
| [`EFI/`](EFI/) | Snapshot EFI OpenCore `1.0.8` aktif (disinkronkan dari ESP internal & sudah di-redact) |
| [`ACPI/README.md`](ACPI/README.md) | Daftar lengkap 15 SSDT aktif di `EFI/OC/ACPI/`, 29 patch/rename, dan tabel `_Qxx` Fn keys |
| [`Aktifkan Fitur Touchpad/README.md`](Aktifkan%20Fitur%20Touchpad/README.md) | Fix lengkap **ELAN `ETD0108`** (`ps2rst=0`), sleep/wake, anti-jumping cursor, & gestures |
| [`Keyboard/README.md`](Keyboard/README.md) | Mapping lengkap `Fn+F1`–`F12`, `Fn+Arrow`, `Pause`, `PrtSc`, `Delete`, dan `Alt`↔`Command` |
| [`Panduan Instalasi/README.md`](Panduan%20Instalasi/README.md) | Setting BIOS, persiapan OpenCore `1.0.8`, `GenSMBIOS`, SIP `0x803`, & instalasi Ventura |
| [`Post Installation/README.md`](Post%20Installation/README.md) | OCLP Root Patch, HeliPort `1.5.0`, Bluetooth TWS tip, Firefox ESR vs Chrome, `pmset`, shortcuts |
| [`Dual Boot Windows 10/`](Dual%20Boot%20Windows%2010/) | Panduan dual boot Windows 10/11 (arsip upstream) |
| [`SECURITY.md`](SECURITY.md) | Kebijakan keamanan & sanitasi data sensitif di repository ini |

---

## Spesifikasi Perangkat (Live Verified)

| Komponen | Detail |
| --- | --- |
| **Model** | ASUS X455LA / X455LAB (Broadwell-U) |
| **Bootloader** | OpenCore `1.0.8` (RELEASE) — `BOOTx64.efi` & `OpenCore.efi` terverifikasi SHA-256 |
| **OS Teruji** | macOS Ventura `13.7.8` (Build `22H730`, Kernel Darwin `22.6.0`) |
| **SMBIOS** | `MacBookPro14,1` (`Mac-B4831CEBD52A0C4C.plist` XCPM) |
| **CPU** | Intel Core i3-5005U @ 2.00 GHz (2 Core / 4 Thread, Broadwell-U) |
| **iGPU** | Intel HD Graphics 5500 (`0x8086:0x1616`, rev `0x0009`) — 1536 MB, Metal 2 (via OCLP) |
| **RAM** | 12 GB DDR3 1600 MHz (8 GB + 4 GB) |
| **Storage Utama** | MidasForce SSD 256 GB SATA (`disk0`, TRIM: **Yes**) |
| **Storage Sekunder** | Seagate `ST500LT012-1DG142` 500 GB SATA HDD (`disk2`) |
| **Layar** | Internal 14" `1366 × 768`, 24-bit ARGB8888 (`AppleBacklightDisplay`) |
| **Wi-Fi** | Intel Dual Band Wireless-AC (`0x8086:0x095a`) — `itlwm.kext` `2.3.0` + `HeliPort` `1.5.0` |
| **Bluetooth** | Intel Bluetooth USB (`0x8087:0x0a2a`) — `IntelBluetoothFirmware` + `IntelBTPatcher` + `BlueToolFixup` |
| **Ethernet** | Realtek RTL8111/8168/8411 (`0x10ec:0x8168`) — `RealtekRTL8111.kext` |
| **Audio** | Conexant CX20751/2 (`0x14f1:0x510f`, rev `0x100100`, `layout-id: 28` / `0x1c`) |
| **Webcam** | Realtek USB Camera (`0x0bda:0x57b5`) pada port internal `HS04` |
| **Keyboard & Touchpad** | PS/2 Keyboard (`PS2K`) & ELAN PS/2 Touchpad (`ETD0108` / `SYN0A00`, IRQ `12`) |

> Catatan perbedaan dari repo upstream (`JaemanPratama/Hackintosh-Asus-X455LAB`): kartu Wi-Fi/BT pada unit ini telah diganti dari **Qualcomm Atheros AR9565/3012** menjadi **Intel Wireless-AC (`0x8086:0x095a`) + Intel BT (`0x8087:0x0a2a`)**, RAM `12 GB`, dan ditambah HDD sekunder `500 GB`.

---

## Status Fitur

### Video & Audio
| Fitur | Status | Keterangan / Dependency |
| --- | :---: | --- |
| Akselerasi Grafis (QE/CI + Metal 2) | ✅ | Intel HD 5500 `1536 MB`, `WhateverGreen` `1.7.1` + **OCLP Root Patch** |
| Kontrol Brightness + Transisi Halus | ✅ | `SSDT-PNLF.aml` + `-igfxbls` + `SSDT-FN.aml` (`Fn+F5`/`F6`) |
| HDMI Output | ✅ | Framebuffer `06002616` (`con1`/`con2` type `00080000`) |
| Internal Speaker & Mic | ✅ | `AppleALC` `1.9.8` (`layout-id: 28`) |
| Webcam Internal | ✅ | `USBPorts.kext` (`HS04`, `UsbConnector=255`) |

### Daya, Baterai & Sleep
| Fitur | Status | Keterangan / Dependency |
| --- | :---: | --- |
| Indikator Baterai & AC Adapter | ✅ | `SMCBatteryManager` `1.3.8` + `ECEnabler` `1.0.6` + `SSDT-BATT.aml` + `SSDT-AC0.aml` |
| CPU Power Management (XCPM) | ✅ | `machdep.xcpm.mode = 1` (`500 MHz`–`2000 MHz`), `CPUFriend` `1.3.0` + `SSDT-PRGEN.aml` |
| S3 Sleep / Wake | ✅ | `SSDT-GPRW.aml` + `HibernationFixup` `1.5.4` (touchpad tetap hidup setelah wake) |
| SSD TRIM | ✅ | `ThirdPartyDrives = True` (`TRIM Support: Yes` pada `disk0`) |
| Hibernate (`S4`) | ⚠️ | Tidak direkomendasikan di Hackintosh (`pmset` default `hibernatemode 3`; opsional set `0`) |

### Jaringan & Input/Output
| Fitur | Status | Keterangan / Dependency |
| --- | :---: | --- |
| Intel Wi-Fi (`0x8086:0x095a`) | ✅ | `itlwm.kext` `2.3.0` + `HeliPort.app` `1.5.0` (`-noht40 itlwm_cc=ID`) |
| Intel Bluetooth (`0x8087:0x0a2a`) | ✅ | `IntelBluetoothFirmware` `2.4.0` + `IntelBTPatcher` `2.4.0` + `BlueToolFixup` `2.7.2` + NVRAM keys |
| Ethernet Realtek RTL8111 | ✅ | `RealtekRTL8111.kext` `3.0.0` (bundle `3.0.4`) |
| USB Port Mapping (`MacBookPro14,1`) | ✅ | `USBPorts.kext`: `XHC` 6 port (`HS01`, `HS02`, `HS03`, `HS04` internal cam, `HS05` internal BT, `HS08`) + `EHC1` `PR01` |
| USB 3.0 SuperSpeed (`SSP*`) | ⚠️ | Belum dipetakan di `USBPorts.kext` (port berjalan di kecepatan USB 2.0 HS) |
| AirDrop / Continuity | ❌ | Keterbatasan driver `itlwm` (bukan native Broadcom `IO80211`) |
| SD Card Reader | ❔ | Belum diuji |

### Touchpad, Keyboard & Sistem
| Fitur | Status | Keterangan / Dependency |
| --- | :---: | --- |
| ELAN PS/2 Touchpad (`ETD0108`) | ✅ | `VoodooPS2Controller` `2.3.7` + `VoodooInput` `1.1.6` + boot-arg **`ps2rst=0`** |
| Multi-Touch Gestures Native macOS | ✅ | Emulasi **Magic Trackpad 2** penuh (scroll, pinch, swipe 3/4 jari, System Settings) |
| Touchpad Sleep / Wake | ✅ | `MouseWakeFirst = true` + `WakeDelay = 500` ms |
| Touchpad Bebas Jumping Cursor | ✅ | **`AsusSMC.kext` dinonaktifkan** (menghilangkan EC polling), `MouseSampleRate = 100`, `UseHighRate = false`, `QuietTimeAfterTyping = 100 ms` |
| Fn Keys (Brightness, Volume, Media, Mission Control, Launchpad) | ✅ | Langsung lewat `SSDT-FN.aml` → `Notify (\_SB.PCI0.LPCB.PS2K, ...)` tanpa `AsusSMC` |
| `Alt` ↔ `Command` Swap | ✅ | `Swap command and option = true` di `VoodooPS2Keyboard.kext` |
| `Fn+F2` / `Fn+F8` / `Fn+F9` | ❌ | Terikat kontrol WMI/ATK ASUS (`ATKD`), tidak dikirim sebagai scancode PS/2 tanpa `AsusSMC` |
| App Sandbox / Firefox / Zen | ✅ | **`AMFIPass.kext` `1.4.1`** menggantikan `amfi=0x80` (memperbaiki crash `EXC_GUARD`) |
| Boot Picker | ℹ️ | `ShowPicker = False`, `Timeout = 0` (langsung boot macOS; tahan `Esc` saat boot untuk membuka picker) |

---

## Ringkasan 5 Fix Penting pada Build Ini

1. **Fix ELAN PS/2 Touchpad (`ETD0108`) Timeout di macOS Modern**
   - Sebelumnya `ApplePS2SmartTouchPad.kext` (`4.6.8`) gagal dimuat di Ventura karena missing kernel symbols, sementara `VoodooPS2Controller.kext` default selalu timeout: `ApplePS2Controller: Timed out on input stream 1.`
   - **Fix:** tambahkan boot-arg **`ps2rst=0`** (melewati reset controller i8042 saat boot yang mengunci port AUX pada ASUS X455LA) + pakai `VoodooPS2Controller` `2.3.7` + `VoodooInput` `1.1.6` (dan **jangan** gunakan `VoodooPS2FocalTech.kext` / `VoodooPS2Mouse.kext`).
   - Detail lengkap: [`Aktifkan Fitur Touchpad/README.md`](Aktifkan%20Fitur%20Touchpad/README.md).

2. **Fix Jumping Cursor & Performa EC Lebih Ringan (`AsusSMC` Off)**
   - Timer polling EC periodik milik `AsusSMC.kext` (`refreshFan` / `refreshALS`) mengganggu bus EC/PS2 dan menyebabkan kursor melompat/tersendat saat digeser pelan.
   - **Fix:** nonaktifkan `AsusSMC.kext` dan pindahkan seluruh `Fn` key (`_Q0C`–`_Q0F`, `_Q13`–`_Q15`, `_Q6C`–`_Q6F`, `_Q71`–`_Q73`) langsung ke `Notify (\_SB.PCI0.LPCB.PS2K, ...)` di `EFI/OC/ACPI/SSDT-FN.aml`.
   - Detail lengkap: [`Keyboard/README.md`](Keyboard/README.md) & [`ACPI/README.md`](ACPI/README.md).

3. **Fix Firefox / Zen Crash (`EXC_GUARD: ILLEGAL_MOVE on mach port`)**
   - Boot-arg global `amfi=0x80` merusak validasi sandbox/Hardened Runtime pada child process `plugin-container` di macOS Ventura+.
   - **Fix:** hapus `amfi=0x80` dan ganti dengan **`AMFIPass.kext` `1.4.1`** (resmi dari OCLP, dimuat tepat setelah `Lilu.kext`).

4. **Fix Intel Bluetooth Tidak Mau ON di Ventura**
   - Firmware sudah termuat tetapi `bluetoothd` stuck di `PowerManager power state is 0` (`BT_ERROR_STACK_NOT_READY`).
   - **Fix:** tambahkan `bluetoothExternalDongleFailed = <00>` dan `bluetoothInternalControllerInfo = <0000000000000000000000000000>` di `NVRAM -> Add` dan `NVRAM -> Delete` (`7C436110-AB2A-4BBB-A880-FE41995C9F82`).

5. **Fix Intel Wi-Fi Stabil (`itlwm` + `HeliPort`)**
   - `AirportItlwm` sebelumnya mengalami ~48.5% packet errors (`Ierrs`). Berpindah ke **`itlwm.kext` `2.3.0`** + **`HeliPort.app` `1.5.0`** dengan boot-arg `-noht40 itlwm_cc=ID` jauh lebih stabil.
   - *(Catatan browser OCLP HD 5500: Chromium/Chrome M152+ telah menghapus backend ANGLE OpenGL di macOS; gunakan **Firefox ESR** atau **Safari** untuk performa mulus — detail di [`Post Installation/README.md`](Post%20Installation/README.md).)*

---

## Ringkasan Konfigurasi OpenCore (`EFI/OC/config.plist`)

### Boot Arguments (`NVRAM -> 7C436110-AB2A-4BBB-A880-FE41995C9F82`)
```text
revpatch=auto revblock=auto -hbfx-dump-nvram -hbfx-disable-patch-pci hbfx-patch-pci=XHC,IMEI,IGPU -noht40 itlwm_cc=ID -igfxbls igfxrpsc=1 ps2rst=0
```
- `csr-active-config` = `<03080000>` (`0x803`: mengizinkan kext unsigned, root FS patch, dan unauthenticated root — **wajib** untuk OCLP Root Patch HD 5500 di Ventura; **jangan** di-enable ulang lewat *Toggle SIP* di picker).
- `bluetoothExternalDongleFailed` = `<00>`
- `bluetoothInternalControllerInfo` = `<0000000000000000000000000000>`
- `prev-lang:kbd` = `<656e2d55533a30>` (`en-US:0`)
- `Misc -> Boot -> ShowPicker` = `False`, `Timeout` = `0`
- `Misc -> Debug -> AppleDebug` = `False`, `ApplePanic` = `True`, `Target` = `0`, `SysReport` = `False`
- `Misc -> Security -> SecureBootModel` = `Disabled`, `Vault` = `Optional`, `ScanPolicy` = `0`, `DmgLoading` = `Signed`

### DeviceProperties (`PciRoot(0x0)/Pci(0x2,0x0)` — Intel HD Graphics 5500)
| Key | Value (hex) | Keterangan |
| --- | --- | --- |
| `AAPL,ig-platform-id` | `06002616` | Broadwell mobile (`0x16260006`) |
| `device-id` | `16160000` | Intel HD Graphics 5500 |
| `framebuffer-patch-enable` | `01000000` | Aktifkan patch WhateverGreen |
| `framebuffer-mobile` | `01000000` | Mobile framebuffer |
| `framebuffer-stolenmem` | `00003001` | 19 MB |
| `framebuffer-fbmem` | `00009000` | 9 MB |
| `framebuffer-unifiedmem` | `00000060` | 1536 MB VRAM |
| `framebuffer-con1-type` / `con2-type` | `00080000` | HDMI output |
| `enable-hdmi20` | `01000000` | Dukungan HDMI |
| `hda-gfx` | `onboard-1` | Audio HDMI (juga di `Pci(0x1B,0x0)`) |

`PciRoot(0x0)/Pci(0x1B,0x0)` → `layout-id = 1c000000` (`28` decimal, Conexant CX20751/2).

### Kexts (`EFI/OC/Kexts/`)
| Kext | Versi | Status | Min/Max Kernel | Fungsi |
| --- | :---: | :---: | :---: | --- |
| `Lilu.kext` | `1.7.2` | ✅ ON | — | Core kernel patcher |
| `AMFIPass.kext` | `1.4.1` | ✅ ON | Min `20.0.0` | Patch AMFI selektif untuk OCLP (pengganti `amfi=0x80`) |
| `VirtualSMC.kext` | `1.3.8` | ✅ ON | — | Emulasi SMC |
| `SMCProcessor.kext` | `1.3.8` | ✅ ON | — | Sensor suhu CPU |
| `SMCSuperIO.kext` | `1.3.8` | ✅ ON | — | Sensor Super I/O |
| `SMCBatteryManager.kext` | `1.3.8` | ✅ ON | — | Manajemen baterai |
| `ECEnabler.kext` | `1.0.6` | ✅ ON | — | Pembacaan field EC > 8-bit |
| `WhateverGreen.kext` | `1.7.1` | ✅ ON | — | Patch iGPU Intel HD 5500 & backlight |
| `AppleALC.kext` | `1.9.8` | ✅ ON | — | Audio Conexant CX20751/2 (`layout-id: 28`) |
| `CPUFriend.kext` | `1.3.0` | ✅ ON | — | Optimasi XCPM (`SSDT-PRGEN.aml`) |
| `CpuTscSync.kext` | `1.1.2` | ✅ ON | — | Sinkronisasi TSC CPU |
| `HibernationFixup.kext` | `1.5.4` | ✅ ON | — | Perbaikan sleep/wake |
| `RestrictEvents.kext` | `1.1.6` | ✅ ON | — | Penanganan kompatibilitas CPU/memori/OTA |
| `itlwm.kext` | `2.3.0` | ✅ ON | — | Driver Wi-Fi Intel (dikelola via HeliPort; `WiFiConfig` di-redact) |
| `IntelBluetoothFirmware.kext` | `2.4.0` | ✅ ON | — | Firmware Bluetooth Intel (`0x8087:0x0a2a`) |
| `IntelBluetoothInjector.kext` | `2.4.0` | ✅ ON | Max `20.99.99` | Khusus Big Sur & lebih lama |
| `BlueToolFixup.kext` | `2.7.2` | ✅ ON | Min `21.0.0` | Khusus Monterey / Ventura+ |
| `IntelBTPatcher.kext` | `2.4.0` | ✅ ON | Min `21.0.0` | Khusus Monterey / Ventura+ |
| `RealtekRTL8111.kext` | `3.0.0` (`3.0.4`) | ✅ ON | — | Driver Ethernet Gigabit |
| `USBPorts.kext` | `1.0` | ✅ ON | — | USB Port Map (`MacBookPro14,1`) |
| `VoodooPS2Controller.kext` | `2.3.7` | ✅ ON | — | Controller PS/2 (`MouseWakeFirst=true`, `WakeDelay=500`) |
| `↳ VoodooInput.kext` | `1.1.6` | ✅ ON | — | Magic Trackpad 2 emulation |
| `↳ VoodooPS2Keyboard.kext` | `2.3.7` | ✅ ON | — | Keyboard (`Swap command and option=true`, `Pause→Play/Pause`, `Breakless PS2`) |
| `↳ VoodooPS2Trackpad.kext` | `2.3.7` | ✅ ON | — | ELAN `ETD0108` (`MouseSampleRate=100`, `UseHighRate=false`, `QuietTimeAfterTyping=100ms`) |
| `↳ VoodooPS2Mouse.kext` | `2.3.7` | ⛔ OFF | — | Dinonaktifkan agar tidak bentrok dengan `ApplePS2Elan` |
| `AsusSMC.kext` | `1.4.1` | ⛔ OFF | — | Dinonaktifkan (EC polling memicu jumping cursor; Fn keys sudah via `SSDT-FN.aml`) |
| `ApplePS2SmartTouchPad.kext` | `4.6.8` | ⛔ OFF | — | Legacy (incompatible dengan Ventura; arsip) |
| `SMCLightSensor.kext` | `1.3.8` | ⛔ OFF | — | Tidak diperlukan |
| `DisableTurboBoost.kext` | `2.1` | ⛔ OFF | — | Opsional (i3-5005U tidak punya Turbo Boost) |
| `ThermalSolution.kext` | `1.0` | ⛔ OFF | — | Legacy/opsional |
| `HoRNDIS.kext` | `9.2` | ⛔ OFF | — | USB tethering Android (opsional) |

### UEFI Drivers (`EFI/OC/Drivers/`)
- `AudioDxe.efi`, `FirmwareSettingsEntry.efi`, `HfsPlus.efi`, `OpenCanopy.efi`, `OpenPartitionDxe.efi`, `OpenRuntime.efi`, `ResetNvramEntry.efi`, `ToggleSipEntry.efi`.

---

## Struktur Folder `EFI/`

```text
EFI/
├── BOOT/
│   ├── .contentFlavour
│   ├── .contentVisibility
│   └── BOOTx64.efi                  (OpenCore 1.0.8)
└── OC/
    ├── ACPI/                        (15 SSDT aktif — lihat ACPI/README.md)
    ├── Drivers/                     (8 driver UEFI)
    ├── Kexts/                       (27 bundle kext — lihat tabel di atas)
    ├── Resources/                   (OpenCanopy GoldenGate theme & audio)
    ├── Tools/
    ├── OpenCore.efi                 (OpenCore 1.0.8)
    └── config.plist                 (SMBIOS & ROM di-redact, lolos ocvalidate 1.0.8)
```

---

## Kredit & Referensi
- [JaemanPratama/Hackintosh-Asus-X455LAB](https://github.com/JaemanPratama/Hackintosh-Asus-X455LAB) — repository upstream & referensi dasar seri X455L/A455L
- [asepms92/Hackintosh-ASUS-A455LF-Notebook](https://github.com/asepms92/Hackintosh-ASUS-A455LF-Notebook) — referensi dump DSDT seri A455L/X455L (`_Q13`–`_Q15`, `_Q6C`–`_Q6F`)
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) & [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher) (`AMFIPass.kext` & Broadwell Ventura root patches)
- [Acidanthera](https://github.com/acidanthera) (`OpenCorePkg`, `Lilu`, `VirtualSMC`, `WhateverGreen`, `AppleALC`, `VoodooPS2`, `CPUFriend`, `RestrictEvents`, `HibernationFixup`)
- [OpenIntelWireless](https://github.com/OpenIntelWireless) (`itlwm`, `HeliPort`, `IntelBluetoothFirmware`)
- [hieplpvip/AsusSMC](https://github.com/hieplpvip/AsusSMC) & [0xMisagi/heliport_icons](https://github.com/0xMisagi/heliport_icons) (ikon menu bar modern HeliPort — Issue #207)
- [1Revenger1/ECEnabler](https://github.com/1Revenger1/ECEnabler), [lvs1974/CpuTscSync](https://github.com/lvs1974/CpuTscSync), [Mieze/RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X)
- Komunitas Hackintosh Indonesia, InsanelyMac, OSXLatitude, dan Reddit `r/hackintosh`
