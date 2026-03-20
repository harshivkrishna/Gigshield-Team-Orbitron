# Development Plan & Timeline

![GigShield Development Timeline](./gigshield_development_timeline.svg)

The 6-week hackathon is divided into three 2-week phases, each with a specific theme, a defined set of deliverables, and a public video submission.

---

## Phase 1 — Ideation & foundation (March 4 – 20)

**Theme:** Ideate & Know Your Delivery Worker

This phase is dedicated entirely to research, design, and documentation. No production code is written. The goal is to have a fully thought-through system before a single line of code is committed.

**Week 1 (Mar 4 – 10):**

- Finalize persona: food delivery workers on Zomato/Swiggy
- Define all disruption categories and their validation requirements
- Design the weekly premium model with worked examples
- Design the payout calculation framework with all caps and formulas
- Map out the 5-phase mobile app workflow
- Map out the 5-phase admin dashboard workflow

**Week 2 (Mar 11 – 20):**

- Create the full system architecture diagram (mobile + dashboard + external integrations)
- Define all parametric triggers with thresholds and API sources
- Write the complete `README.md` covering all sections
- Set up GitHub repository with correct folder structure
- Create wireframes for the mobile app (chatbot, evidence capture, SOS widget)
- Create wireframes for the admin dashboard (claims queue, analytics, fraud graph, heatmap)
- Record and upload the 2-minute strategy video

**Deliverables due March 20:**

- `README.md` in GitHub repository
- Link to public GitHub repository
- 2-minute strategy video (publicly accessible link)

---

## Phase 2 — Automation & protection (March 21 – April 4)

**Theme:** Protect Your Worker

This phase builds the working prototype covering all four core features: worker onboarding, policy management, premium calculation, and claims management.

**Week 3 (Mar 21 – 27):**

- Worker registration and onboarding flow (mobile app)
- Insurance policy creation interface
- Dynamic premium calculation engine (backend + UI)
- Basic mobile app claim flow: chatbot → evidence capture → submission
- Delivery platform mock API integration

**Week 4 (Mar 28 – Apr 4):**

- Build 3–5 parametric trigger integrations using public APIs:
  - OpenWeatherMap (heavy rain / heat)
  - TomTom Traffic (congestion / road closure)
  - OpenAQ (air quality / AQI)
  - Government feed mock (curfew / strike simulation)
  - Peer corroboration query (PostgreSQL)
- Basic validation pipeline (Stage 1 + Stage 2)
- Claim lifecycle state machine (Submitted → Validating → Scoring)
- Record and upload the 2-minute demo video

**Deliverables due April 4:**

- Executable source code demonstrating:
  - Registration process
  - Insurance policy management
  - Dynamic premium calculation
  - Claims management
- 2-minute demo video (publicly accessible link)

---

## Phase 3 — Scale & optimise (April 5 – 17)

**Theme:** Perfect for Your Worker

This phase completes the full platform with advanced fraud detection, instant payouts, and the final dashboards for both workers and administrators.

**Week 5 (Apr 5 – 10):**

- Advanced fraud detection:
  - XGBoost Ensemble Classifier (trust score 0–1)
  - GPS telemetry analysis (teleport detection, map-matching)
  - EXIF forensics + ELA detection
  - Tesseract OCR + SerpAPI reverse image search
  - Neo4j Fraud Ring Knowledge Graph
  - SHAP explainability integration (top-3 decision drivers per claim)
  - Immutable audit ledger (QLDB)

**Week 6 (Apr 11 – 17):**

- Razorpay test mode integration (instant micro-payout + weekly batch)
- Admin dashboard (React.js):
  - Real-time claim processing feed (WebSocket)
  - Predictive risk heatmaps (D3.js)
  - Fraud graph visualizer (Neo4j node-link)
  - Claim review interface with SHAP reasons
- Worker dashboard:
  - Active weekly coverage status
  - Earnings protected this week
  - Claim history and appeal flow
- End-to-end testing: simulate a disruption trigger → claim → payout
- Record and upload the 5-minute final demo video
- Prepare and export the final pitch deck (PDF)

**Deliverables due April 17:**

- Complete executable source code (entire platform)
- 5-minute walkthrough demo video demonstrating:
  - Simulated external disruption trigger (fake rainstorm)
  - Automated AI claim approval
  - Instant payout process
- Final pitch deck (PDF) covering:
  - Delivery persona
  - AI and fraud architecture
  - Business viability of the weekly pricing model
