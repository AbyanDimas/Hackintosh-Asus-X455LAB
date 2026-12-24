# Fix & Konfigurasi ELAN PS/2 Touchpad (`ETD0108`) — ASUS X455LA / X455LAB

Panduan ini mendokumentasikan solusi **modern dan stabil** untuk **ELAN PS/2 Touchpad (`ETD0108` / `SYN0A00`, IRQ `12`)** di **macOS Ventura 13.7.8** menggunakan **Acidanthera `VoodooPS2Controller.kext` v2.3.7 + `VoodooInput.kext` v1.1.6** (native Magic Trackpad 2 emulation & multi-touch gestures).

> **Catatan Legacy:** Arsip lama di repo upstream menggunakan `ApplePS2SmartTouchPad.kext` (`4.6.8`), namun kext tersebut **tidak bisa dimuat di macOS Ventura+** karena ratusan *missing kernel symbols*. Di `EFI/OC/Kexts/`, kext tersebut disimpan dalam kondisi **`Enabled = False`**.

---

## 1. Masalah Utama: `Timed out on input stream 1.`

Saat beralih ke `VoodooPS2Controller.kext`, secara default driver menjalankan `resetController()` dan `resetDevices()` saat boot (`_resetControllerFlag`). Pada controller i8042/EC ASUS X455LA, proses reset ini mengunci port AUX PS/2 sehingga semua sub-driver (`ApplePS2Elan`, `Synaptics`, `Sentelic`, `ALPS`) membaca `0x00 0x00 0x00` lalu keluar:

```text
ApplePS2Controller: Timed out on input stream 1.
ApplePS2ALPSGlidePoint: Touchpad didn't match any known IDs: E7=0x00 0x00 0x00, EC=0x00 0x00 0x00 ... driver will now exit
```

### Solusi
1. Tambahkan **`ps2rst=0`** di `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args`.  
   Flag ini melewati reset i8042 saat boot sehingga port AUX tetap hidup dan `ApplePS2Elan` langsung mengenali `ETD0108`.
2. Urutan `Kernel -> Add` di `EFI/OC/config.plist`:
   | BundlePath | Status | Keterangan |
   | --- | :---: | --- |
   | `VoodooPS2Controller.kext` | ✅ ON | Controller utama PS/2 |
   | `VoodooPS2Controller.kext/Contents/PlugIns/VoodooInput.kext` | ✅ ON | Emulasi Magic Trackpad 2 & gestures |
   | `VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Keyboard.kext` | ✅ ON | Driver keyboard |
   | `VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Trackpad.kext` | ✅ ON | Driver ELAN (`ApplePS2Elan`) |
   | `VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Mouse.kext` | ⛔ OFF | Harus dimatikan |
3. **Jangan** memasang `VoodooPS2FocalTech.kext` karena `IOProbeScore`-nya lebih tinggi (`9000`) dibanding `ApplePS2Elan` (`7000`) dan akan meng-probe lebih dulu.

---

## 2. Fix Touchpad Mati Setelah S3 Sleep / Wake

Pada pengaturan default `VoodooPS2Controller` (`MouseWakeFirst = false`, `WakeDelay = 10`), touchpad sering gagal bangun setelah S3 sleep. Konfigurasi yang sudah diterapkan di `EFI/OC/Kexts/VoodooPS2Controller.kext/Contents/Info.plist`:

```xml
<key>MouseWakeFirst</key>
<true/>
<key>WakeDelay</key>
<integer>500</integer>
```

---

## 3. Fix Jumping Cursor & Tersendat Saat Geser Pelan

Pada ASUS X455LA, dua hal menyebabkan kursor melompat/tersendat:
1. **EC Polling dari `AsusSMC.kext`** — dinonaktifkan di `EFI/OC/config.plist` (`Enabled = False`), sementara seluruh tombol `Fn` dipindahkan ke [`SSDT-FN.aml`](../ACPI/README.md) → `PS2K`.
2. **Polling rate terlalu tinggi** — disesuaikan di `EFI/OC/Kexts/VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Trackpad.kext/Contents/Info.plist` (profil `Elantech TouchPad`):

| Key | Default | Nilai Aktif | Alasan |
| --- | :---: | :---: | --- |
| `MouseSampleRate` | `200` | **`100`** | Mengurangi packet drop/jitter pada bus PS/2 ASUS |
| `UseHighRate` | `true` | **`false`** | Lebih halus saat digeser pelan |
| `QuietTimeAfterTyping` | `500000000` (500 ms) | **`100000000` (100 ms)** | Mengurangi jeda touchpad setelah menekan tombol keyboard |
| `MouseResolution` | `3` | `3` | Resolusi sensor `8 counts/mm` |
| `ScrollResolution` | `400` | `400` | Sensitivitas scroll |
| `ForceTouchMode` | `1` | `1` | Emulasi Force Touch |
| `WakeDelay` | `1000` | `1000` | Jeda re-init `ApplePS2Elan` pasca-wake |

---

## 4. Verifikasi di IORegistry

Jalankan perintah berikut di Terminal macOS:
```bash
ioreg -rc ApplePS2MouseDevice -d 4
```
Output yang diharapkan:
```text
ApplePS2MouseDevice
 └─ ApplePS2Elan
     └─ VoodooInput
         ├─ VoodooInputSimulatorDevice
         └─ VoodooInputActuatorDevice
```
Di **System Settings → Trackpad**, seluruh gesture native macOS aktif (tap to click, scroll dua jari, klik kanan dua jari, zoom/pinch, swipe 3/4 jari).

---

## 5. Tips Drag & Drop Tanpa Jeda di macOS

Mode default *tap-to-drag* (`Dragging = 1`, `DragLock = 0`) di macOS memiliki jeda pelepasan bawaan ~700 ms. Dua opsi native:
- **Drag Lock** (tap 2x untuk drag, tap 1x untuk lepas seketika):
  ```bash
  defaults write com.apple.AppleMultitouchTrackpad DragLock -bool true
  defaults write com.apple.driver.AppleBluetoothMultitouch.trackpad DragLock -bool true
  /System/Library/PrivateFrameworks/SystemAdministration.framework/Resources/activateSettings -u
  ```
- **Three-Finger Drag** (geser 3 jari, lepas instan saat jari diangkat):
  Buka **System Settings → Accessibility → Pointer Control → Trackpad Options → Use trackpad for dragging → Three Finger Drag**.

---

## Arsip Legacy (`Smart Touchpad/`)
Folder `Smart Touchpad/` berisi dokumentasi & preset lama `ApplePS2SmartTouchPad.kext` untuk macOS lawas (Catalina / Big Sur). Jangan gunakan keduanya bersamaan dengan `VoodooPS2Controller.kext`.
