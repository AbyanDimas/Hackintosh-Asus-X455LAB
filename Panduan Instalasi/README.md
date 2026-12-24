# Panduan Singkat Instalasi — ASUS X455LA / X455LAB (OpenCore 1.0.8)

Panduan ini disesuaikan untuk **macOS Ventura 13.7.8 (22H730)** dengan **OpenCore 1.0.8**. Untuk pemahaman penuh, selalu ikuti [Dortania OpenCore Install Guide (Broadwell Laptop)](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/broadwell.html).

---

## 1. Pengaturan BIOS (Tekan `F2` saat menyalakan laptop)
- *Security* → **Secure Boot** → `Disabled`
- *Advanced* → **Intel Virtualization** → `Enabled`
- *Advanced* → **VT-d** → `Enabled` *(dihandle oleh `DisableIoMapper = True`)*
- *Advanced* → **Graphics Configuration** → **DVMT Pre-Allocation** → `64M` (minimal `32M` + patch `stolenmem`/`fbmem`)
- *Advanced* → **USB Configuration** → **XHCI Pre-Boot Mode** → `Smart Auto` / `Enabled`
- *Advanced* → **SATA Configuration** → **SATA Mode** → `AHCI`
- *Boot* → **Launch CSM** → `Disabled`

---

## 2. Siapkan `EFI/` & Generate SMBIOS Baru (WAJIB)
Nilai SMBIOS di `EFI/OC/config.plist` di repo ini **sudah di-redact**. Sebelum menyalin `EFI/` ke USB installer atau ESP SSD:

1. Unduh [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) dan generate serial baru untuk model **`MacBookPro14,1`**.
2. Buka `EFI/OC/config.plist` menggunakan [ProperTree](https://github.com/corpnewt/ProperTree) dan isi `PlatformInfo -> Generic`:
   - `SystemProductName`: `MacBookPro14,1`
   - `SystemSerialNumber`: *(hasil GenSMBIOS)*
   - `MLB`: *(Board Serial hasil GenSMBIOS)*
   - `SystemUUID`: *(SmUUID hasil GenSMBIOS)*
   - `ROM`: *(6 byte MAC address unik / Ethernet Anda)*
3. Validasi `EFI/OC/config.plist` dengan `ocvalidate` dari rilis **OpenCore 1.0.8** dan pastikan muncul **`No issues found`**.

---

## 3. Catatan Penting Saat Instalasi macOS Ventura
- Karena dukungan native Intel Broadwell (HD 5500) sudah dihentikan Apple di macOS Ventura:
  - Selama instalasi/boot pertama (sebelum menjalankan OCLP Root Patch), jika boot hang di grafis, tambahkan **`-igfxvesa`** sementara di `boot-args`.
  - Setelah masuk desktop macOS Ventura, lanjutkan langkah **OCLP Root Patch** pada [`Post Installation/README.md`](../Post%20Installation/README.md), lalu hapus `-igfxvesa` jika tadi dipakai.
- **Jangan** mengaktifkan ulang SIP lewat opsi *Toggle SIP* di boot picker saat memakai OCLP (`csr-active-config = 03080000` / `0x803` wajib dipertahankan agar macOS tidak stuck di logo Apple).
- **Boot picker** pada config repo diset ke `ShowPicker = False` (`Timeout = 0`) untuk langsung boot macOS. Untuk menampilkan menu picker (USB installer / Reset NVRAM), tekan/tahan **`Esc`** segera setelah laptop menyala.
