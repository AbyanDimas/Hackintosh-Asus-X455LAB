# Pemetaan Keyboard & Fn Keys — ASUS X455LA / X455LAB

Konfigurasi aktif saat ini berjalan **tanpa `AsusSMC.kext`** (untuk mencegah *jumping cursor* akibat EC polling). Seluruh tombol `Fn` ditangani langsung oleh kombinasi:
- **`EFI/OC/ACPI/SSDT-FN.aml`** → `Notify (\_SB.PCI0.LPCB.PS2K, ...)`
- **`EFI/OC/Kexts/VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Keyboard.kext/Contents/Info.plist`**
- Shortcut macOS (`AppleSymbolicHotKeys` & `NSUserKeyEquivalents` di Finder)

---

## 1. Fungsi Tombol `Fn` & Tombol Khusus

| Tombol | Metode / Sumber | Status | Fungsi |
| --- | --- | :---: | --- |
| `Fn + F1` | `_Q0A` (`SSDT-FN.aml`) | ℹ️ | Di-*override* no-op pada `Darwin` (mencegah hibernate otomatis) |
| `Fn + F2` | `_Q0B` (`ATKD`) | ❌ | Airplane mode (hanya didukung jika `AsusSMC` aktif) |
| `Fn + F3` | `_Q0C` → `0x0367` (`F16`) | ✅ | **Mission Control** *(set via shortcut macOS `ID 32`)* |
| `Fn + F4` | `_Q0D` → `0x0368` (`F17`) | ✅ | **Launchpad** *(set via shortcut macOS `ID 160`)* |
| `Fn + F5` | `_Q0E` → `0x0365` (`F14`) | ✅ | **Brightness Down** |
| `Fn + F6` | `_Q0F` → `0x0366` (`F15`) | ✅ | **Brightness Up** |
| `Fn + F7` | — | ℹ️ | Matikan layar (tidak dipetakan tanpa `AsusSMC`) |
| `Fn + F8` | `_Q11` (`ATKD`) | ❌ | Toggle display (Windows `Win+P`; tidak aktif di macOS) |
| `Fn + F9` | `_Q12` (`ATKD`) | ❌ | Toggle touchpad (tidak aktif tanpa `AsusSMC`) |
| `Fn + F10` | `_Q13` → `0x0420` | ✅ | **Mute** |
| `Fn + F11` | `_Q14` → `0x042E` | ✅ | **Volume Down** |
| `Fn + F12` | `_Q15` → `0x0430` | ✅ | **Volume Up** |
| `Fn + Panah Kiri` | `_Q6C` → `0x0410` | ✅ | **Previous Track** |
| `Fn + Panah Kanan` | `_Q6D` → `0x0419` | ✅ | **Next Track** |
| `Fn + Panah Atas` | `_Q6E` → `0x0422` | ✅ | **Play / Pause** |
| `Fn + Panah Bawah` | `_Q6F` → `0x0422` | ✅ | **Play / Pause** |
| `Pause / Break` | `Custom ADB Map` (`e045=34`) | ✅ | **Play / Pause Media** |
| `PrtSc` | Default `F13` (`0x69`) | ✅ | **Select Area Screenshot** *(set via shortcut macOS `ID 30`)* |
| `Delete` (`Del`) | Default Forward Delete (`0x75`) | ✅ | Forward Delete di teks + **Move to Trash** di Finder *(set via `NSUserKeyEquivalents`)* |
| `Alt` ↔ `Windows` | `Swap command and option = true` | ✅ | **Alt = Command (⌘)**, **Windows = Option (⌥)** |

---

## 2. Kustomisasi `VoodooPS2Keyboard.kext/Contents/Info.plist`

Di bawah `IOKitPersonalities -> ApplePS2Keyboard -> Platform Profile -> Default`:
- `Swap command and option`: `true`
- `Custom ADB Map`: `e045=34;Pause => Play/Pause`
- `Breakless PS2`: `e020`, `e02e`, `e030`
- `Custom PS2 Map`: `e027=0`, `e028=0`
- `LogScanCodes`: `0` (ubah sementara ke `1` jika ingin mendiagnosis scancode PS/2 lewat `sudo dmesg | grep "sending key"`)

---

## 3. Cara Mengaktifkan Shortcut macOS (`Fn+F3`, `Fn+F4`, `PrtSc`, `Delete`)

Pengaturan ini berada di sisi user macOS (tidak ikut di folder `EFI/`). Jalankan di Terminal macOS setelah instalasi selesai:

```bash
# Fn+F3 (F16 / keyCode 106) -> Mission Control
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 32 '<dict><key>enabled</key><true/><key>value</key><dict><key>parameters</key><array><integer>65535</integer><integer>106</integer><integer>8388608</integer></array><key>type</key><string>standard</string></dict></dict>'

# Fn+F4 (F17 / keyCode 64) -> Launchpad
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 160 '<dict><key>enabled</key><true/><key>value</key><dict><key>parameters</key><array><integer>65535</integer><integer>64</integer><integer>8388608</integer></array><key>type</key><string>standard</string></dict></dict>'

# PrtSc (F13 / keyCode 105) -> Select Area Screenshot
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 30 '<dict><key>enabled</key><true/><key>value</key><dict><key>parameters</key><array><integer>65535</integer><integer>105</integer><integer>8388608</integer></array><key>type</key><string>standard</string></dict></dict>'

/System/Library/PrivateFrameworks/SystemAdministration.framework/Resources/activateSettings -u

# Delete -> Move to Trash / Move to Bin di Finder
python3 -c 'import subprocess; subprocess.run(["defaults", "write", "com.apple.finder", "NSUserKeyEquivalents", "-dict-add", "Move to Trash", "\uf728"], check=True); subprocess.run(["defaults", "write", "com.apple.finder", "NSUserKeyEquivalents", "-dict-add", "Move to Bin", "\uf728"], check=True)'
killall Finder
```

> Untuk referensi manual lanjutan (arsip lama), lihat [`Keyboard/Manual/README.md`](Manual/README.md).
