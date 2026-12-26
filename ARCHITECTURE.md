# LibQ Technical Architecture

## 1. Design Goals
- **Zero-Friction Front Desk:** Every core operation (admission, seat assignment, fee logging, receipt dispatch) completes in under 30 seconds.
- **Voice-First Accessibility:** Built for Tier-2/3 Indian operators who prefer speaking in Hindi or Hinglish over filling multi-page English forms.
- **Multi-Tenant Isolation:** Strict logical separation across branches and business verticals (Library, Gym, Hostel, Coaching) within a unified relational backend.
- **Auditable AI Actions:** Every AI-driven state change (e.g., logging a payment or updating a seat) is orchestrated via structured LangGraph nodes and traced in LangSmith.

## 2. Core Modules
1. **Capacity & Hall Engine:** Maps physical resources (seats, shifts, rooms, beds, batches) with real-time color-coded payment states.
2. **Bulk Onboarding Pipeline:** Parses legacy Excel/CSV ledgers to migrate businesses off spreadsheets without manual re-entry.
3. **Agentic Voice Console:** Converts Hindi/Hinglish speech to structured intents, validates parameters against database state, and confirms updates via TTS.
4. **WhatsApp Receipt Engine:** Automatically triggers payment confirmations and renewal alerts upon ledger updates.
5. **Health & Uptime Monitoring:** Automated endpoint checks ensuring continuous availability across the Render backend and static frontend.
