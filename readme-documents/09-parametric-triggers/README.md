# Parametric Triggers

Parametric triggers are the zero-touch heart of GigShield. When an external disruption is confirmed by real-world data at the worker's exact GPS location, the system automatically initiates and scores the claim — no manual filing required. The worker receives money without paperwork.

---

## How a trigger fires (execution flow)

![Parametric Trigger Execution Flow](./parametric_trigger_execution_flow.svg)

Every parametric trigger passes through the same four-step pipeline regardless of disruption type:

**Step 1 — Real-time API monitoring**

Tech: Python async workers · APScheduler · REST polling

The system polls all relevant external APIs every 5 minutes, continuously scanning for threshold breaches in every active worker's GPS zone. Each worker's geofence is a radius around their last known GPS position. Polling is zone-based, not worker-by-worker — one API call covers all workers inside the same disruption area.

**Step 2 — Threshold breach detected**

Tech: Rule engine · API response parser

When an API response crosses a defined severity threshold (e.g., rainfall intensity exceeds the city-specific limit, AQI crosses 300, or a curfew order is confirmed in the feed), the system flags the zone as disrupted and logs the disruption with a unique `event_id`, severity tier, affected geofence, and timestamp.

**Step 3 — Worker GPS cross-verification**

Tech: PostGIS (geospatial queries) · Worker GPS trace from mobile app

The system queries the worker's most recent GPS coordinates (from the continuous mobile trace) and confirms they were inside the affected geofence at the time of the disruption. If the GPS trace shows the worker had already left the zone before the disruption started, no trigger is raised. If the worker was mid-delivery inside the zone, the trigger is confirmed and the claim is auto-initiated.

**Step 4 — Trust score evaluation and payout routing**

Tech: XGBoost Ensemble Classifier · Razorpay

- Trust score **>= 0.85** with mandatory evidence present: **instant micro-payout** triggered immediately via Razorpay (up to 50% of the Final Payout amount)
- Trust score **< 0.85**: claim enters the **standard validation pipeline** for human review or additional evidence request

---

## Trigger catalog

![Parametric Trigger Catalog](./parametric_trigger_catalog.svg)

### Weather / environmental triggers

**Tech:** OpenWeatherMap One Call API · Copernicus GloFAS · OpenAQ · AccuWeather · BreezoMeter

| Trigger | Threshold | Data Source | Severity Tier |
|---|---|---|---|
| Heavy rain | Rainfall intensity > city-specific mm/hr threshold | OpenWeatherMap Alerts API | Tier 2 / Tier 3 |
| Flooding | Flood alert issued for worker's GPS zone | Copernicus GloFAS · local hydrology feeds | Tier 3 (full shift) |
| Extreme heat | Temperature > 44°C in worker zone | OpenWeatherMap · AccuWeather | Tier 2 |
| Dense fog | Visibility < 50m in worker zone | AccuWeather · WeatherAPI.com | Tier 1 / Tier 2 |
| Cyclone / storm | Severe weather alert issued for the region | AccuWeather Alerts · Weatherbit | Tier 3 (full shift) |
| Air pollution | AQI > 200 (Tier 2) or AQI > 300 (Tier 3) | OpenAQ · BreezoMeter · IQAir | Tier 2 / Tier 3 |

**Severity tiers determine the Lost Time multiplier:**

- Tier 1 (mild): standard lost time calculation (1.0x)
- Tier 2 (moderate): 1.15x multiplier + partial shift credit
- Tier 3 (severe): full active shift window credited (max 8 hours)

---

### Social disruption triggers

**Tech:** Government / municipal RTI feeds · LLM OSINT scraper (OpenAI GPT API) · Peer corroboration check

| Trigger | Threshold | Data Source |
|---|---|---|
| Unplanned curfew | Official order confirmed in RTI feed + worker GPS inside restricted zone | Municipal RTI feeds · LLM news scan |
| Local strike / bandh | Keyword spike ("bandh", "strike") geotagged to worker zone + peer corroboration (min 3 workers) | LLM OSINT scraper · social media |
| Election restrictions | Section 144 or VIP movement restriction confirmed in official data | Open government portals · RTI feeds |
| Road closure order | Official sudden traffic restriction (odd-even, VIP convoy) | Municipal feed · TomTom incident layer |

**Peer corroboration rule:** For social triggers, at least 3 other workers must have reported the same disruption from the same zone within the same 2-hour window before the trigger is elevated to auto-approve status. This prevents isolated false claims from being parametrically paid.

---

### Infrastructure disruption triggers

**Tech:** Google Maps Platform (Traffic layer) · TomTom Traffic API · HERE Traffic API

| Trigger | Threshold | Data Source |
|---|---|---|
| Heavy congestion | Worker GPS speed < 5 km/h for > 5 continuous minutes + Traffic API confirms congestion in that zone | TomTom · Google Maps Traffic |
| Road closure | Traffic API confirms road closure or blockage on worker's route | HERE Traffic · TomTom incident feed |
| Route diversion | Worker's actual GPS route deviates > 1.5x the expected route distance | GPS trace comparison · Google Maps |
| Construction delay | Construction schedule data confirms active work on the worker's route at that time | TomTom · OpenStreetMap + local datasets |

---

## Tech stack summary

| Component | Technology |
|---|---|
| API polling scheduler | APScheduler (Python) — every 5 min per zone |
| Geofence matching | PostGIS spatial queries on worker GPS coordinates |
| Weather detection | OpenWeatherMap One Call API + Copernicus GloFAS + OpenAQ |
| Traffic detection | TomTom Traffic API + Google Maps Platform + HERE Traffic |
| Social detection | Government RTI feeds + LLM OSINT scraper (OpenAI GPT API) |
| Peer corroboration | PostgreSQL query across worker claim records per zone/time window |
| Event deduplication | Neo4j assigns unique `event_id` per disruption; prevents double-claiming |
| Trust scoring | XGBoost Ensemble Classifier → trust score 0–1 |
| Instant payout | Razorpay API (test mode for hackathon) triggered at score >= 0.85 |
| Standard pipeline | Kafka queue → Phase 2 validation → human review if needed |

---

## Anti-abuse safeguards on parametric triggers

Parametric triggers are powerful but exploitable without safeguards. The following rules prevent abuse:

| Rule | Detail |
|---|---|
| GPS must be inside geofence | Worker's GPS trace must confirm presence in the disrupted zone at the time of trigger — not just near it |
| event_id deduplication | Each confirmed disruption gets one `event_id`; a worker cannot claim the same event twice |
| Tier 3 full-shift rule | Full shift credit only triggers if worker's GPS shows they stopped or sheltered — not simply stopped working |
| Peer corroboration (social) | Minimum 3 workers must corroborate social disruptions before auto-approve |
| Max 3 claims per week | Claims beyond 3 per week are automatically routed to human review regardless of trust score |
| Pre-existing lateness exclusion | If GPS shows the worker was already running late before the disruption, only the additional delay caused by the disruption is compensated |
| No stacking | If a delivery is affected by both traffic and a curfew simultaneously, only the higher of the two Lost Time values is compensated — not both added |
