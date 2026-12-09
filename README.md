<div align="center">

# T.U.L.I.P. — Local-First Wearable Hardware & AI Ecosystem

**Sub-40 g ESP32-S3 camera pendant and charging dock routing through phone Whisper Nano + Tailscale to a local RTX 4060 Ollama/Neo4j workstation.**

<p>
  <img src="https://img.shields.io/badge/Domain-Local--First_Wearable_AI-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Prototype_Hardware_%2B_Bridge_Codec_Active-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `tulip-wearables`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `tulip-wearables-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Commercial AI wearables stream continuous audio and camera footage to third-party cloud servers, creating severe privacy exposure, recurring subscription fees, and high-latency cloud round-trips.

### The Solution
**T.U.L.I.P.** is a **local-first wearable hardware & AI ecosystem**: a `~38 g` (`42 × 42 × 14 mm`) ESP32-S3 Sense camera/mic pendant paired with a custom charging valet dock, routing through a Galaxy S24 FE (**Whisper Nano + Tailscale**) to a private home RTX 4060 workstation (**Ollama, Neo4j, FastMCP**) for spoken earbud summaries.

### Key Capabilities
- **Local-First Wearable AI**: Audio and visual context stay on your own phone and home RTX 4060 workstation — zero third-party cloud.
- **Compact 38 g Pendant Hardware**: 42 × 42 × 14 mm enclosure with OV2640, PDM/I2S mics, tactile switches, 600 mAh LiPo, and custom charging valet dock.
- **Tested Bridge & Frame Codec**: Verified phone-to-workstation bridge contract and binary frame codec powering spoken earbud summaries.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Pendant Form Factor** | `42 × 42 × 14 mm (~38 g)` | XIAO ESP32-S3 Sense (OV2640 + PDM), INMP441 I2S mic, 600 mAh LiPo (~3.9h stream) |
| **Prototype BOM** | `₹3,451 (Dec 2026)` | Clean BOM with zero missing LDOs and printable Fusion/STEP dock enclosures |
| **Visual & Firmware Artifacts** | `17 renders + frame codec` | Tested binary frame codec, phone-to-workstation bridge contract & firmware scaffold |
| **Privacy Model** | `100% self-hosted` | Tailscale encrypted tunnel straight to your own RTX 4060 GPU |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Pendant["T.U.L.I.P. Pendant (ESP32-S3 Sense)"] --> Phone["Galaxy S24 FE (Whisper Nano + Tailscale)"]
  Phone --> WS["Workstation (RTX 4060 · Ollama · Neo4j · FastMCP)"]
  WS --> Earbud["Spoken Summary -> Earbud + Cards -> Phone"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Pen as T.U.L.I.P. Pendant (ESP32-S3)
  participant Phone as Galaxy S24 FE (Whisper + Tailscale)
  participant WS as Home Workstation (Ollama + Neo4j + FastMCP)
  participant Bud as Bluetooth Earbud
  Pen->>Phone: Stream audio/frame via tested binary codec
  Phone->>Phone: Transcribe speech locally (Whisper Nano)
  Phone->>WS: Send encrypted context over Tailscale
  WS-->>Bud: Brief spoken summary
  WS-->>Phone: Rich context cards on phone screen
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Docked: Charging Valet Tray
  Docked --> Standby: Worn (~38g Pendant)
  Standby --> Capturing: Tactile Switch / Wake
  Capturing --> Transcribed: Phone Whisper Nano
  Transcribed --> Reasoned: RTX 4060 Ollama + Neo4j
  Reasoned --> Standby: Spoken Summary -> Earbud
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **ESP32-S3 Pendant** | Firmware & Binary Codec | Low-power audio/image capture streaming over BLE/Wi-Fi using tested frame codec. |
| **Phone Relay** | Whisper Nano + Tailscale | On-phone speech-to-text transcription and encrypted Tailscale tunnel to workstation. |
| **Workstation Brain** | Ollama + Neo4j + FastMCP | Local LLM reasoning, personal knowledge graph memory, and tool invocation. |
| **Dock & Mechanical CAD** | Fusion 360 / STEP / STL | Valet charging tray, printable STL meshes, and 17 industrial product renders. |

### Technology Stack
`ESP32-S3 Sense` `C++ Firmware` `Whisper Nano` `Tailscale` `Ollama` `Neo4j` `FastMCP` `Fusion 360 / STL`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Hardware CAD, BOM & 17 Product Renders** | `Completed` | Updated charging dock F3D/STEP/STL and fixed BOM CSV/LDO specs. |
| **Bridge Contract, Frame Codec & Firmware Scaffold** | `Completed` | Verified binary frame codec and phone-to-workstation bridge contract. |
| **V2 Consumer Benchmark & Enclosure Prototype** | `In Progress` | Print validation and end-to-end battery/latency tests. |

### Recent Release Notes

### Public Showcase & Spec Portal (2026-12-09)
- Published public hardware specs, architecture overview, and milestone log; CAD files, firmware, and bridge code stay private.

### Bridge Contract & Dock CAD Sync (2026-12-09)
- Added tested frame codec, bridge contract, firmware scaffold, charging dock STEP/STL updates, and 17 product renders.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Does T.U.L.I.P. use OpenAI or external cloud APIs?</strong></summary>

No — transcription runs on-phone via Whisper Nano and reasoning runs on your own workstation via Ollama + Neo4j.

</details>

<details>
<summary><strong>Where are the CAD/firmware files?</strong></summary>

Maintained privately in `tulip-wearables-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

