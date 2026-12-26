# LibQ Agent — AI Operating System for Monthly-Subscription Businesses

> **Hack Uttar Pradesh 2026 Submission**  
> **Live Demo:** [https://libq.in/agent](https://libq.in/agent) · **Pilot:** SJ Cubicles, Ramnagar, Varanasi (~200 active students)

LibQ is a voice-first, WhatsApp-native operating system built for India's neighborhood monthly-subscription businesses—starting with self-study libraries and scaling across gyms, hostels/PGs, coaching centers, coworking spaces, tiffin/mess services, and hobby academies.

---

## The Problem

Thousands of local recurring-billing businesses in Tier-2 and Tier-3 India still run on paper registers and manual spreadsheets, resulting in:
- Seat, bed, or batch allocation conflicts and stale records
- Missed monthly fee renewals due to manual follow-ups
- Payment disputes caused by handwritten or unrecorded receipts
- High friction from English-heavy, complex desktop accounting tools

## The Solution (`libq.in/agent`)

LibQ replaces registers with a fast, single-screen operational dashboard paired with Hindi/Hinglish voice workflows and automated WhatsApp billing:

- **Single-Page 200-Seat Visual Hall View:** Track occupied, vacant, paid, pending, and overdue seats at a glance.
- **Complete Admission & Migration Flow:** Capture member details, ID proof, shift, and plan—or bulk-import existing Excel/CSV sheets in minutes.
- **Live WhatsApp Automation:** Verified pipeline sending real-time notifications and automatic digital payment receipts.
- **Hindi & Hinglish Voice AI Console:** Speech-to-Text (STT) and Text-to-Speech (TTS) assistant so non-technical operators can update records hands-free.
- **Multi-Business Switchboard:** One shared recurring-billing engine adaptable across:
  - Self-Study Libraries *(Live Pilot)*
  - Gyms & Fitness Studios *(Switchboard Ready)*
  - Hostels & PGs *(Switchboard Ready)*
  - Coaching & Tuition Centers, Coworking Spaces, Tiffin/Mess & Hobby Studios *(Expansion)*

---

## Live Pilot Traction

- **Venue:** SJ Cubicles (Self-Study Library), Sangat Maidan, Ramnagar, Varanasi
- **Scale:** ~200 active students managed in daily operations
- **Verified Features in Production:** Live WhatsApp integration, automatic payment receipts, real-time notifications, and email/mobile OTP login.

---

## System Architecture

```mermaid
flowchart LR
    U[Business Operator] -->|Web / Voice Hindi-Hinglish| FE[Frontend UI - libq.in/agent]
    FE -->|REST API / OTP Auth| BE[Python & Django Backend - Render]
    BE -->|Tool Execution| AG[LangChain & LangGraph Agent]
    AG -->|Tracing & Evals| LS[LangSmith Observability]
    BE -->|Tenant-Isolated Data| DB[(PostgreSQL / AlloyDB)]
    BE -->|Auto Receipts & Alerts| WA[WhatsApp Notification Pipeline]
    WA --> M[Students / Members]
```

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for full technical details and [`docs/ROADMAP.md`](docs/ROADMAP.md) for our 90-day and 6-month execution plan.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & API** | Python, Django, REST APIs, Multi-Tenant Data Isolation |
| **AI & Agentic Layer** | LangChain, LangGraph, LangSmith (tracing & evaluation), Hindi/Hinglish STT & TTS |
| **Database** | PostgreSQL / AlloyDB-ready relational schema |
| **Messaging** | Automated WhatsApp receipt & live notification pipeline |
| **Deployment & Ops** | Render (backend), GitHub Pages (frontend), Automated Uptime Monitoring |

---

## Contact & Links

- **Founder & Developer:** Aditya
- **Live Product:** [https://libq.in/agent](https://libq.in/agent)
- **Phone / WhatsApp:** +91 8840699057
- **Note:** Production source code is kept in a private repository for security and customer data protection; this repository serves as the public architecture, documentation, and hackathon showcase for **Hack Uttar Pradesh 2026**.
