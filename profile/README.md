# Indexo Health

**Contactless fiber-optic under-mattress sensors & factory-paired SpO₂ rings with an open HTTP REST API** — purpose-built for home care, senior living, and remote patient monitoring (RPM) platforms.

- **Website**: [indexo.health](https://indexo.health/?utm_source=github&utm_medium=org_profile)
- **Open API Documentation (No Sign-Up Required)**: [indexo.health/docs/api/en](https://indexo.health/docs/api/en?utm_source=github&utm_medium=org_profile)
- **Quickstart & Sample Payloads**: [`indexo-api-examples`](https://github.com/Indexo-health/indexo-api-examples)
- **Evaluation Units (1–5 units)**: [Request Evaluation Kit](https://indexo.health/contact?utm_source=github&utm_medium=org_profile)

---

## Why Care & RPM Platforms Integrate Indexo Health

| Capability | Details |
| :--- | :--- |
| **Sensing Modality** | Under-mattress fiber-optic ballistocardiography (BCG) — zero wearables, zero cameras, zero charging for the bed sensor |
| **Single-API Bed + SpO₂** | **Basic** (`WS03` Wi-Fi / `CS03` 4G LTE eSIM) for bed sensing; **Pro** (`AW03` Wi-Fi / `AS03` 4G LTE eSIM) adds a factory-paired SpO₂ ring under the **same cloud REST API** |
| **Connectivity** | 2.4 GHz Wi-Fi or **4G LTE eSIM** (no home Wi-Fi required for elderly home care) |
| **Privacy-First Telemetry** | Pure device-ID architecture — no PII required on Indexo servers |
| **Technology Lineage** | Backed by 10+ years of fiber-optic sensing R&D (DARMA technology lineage) |

---

## Integration Scope (Honest Boundaries)

- **Available Today (13 Standard Cloud HTTP Endpoints)**: Authentication, device listing, online/in-bed/out-of-bed status & history, 1 Hz live heart/respiration/motion (`±3 bpm` / `±2 rpm` in bed at rest), minute-level & daily vitals, nightly sleep reports (stages, sleep efficiency, bed-exit count), and Pro ring status, 1 Hz SpO₂ series, ODI3/ODI4, desaturation events, and estimated AHI reliability flags.
- **By Project**: Webhook / WebSocket push delivery, 500 Hz raw BCG waveforms, extended HRV breakdowns, multi-night baseline endpoints, seat cushion / blood pressure API integration, and regional dedicated cloud hosting.
- **Regulatory Scope**: Indexo Health hardware and APIs are positioned for **non-diagnostic wellness and remote monitoring** integration. Target-market certifications are scoped per deployment.

---

## Start Evaluating in Minutes

1. Browse the live [Open API Docs](https://indexo.health/docs/api/en?utm_source=github&utm_medium=org_profile) and inspect real JSON fixtures in [`indexo-api-examples`](https://github.com/Indexo-health/indexo-api-examples).
2. Run the zero-dependency Python, Node.js, or cURL quickstart scripts against your sandbox/evaluation credentials.
3. Need 1–5 evaluation units or sandbox access? Reach out via [indexo.health/contact](https://indexo.health/contact?utm_source=github&utm_medium=org_profile).
