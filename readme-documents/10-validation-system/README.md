# Validation System

Every GigShield claim — whether filed manually by the worker or triggered parametrically — passes through the same four-stage validation pipeline before it reaches the fraud scoring layer. No claim can skip a stage. If any stage fails, the claim is held and the worker is notified with specific reasons.

**Tech:** Python (FastAPI) · PostgreSQL · Redis · OpenWeatherMap · TomTom · Google Maps Platform · Copernicus GloFAS · OpenAQ · RTI municipal feeds · OpenAI GPT API (LLM OSINT)

---

## The four-stage pipeline

![Validation Pipeline Overview](./validation_pipeline_overview.svg)

### Stage 1 — Data fetch from delivery platform

**Tech:** Delivery platform REST API (simulated for hackathon)

Before any worker-provided data is even examined, the system calls the delivery platform API to independently establish ground truth. This includes:

- The specific order details (order ID, pickup and drop coordinates, assigned worker ID)
- Worker's active status at the time of the disruption
- The platform-suggested route for that delivery
- Actual ETA updates and order status logs
- Whether the order was marked as failed, delayed, or cancelled

This cross-reference is the first layer of defence against fabricated claims. If the platform data shows the worker was not active, the order does not exist, or the route never passed through the claimed disruption zone, the claim is rejected at this stage before any further processing.

### Stage 2 — Minimum requirements check

**Tech:** Rule-based validator (Python) · PostgreSQL

The system checks that the claim packet contains all mandatory baseline fields. A claim cannot advance to Stage 3 if any of these are missing or internally inconsistent:

| Field | Validation rule |
|---|---|
| Order / shift identifier | Must match an active order in the platform API response |
| Timestamps | Must be internally consistent; submission time must be after incident time |
| GPS trace snippet | Must cover the incident window; coordinates must be within the claimed disruption zone |
| Status logs / screenshots | Must be present from the delivery platform app for the relevant time window |
| Short incident statement | Minimum 10 words; transcribed from voice or typed via chatbot |

### Stage 3 — Mandatory evidence validation

**Tech:** EXIF validator · SHA-256 integrity check · PostGIS geospatial queries

This stage validates the quality and authenticity of the evidence submitted:

- Geotagged photo or video must be present; EXIF metadata (timestamp, GPS coordinates, device ID, orientation) must be intact and consistent with the incident location and time
- SHA-256 hash of the evidence file is verified against the hash computed on-device at capture time — any modification in transit is flagged immediately
- Call and message logs are verified: the dialed number must match the customer registered on the platform API for that order
- For social disruptions, peer corroboration is verified: at minimum 3 other workers must have reported the same disruption from the same geofence within the same 2-hour window
- Delivery path comparison: the app-suggested route is compared against the worker's actual GPS trace to quantify the deviation

If mandatory evidence is missing, the worker is prompted via the mobile app to submit the specific missing items. The claim is held in `Validating` state and rescored once the evidence is resubmitted.

### Stage 4 — Fraud detection

**Tech:** XGBoost Ensemble Classifier · Neo4j · NTP servers · ELA · Tesseract

Once all three prior stages pass, the claim enters the fraud detection and ML scoring layer. See Section 12 (Fraud Detection System) for full detail. The output of this stage is a trust score from 0 to 1 that drives the final decisioning table.

---

## Disruption-specific validation requirements

![Validation by Disruption Type](./validation_by_disruption_type.svg)

### Weather / environmental claims

**Tech:** OpenWeatherMap One Call API · Copernicus GloFAS · OpenAQ · BreezoMeter · AccuWeather Alerts API

**Worker must provide:**

- Geotagged and timestamped photo or video captured during the disruption
- GPS trace showing speed reduction compared to normal conditions on the same route
- Shift hours logged during the weather window (start and end times)
- For pollution claims: AQI reading from the phone's local sensor or a screenshot from a weather app showing the AQI at the time

**External API cross-verification:**

| API | What it confirms |
|---|---|
| OpenWeatherMap One Call | Rainfall intensity, storm severity, temperature at worker's GPS coordinates at the exact time of claim |
| AccuWeather Alerts | Active weather warnings or advisories for the worker's city zone |
| Copernicus GloFAS | Flood alert status for the worker's geographical zone |
| OpenAQ / BreezoMeter | AQI reading at the worker's coordinates at the time of the claim; breach of 200 (Tier 2) or 300 (Tier 3) threshold |
| WeatherAPI.com | Fog visibility data; < 50m visibility triggers Tier 2 |

**Severity tier assignment:**

| Tier | Condition | Lost time multiplier |
|---|---|---|
| Tier 1 — Mild | Light rain, mild fog, heat below extreme threshold | 1.0x (standard calculation) |
| Tier 2 — Moderate | Heavy rain, dense fog, AQI 200–300, temperature > 42°C | 1.15x + partial shift credit |
| Tier 3 — Severe | Active flood alert, cyclone, AQI > 300, snowfall | Full active shift window (max 8 hours) |

Tier 3 only activates if the weather API confirms the event at the worker's exact GPS zone AND the worker's GPS trace shows they stopped moving or moved to shelter — not simply stopped taking orders.

---

### Social disruption claims

**Tech:** Government / municipal RTI feeds · OpenAI GPT API (LLM OSINT scraper) · Google Maps Traffic layer · PostgreSQL peer corroboration query

**Worker must provide:**

- Geotagged and timestamped photo or video from the disruption location
- Call and message logs showing communication attempts during the disruption period
- Status logs or screenshots from the delivery platform app confirming order status during the disruption
- Short incident statement (minimum 10 words, describing the specific situation)

**External verification sources:**

| Source | What it confirms |
|---|---|
| Municipal / RTI feeds | Official curfew declarations, Section 144 orders, election zone notifications, VIP movement advisories |
| LLM OSINT scraper | Geotagged keyword spikes ("curfew", "bandh", "strike") in local news and social media within the worker's zone and time window |
| Traffic APIs | Sudden road closures or abnormal zero-movement congestion consistent with a shutdown event |
| Platform order data | Whether orders were active in that zone during the claimed period — confirms demand existed and the worker was not simply choosing not to work |

**Peer corroboration logic:**

The system queries PostgreSQL for all claims submitted from within the same geofence ± 2km in the same 2-hour window. A minimum of 3 independent workers must have reported the same disruption type for the social trigger to be elevated to auto-approve status. Without peer corroboration, the claim is routed to human review.

**Time coverage rules:**

| Scenario | Time covered |
|---|---|
| Worker was mid-delivery when curfew started | From curfew start timestamp to estimated delivery completion |
| Worker's full shift fell within curfew window | Entire blocked shift window (max 12 hours) — requires official confirmation |
| Partial shift — curfew lifted mid-shift | Only the blocked portion confirmed by the official end-time from govt. feed |
| GPS shows worker left the zone before curfew | Zero compensation — GPS contradiction results in denial |

---

### Infrastructure disruption claims

**Tech:** TomTom Traffic API · Google Maps Platform · HERE Traffic API · PostGIS GPS analysis

**Worker must provide:**

- Geotagged and timestamped photo or video of the blockage or congestion
- GPS trace showing speed < 5 km/h for more than 5 continuous minutes in the affected area
- Waiting time start and end timestamps (logged automatically by the mobile app when the worker is stationary)
- Worker app status logs showing the delivery was active and in-progress
- Actual route taken vs the app-suggested route (deviation is automatically computed from the GPS trace)

**External API cross-verification:**

| API | What it confirms |
|---|---|
| TomTom Traffic API | Congestion level, road closure status, real-time incident data at the worker's GPS coordinates |
| Google Maps Platform (Traffic layer) | Independent congestion and closure confirmation; movement speed expectation for that road at that time |
| HERE Traffic API | Road closure alerts and construction schedules for the specific route segment |
| OpenStreetMap + local datasets | Open-source fallback for road closure and diversion data |

**Lost time measurement for infrastructure claims:**

| Component | How measured |
|---|---|
| Extra transit time | Actual travel time minus expected travel time for that route segment |
| Idle / stuck time | GPS confirms worker near-stationary (< 5 km/h for > 5 minutes) |
| Detour penalty | Extra distance from forced detour divided by normal speed for that area |
| Waiting time at blockage | Start to end timestamp of confirmed stationary period, verified by GPS |

Maximum compensable time for infrastructure claims: 3 hours per incident for road blocks and heavy congestion; 2 hours per incident for construction delays.

---

## Worker device data (automatic with permission)

In addition to manually submitted evidence, the following device-level data is collected automatically by the mobile app throughout the shift and included in the validation packet:

| Data point | Purpose |
|---|---|
| High-frequency GPS trace (encrypted) | Confirms exact worker position throughout the incident window |
| Cell tower / network metadata | Cross-reference against GPS for spoofing detection |
| OS version | Device compatibility and security baseline check |
| Time sync status (NTP) | Detects clock manipulation attempts |
| Mock location flag | OS-level GPS spoofing detection |
| Screen on/off timeline | Confirms device was actively in use during the claimed disruption period |

---

## Validation tech stack summary

| Component | Technology |
|---|---|
| Platform API integration | Simulated REST API (delivery platform mock) |
| Minimum requirements checker | Python rule engine · PostgreSQL |
| EXIF validation | Python Pillow / ExifRead library |
| SHA-256 integrity | hashlib (Python) — compared against mobile-computed hash |
| GPS geofence matching | PostGIS spatial queries on PostgreSQL |
| Weather validation | OpenWeatherMap One Call API · AccuWeather · Weatherbit |
| Flood validation | Copernicus GloFAS REST API |
| Air quality validation | OpenAQ · BreezoMeter · IQAir API |
| Traffic validation | TomTom Traffic API · Google Maps Platform · HERE Traffic |
| Social / govt. validation | Municipal RTI feeds · open govt. data portals |
| OSINT monitoring | OpenAI GPT API — keyword extraction and geotag matching |
| Peer corroboration | PostgreSQL GROUP BY zone + time window query |
| Claim state tracking | PostgreSQL claim lifecycle table · Redis state cache |
