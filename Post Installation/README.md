# Post Installation — ASUS X455LA / X455LAB (macOS Ventura 13.7.8)

Daftar langkah pasca-instalasi yang digunakan pada unit ini agar seluruh fitur bekerja optimal.

---

## 1. Akselerasi Grafis Intel HD 5500 (OCLP Root Patch)
macOS Ventura menghapus dukungan native Intel Broadwell (HD 5500).
1. Pastikan `EFI/OC/config.plist` sudah memuat:
   - **`AMFIPass.kext` `1.4.1`** (tepat setelah `Lilu.kext`, **tanpa** boot-arg `amfi=0x80`)
   - **`csr-active-config` = `<03080000>`** (`0x803`) di `NVRAM -> Add` dan `Delete`
2. Unduh dan jalankan [OpenCore Legacy Patcher (OCLP)](https://github.com/dortania/OpenCore-Legacy-Patcher/releases) (`2.5.1+`).
3. Pilih **Post-Install Root Patch → Start Root Patching**, lalu reboot.
4. Verifikasi di **About This Mac / System Information → Graphics/Displays**:
   - `Intel HD Graphics 5500`, `VRAM (Dynamic, Max): 1536 MB`, `Metal Support: Metal 2`.

> **Peringatan SIP:** Jangan tekan *Toggle SIP* di boot picker OpenCore setelah root patch terpasang. Mengembalikan SIP ke penuh (`00000000`) akan membuat Ventura stuck di logo Apple.

---

## 2. Wi-Fi Intel (`itlwm.kext` + `HeliPort.app`)
- Kredensial Wi-Fi di `EFI/OC/Kexts/itlwm.kext/Contents/Info.plist` sengaja dikosongkan.
- Install **[HeliPort v1.5.0](https://github.com/OpenIntelWireless/HeliPort/releases/latest)** ke `/Applications/HeliPort.app`.
- Agar HeliPort otomatis berjalan saat login, buat `~/Library/LaunchAgents/com.openintelwireless.HeliPort.plist`:
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
  <plist version="1.0">
  <dict>
      <key>Label</key>
      <string>com.openintelwireless.HeliPort</string>
      <key>ProgramArguments</key>
      <array>
          <string>/Applications/HeliPort.app/Contents/MacOS/HeliPort</string>
      </array>
      <key>RunAtLoad</key>
      <true/>
  </dict>
  </plist>
  ```
- **Opsional — Ikon Menu Bar Modern (Big Sur / Ventura style):**  
  Lihat diskusi [OpenIntelWireless/HeliPort#207](https://github.com/OpenIntelWireless/HeliPort/issues/207) (aset 1x & 2x dari `0xMisagi/heliport_icons` cocok untuk layar `1366×768`). Backup `Assets.car` dan `AppIcon.icns` asli sebelum menggantinya, lalu `codesign --force --deep --sign - /Applications/HeliPort.app`.

---

## 3. Bluetooth Intel (`0x8087:0x0a2a`) & Tips TWS
- Pastikan dua key NVRAM berikut ada di `EFI/OC/config.plist` (sudah disertakan):
  - `bluetoothExternalDongleFailed` = `<00>`
  - `bluetoothInternalControllerInfo` = `<0000000000000000000000000000>`
- **Tips jika suara TWS hilang saat call (Discord/Zoom):**  
  Saat mic + speaker TWS dipakai bersamaan (profil HFP/SCO), Bluetooth Intel di macOS rentan drop. Atur **Input Device** ke **Internal Microphone** laptop, sementara **Output Device** tetap ke **TWS** agar TWS bertahan di mode stereo **A2DP**.

---

## 4. Browser di macOS Ventura + OCLP HD 5500
- **Google Chrome / Brave / Chromium M152+** telah menghapus backend ANGLE OpenGL di macOS dan memaksa Metal modern, sehingga pada GPU Broadwell hasil patch OCLP otomatis jatuh ke `--use-gl=disabled` (software rendering / patah-patah).
- **Rekomendasi:** gunakan **Safari** (WebKit native) atau **Firefox ESR** (teruji mulus di unit ini: **Firefox `153.8.0esr`**; berkat `AMFIPass.kext` `1.4.1`, bug crash `EXC_GUARD` `plugin-container` sudah tuntas tanpa workaround tambahan).

---

## 5. Keyboard Shortcuts & Trackpad Tuning
- Lihat perintah lengkap di [`Keyboard/README.md`](../Keyboard/README.md) untuk mengaktifkan `Fn+F3` (Mission Control), `Fn+F4` (Launchpad), `PrtSc` (Select Area Screenshot), dan `Delete` (Move to Trash di Finder).
- Untuk menghilangkan jeda lepas drag di mode *tap-to-drag*, lihat [`Aktifkan Fitur Touchpad/README.md`](../Aktifkan%20Fitur%20Touchpad/README.md) (opsi `DragLock` atau `Three-Finger Drag`).

---

## 6. TRIM & Power Management (`pmset`)
- **TRIM** pada SSD sudah aktif otomatis lewat `Kernel -> Quirks -> ThirdPartyDrives = True` (terverifikasi `TRIM Support: Yes`).
- Untuk S3 Sleep murni (mematikan hibernate/standby agar tidur lebih cepat & menghemat write SSD — *opsional*):
  ```bash
  sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0
  sudo rm -f /var/vm/sleepimage
  ```
  *(Pada mesin ini `hibernatemode 3` tetap bisa digunakan dengan normal bersama `HibernationFixup.kext` dan `SSDT-GPRW.aml`.)*

---

## Referensi Lengkap
- [Dortania OpenCore Post-Install Guide](https://dortania.github.io/OpenCore-Post-Install/)
