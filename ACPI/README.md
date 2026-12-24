# Dokumentasi ACPI — ASUS X455LA / X455LAB (OpenCore 1.0.8)

Folder aktif yang dipakai saat boot berada di **[`EFI/OC/ACPI/`](../EFI/OC/ACPI/)**.  
*(Folder `ACPI/SSDT/` di dalam direktori ini adalah arsip legacy dari repository upstream `JaemanPratama/Hackintosh-Asus-X455LAB`.)*

---

## 1. Daftar 15 SSDT Aktif (`EFI/OC/ACPI/`)

| File | Status | Fungsi |
| --- | :---: | --- |
| `SSDT-AC0.aml` | ✅ ON | Perbaikan deteksi status adaptor AC |
| `SSDT-ALS0.aml` | ✅ ON | Perangkat *Ambient Light Sensor* palsu (untuk dukungan brightness/SMC) |
| `SSDT-BATT.aml` | ✅ ON | Patch metode EC baterai (berpasangan dengan patch `FBST`/`_BIX`/`BIFA`/`SMBR`/`SMBW`/`ECSB`) |
| `SSDT-EC.aml` | ✅ ON | Membuat perangkat `EC` palsu (`ACID0001`) di `\_SB.PCI0.LPCB` untuk macOS |
| `SSDT-FAN0.aml` | ✅ ON | Patch pembacaan tachometer fan (berpasangan dengan `TACH -> XACH`) |
| `SSDT-FN.aml` | ✅ ON | **Hotpatch Fn Keys tanpa `AsusSMC`** — langsung mengirim `Notify (\_SB.PCI0.LPCB.PS2K, ...)` |
| `SSDT-GPRW.aml` | ✅ ON | Mencegah *instant wake* USB/EC saat S3 Sleep (berpasangan dengan `GPRW -> XPRW`) |
| `SSDT-HPET.aml` | ✅ ON | Perbaikan konflik IRQ HPET/RTC/TIMR (hanya IRQ `{0, 8, 11}`, tidak bentrok dengan IRQ `12` PS/2 touchpad) |
| `SSDT-MEM2.aml` | ✅ ON | Menambahkan perangkat `MEM2` di ACPI |
| `SSDT-PMC.aml` | ✅ ON | Dukungan native NVRAM `PMC` |
| `SSDT-PNLF.aml` | ✅ ON | Mengaktifkan kontrol backlight layar internal (`AppleBacklightDisplay`) |
| `SSDT-PRGEN.aml` | ✅ ON | Power Management CPU (`XCPM` + `cf-frequency-data` untuk `CPUFriend.kext`) |
| `SSDT-PWRB.aml` | ✅ ON | Menambahkan perangkat tombol power (`PWRB`) |
| `SSDT-SBUS-MCHC.aml` | ✅ ON | Dukungan SMBus & MCHC |
| `SSDT-UIAC.aml` | ✅ ON | Konfigurasi port USB ACPI (pelengkap `USBPorts.kext`) |

---

## 2. Detail `SSDT-FN.aml` (Direct `PS2K` — Tanpa `AsusSMC`)

Pada unit ini `AsusSMC.kext` **dinonaktifkan** karena timer polling EC periodiknya menyebabkan *jumping cursor* pada touchpad ELAN `ETD0108`. Sebagai gantinya, metode EC query `_Qxx` pada `Scope (_SB.PCI0.LPCB.EC0)` langsung mengirim notifikasi scancode ke `VoodooPS2Keyboard` (`\_SB.PCI0.LPCB.PS2K`):

| Metode EC | Tombol Fisik | Aksi pada `Darwin` | Fungsi macOS |
| --- | --- | --- | --- |
| `_Q0A` | `Fn+F1` | *(no-op / melewati `XQ0A`)* | Mencegah trigger hibernate otomatis |
| `_Q0B` | `Fn+F2` | `\_SB.ATKD.IANE (0x7D)` + `XQ0B` | Airplane mode (hanya aktif jika `AsusSMC` dipakai) |
| `_Q0C` | `Fn+F3` | `Notify (PS2K, 0x0367)` (`F16`) | **Mission Control** (diikat via `AppleSymbolicHotKeys` ID `32`) |
| `_Q0D` | `Fn+F4` | `Notify (PS2K, 0x0368)` (`F17`) | **Launchpad** (diikat via `AppleSymbolicHotKeys` ID `160`) |
| `_Q0E` | `Fn+F5` | `Notify (PS2K, 0x0365)` (`F14`) | **Brightness Down** |
| `_Q0F` | `Fn+F6` | `Notify (PS2K, 0x0366)` (`F15`) | **Brightness Up** |
| `_Q13` | `Fn+F10` | `Notify (PS2K, 0x0420)` | **Mute** |
| `_Q14` | `Fn+F11` | `Notify (PS2K, 0x042E)` | **Volume Down** |
| `_Q15` | `Fn+F12` | `Notify (PS2K, 0x0430)` | **Volume Up** |
| `_Q6C` | `Fn+Panah Kiri` | `Notify (PS2K, 0x0410)` | **Previous Track** |
| `_Q6D` | `Fn+Panah Kanan` | `Notify (PS2K, 0x0419)` | **Next Track** |
| `_Q6E` | `Fn+Panah Atas` | `Notify (PS2K, 0x0422)` | **Play / Pause** |
| `_Q6F` | `Fn+Panah Bawah` | `Notify (PS2K, 0x0422)` | **Play / Pause** |
| `_Q71` | *(media key)* | `Notify (PS2K, 0x0422)` | **Play / Pause** |
| `_Q72` | *(media key)* | `Notify (PS2K, 0x0410)` | **Previous Track** |
| `_Q73` | *(media key)* | `Notify (PS2K, 0x0419)` | **Next Track** |

> Sumber mapping `_Q13`–`_Q15` dan `_Q6C`–`_Q6F` dirujuk dari DSDT seri serupa ([`asepms92/Hackintosh-ASUS-A455LF-Notebook`](https://github.com/asepms92/Hackintosh-ASUS-A455LF-Notebook)) dan telah diverifikasi langsung pada ASUS X455LA.

---

## 3. Daftar `ACPI -> Patch` (29 Entri di `EFI/OC/config.plist`)

| Kelompok | Patch Rename | Count | TableSignature |
| --- | --- | :---: | :---: |
| **IRQ / HPET** | `HPET _CRS -> XCRS`, `RTC IRQ 8 Patch`, `TIMR IRQ 0 Patch` | `0` | Any |
| **Sleep** | `GPRW -> XPRW` (`4750525702 -> 5850525702`) | `0` | Any |
| **Baterai & Fan** | `FBST -> XBST`, `_BIX -> XBIX`, `BIFA -> XIFA`, `SMBR -> XMBR`, `SMBW -> XMBW`, `ECSB -> XCSB`, `TACH -> XACH` | `0` | Any |
| **Fn / EC Query (dasar)** | `_Q0A -> XQ0A`, `_Q0B -> XQ0B`, `_Q0C -> XQ0C`, `_Q0D -> XQ0D`, `_Q0E -> XQ0E`, `_Q0F -> XQ0F`, `_Q11 -> XQ11`, `_Q6F -> XQ6F`, `_Q71 -> XQ71`, `_Q72 -> XQ72`, `_Q73 -> XQ73`, `_Q76 -> XQ76` | `1` | Any |
| **Fn / Volume & Media** | `_Q13 -> XQ13`, `_Q14 -> XQ14`, `_Q15 -> XQ15`, `_Q6C -> XQ6C`, `_Q6D -> XQ6D`, `_Q6E -> XQ6E` | `1` | `DSDT` |

---

## Catatan Kompilasi Ulang `.dsl`
Jika Anda ingin memodifikasi file `.aml`, selalu decompile & compile menggunakan `iasl` (atau MaciASL) dan pastikan hasil kompilasi **0 Errors, 0 Warnings**:
```bash
iasl -d SSDT-FN.aml
# edit SSDT-FN.dsl sesuai kebutuhan
iasl SSDT-FN.dsl
```
Jangan lupa validasi `EFI/OC/config.plist` dengan `ocvalidate` versi **1.0.8** setiap kali mengubah `ACPI -> Add` atau `ACPI -> Patch`.
