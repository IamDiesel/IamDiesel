# 🇩🇪 Hi, ich bin Daniel. 👋

Hauptberuflich arbeite ich als Projektleiter im Bereich ADAS. Meine eigentliche Leidenschaft ist jedoch die tiefgreifende, praktische Entwicklung. Um technologisch am Ball zu bleiben und komplexe Architekturen von Grund auf zu durchdringen, realisiere ich in meiner Freizeit anspruchsvolle Hardware- und Softwareprojekte.

Dabei bewege ich mich am liebsten an der Schnittstelle zwischen hardwarenaher Programmierung (Sensoren, PCBs, Mikrocontroller), algorithmischer Datenverarbeitung und der Anbindung an IoT-Infrastrukturen. In meinen Workflows setze ich zudem auf moderne, KI-gestützte Entwicklungsmethoden (AI-assisted Engineering), um Architekturen effizient und skalierbar auf den Code zu übertragen.

### 🛠️ Tech Stack & Hands-on Erfahrung
* **Software & Security:** C/C++, Python, Linux (IPC Tracing), ARM64 Assembly, Ghidra (Reverse Engineering)
* **Hardware & Algorithmen:** ESP32, DSP, KiCad (PCB Design), Sensor Fusion (EKF, IMM-CKF, AMCL Particle Filter, DBSCAN)
* **Architektur & Tools:** CI/CD (GitHub Actions), TDD, PlatformIO, LVGL, WebSockets, MQTT, CAN-Bus

---

### 🚀 Engineering-Projekte & Case Studies

#### 1. Smart Home Dashboard & Control Hub (C++ / PlatformIO)
[**Lela**](https://github.com/IamDiesel/Lela)
* **Was es ist:** Ein modulares Bedienpanel auf Basis eines ESP32-SoC, das UI, Echtzeit-Netzwerkkommunikation und dezentrale Hardware-Steuerung in einem Embedded-System vereint.
* **Highlights:** Native Integration von Home Assistant via WebSockets inklusive eines eigenen Lovelace-Dashboard-Parsers. Implementierung einer hochoptimierten Echtzeit-Video-Streaming-Pipeline, kombiniert mit pragmatischer Audio-Streaming-Logik. Umsetzung komplexer UI-Zustände mit der LVGL-Bibliothek und ereignisbasierter Steuerungen.

#### 2. Android White-Box RE & Anti-Tamper Bypass — Public Writeup (ARM64 / Ghidra / C++)
[**LibreLinkUp ALE Writeup**](https://github.com/IamDiesel/librelinkup-ale-writeup) | [**GlucoBridge (Begleit-App)**](https://github.com/IamDiesel/GlucoBridge)
* **Was es ist:** Ein ausführlicher, öffentlicher Reverse-Engineering-Bericht über die doppelt verschlüsselte (TLS + Application-Level Encryption), White-Box-geschützte Krypto-Architektur einer kommerziellen Gesundheits-App — motiviert durch echte Interoperabilität (eigener Glukosewert auf der eigenen Smartwatch), mit Fokus auf Methodik statt Anleitung.
* **Highlights:** Native-Lib-Dump zur Laufzeit und Adressauflösung über die **ELF-Dynamic-Symbol-Table** trotz isoliertem Linker-Namespace. Umgehung mehrschichtiger **Anti-Tamper**-Mechanismen (Integritätsprüfung, Frida-Erkennung, Java-RASP) auf **ungerootetem** Gerät via **byte-erhaltendem Hardware-Breakpoint-Hook** und **Smali-Patching**. Herleitung des Schlüssel-Modells aus **Live-Traces** (ARM64/AAPCS64) sowie **„Code Lifting"** der White-Box in einen eigenen Prozess (**Replay-Mint** lebender C++-Objekte, **Ghidra**-Disassembly) — byte-identisch verifiziert, ohne Schlüssel-Extraktion.

#### 3. Advanced Sensor Fusion & Tracking (M.Sc. Thesis / NVIDIA Jetson)
*(Code under NDA until 09/2026)*
* **Was es ist:** Entwicklung eines "Triple Radar & Camera"-Systems zur domänenübergreifenden Sensorfusion und zum Tracking von Fahrzeugen und Fußgängern.
* **Highlights:** Eigenständige Implementierung komplexer Algorithmen zur Objektverfolgung (**Extended Kalman Filter / EKF**) und zum Data-Clustering (**DBSCAN**). Lösung anspruchsvoller Datenassoziationsprobleme über Graph-basierte Ansätze (**GNN mit Auction Algorithm** für das gewichtete Zuordnungsproblem auf bipartiten Graphen) sowie mittels **KNN Cost Matrix** und dem **Jonker-Volgenant / Hungarian Algorithm**. Ausführung der gesamten Signalverarbeitungs-Pipeline auf einem Embedded NVIDIA Jetson System.

#### 4. System-Level Reverse Engineering (C++ / Linux)
[**DobbySpeak**](https://github.com/IamDiesel/D9DobbySpeak)
* **Was es ist:** Eine C++ Applikation zur Analyse und Modifikation des Laufzeitverhaltens eines kommerziellen Linux-basierten Robotersystems.
* **Highlights:** Blackbox-Analyse proprietärer Interprozesskommunikation (IPC) mittels System-Call-Tracing (`strace`). Entwicklung maßgeschneiderter C++ Parser, um die interne State Machine des Systems zu kapern und ereignisbasiert eigene Audio-Pipelines zu injizieren.

#### 5. Hardware Integration & IoT Middleware (Python / KiCad)
[**Alarm2Coffee**](https://github.com/IamDiesel/Alarm2Coffee) | [**Coffee_2026**](https://github.com/IamDiesel/Coffee_2026)
* **Was es ist:** Eine physische Man-in-the-Middle-Hardwarelösung, um ein geschlossenes, konventionelles Haushaltsgerät vollständig in ein automatisiertes Ökosystem zu integrieren.
* **Highlights:** Vollständiges Schaltungs- und Platinendesign (KiCad PCB) zur Signalinterzeption auf Hardware-Ebene, gekoppelt mit einer ereignisgesteuerten Python-Middleware zur IoT-Anbindung via MQTT.

#### 6. Radar Data Engineering & DSP Modification (Embedded C / Python)
[**Dual Radar TI AWR1642**](https://github.com/IamDiesel/DUAL_RADAR_TI_AWR1642)
* **Was es ist:** Modifikation der Texas Instruments DSP-Firmware und Entwicklung einer Python-Datenpipeline als Fundament für ein IEEE-Forschungsprojekt.
* **Highlights:** Tiefer Eingriff in den C-Code des digitalen Signalprozessors zur erweiterten Rohdatenextraktion (Export der Doppler-Matrix) sowie hardwarenahes Bugfixing (Cosinus-Berechnung) und Rekonfiguration. Die extrahierten Daten wurden über eine maßgeschneiderte Python-Pipeline für das Training von Convolutional Neural Networks (CNNs) genutzt.

#### 7. Mobile Security & Android Reverse Engineering Framework (Python)
[**Android-RE-Patching-Framework**](https://github.com/IamDiesel/Android-RE-Patching-Framework/)
* **Was es ist:** Ein Python-Framework, das den iterativen Android-RE-Zyklus (Flutter/Dart AOT & Java/Kotlin) automatisiert und statische Analyse, dynamische Instrumentierung und Patch-Management in einer Tkinter-IDE vereint — zusätzlich über einen eigenen, **gated & auditierten MCP-Server** KI-agentisch steuerbar.
* **Highlights:** Vollautomatischer Zyklus (ADB-Extraction, Split-APK-Merging, Repack, Signatur, Flashing, Logcat-Parsing); In-Memory „Smali Studio" mit XREF-/Call-Graph-Auflösung und Code-Injection; dynamisches **ARM64-Hex-Patching** in statisch gelinkten Bibliotheken (z. B. BoringSSL) plus **Fuzzy-Matching** zur automatischen Smali-Patch-Anpassung über App-Updates; DAST-„API Inspector" auf MitM-Basis mit On-the-fly-Manipulation. Zuletzt ergänzt: konfliktsicherer GUI↔Agent-Sync sowie vollständige **Frida-Steuerung über MCP**.

#### 8. Enterprise-Grade API Integration & CI/CD (Python)
[**Kippy Home Assistant Integration**](https://github.com/IamDiesel/kippy-homeassistant-lola)
* **Was es ist:** Eine nach modernen Software-Engineering-Standards entwickelte Home Assistant Custom Component, basierend auf der zuvor per Reverse Engineering freigelegten API.
* **Highlights:** Stringente Umsetzung von Test-Driven Development (TDD) mit hoher Testabdeckung und modularer API-Kapselung. Aufbau vollständiger GitHub Actions CI/CD-Pipelines (HACS Validation, Flake8, Black) für kontinuierliche Code-Qualitätssicherung.

#### 9. Advanced BLE Tracking & Stochastics (Python)
[**TriLola / Bluecat Tracker**](https://github.com/IamDiesel/bluecat_26)
* **Was es ist:** Ein hochpräzises, stochastisches Indoor-Tracking-System (BLE/MQTT) zur Echtzeit-Lokalisierung über eine heterogene Sensorlandschaft (Unix, ESP32, Shelly).
* **Highlights:** Implementierung einer 5-stufigen Filterarchitektur, inklusive eines kinematischen AMCL-Partikelfilters und eines Interacting Multiple Model Constrained Kalman Filters (IMM-CKF). Dynamische Umgebungsmodellierung (SLAM/Tomographie) via Voxel-Grid zur Erkennung von Funkwiderständen und Hardware-Schwankungen im Mesh-Netzwerk.

---
📫 **Kontakt:** [LinkedIn](https://www.linkedin.com/in/daniel-kahrizi-745224215)

<br><br>

---

# 🇬🇧 Hi, I'm Daniel. 👋

Professionally, I work as a Technical Project Manager in the ADAS sector. However, my true passion lies in deep, hands-on engineering. To stay technologically sharp and thoroughly understand complex architectures from the ground up, I build advanced hardware and software projects in my free time.

My sweet spot is the intersection of low-level programming (sensors, PCBs, microcontrollers), algorithmic data processing, and IoT infrastructure integration. In my workflows, I heavily leverage modern, AI-assisted engineering methods to translate architectures into scalable code efficiently.

### 🛠️ Tech Stack & Hands-on Experience
* **Software & Security:** C/C++, Python, Linux (IPC Tracing), ARM64 Assembly, Ghidra (Reverse Engineering)
* **Hardware & Algorithms:** ESP32, DSP, KiCad (PCB Design), Sensor Fusion (EKF, IMM-CKF, AMCL Particle Filter, DBSCAN)
* **Architecture & Tools:** CI/CD (GitHub Actions), TDD, PlatformIO, LVGL, WebSockets, MQTT, CAN-Bus

---

### 🚀 Engineering Projects & Case Studies

#### 1. Smart Home Dashboard & Control Hub (C++ / PlatformIO)
[**Lela**](https://github.com/IamDiesel/Lela)
* **What it is:** A modular control panel based on an ESP32 SoC that unifies UI, real-time network communication, and decentralized hardware control in one embedded system.
* **Highlights:** Native Home Assistant integration via WebSockets, including a custom Lovelace dashboard parser. Implemented a highly optimized real-time video streaming pipeline combined with pragmatic audio streaming logic. Realized complex UI states using the LVGL library and event-driven controls.

#### 2. Android White-Box RE & Anti-Tamper Bypass — Public Writeup (ARM64 / Ghidra / C++)
[**LibreLinkUp ALE Writeup**](https://github.com/IamDiesel/librelinkup-ale-writeup) | [**GlucoBridge (companion app)**](https://github.com/IamDiesel/GlucoBridge)
* **What it is:** An in-depth, public reverse-engineering report on the double-encrypted (TLS + Application-Level Encryption), white-box-protected crypto architecture of a commercial health app — driven by genuine interoperability (my own glucose value on my own smartwatch), focused on methodology rather than a how-to.
* **Highlights:** Runtime native-library dump and address resolution via the **ELF dynamic symbol table** despite an isolated linker namespace. Bypass of multi-layered **anti-tamper** protections (integrity checks, Frida detection, Java-level RASP) on an **unrooted** device via a **byte-preserving hardware-breakpoint hook** and **Smali patching**. Key-model reconstruction from **live traces** (ARM64/AAPCS64) and **"code lifting"** the white-box into a separate process (**replay-mint** of live C++ objects, **Ghidra** disassembly) — verified byte-identically, without key extraction.

#### 3. Advanced Sensor Fusion & Tracking (M.Sc. Thesis / NVIDIA Jetson)
*(Code under NDA until 09/2026)*
* **What it is:** Development of a "Triple Radar & Camera" system for cross-domain sensor fusion and tracking of vehicles and pedestrians.
* **Highlights:** Independent implementation of complex tracking algorithms (**Extended Kalman Filter / EKF**) and data clustering (**DBSCAN**). Solved challenging data association problems using graph-based approaches (**GNN with Auction Algorithm** for weighted bipartite matching) as well as **KNN Cost Matrices** and the **Jonker-Volgenant / Hungarian Algorithm**. Deployed the entire signal processing pipeline on an embedded NVIDIA Jetson system.

#### 4. System-Level Reverse Engineering (C++ / Linux)
[**DobbySpeak**](https://github.com/IamDiesel/D9DobbySpeak)
* **What it is:** A C++ application for analyzing and modifying the runtime behavior of a commercial Linux-based robot system.
* **Highlights:** Blackbox analysis of proprietary Inter-Process Communication (IPC) using system call tracing (`strace`). Developed custom C++ parsers to hijack the system's internal state machine and inject custom event-driven audio pipelines.

#### 5. Hardware Integration & IoT Middleware (Python / KiCad)
[**Alarm2Coffee**](https://github.com/IamDiesel/Alarm2Coffee) | [**Coffee_2026**](https://github.com/IamDiesel/Coffee_2026)
* **What it is:** A physical man-in-the-middle hardware solution to fully integrate a closed, conventional household appliance into an automated ecosystem.
* **Highlights:** End-to-end circuit and PCB design (KiCad) for hardware-level signal interception, coupled with event-driven Python middleware for IoT connectivity via MQTT.

#### 6. Radar Data Engineering & DSP Modification (Embedded C / Python)
[**Dual Radar TI AWR1642**](https://github.com/IamDiesel/DUAL_RADAR_TI_AWR1642)
* **What it is:** Modification of Texas Instruments DSP firmware and development of a Python data pipeline as the foundation for an IEEE research project.
* **Highlights:** Deep modification of the digital signal processor's C code for advanced raw data extraction (Doppler matrix export), alongside hardware-level bug fixing (cosine calculation) and reconfiguration. The extracted data was processed via a custom Python pipeline to train Convolutional Neural Networks (CNNs).

#### 7. Mobile Security & Android Reverse Engineering Framework (Python)
[**Android-RE-Patching-Framework**](https://github.com/IamDiesel/Android-RE-Patching-Framework/)
* **What it is:** A Python framework that automates the iterative Android RE cycle (Flutter/Dart AOT & Java/Kotlin) and unifies static analysis, dynamic instrumentation, and patch management in a Tkinter IDE — additionally controllable AI-agentically via a custom, **gated & audited MCP server**.
* **Highlights:** Fully automated cycle (ADB extraction, split-APK merging, repacking, signing, flashing, logcat parsing); in-memory "Smali Studio" with XREF/call-graph resolution and code injection; dynamic **ARM64 hex patching** in statically linked libraries (e.g. BoringSSL) plus **fuzzy matching** to auto-adapt Smali patches across app updates; MitM-based DAST "API Inspector" with on-the-fly manipulation. Recently added: conflict-safe GUI↔agent sync and full **Frida control over MCP**.

#### 8. Enterprise-Grade API Integration & CI/CD (Python)
[**Kippy Home Assistant Integration**](https://github.com/IamDiesel/kippy-homeassistant-lola)
* **What it is:** A Home Assistant custom component developed to modern software engineering standards, utilizing the API exposed via reverse engineering.
* **Highlights:** Strict implementation of Test-Driven Development (TDD) with high test coverage and modular API encapsulation. Setup of full GitHub Actions CI/CD pipelines (HACS Validation, Flake8, Black) for continuous code quality assurance.

#### 9. Advanced BLE Tracking & Stochastics (Python)
[**TriLola / Bluecat Tracker**](https://github.com/IamDiesel/bluecat_26)
* **What it is:** A highly precise, stochastic indoor tracking system (BLE/MQTT) for real-time localization across a heterogeneous sensor landscape (Unix, ESP32, Shelly).
* **Highlights:** Implemented a 5-stage filter architecture, including a kinematic AMCL Particle Filter and an Interacting Multiple Model Constrained Kalman Filter (IMM-CKF). Dynamic environment modeling (SLAM/Tomography) via a voxel grid to detect radio resistance and hardware fluctuations in the mesh network.

---
📫 **Get in touch:** [LinkedIn](https://www.linkedin.com/in/daniel-kahrizi-745224215)
