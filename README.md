<div align="center">

# 🛰️ AEGIS-BIO // OS-26
### Deep-Space Autonomous Clinical Decision Support System (CDSS)
**NASA Space Apps Challenge 2026 | Human Health & Exploration Challenge**

[![Java](https://img.shields.io/badge/Java-21_LTS-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![JavaFX](https://img.shields.io/badge/JavaFX-21.0.2-0284C7?style=for-the-badge)](https://openjfx.io/)
[![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![NASA HRP](https://img.shields.io/badge/NASA-HRP_RIDGE-0B3D91?style=for-the-badge)](https://www.nasa.gov/hrp/)

*“When the round-trip signal delay to Earth exceeds 14 minutes, a flight surgeon cannot triage an acute crisis in real time. The spacecraft's onboard system must become the doctor.”*

---

[Overview](#-system-overview) •
[RIDGE Hazard Model](#-nasa-ridge-hazard-model) •
[Features](#-core-features) •
[Architecture](#-architecture--design) •
[Quick Start](#-quick-start) •
[CSV Import](#-csv-data-import) •
[Roadmap](#-roadmap)

</div>

---

## 🌌 System Overview

During long-duration missions under the **Artemis** program and future crewed transits to **Mars**, real-time telemedicine with Mission Control is physically impossible because of communication latency.

**AEGIS-BIO** is an offline, autonomous desktop clinical terminal written in **Java 21** and **JavaFX**. It runs entirely on local hardware and needs no network for its core logic. It tracks vital biometrics, compares them with normal ranges, shows problems on an interactive holographic body, forecasts trends, and issues rule-based clinical advisories (CDSS protocols). It also keeps a compact, verifiable log of the mission for Earth, and connects the crew in a local mesh.

```
   [ SIMULATED SENSORS ]        [ CSV / NASA OSDR-style data ]        [ USER ACTIONS ]
            │                               │                               │
            └───────────────────────────────┼───────────────────────────────┘
                                            ▼
              ┌──────────────────────────────────────────────────────┐
              │            AEGIS-BIO AUTONOMOUS CORE (JAVA)          │
              │  • Rule-based triage (NOMINAL / MEDIUM / HIGH / CRIT)│
              │  • Autopilot countermeasures (water, breathing, LBNP)│
              │  • Trend engine & forecast                           │
              │  • Merkle-Delta Sync Vault (latency-tolerant log)    │
              │  • Crew mesh (encrypted emergency packets)           │
              │  • MindCare stress engine                            │
              └──────────────────────────────────────────────────────┘
                                            │
                    ┌───────────────────────┴───────────────────────┐
                    ▼                                               ▼
        [ HOLOGRAPHIC BODY HUD ]                      [ ACTIONABLE CDSS ADVISORIES ]
     • Live metrics on the body                    • Radiation shelter order (> 100 mSv)
     • Spine elongation (+4.2 cm)                  • LBNP session for SANS
     • Bone strength, optic pressure               • Blue light (480 nm) for circadian reset
```

> ⚠️ **Disclaimer:** AEGIS-BIO is a demonstration model built for a hackathon. It is not a medical device. Real doses and treatment must be prescribed by the mission doctor.

---

## 🛡️ NASA RIDGE Hazard Model

The app is built around the five hazards of the **NASA Human Research Program (HRP)**. The in-app *Sources* screen links each hazard to its NASA/CSA source material.

| NASA Hazard | Physiological Impact | AEGIS-BIO Logic |
|---|---|---|
| **R** — Space Radiation | DNA damage, solar particle events, cancer risk | Tracks cumulative dose (mSv). When the dose exceeds **100 mSv**, a `CRITICAL` advisory orders the crew to the shielded compartment (water-wall shelter) and recommends radioprotective tablets. |
| **I** — Isolation & Confinement | Circadian desynchrony, sleep loss, stress | Evaluates HRV, hydration and sleep in the **MindCare** stress engine and advises blue light (**480 nm**) in the cabin. |
| **D** — Distance from Earth | Signal delay from 1.3 s (Moon) to 14 min (Mars) | Core logic runs 100% locally. The **Mission** screen simulates four link states, including a full communication blackout. |
| **G** — Gravity Fields | Fluid shift, cardiovascular deconditioning, bone loss | The body HUD shows bone strength and spine elongation (**+4.2 cm**). Daily ARED, T2 treadmill and CEVIS cycle sessions counter the effects. |
| **E** — Closed & Hostile Env. | SANS, intracranial hypertension | Monitors optic nerve pressure. Above **18 mmHg** an advisory is raised, and the autopilot can start an **LBNP** session before the limit is reached. |

---

## ⚡ Core Features

* **🩺 Live biometrics (10 metrics):** heart rate, HRV, systolic blood pressure, blood glucose, body temperature, SpO₂, optic nerve pressure (SANS), radiation dose, hydration, bone strength. Each has a nominal range and hard limits.
* **🧬 Holographic body view:** custom `Canvas` renderer with pulse animation on problem areas, plus a live heart monitor.
* **🧠 Autonomous triage:** rule-based engine producing tiered advisories (`NOMINAL`, `MEDIUM`, `HIGH`, `CRITICAL`) with concrete actions and a prioritised "What to do now" list.
* **🤖 Autopilot:** automatically performs countermeasures (water, breathing, LBNP) when a metric approaches its limit, with cooldowns and daily limits.
* **📈 History & Forecast:** `TrendEngine` keeps a rolling history, computes slope and direction, and extends the line forward to warn before a limit is crossed.
* **🏋️ Countermeasures & Activity Log:** ARED strength training, T2/CEVIS cardio, LBNP, water, meals, breathing and sleep. The journal records what was *really* done versus what was planned and feeds the report for the doctor.
* **💊 Pharmacy:** a small catalogue of countermeasure supplements with their effects on metrics.
* **🛰️ Mission & latency simulation:** LEO (ISS), Lunar Gateway, Mars Transit and Solar Conjunction (no link with Earth). The UI adapts to the signal delay.
* **🔐 Merkle-Delta Sync Vault:** every mission minute produces a micro-packet containing only the *delta* from the previous one (fixed-point, zig-zag + varint). Packet hashes (SHA-256) form a Merkle tree. After a blackout only the 32-byte root is sent to Earth. On a mismatch, Earth walks down the tree, finds the corrupted packet and requests only that one again. A visual tree view is included.
* **👥 Crew mesh network:** a simulated Bluetooth LE/UWB crew network (3 crew members: Commander, Engineer, Medic). Devices exchange heartbeats. If vitals are critical and "I'm OK" is not confirmed within 60 s, the device sends an emergency packet to everyone. Packets are encrypted with **AES-256-GCM**. The radio channel itself is simulated.
* **🧘 VITAL MindCare:** transparent rule-based stress assessment (no neural networks, no network access), breathing exercises, mood check-ins and tools to help a crewmate.
* **📚 Sources panel:** the scientific basis (NASA HRP, CSA) with an in-app web browser (`javafx-web`) and a fallback to the system browser.
* **🎛️ Orbit menu UI:** eight screens: Crew Hologram, Status & Actions, Log, History & Forecast, Mission, Crew, Sources, Psychological Support.

---

## 🏛️ Architecture & Design

A lean standard Java stack: JavaFX plus the JDK only (`javax.crypto`, `java.security`, `javax.sound`). No Spring, no database, no cloud SDKs.

```
src/main/java/nasa/spaceapps/aegis/
│
├── Launcher.java              # Entry point for the shaded JAR (avoids the JavaFX module issue)
├── AegisBioApp.java           # JavaFX app, screens, mission clock, triage, autopilot, CSV import.
│                              #   Nested domain types: MetricType, MissionLocation,
│                              #   TelemetryPoint, ClinicalProtocol, Activity, Effect, Pill
│
├── [Engines — no JavaFX dependency]
│   ├── TrendEngine            # Rolling history, slope, direction, forecast
│   ├── StressEngine           # MindCare rule-based stress assessment
│   ├── MerkleDeltaVault       # Delta packets, Merkle tree, verify & repair
│   ├── CrewMeshNetwork        # Heartbeats, emergency packets, AES-256-GCM
│   ├── CrewMemberState        # Per-astronaut state and status
│   └── ActivityJournal        # Planned vs. actual activity log
│
├── [Visualisation & UI]
│   ├── AstronautView          # Holographic body renderer
│   ├── HeartMonitor           # Live ECG-style canvas
│   ├── MissionMapCanvas       # Mission / link map
│   ├── MeshMapCanvas          # Crew mesh map
│   ├── MerkleTreeView         # Merkle tree visualiser
│   ├── OrbitMenu, HoloUi, ChoiceBar, CrewCardComponent, CrewMeshPanel, MindCarePanel
│   └── MeshSound              # Alarm sounds (javax.sound)
│
├── [Sources]
│   ├── SpaceSources           # RIDGE hazards, risks and studies with references
│   ├── SourcesPanel, SourceBrowserWindow
│   └── SourceLinks            # WebView with system-browser fallback
│
src/main/resources/
├── nasa_telemetry_sample.csv  # Sample NASA-style data
├── demo_forecast.csv          # Scenario for the forecast demo
├── stress_test.csv            # Scenario for the stress / MindCare demo
└── images/crew_01..03.png     # Crew avatars
```

### Visual Interface Standards
* **Background:** Deep Space Obsidian (`#080C14` / `#0E1726`) to preserve dark adaptation in low-light cabins.
* **Nominal:** Bioluminescent Emerald (`#10B981`)
* **Warning:** High-Orbit Amber (`#F59E0B`)
* **Critical:** Solar Flare Crimson (`#EF4444`)

---

## 🚀 Quick Start

### Prerequisites
* **JDK 21** or newer
* **Apache Maven 3.9+**

### Run from source

```bash
git clone https://github.com/MaykaXX/aegis-bio-space-health.git
cd aegis-bio-space-health
mvn clean compile
mvn javafx:run
```

### Build a runnable JAR

```bash
mvn clean package -DskipTests
java -jar target/aegis-bio-space-health-1.0.0.jar
```

The shaded JAR uses `Launcher` as its main class.

### Windows executable
Pushing a tag that matches `v*` (for example `v1.0.0`) triggers the **Build Windows EXE** GitHub Actions workflow. It builds the JAR, packages it with `jpackage` into an `AEGIS-BIO` app image, and publishes it as a GitHub Release.

---

## 📊 CSV Data Import

Click **"📂 Load data from file (CSV)"** on the **Mission** screen to load records into the live telemetry.

Format (`METRIC_CODE` must match a `MetricType` name):

```csv
METRIC_CODE,VALUE,UNIT,SOURCE_MISSION
ICP_OPTIC,21.5,mmHg,Artemis-II-Simulation
RADIATION_DOSE,112.0,mSv,SPE-Event-OSDR
HEART_RATE,92.0,bpm,CEVIS-Ergometer
HRV,34.0,ms,Cardio-Deconditioning
```

Supported codes: `HEART_RATE`, `HRV`, `BLOOD_PRESSURE`, `BLOOD_GLUCOSE`, `BODY_TEMP`, `SPO2`, `ICP_OPTIC`, `RADIATION_DOSE`, `HYDRATION`, `BONE_DENSITY`.

Bundled examples are in `src/main/resources/`:

| File | Purpose |
|---|---|
| `nasa_telemetry_sample.csv` | SANS + radiation event scenario (triggers advisories) |
| `demo_forecast.csv` | Baseline for the trend/forecast demo |
| `stress_test.csv` | High-stress scenario for MindCare |

> The sample files are synthetic and only follow an OSDR-like layout. They are not real NASA flight data.

---

## 🔮 Roadmap

- [ ] **Edge AI Vision Engine:** on-device analysis of OCT retinal scans for SANS.
- [ ] **Persistent flight blackbox:** encrypted local storage (e.g. SQLite) for 1000+ day missions.
- [ ] **Real sensor and radio integration:** replace simulated sensors and the simulated BLE/UWB link with real hardware interfaces.
- [ ] **Unit tests** for the engines (`TrendEngine`, `StressEngine`, `MerkleDeltaVault`, `CrewMeshNetwork`), which are already free of JavaFX dependencies.
- [ ] **Localisation** (UI language switch).

---

<div align="center">

**Developed for the NASA International Space Apps Challenge 2026**
*Safeguarding Human Health on the Journey to the Moon and Mars*

</div>
