# Security Policy

## Sensitive Data Hygiene
This repository intentionally redacts device-specific identifiers and personal credentials before committing:
- `EFI/OC/config.plist` → `PlatformInfo -> Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) uses placeholder values. Users **must** generate unique values with GenSMBIOS.
- `EFI/OC/Kexts/itlwm.kext/Contents/Info.plist` → `WiFiConfig` SSID and password entries are cleared.
- `EFI/APPLE/` and `.DS_Store` are excluded via `.gitignore`.

## Reporting Issues
If you spot any accidentally committed sensitive data, broken ACPI/kext configuration, or security concern, please open an issue in this repository without posting real serial numbers, passwords, UUIDs, or hardware MAC addresses.
