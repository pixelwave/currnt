# CURRNT

USB install: https://pixelwave.github.io/currnt/

The page has one card per board. The Unit PoE-P4 card installs `currnt-factory.bin` from `manifest.json`. Its current release is `2026.51.1`. The Spotpear ESP32-C3 card installs `currnt-c3-factory.bin` from `manifest-c3.json`. Its current release is `2026.51.10`.

These factory images are for the USB installer. Later updates come from the GitHub release for that board. The PoE meter installs `currnt.ota.bin` and checks `currnt.ota.md5`. The C3 meter installs `currnt-c3.ota.bin` and checks `currnt-c3.ota.md5`. The PoE image is built for the v1.x Unit PoE-P4.
