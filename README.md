# World Monitor

**A real-time global intelligence dashboard** that brings AI-assisted news analysis, geopolitical monitoring, and critical infrastructure tracking together in one situational-awareness interface.

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

<p align="center">
  <a href="https://github.com/bill143/dashboard_monde"><strong>Source code</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/bill143/dashboard_monde/releases"><strong>Releases</strong></a>
</p>

![World Monitor Dashboard](docs/images/worldmonitor-7-mar-2026.jpg)

---

## Features

- **500+ news feeds** across 15 categories, summarized by AI into briefings
- **Two map engines** — a 3D globe (globe.gl) and a flat WebGL map (deck.gl) with 45 data layers
- **Cross-domain correlation** — detects convergence across military, economic, disaster, and escalation signals
- **Country intelligence index** — composite risk score based on 12 signal categories
- **Financial radar** — 92 global exchanges, commodities, crypto, and a seven-signal market composite
- **Local AI** — run everything with Ollama; no API key required for local inference
- **Five variants** from one codebase: world, tech, finance, commodities, and positive news
- **Native desktop app** (Tauri 2) for macOS, Windows, and Linux
- **21 languages**, including native-language feeds and right-to-left support

---

## Quick start

```bash
git clone https://github.com/bill143/dashboard_monde.git
cd dashboard_monde
npm install
npm run dev
```

Open [localhost:5173](http://localhost:5173). No environment variables are required for basic use.

To develop a specific variant:

```bash
npm run dev:tech       # Technology variant
npm run dev:finance    # Finance variant
npm run dev:commodity  # Commodities variant
npm run dev:happy      # Positive-news variant
```

---

## Technology stack

| Area | Technologies |
|---|---|
| **Frontend** | TypeScript, Vite, globe.gl + Three.js, deck.gl + MapLibre GL |
| **Desktop** | Tauri 2 (Rust) with a Node.js sidecar |
| **AI/ML** | Ollama / Groq / OpenRouter, Transformers.js (in the browser) |
| **API contracts** | Protocol Buffers (92 protos, 22 services), sebuf HTTP annotations |
| **Deployment** | Vercel Edge Functions (60+), Railway relay, Tauri, PWA |
| **Caching** | Redis (Upstash), three-tier cache, CDN, service worker |

---

## Flight data

Flight data is provided by [Wingbits](https://wingbits.com), an ADS-B data provider.

---

## Data sources

The dashboard aggregates more than 65 external data sources covering geopolitics, finance, energy, climate, aviation, cybersecurity, military activity, infrastructure, and current intelligence.

---

## Contributing

```bash
npm run typecheck        # Type-check the project
npm run build:full       # Create a production build
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and contribution guidance.

---

## License

**AGPL-3.0** for non-commercial use. A **commercial license** is required for commercial use.

| Use case | Permitted? |
|---|---|
| Personal use, research, or education | Yes |
| Non-commercial self-hosting | Yes, with attribution |
| Non-commercial forking and modification | Yes; share source under AGPL-3.0 |
| Commercial use, SaaS, or rebranding | Requires a commercial license |

See [LICENSE](LICENSE) for the full terms.

> This repository is a fork of [WorldMonitor](https://github.com/koala73/worldmonitor), an open-source project by Elie Habib.
>
> Adapted by [Grominet95](https://github.com/Grominet95/dashboard_monde).
