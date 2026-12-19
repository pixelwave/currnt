If you find my work useful, please consider supporting:

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-pixelWAVE-ea4aaa?logo=github-sponsors&logoColor=white)](https://donate.p-wave.de/) [![MakerWorld](https://img.shields.io/badge/MakerWorld-pixelWAVE-00AE42?logo=bambulab&logoColor=white)](https://makerworld.com/en/models/3854765)

# CURRNT
<img width="2580" height="1932" alt="horizontal" src="https://github.com/user-attachments/assets/2058e5df-36ae-4fb9-872d-c72f92870970" />


CURRNT comes with a powerful web frontend as well as ESPHome based Home Assistant compatibility:
<img width="1876" height="1588" alt="web" src="https://github.com/user-attachments/assets/04b75a9e-4545-4773-ae79-f1206d20fdc4" />

USB install: https://pixelwave.github.io/currnt/

The page has one card per board. The Unit PoE-P4 card installs `currnt-factory.bin` from `manifest.json`. Its current release is `2026.51.1`. The Spotpear ESP32-C3 card installs `currnt-c3-factory.bin` from `manifest-c3.json`. Its current release is `2026.51.10`.

These factory images are for the USB installer. Later updates come from the GitHub release for that board. The PoE meter installs `currnt.ota.bin` and checks `currnt.ota.md5`. The C3 meter installs `currnt-c3.ota.bin` and checks `currnt-c3.ota.md5`. The PoE image is built for the v1.x Unit PoE-P4.
