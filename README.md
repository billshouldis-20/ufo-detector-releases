# UFO Detector firmware releases

Firmware files for the UFO Detector plane radar (ESP32 boards). This repo holds
release binaries and update manifests only: no source code and no settings.
The boards check here for wireless updates.

| Board | Manifest | Firmware |
|---|---|---|
| 2.8" CYD (ESP32-2432S028) | `manifest-cyd28.json` | `ufo-detector-cyd28.bin` |
| Freenove 4.0" (FNK0104S, ESP32-S3) | `manifest-fnk0104s.json` | `ufo-detector-fnk0104s.bin` |

Each manifest gives the version, download address, size and MD5. A board
installs only a newer version whose MD5 matches, into its spare app slot, and
goes back to the previous version by itself if the new one doesn't start up
properly. Release builds contain no Wi-Fi details or location: those stay on
each board.
