# GigShield — AI & ML Integration

A comprehensive guide to every artificial intelligence and machine learning model, algorithm, and intelligent pipeline embedded in the GigShield income protection platform.

---

## Table of Contents

1. [Overview — Where AI/ML Lives in the System](#1-overview--where-aiml-lives-in-the-system)
2. [AI Chatbot & NLP Engine](#2-ai-chatbot--nlp-engine)
   - [Conversational Claim Triage](#21-conversational-claim-triage)
   - [Multilingual NLP & Voice Transcription](#22-multilingual-nlp--voice-transcription)
   - [Dynamic Form State Machine](#23-dynamic-form-state-machine)
3. [Edge AI Pipeline (On-Device)](#3-edge-ai-pipeline-on-device)
   - [Real-Time PII Blurring](#31-real-time-pii-blurring)
   - [AR Viewfinder Guidance](#32-ar-viewfinder-guidance)
4. [Fraud Detection ML Models](#4-fraud-detection-ml-models)
   - [Ensemble Classifier — Trust Scoring](#41-ensemble-classifier--trust-scoring)
   - [GPS & Telemetry Anomaly Detector](#42-gps--telemetry-anomaly-detector)
   - [Error-Level Analysis (ELA) — Image Forensics](#43-error-level-analysis-ela--image-forensics)
   - [Visual Scene Similarity Model](#44-visual-scene-similarity-model)
   - [OCR Pipeline](#45-ocr-pipeline)
   - [Statistical Behavioral Anomaly Detection](#46-statistical-behavioral-anomaly-detection)
   - [Worker-Customer Collusion Graph Model](#47-worker-customer-collusion-graph-model)
5. [LLM OSINT Scraper](#5-llm-osint-scraper)
6. [Dynamic Trust Profiler](#6-dynamic-trust-profiler)
7. [Dynamic Premium Calculator (Risk ML)](#7-dynamic-premium-calculator-risk-ml)
8. [Parametric Automation Engine](#8-parametric-automation-engine)
9. [Predictive Heatmap Engine](#9-predictive-heatmap-engine)
10. [Auditable Decision Engine](#10-auditable-decision-engine)
11. [Data Flow — End-to-End ML Pipeline](#11-data-flow--end-to-end-ml-pipeline)
12. [Feature Engineering Reference](#12-feature-engineering-reference)
13. [Model Retraining & Feedback Loops](#13-model-retraining--feedback-loops)

---

## 1. Overview — Where AI/ML Lives in the System

GigShield is not a rules-only system. AI and ML are embedded at every critical decision point — from the moment a worker opens the app to report a disruption, all the way through to fraud scoring, payout calculation, and premium adjustment. The table below maps each AI/ML component to its host layer.

| Component | Host Layer | Purpose |
|---|---|---|
| AI Chatbot & NLP Engine | Mobile App — Presentation Layer | Claim triage, dynamic form generation |
| Multilingual Voice NLP | Mobile App — Presentation Layer | Regional language transcription |
| Edge AI PII Blurring | Mobile App — Media Processing Layer | On-device face/plate blurring |
| AR Viewfinder | Mobile App — Media Processing Layer | Camera guidance and liveness |
| Ensemble Classifier | Web App — Fraud Detection Layer | Trust score 0–1 |
| GPS Telemetry Anomaly Detector | Web App — Fraud Detection Layer | Spoofing and route fraud |
| ELA Image Forensics | Web App — Fraud Detection Layer | Tampered media detection |
| Visual Scene Similarity | Web App — Fraud Detection Layer | Repeated-scene fraud |
| OCR Pipeline | Web App — Fraud Detection Layer | Signboard and screenshot text extraction |
| Statistical Anomaly Detector | Web App — Fraud Detection Layer | Claim frequency and peer outliers |
| Collusion Graph Model | Web App — Fraud Detection Layer | Worker-customer ring detection |
| LLM OSINT Scraper | Web App — Validation Layer | News and social media corroboration |
| Dynamic Trust Profiler | Web App — Orchestration Layer | Per-worker threshold management |
| Risk Premium ML | Web App — Financial Layer | Weekly premium adjustment |
| Parametric Automation Engine | Web App — Financial Layer | Auto-trigger payouts |
| Predictive Heatmap Engine | Web App — Presentation Layer | Admin risk visualisation |

![AI/ML System Overview](./aiml_system_overview.svg)

---

## 2. AI Chatbot & NLP Engine

### 2.1. Conversational Claim Triage

#### What it does
The chatbot is the primary entry point for all claims. Instead of presenting a static form, it conducts a structured conversation with the delivery worker to understand the specific disruption context. It classifies the disruption type and generates a tailored minimum-requirements checklist in real time.

#### How it works
- The chatbot uses a fine-tuned instruction-following language model hosted on the backend.
- The worker's free-text statement is passed to the model alongside a system prompt defining the four disruption categories (weather, social, infrastructure, technology).
- The model outputs a structured JSON payload identifying the disruption type, severity estimate, and the specific evidence fields required.
- This payload is consumed by the Dynamic Form State Machine (see Section 2.3) to render the next UI step.

#### Key inputs
- Worker's free-text or voice-transcribed statement
- Worker's GPS location at time of report
- Active delivery order metadata (order ID, route, timestamp)

#### Key outputs
- Disruption type classification
- Minimum requirement fields list
- Mandatory evidence fields list
- Confidence score for classification

---

### 2.2. Multilingual NLP & Voice Transcription

#### What it does
Recognising that most gig delivery workers in India communicate in regional languages, the app supports voice notes in Hindi, Tamil, Telugu, Kannada, Marathi, Bengali, and other major regional languages. The spoken input is transcribed and translated into the structured English text required by the backend.

#### How it works
- The Voice-to-Text Transcriber captures the audio buffer and passes it to an on-device or cloud-based Automatic Speech Recognition (ASR) model fine-tuned for Indian regional accents.
- The transcribed text is then passed through a Neural Machine Translation (NMT) model to produce standardised English.
- The translated text feeds directly into the chatbot triage pipeline described in Section 2.1.

#### Models involved
- ASR model: Whisper-class architecture fine-tuned for Indian multilingual audio
- NMT model: Seq2Seq transformer fine-tuned on Indian language pairs

---

### 2.3. Dynamic Form State Machine

#### What it does
This component is the bridge between the chatbot's AI output and the UI. It acts as a rule engine that evaluates the chatbot's JSON payload and decides what to render next — which fields, which evidence prompts, and whether additional clarification is needed.

#### How it works
- Receives the structured payload from the chatbot.
- Checks which minimum requirement fields have already been filled.
- Evaluates whether the submitted evidence is sufficient to proceed to submission.
- If insufficient, it triggers a new chatbot prompt requesting the specific missing item.
- This loop continues iteratively until all mandatory fields are satisfied.

---

## 3. Edge AI Pipeline (On-Device)

![Edge AI Mobile Pipeline](./aiml_mobile_pipeline.svg)

### 3.1. Real-Time PII Blurring

#### What it does
Before any photo or video is saved or transmitted, the app runs on-device ML inference to detect and blur personally identifiable information — specifically human faces and vehicle licence plates. This protects the privacy of third parties who may appear in evidence media.

#### How it works
- The Edge AI Pipeline intercepts the raw camera buffer before it is written to storage.
- A lightweight object detection model (MobileNet-class or equivalent) runs on the device's neural processing unit (NPU) or GPU.
- Detected bounding boxes for faces and licence plates are immediately filled with a Gaussian blur kernel.
- The blurred frame is then finalised as the media file. The original unblurred buffer is never written to disk.

#### Why on-device
Running this on-device (rather than server-side) ensures that unblurred frames containing third-party faces are never transmitted across the network, satisfying privacy-by-design requirements before data ever leaves the phone.

---

### 3.2. AR Viewfinder Guidance

#### What it does
The AR Viewfinder uses the device's camera and sensor stack to guide the worker to capture evidence correctly. It renders real-time overlays showing framing guidance and runs a liveness check to defeat screen-recapture attacks.

#### How it works
- Scene understanding: a lightweight image classification model checks whether the camera is pointed at a recognisable disruption scenario (flooded road, blocked gate, etc.) and provides framing prompts.
- Liveness prompt: the app issues a randomised AR instruction (tilt slightly, zoom in) and verifies response using the device's accelerometer and gyroscope readings. A flat screen cannot respond to these depth-based prompts, defeating screen-recapture attacks.

---

## 4. Fraud Detection ML Models

![Fraud Detection ML Models](./aiml_fraud_detection_models.svg)

### 4.1. Ensemble Classifier — Trust Scoring

#### What it does
This is the central fraud detection model. It aggregates all engineered features from the claim — GPS signals, device diagnostics, EXIF data, peer corroboration, OSINT signals, behavioral history — and outputs a single trust score between 0 and 1. This score drives the automated decision table.

#### Model architecture
- Primary model: Gradient Boosted Decision Tree (XGBoost or LightGBM)
- Secondary model: Logistic Regression as a calibration layer to produce well-calibrated probabilities
- Ensemble method: weighted average of primary and secondary outputs

#### Decision table applied to trust score

| Trust Score Band | Action | Payout |
|---|---|---|
| 0.85 – 1.00 | Auto-approve + instant micro-payout | 100% of capped income |
| 0.60 – 0.85 | Human review queue | 85% on approval |
| 0.30 – 0.60 | Request additional evidence, rescore | 0% until rescore |
| Below 0.30 | Claim denied — fraud flag raised | 0% |

#### Key input features (see full list in Section 12)
- `gps_spoof_score` — output of GPS anomaly detector
- `exif_integrity_score` — EXIF hash match result
- `peer_corroboration_count` — number of peers reporting same disruption
- `osint_signal_strength` — LLM OSINT confidence score
- `claim_freq_delta` — deviation from worker's historical claim rate
- `route_deviation_ratio` — actual vs platform-suggested route
- `ela_score` — Error-Level Analysis result on submitted media
- `device_root_flag` — whether device is rooted or jailbroken

---

### 4.2. GPS & Telemetry Anomaly Detector

#### What it does
Analyses the high-frequency GPS trace captured continuously during the worker's shift to detect impossible movement patterns, off-road travel, and cell-tower/GPS mismatches that indicate location spoofing.

#### Algorithms used

**Teleportation detection**
Computes the maximum speed implied by consecutive GPS coordinates. Speed above a human-achievable threshold (e.g. >200 km/h between two consecutive readings) triggers a spoofing flag.

**Map-matching**
Uses a Hidden Markov Model (HMM) to match the observed GPS trace against the road network graph. Points that consistently fall off navigable roads produce a high off-road score.

**Cell-tower cross-check**
Compares the GPS coordinates against the physical cell tower the device is registered to. A large geographic mismatch (e.g. GPS says Zone A, cell tower says Zone B, 15 km away) is a strong spoofing indicator.

**Mock-location flag**
Reads OS-level developer flags at the time of each GPS reading. Any reading taken while `mock_location_enabled = true` is immediately flagged.

**Idle time validation**
For infrastructure claims, the GPS trace is checked for confirmed idle periods — the worker must have been moving at less than 5 km/h for more than 5 continuous minutes within the claimed disruption window to validate waiting time.

---

### 4.3. Error-Level Analysis (ELA) — Image Forensics

#### What it does
Detects whether a submitted photo or video has been digitally manipulated, re-encoded, or composited after original capture. Re-saved or edited images show different JPEG compression artefact levels in different regions, which ELA makes visible.

#### How it works
- The image is re-compressed at a known quality level (e.g. JPEG quality 95).
- The pixel-level difference between the re-compressed version and the original is computed and amplified.
- Regions that were edited or composited after original capture appear as bright patches in the ELA output because their compression history differs from the rest of the image.
- A CNN classifier trained on labelled authentic/manipulated image pairs scores the ELA output and produces an `ela_score` between 0 (authentic) and 1 (highly suspect).

---

### 4.4. Visual Scene Similarity Model

#### What it does
Detects workers who exploit a fixed location — such as a permanently closed gate near their home — by photographing it repeatedly across many separate claims. Even though each photo is captured live, the repeated scene is flagged as suspicious.

#### How it works
- Each submitted photo is converted to a compact feature embedding using a pre-trained CNN (e.g. ResNet or EfficientNet with the classification head removed).
- The embedding is stored in a vector database indexed by worker ID and delivery zone.
- For each new submission, a cosine similarity search is run against the worker's historical embeddings.
- If the similarity score exceeds a threshold (e.g. 0.92) with a previously submitted photo for a different claim, the system flags the submission as a potential repeated-scene fraud.

---

### 4.5. OCR Pipeline

#### What it does
Extracts text from photos submitted as evidence — primarily signboards, restaurant names, address boards, and delivery app screenshots — to verify that the claimed location matches the delivery address and that app screenshots are authentic.

#### How it works
- A CRAFT (Character Region Awareness for Text detection) model detects text regions in the image.
- A CRNN (Convolutional Recurrent Neural Network) model reads the detected text regions.
- Extracted text is matched against the expected delivery address from the platform API.
- For app screenshots, extracted text (order ID, timestamps, status labels) is validated against the platform's records via API.
- A reverse image search is also run to detect stock photos presented as original evidence.

---

### 4.6. Statistical Behavioral Anomaly Detection

#### What it does
Monitors each worker's claim behavior over time and flags statistical outliers — workers who claim significantly more frequently than their peers, or whose disruption rate is inconsistent with everyone else operating in the same zone.

#### Algorithms used

**Individual claim frequency monitoring**
- Maintains a rolling 4-week baseline of claims per week for each worker.
- If the current week's claim count exceeds the baseline mean by more than 2 standard deviations (Z-score > 2), automatic payouts are paused and the account is flagged for review.
- Hard caps: maximum 3 claims per week and 8 per month before mandatory human review.

**Peer-to-peer shift comparison**
- For a given zone and time window, computes the average disruption rate across all active workers.
- A worker whose disruption rate is more than 2× the zone average is escalated to fraud review.
- Uses a one-sample Z-test comparing the individual worker's rate against the zone population distribution.

---

### 4.7. Worker-Customer Collusion Graph Model

#### What it does
Detects coordinated fraud rings where a delivery worker and a customer repeatedly engineer claim situations together — for example, a customer placing orders to blocked locations that their partner worker is assigned to, generating repeated legitimate-looking claims.

#### How it works
- A graph database maps edges between worker IDs and customer IDs based on shared claim events.
- Each time a worker files a disruption claim on a customer's order, an edge is created or its weight incremented.
- Graph analytics (PageRank variant, community detection via Louvain algorithm) identify tightly connected subgraphs with unusually high edge weights.
- A specific rule prevents the same worker-customer pair from being assigned together again after a disruption claim is filed during a disruption window. If the customer repeatedly cancels and reorders until the same worker is assigned, those cancellation events are themselves fed as features into the ensemble classifier.

---

## 5. LLM OSINT Scraper

#### What it does
Acts as a real-time intelligence engine that scans local news sources and social media to verify that a reported disruption (strike, bandh, curfew, flood) actually corresponds to publicly documented events in the worker's geographic area and time window.

#### How it works
- A scheduled scraper collects content from regional news APIs, Twitter/X geofenced search, and Reddit local subreddits for each active city.
- The scraped text is chunked and embedded using a text embedding model.
- An LLM (instruction-tuned model) is prompted to summarise whether credible sources confirm a disruption of the claimed type in the worker's zone at the claimed time.
- The LLM output is distilled into a structured signal: `osint_confirmed` (boolean) and `osint_confidence` (0–1).
- Source credibility scoring down-weights unverified rumour sources (e.g. anonymous WhatsApp forwards) compared to government feeds or established news outlets.

#### Why an LLM
Traditional keyword matching produces too many false positives (a news article about a bandh in another city triggering a match for a worker in a different city). The LLM provides geographic and temporal reasoning that keyword matching cannot.

---

## 6. Dynamic Trust Profiler

#### What it does
Maintains a persistent, evolving risk profile for each individual worker. Rather than applying a fixed auto-approval threshold to all workers equally, the profiler adjusts thresholds based on the worker's track record.

#### How it works
- **Veteran workers** with a consistent history of legitimate claims (e.g. >12 months, zero fraud flags) have their auto-approval threshold lowered slightly, meaning a slightly lower trust score still triggers instant payout.
- **New workers** (<3 months) have all claims automatically routed to human review for the first 30 days.
- **Workers with fraud flags** have their thresholds tightened — a higher trust score is required before any auto-approval occurs.
- The profiler updates after every closed claim, treating each outcome as a Bayesian update to the worker's prior.

---

## 7. Dynamic Premium Calculator (Risk ML)

#### What it does
Calculates each worker's personalised weekly insurance premium using a risk model that combines zone-level environmental risk, individual claim history, and forward-looking weather and traffic forecasts.

#### Base premium formula
```
Base Premium = Worker's Average Weekly Earnings × 1.5%
```

#### Risk adjustment factors (ML-informed)

| Factor | Adjustment | Data Source |
|---|---|---|
| High-risk zone (flood-prone, fog-heavy) | +10% to +30% | Weather API historical data |
| Clean claims history (0 claims, last 3 months) | −10% | Internal claims DB |
| Multiple fraud flags in history | +20% to +50% | Fraud detection system |
| Veteran worker (>12 months, consistent) | −15% | Internal worker DB |
| New worker (<3 months on platform) | +10% | Internal worker DB |
| Upcoming high-risk weather forecast (7-day) | +5% to +20% | Weather API forecast |
| Multiple high-risk zones | +5% per additional zone | GPS trace + zone DB |

#### Final premium formula
```
Final Premium = Base Premium × (1 + Sum of All Adjustment Factors)
Premium Floor: Rs. 25/week
Premium Ceiling: 3% of average weekly earnings
```

#### ML component
- A gradient-boosted regression model is trained on historical claim outcomes per zone and season to predict the probability of a disruption event in a given zone in the next 7 days.
- This predicted probability is translated into the +5% to +20% forward-looking weather adjustment.
- The model is retrained weekly as new disruption outcomes are logged.

---

## 8. Parametric Automation Engine

#### What it does
Monitors real-time external data feeds continuously. When a qualifying disruption event is detected — without any worker filing a claim — the engine automatically initiates claims for all workers active in the affected zone, reducing the burden on workers to self-report during dangerous conditions.

#### How it works
- Thresholds for automatic trigger are defined per disruption type (e.g. rainfall > 50mm/hr, AQI > 300, confirmed curfew order).
- When a threshold is breached, the engine queries the GPS trace database to identify all workers who were active in the affected geofence during the disruption window.
- For qualifying workers, the engine creates pre-populated claim records and routes them through the standard validation and scoring pipeline.
- If the ensemble classifier assigns a trust score ≥ 0.85 for a parametrically-triggered claim, an instant micro-payout of up to 50% of the calculated payout is released immediately.

#### Trigger data sources
- OpenWeatherMap / AccuWeather — rainfall, temperature, wind speed
- OpenAQ / IQAir — Air Quality Index
- Copernicus GloFAS — flood hydrology
- Government advisory feeds — curfew and election zone orders
- TomTom / HERE Traffic APIs — road closures and congestion

---

## 9. Predictive Heatmap Engine

#### What it does
Powers the admin dashboard's Predictive Premium Heatmap — a geographic visualisation that shows administrators which zones are likely to experience high-disruption events in the coming 7 days, allowing proactive resource allocation and premium adjustment.

#### How it works
- Zone-level risk scores are computed by combining:
  - 7-day weather forecast data
  - Historical disruption frequency per zone per season
  - Active construction schedules and planned events
  - Election calendars and known bandh dates
- The risk scores are rendered as a choropleth heatmap on the admin dashboard, updated every 6 hours.
- Zones crossing a risk threshold trigger automatic premium adjustments for all workers active in those zones (feeding into Section 7).

---

## 10. Auditable Decision Engine

#### What it does
Executes the final claim decision and generates a human-readable explainability output for every claim — both for insurance compliance and for workers who wish to appeal.

#### How it works
- Applies the decision table (Section 4.1) to the trust score.
- Records the top 3 features that most influenced the trust score (using SHAP — SHapley Additive exPlanations values from the ensemble classifier).
- Stores the raw evidence, all derived signals, the model version used, and the rule version used in the immutable audit ledger.
- For claims routed to human review, displays the top 3 SHAP-derived reasons in the Claim Review Interface so the reviewer understands what the model found suspicious.

#### Example explainability output
```
Claim ID: CLM-2026-03-07-00412
Trust Score: 0.71 → Human Review Queue

Top 3 reasons:
1. GPS trace shows 2 impossible jumps during disruption window (gps_spoof_score: 0.62)
2. EXIF timestamp is 47 minutes ahead of NTP server time (clock_drift: 2820s)
3. Claim frequency this week is 2.8× worker's 4-week baseline (claim_freq_delta: +180%)
```

---

## 11. Data Flow — End-to-End ML Pipeline

```
Mobile App
│
├── Voice/Text Input → ASR + NMT → Chatbot Triage → Dynamic Form
├── Camera Buffer → Edge AI PII Blur → EXIF Embed → SHA-256 Hash
└── GPS Sensor → Continuous Trace → Encrypted Local Cache
        │
        ▼ (encrypted packet transmitted)
Web App Ingestion Layer
│
├── Decrypt + Parse → NTP Clock Sync Check → Hash Verify
│
├── Platform API → Order/Route/Worker Verification
│
├── External APIs → Weather / Traffic / Flood / Govt Feeds
│
├── LLM OSINT Scraper → osint_confirmed + osint_confidence
│
├── Fraud Detection Layer
│   ├── GPS Telemetry Anomaly Detector → gps_spoof_score
│   ├── ELA Image Forensics → ela_score
│   ├── Visual Scene Similarity → scene_repeat_score
│   ├── OCR Pipeline → address_match_score
│   └── Statistical Anomaly Detector → claim_freq_delta, peer_outlier_flag
│
├── Feature Engineering → Feature Vector
│
├── Ensemble Classifier → Trust Score (0–1)
│
├── Auditable Decision Engine → Decision + SHAP Top 3 Reasons
│
└── Financial Layer
    ├── Trust Score ≥ 0.85 → Instant Micro-Payout (up to 50%)
    ├── Trust Score 0.60–0.85 → Human Review Queue
    ├── Trust Score 0.30–0.60 → Request Additional Evidence
    └── Trust Score < 0.30 → Deny + Fraud Flag
```

---

## 12. Feature Engineering Reference

The following features are engineered from raw signals and fed into the Ensemble Classifier.

| Feature Name | Type | Source | Description |
|---|---|---|---|
| `gps_spoof_score` | Float 0–1 | GPS Anomaly Detector | Probability of GPS spoofing based on trace analysis |
| `impossible_jump_count` | Integer | GPS Trace | Number of teleportation events in shift trace |
| `off_road_ratio` | Float 0–1 | Map-Matching HMM | Fraction of GPS points off navigable roads |
| `cell_gps_mismatch_km` | Float | Cell Tower Cross-Check | Geographic distance between GPS pin and cell tower |
| `mock_location_flag` | Boolean | OS Diagnostics | Whether mock location was active during evidence capture |
| `exif_integrity_score` | Float 0–1 | EXIF Manager | Hash match + timestamp consistency score |
| `clock_drift_seconds` | Integer | NTP Validation | Deviation between device clock and NTP server |
| `ela_score` | Float 0–1 | ELA Model | Probability that image has been manipulated |
| `scene_repeat_score` | Float 0–1 | Visual Similarity Model | Cosine similarity to previous submissions |
| `ocr_address_match` | Boolean | OCR Pipeline | Whether extracted text matches delivery address |
| `exif_orientation_vs_gyro` | Float | Sensor Matching | Mismatch between EXIF orientation and live gyroscope |
| `device_root_flag` | Boolean | Device Diagnostics | Device rooted or jailbroken |
| `screen_recapture_flag` | Boolean | AR Liveness | Liveness prompt response failed |
| `peer_corroboration_count` | Integer | Peer GPS DB | Workers reporting same disruption in same zone |
| `peer_delivery_success_count` | Integer | Platform API | Workers who completed deliveries in same zone/time |
| `route_deviation_ratio` | Float | Route Analysis | Ratio of actual to platform-suggested route length |
| `waiting_time_minutes` | Float | GPS Trace | Confirmed idle time during disruption window |
| `osint_confirmed` | Boolean | LLM OSINT | Whether OSINT corroborates disruption |
| `osint_confidence` | Float 0–1 | LLM OSINT | OSINT model confidence score |
| `govt_feed_confirmed` | Boolean | Govt Feed Connector | Official curfew/order confirmed |
| `weather_api_confirmed` | Boolean | Environmental API | Weather API confirms disruption at GPS coordinates |
| `claim_freq_delta` | Float | Behavioral Anomaly | Z-score of current claim rate vs worker's baseline |
| `peer_outlier_flag` | Boolean | Peer Comparison | Worker's disruption rate > 2× zone average |
| `worker_customer_edge_weight` | Float | Collusion Graph | Repeat claim count between this worker-customer pair |
| `order_status_sequence_valid` | Boolean | App Status Validator | Delivery app status events follow valid sequence |
| `worker_age_days` | Integer | Worker Profile | Days since worker joined the platform |
| `historical_fraud_flag_count` | Integer | Worker Profile | Number of previous fraud flags on account |
| `trust_profile_multiplier` | Float | Dynamic Trust Profiler | Per-worker threshold adjustment factor |

---

## 13. Model Retraining & Feedback Loops

![Financial Risk & Retraining Flow](./aiml_financial_retraining.svg)

### Ensemble Classifier retraining
- Retrained weekly using the previous week's adjudicated claims as labelled training data.
- Human reviewer decisions on borderline claims (0.60–0.85 band) serve as high-quality ground truth labels.
- Confirmed fraud cases (post-investigation) are added as negative examples with high weight.
- Model performance is evaluated on a held-out validation set before deployment; a new model version is only promoted if AUC-ROC improves or holds.

### Premium Risk Model retraining
- Retrained weekly after new disruption outcomes are logged.
- Zone-level disruption frequency is recalculated with each new week of data.
- Seasonal patterns (monsoon, winter fog) are handled via cyclical time features.

### Visual Scene Similarity — vector index updates
- New embeddings are added to the vector database after each approved claim.
- Denied claims (confirmed fraud) have their embeddings flagged so they contribute to future similarity detection rather than being treated as valid scene baselines.

### Feedback loop integrity
- A human review override always takes precedence over model output and is logged as a corrective signal.
- Workers who successfully appeal a denied claim have the claim re-labelled as legitimate, and the corrected label feeds back into the next retraining cycle.
- Model drift is monitored via a weekly report comparing the distribution of trust scores and approval rates against the prior 4-week baseline.

---

## Summary

GigShield's AI/ML stack operates across three tiers:

**On-device (mobile):** Lightweight edge models handle real-time PII blurring, AR liveness, and voice transcription before any data leaves the phone — ensuring privacy by design.

**Real-time inference (web backend):** A coordinated set of specialised models — GPS anomaly detection, image forensics, OCR, behavioral statistics, and graph analytics — each produces a domain-specific signal that feeds the central ensemble classifier.

**Continuous learning (scheduled):** Weekly retraining cycles, human reviewer feedback, and appeal outcomes keep models current as fraud patterns evolve and worker populations change.

Every model decision is logged with full explainability (SHAP values, top 3 reasons) in an immutable audit ledger, ensuring the system meets insurance industry compliance requirements while remaining transparent to workers who wish to understand or appeal a decision.