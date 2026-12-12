# Daniel Kahrizi

**Reverse engineering · embedded & systems programming**

Everything on this page is private, after-hours work. In my day job I lead ADAS projects
as a technical project lead, which is unrelated to these repositories.

M.Sc. Applied Computer Science (thesis: triple radar and camera fusion and tracking on NVIDIA Jetson)

I take closed systems apart to understand them: Android apps and their crypto,
proprietary UART and BLE protocols, Linux-based devices. Then I build something
useful on top, from firmware to Android apps. Always on my own devices, with my own data.

### Focus

- **Software RE & mobile security:** Android (Smali, ARM64, ELF), dynamic instrumentation, Ghidra, traffic analysis
- **Systems & embedded:** C/C++, FreeRTOS, ESP32-S3/P4, LVGL, Linux IPC, UART/BLE, KiCad
- **Algorithms:** sensor fusion and tracking (EKF, IMM, particle filters), signal processing

### Reverse engineering & security

- [**librelinkup-ale-writeup**](https://github.com/IamDiesel/librelinkup-ale-writeup):
  research report on the encryption and protection architecture of a health app,
  written for personal interoperability. Methodology only, no exploit code (DE/EN).
- [**refoundry**](https://github.com/IamDiesel/refoundry): my Android RE research framework.
  APK pipeline, Smali studio with XREF and call graph, native AArch64 analysis and
  emulation, API inspector. Its MCP server lets AI agents prepare and observe, while
  build, flash and device actions stay gated, confirmed and audited.
- [**GlucoBridge**](https://github.com/IamDiesel/GlucoBridge): Kotlin/Compose app for Android,
  Wear OS and Android Auto built around my own glucose data: on-device forecast, alarms that
  handle sensor artefacts, a meal and insulin diary with offline food databases and on-device
  photo recognition, retrospective analytics, and export to Health Connect, Nightscout and FHIR.
  Multi-module, clean architecture. Not a medical device.
- [**D9DobbySpeak**](https://github.com/IamDiesel/D9DobbySpeak): runtime analysis of a
  Linux-based vacuum robot via syscall tracing; C++ parsers react to internal events.
- [**Coffee_2026**](https://github.com/IamDiesel/Coffee_2026) /
  [**Alarm2Coffee**](https://github.com/IamDiesel/Alarm2Coffee): Raspberry Pi as a
  man-in-the-middle on a coffee machine's UART bus, with a hardware failsafe and my own PCB.

### Embedded & IoT

- [**LeLa OS**](https://github.com/IamDiesel/Lela): smart-home OS for the M5Stack Tab5 (ESP32-P4)
  on FreeRTOS and LVGL, with a native Home Assistant dashboard, a baby monitor with two-way audio
  and BLE sensors. Hardened against driver and silicon faults (stall guard for the second core,
  PPA and I2S hangs, corrupt JPEG headers) and covered by host tests. Comes with a
  [BLE coprocessor](https://github.com/IamDiesel/T-Dongle-S3-bt-coprocessor)
  and a [sensor-mat gateway](https://github.com/IamDiesel/catmat_gateway).
- [**bluecat_26**](https://github.com/IamDiesel/bluecat_26): TriLola, BLE indoor tracking with
  a particle filter and an IMM Kalman filter, shipped as a Home Assistant add-on.
- [**kippy-homeassistant-lola**](https://github.com/IamDiesel/kippy-homeassistant-lola):
  Home Assistant integration with its own GraphQL client, tests and CI.
- [**DUAL_RADAR_TI_AWR1642**](https://github.com/IamDiesel/DUAL_RADAR_TI_AWR1642): modified
  TI radar DSP firmware and data pipeline (joint university project).

### Local AI & applications

- [**swipefile**](https://github.com/IamDiesel/swipefile): Python/FastAPI web app for household
  paperwork, built around local LLMs: scanned letters, e-mail and bank statements become cards
  with a suggested action, handled with a single swipe. Tasks and deadlines, contract tracking,
  calendar sync, Splitwise and a yearly tax folder. Privacy rules per document category, and an
  MCP server that exposes only released data to Claude. PostgreSQL with pgvector, Paperless-ngx,
  CI with API and browser tests.

### How I work with AI

I use Claude as a coding agent every day. I set architecture, constraints and tests,
the agent writes and refactors, and I review and verify every change. Commits with
substantial AI contribution carry a Co-Authored-By trailer. My tools follow the same rule:
agents may prepare and observe freely, anything with side effects needs my approval.

### Principles

Own devices, own accounts, own data. Write-ups explain methodology and leave out
anything that would turn them into a ready-made bypass.

[LinkedIn](https://www.linkedin.com/in/daniel-kahrizi-745224215)

<details>
<summary>Kurzfassung auf Deutsch</summary>

Ich nehme geschlossene Systeme auseinander, um sie zu verstehen: Android-Apps und ihre
Kryptografie, proprietäre UART- und BLE-Protokolle, Linux-basierte Geräte. Darauf baue ich
etwas Nützliches, von Firmware bis zur Android-App. Immer auf eigenen Geräten und mit eigenen Daten.

Alles hier ist private Arbeit in meiner Freizeit. Beruflich leite ich als technischer
Projektleiter ADAS-Projekte; das hat mit diesen Repositories nichts zu tun.

- **Reverse Engineering und Security:** Forschungsbericht zur Schutzarchitektur einer
  Gesundheits-App (librelinkup-ale-writeup), eigenes Android-RE-Framework mit abgesicherter
  KI-Agentensteuerung (refoundry), App für Android, Wear OS und Android Auto rund um den eigenen
  Glukosewert (GlucoBridge), Laufzeitanalyse
  eines Saugroboters (D9DobbySpeak), Hardware-Man-in-the-Middle an einer Kaffeemaschine (Coffee_2026).
- **Embedded und IoT:** Smart-Home-Betriebssystem LeLa OS auf dem ESP32-P4, gehärtet gegen Treiber- und Hardwarefehler (Lela), BLE-Indoor-Ortung
  mit Partikel- und Kalman-Filter (bluecat_26), Home-Assistant-Integration mit Tests und CI
  (kippy-homeassistant-lola).
- **Lokale KI und Anwendungen:** Second Brain für Haushaltspost, Zahlungen und Aufgaben mit lokalen
  Sprachmodellen, Wisch-Bedienung und freigabegesteuertem Claude-Zugang über MCP (swipefile).
- **Arbeitsweise mit KI:** Ich gebe Architektur, Randbedingungen und Tests vor, der Agent
  schreibt und refaktoriert, ich prüfe jede Änderung. Aktionen mit Nebenwirkungen brauchen
  meine Freigabe.

</details>
