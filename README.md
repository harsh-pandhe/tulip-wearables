<div align="center">

# T.U.L.I.P. — Local-First Wearable Hardware & AI Ecosystem

**Sub-40 g ESP32-S3 camera pendant and charging dock routing through phone Whisper Nano + Tailscale to a local RTX 4060 Ollama/Neo4j workstation.**

<p>
  <img src="https://img.shields.io/badge/Status-Prototype_Hardware_%2B_Bridge_Codec_Active-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `tulip-wearables`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `tulip-wearables-core`.

## Overview

T.U.L.I.P. Wearables: local-first wearable AI hardware suite (ESP32-S3 Sense pendant, BLE/frame codec, Whisper Nano, Tailscale, Ollama, Neo4j, FastMCP). Public specs, BOM summary & updates.

## Key Capabilities

- **Local-First Wearable AI**: Audio and visual context stay on your own phone and home RTX 4060 workstation — zero third-party cloud.
- **Compact 38 g Pendant Hardware**: 42 × 42 × 14 mm enclosure with OV2640, PDM/I2S mics, tactile switches, 600 mAh LiPo, and custom charging valet dock.
- **Tested Bridge & Frame Codec**: Verified phone-to-workstation bridge contract and binary frame codec powering spoken earbud summaries.

## High-Level Architecture

```mermaid
flowchart LR
  Pendant["T.U.L.I.P. Pendant (ESP32-S3 Sense)"] --> Phone["Galaxy S24 FE (Whisper Nano + Tailscale)"]
  Phone --> WS["Workstation (RTX 4060 · Ollama · Neo4j · FastMCP)"]
  WS --> Earbud["Spoken Summary -> Earbud + Cards -> Phone"]
```

## Technology Stack

| Component / Technology |
|---|
| `ESP32-S3 Sense` |
| `C++ Firmware` |
| `Whisper Nano` |
| `Tailscale` |
| `Ollama` |
| `Neo4j` |
| `FastMCP` |
| `Fusion 360 / STL` |

## Latest Updates

### Bridge Contract & Dock CAD Sync (2026-12-09)
- Added tested frame codec, bridge contract, firmware scaffold, charging dock STEP/STL updates, and 17 product renders.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
