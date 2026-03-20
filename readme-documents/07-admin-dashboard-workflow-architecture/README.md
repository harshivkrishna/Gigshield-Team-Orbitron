# Admin Web Dashboard — Workflow & Architecture

The Admin Web Dashboard is the backend brain of GigShield. It receives every encrypted claim payload from the mobile app and routes it through five sequential processing phases — ingestion, validation, fraud detection, decisioning, and payout — before money moves. The system is built event-driven so a sudden flood of thousands of simultaneous claims during a city-wide disruption never crashes the core pipeline. Every decision made by the system is stored immutably for insurance compliance and full auditability.

## Workflow

![Admin Dashboard Workflow Phases](./admin_dashboard_workflow_phases.svg)

### Phase 1 — Data Ingestion & Pre-Processing

**Tech:** Apache Kafka · Node.js (Express) · AES-256 · Delivery platform REST API

The incoming encrypted payload from the mobile app is placed into an Apache Kafka topic immediately upon arrival — it is never processed synchronously. This event-driven ingestion model ensures the system remains stable when thousands of claims hit simultaneously during a mass disruption event. A consumer service decrypts the payload using AES-256, unpacks the GPS trace, media hashes, EXIF data, and chatbot transcript, and normalizes everything into a standardized internal schema. Simultaneously, the Platform Integration Gateway calls the delivery platform's REST API to verify the specific order, confirm the worker's active status, and retrieve the actual route taken — forming the first layer of cross-reference before any validation begins. Data minimization rules are enforced immediately: only fields required for claim adjudication are retained; all surplus data is flagged for deletion per the retention policy.

### Phase 2 — Multi-Source Validation & Cross-Referencing

**Tech:** OpenWeatherMap API · Copernicus GloFAS · OpenAQ · TomTom · Google Maps API · RTI municipal feeds · LLM OSINT scraper (OpenAI)

The system verifies that the reported disruption actually exists in the real world. External API calls are made in parallel based on disruption type. For weather claims, OpenWeatherMap confirms severity at the worker's exact GPS coordinates; GloFAS confirms flood alerts; OpenAQ confirms AQI breach for pollution claims. For infrastructure claims, TomTom and Google Maps Traffic APIs confirm congestion levels, road closures, and movement speed expectations at the location and time of claim. For social disruptions, the Government Feed Connector queries municipal RTI feeds for official curfew orders, while the LLM OSINT Scraper actively monitors local news and social media for geotagged keyword spikes — "strike", "bandh", "curfew" — in the worker's area. Minimum requirements are also checked here: order identifiers, timestamps, GPS trace, and incident statement must all be present and internally consistent before the claim advances.

### Phase 3 — Deep Fraud Detection & Scoring

**Tech:** Python · XGBoost (Gradient-boosted ensemble) · NTP servers · Tesseract OCR · SerpAPI (reverse image search) · Neo4j · Error-Level Analysis (ELA)

This is the most computationally intensive phase. Every technical signal is analyzed in parallel. The Data Authenticity Checker compares device timestamps against NTP servers to detect clock drift, runs Error-Level Analysis on submitted media to detect JPEG re-encoding (a signal of image manipulation), and verifies EXIF integrity end-to-end. The GPS & Telemetry Analyzer checks for impossible coordinate jumps (teleportation patterns), verifies that the route follows actual roads via map-matching, and cross-references GPS against cell-tower metadata. The Multimedia OCR & Reverse Search module uses Tesseract to extract text from signboard photos and verifies it against the claimed delivery address; SerpAPI runs reverse image searches to flag photos that exist online as stock images. The Fraud Ring Knowledge Graph in Neo4j deduplicates external events by assigning unique event_ids and maps connections between workers sharing devices, images, or coordinated claim patterns. All engineered features are fed into the XGBoost Ensemble Classifier, which outputs a final trust score from 0 to 1.

### Phase 4 — Decisioning & Explainability

**Tech:** Python decision engine · SHAP (SHapley Additive exPlanations) · PostgreSQL · Immutable audit ledger (QLDB)

The trust score from Phase 3 drives an auditable decision table:

| Trust Score | Action |
|-------------|--------|
| ≥ 0.85 | Auto-approve + instant micro-payout triggered |
| 0.60 – 0.85 | Route to human review queue |
| 0.30 – 0.60 | Request additional evidence; rescore on resubmission |
| Below 0.30 | Deny claim; fraud flag raised; worker notified |

For every decision — automated or human — the system generates an explainable output using SHAP values, storing the top 3 feature contributions that drove the decision (e.g., "EXIF timestamp mismatch", "GPS off-road pattern", "peer corroboration confirmed"). This is mandatory for insurance compliance. Raw evidence, derived signals, model version, and rule version used are all written to an immutable append-only QLDB audit ledger. Workers with scores in the 0.30–0.60 band can submit additional evidence via a one-click appeal flow; the claim is re-scored from Phase 3 on resubmission.

### Phase 5 — Payouts, Premiums & Analytics

**Tech:** Razorpay (test mode / production) · Python weekly batch processor · React.js dashboard · WebSocket (real-time updates)

Once a claim is approved, the payout mode depends on trust score and evidence:

- Trust score ≥ 0.85 with mandatory evidence: the Parametric Automation Trigger fires instantly via Razorpay, crediting up to 50% of the Final Payout to the worker within minutes as a micro-payout
- All remaining validated claims are queued and settled every Friday/Saturday via the Weekly Batch Processor
- Post-review payouts (0.60–0.85 band, human-approved) are disbursed within 48 hours

The Dynamic Premium Calculator simultaneously updates the worker's risk profile for the following week, recalculating the weekly premium based on updated claim history, zone risk data, and the current week's disruption patterns. Administrators monitor all of this through the React.js dashboard, which receives real-time updates via WebSocket connections — claim processing rates, fraud detection statistics, payout volumes, and predictive risk heatmaps for the coming week.

---

## Architecture

![Admin Dashboard Architecture Layers](./admin_dashboard_architecture_layers.svg)

The admin dashboard is structured across seven distinct layers.

### Layer 1 — Presentation & UI

**Tech:** React.js · Tailwind CSS · WebSocket · D3.js / Recharts

| Component | Responsibility |
|-----------|----------------|
| Real-time analytics dashboard | Renders live claim processing metrics, fraud detection rates, payout volumes, and parametric event triggers via WebSocket |
| Predictive risk heatmap | Geo-zone map view visualizing areas with upcoming high-risk disruptions based on weather forecasts and historical claim density |
| Claim review interface | Displays submitted claim alongside explainable output; shows the top 3 SHAP-derived reasons that drove the automated decision (e.g., "photo EXIF missing") |
| Fraud graph visualizer | Renders interactive Neo4j node-link diagrams allowing forensic teams to explore coordinated fraud rings, shared devices, and shared image vectors |

### Layer 2 — Ingestion & API Gateway

**Tech:** Apache Kafka · Node.js (Express) · AES-256

| Component | Responsibility |
|-----------|----------------|
| Message broker | Apache Kafka topic receives all incoming encrypted mobile payloads; decouples ingestion from processing to prevent overload during mass disruption events |
| Platform integration gateway | Calls the delivery platform REST API to verify order identifiers, confirm worker status, and retrieve actual route taken |
| Decrypt & payload parser | Decrypts AES-256 payload; unpacks GPS trace, EXIF hashes, media hashes, and chatbot transcript; normalizes into internal schema |

### Layer 3 — Orchestration

**Tech:** Python (FastAPI) · PostgreSQL · Redis (state cache)

| Component | Responsibility |
|-----------|----------------|
| Claim lifecycle manager | Tracks claim state machine: Submitted → Validating → Scoring → Human Review → Approved / Denied; persisted in PostgreSQL |
| Auditable decision engine | Executes the final judgment using the strict score-based decision table; routes borderline claims (0.60–0.85) to the human review queue |
| Dynamic trust profiler | Maintains historical profiles per worker; autonomously tightens auto-approval thresholds for new or suspicious accounts; relaxes them for veterans with consistent legitimate claim history |

### Layer 4 — Validation & OSINT

**Tech:** REST API adapters · OpenAI GPT API · Python async workers

| Component | Responsibility |
|-----------|----------------|
| Environmental API adapter | Connects to OpenWeatherMap, Copernicus GloFAS (flood), and OpenAQ (air quality) to confirm disruption severity at the worker's exact GPS zone |
| Traffic API adapter | Pings TomTom and Google Maps Platform to confirm congestion levels, road closures, and abnormal movement speed at the claimed location and time |
| Government feed connector | Monitors municipal RTI feeds and open government data portals for official curfew declarations and election zone notifications |
| LLM OSINT scraper | Uses OpenAI GPT API to scrape and summarize local news and social media; detects geotagged spikes in keywords like "strike", "bandh", "curfew" in the worker's area |

### Layer 5 — Fraud Detection & ML

**Tech:** Python · XGBoost · Tesseract OCR · SerpAPI · Neo4j · scikit-learn · SHAP

| Component | Responsibility |
|-----------|----------------|
| Data authenticity checker | Compares device timestamps against NTP servers; runs ELA on media to detect JPEG re-encoding; verifies SHA-256 hash integrity end-to-end |
| GPS & telemetry analyzer | Detects impossible coordinate jumps (teleportation); verifies map-matching (route follows real roads); cross-references GPS against cell-tower metadata |
| OCR & reverse image search | Tesseract extracts text from signboards to verify delivery address; SerpAPI reverse image search flags photos found online as stock images |
| Ensemble classifier | XGBoost gradient-boosted model processes engineered features (gps_spoof_score, ela_score, timestamp_drift, peer_corroboration, claim_frequency_ratio) and outputs a trust score 0–1; SHAP generates top 3 decision drivers |
| Fraud ring knowledge graph | Neo4j graph database maps connections between workers; deduplicates events by event_id; detects claim stacking and coordinated peer manipulation |

### Layer 6 — Financial

**Tech:** Razorpay API (test mode / production) · Python batch processor · Celery

| Component | Responsibility |
|-----------|----------------|
| Parametric automation trigger | Fires instantly when trust score ≥ 0.85 with mandatory evidence; initiates micro-payout via Razorpay within minutes (up to 50% of Final Payout) |
| Weekly payout batch processor | Celery-scheduled job runs every Friday/Saturday; processes all remaining validated claims; sends bulk payout via Razorpay |
| Dynamic premium calculator | Recalculates the worker's weekly premium post-claim using updated risk factors, zone data, claim history, and 7-day weather forecast adjustments |

### Layer 7 — Storage & Compliance

**Tech:** PostgreSQL · AWS S3 (AES-256 at rest) · Amazon QLDB · Background Celery worker

| Component | Responsibility |
|-----------|----------------|
| Immutable audit ledger | QLDB append-only store; records raw evidence references, derived signals, model version, rule version, and full decision rationale for every claim |
| Encrypted blob storage | AWS S3 bucket with AES-256 server-side encryption stores all submitted photos, videos, GPS logs, and chatbot transcripts |
| Privacy minimization worker | Celery background job enforces data retention policy; automatically redacts high-frequency GPS logs and unneeded evidence after claim closure; maintains compliance with data protection regulations |

---

## Key Design Properties

| Property | Implementation |
|----------|----------------|
| Event-driven ingestion | Apache Kafka prevents server overload during mass disruption events |
| Full explainability | SHAP top-3 reasons stored per decision for insurance compliance |
| Immutable audit trail | QLDB append-only ledger; every rule version and model version logged |
| Real-world verification | 4 external API categories queried in parallel before scoring |
| Fraud ring detection | Neo4j graph maps shared devices, images, and peer coordination |
| Dynamic risk profiling | Per-worker trust thresholds adjust based on claim history |
| Instant + weekly payouts | Razorpay handles both micro-payouts and weekly batch settlements |
| Privacy compliance | Background worker enforces data minimization post-claim closure |
