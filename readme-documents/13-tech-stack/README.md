# Tech Stack

![GigShield Tech Stack](./gigshield_tech_stack.svg)

## Mobile app (worker-facing)

| Layer | Technology | Purpose |
|---|---|---|
| Framework | React Native (cross-platform) | Single codebase for iOS and Android |
| Background GPS | Android Foreground Service / iOS CoreLocation | Continuous high-frequency GPS trace during shift |
| Anti-spoofing | Android LocationManager mock_location flag / iOS CLLocationManager | Detects GPS spoofing attempts at OS level |
| Local database | SQLCipher (AES-256 encrypted SQLite) | Encrypted offline storage for GPS traces, logs, transcripts |
| Blob storage | Android Scoped Storage | Isolated sandbox for captured photos and videos |
| Offline sync | WorkManager (Android) / BGTaskScheduler (iOS) | Queues unsynced payloads; retries on reconnection |
| Camera | CameraX API | Raw image and video capture buffer management |
| On-device AI | TensorFlow Lite | Real-time face and license plate blurring before file is saved |
| EXIF management | ExifInterface (Android) / CGImageProperties (iOS) | Embeds and protects GPS, timestamp, device ID in media metadata |
| Cryptography | SHA-256 (hashlib) · AES-256 | Chain-of-custody hash on capture; payload encryption at rest |
| Network | OkHttp + certificate pinning | Secure HTTP with MITM prevention; chunked upload for media |
| NLP / chatbot | On-device NLP intent classifier + SpeechRecognizer | Multilingual voice input; adaptive form generation |

---

## Admin web dashboard

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React.js + Tailwind CSS | Responsive admin UI; real-time claim and analytics views |
| Real-time updates | WebSocket (Socket.io) | Live claim processing feed and payout notifications |
| Charts / maps | Recharts + D3.js | Analytics dashboard; predictive risk heatmaps |
| Backend API | Python (FastAPI) | High-performance async REST API |
| Message broker | Apache Kafka | Event-driven claim ingestion; prevents overload during mass disruptions |
| Task queue | Celery + Redis | Background jobs: weekly batch payouts, premium recalculation, privacy worker |
| State cache | Redis | Claim lifecycle state; session management |
| Primary database | PostgreSQL + PostGIS | Claim records, worker profiles, geospatial zone queries |
| ML model | XGBoost (scikit-learn pipeline) | Ensemble classifier producing trust score 0–1 |
| Explainability | SHAP (SHapley Additive exPlanations) | Top-3 decision drivers per claim for insurance compliance |
| Graph database | Neo4j | Fraud ring detection; shared device / image mapping |
| OCR | Tesseract (pytesseract) | Extracts signboard text to verify delivery address |
| Reverse image search | SerpAPI (Google Reverse Image) | Flags stock or reused photos |
| LLM / OSINT | OpenAI GPT API | Social media and news keyword scraping and geotag matching |
| Audit ledger | Amazon QLDB | Immutable append-only store for all decisions and evidence references |
| Blob storage | AWS S3 (AES-256 SSE) | Encrypted storage for photos, videos, GPS logs, transcripts |

---

## External API integrations

| Category | Service | Usage |
|---|---|---|
| Weather | OpenWeatherMap One Call API | Rainfall, storm, temperature severity at worker GPS zone |
| Weather alerts | AccuWeather Alerts API | Active weather warnings for worker's city zone |
| Weather forecast | WeatherAPI.com · Weatherbit | 7-day forecast for weekly premium adjustment |
| Flood / hydrology | Copernicus GloFAS | Flood alert confirmation at worker GPS zone |
| Air quality | OpenAQ · BreezoMeter · IQAir | AQI breach detection for pollution-based claims |
| Traffic | TomTom Traffic API | Congestion levels, road closures, real-time incident data |
| Traffic | Google Maps Platform (Traffic layer) | Independent congestion confirmation; route speed expectations |
| Traffic | HERE Traffic API | Road closure alerts and construction schedules |
| Government data | Municipal RTI feeds · open govt. portals | Official curfew orders, election zone notifications |
| Payment (mock) | Razorpay test mode | Instant micro-payouts and weekly batch settlement simulation |

---

## Dev tools and infrastructure

| Tool | Purpose |
|---|---|
| GitHub | Version control; same repo used across all 3 phases |
| Docker + Docker Compose | Containerized local development and deployment |
| APScheduler (Python) | Parametric trigger polling scheduler (every 5 min per zone) |
| Pytest | Python backend unit and integration tests |
| Jest + React Testing Library | Frontend component tests |
| Postman | API testing and mock delivery platform simulation |
| draw.io / Figma | Architecture diagrams and UI wireframes |
