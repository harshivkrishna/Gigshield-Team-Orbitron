# Solution Architecture Overview

GigShield is built as two deeply integrated systems that work in tandem for every claim: a Mobile App used by delivery workers in the field, and an Admin Web Dashboard used by insurance administrators in the backend.

## Two-System Design

**Mobile App (Worker-Facing)**

The mobile app is the data collection engine. It runs silently in the background throughout the worker's shift, capturing a continuous high-frequency GPS trace, device diagnostics, and network metadata. When a disruption occurs, the worker initiates a claim through an AI chatbot, a hands-free voice command, or a persistent floating SOS widget. The app guides evidence collection, validates EXIF metadata locally, computes a SHA-256 hash for chain of custody, and transmits an AES-256 encrypted payload to the admin dashboard — even caching offline and syncing automatically if the network drops.

**Admin Web Dashboard (Administrator-Facing)**

The dashboard receives the encrypted payload through an event-driven message broker, which prevents server overload during mass disruption events when thousands of claims arrive simultaneously. From there, each claim passes through five sequential processing phases: ingestion and decryption, multi-source external validation, deep fraud detection and ML scoring, automated decisioning, and payout processing.

## System Architecture Diagram

![GigShield System Architecture](./GigShield_System_Architecture.jpg)

The diagram above illustrates the complete end-to-end architecture showing how the mobile app and admin dashboard interact through secure APIs, message brokers, and external data sources.

## Data Flow

```
Worker (Mobile App)
│
│  [Encrypted payload — GPS trace, evidence hashes, chatbot transcript]
│
▼
Admin Web Dashboard
│
├── Ingestion → Message broker decrypts and queues claim
├── Validation → Weather, Traffic, Govt. APIs + Platform API cross-check
├── Fraud Detection → GPS analysis, EXIF forensics, Ensemble Classifier
├── Decisioning → Trust score routes to auto-approve / review / deny
└── Payouts → Instant micro-payout (≥0.85) or Weekly batch
    │
    ▼
Worker receives payout
```

## External Data Sources

Every claim is cross-verified against real-world data before a decision is made. The validation layer queries:

- **Weather APIs**: OpenWeatherMap, AccuWeather, Copernicus GloFAS (floods), OpenAQ (air quality)
- **Traffic APIs**: Google Maps Platform, TomTom, HERE Traffic
- **Government & Municipal Feeds**: RTI feeds, police advisories, election zone notifications
- **LLM-Powered OSINT Scraper**: Social media and news keyword monitoring for real-time disruption detection
- **Delivery Platform API**: Order verification, worker status confirmation, route data validation

## Trust Score Decisioning

The Ensemble Classifier produces a single trust score (0 to 1) that drives the entire decisioning layer:

| Score Band | Action |
|------------|--------|
| ≥ 0.85 | Auto-approve + instant micro-payout |
| 0.60 – 0.85 | Route to human review queue |
| 0.30 – 0.60 | Hold — request additional evidence |
| Below 0.30 | Deny — fraud flag raised |

**Trust Score Components:**
- External data corroboration (weather, traffic, news)
- GPS authenticity and pattern analysis
- EXIF metadata integrity
- Device security diagnostics
- Historical worker behavior
- Peer corroboration (other workers in same area)
- Temporal consistency checks
- Evidence quality assessment



## Mobile App Architecture (6 Layers)

**1. Presentation & Interaction Layer**
- Conversational AI chatbot interface
- Floating SOS widget for emergency reporting
- Voice-to-text transcriber for multilingual support
- AR viewfinder for guided evidence capture

**2. Core Domain & Business Logic Layer**
- Dynamic form state machine (adaptive form generation)
- Validation rule evaluator (local requirement checks)
- Claim submission orchestrator

**3. Low-Level OS & Sensor Integration Layer**
- Continuous location daemon (high-frequency GPS tracking)
- Hardware diagnostic scanner (rooted device detection)
- Anti-spoofing monitor (mock location detection)

**4. Media & Hardware Processing Engine**
- Hardware camera controller
- Edge AI pipeline (on-device face/license plate blurring)
- Metadata (EXIF) manager (embeds GPS, timestamp, device ID)
- Cryptographic hashing engine (SHA-256 for chain of custody)

**5. Local DBMS & Offline Caching Layer**
- Encrypted local database (offline claim storage)
- Blob storage controller (media file management)
- Data serialization & encryption (AES-256)
- Cache eviction manager (auto-purge after sync)

**6. Network & Synchronization Layer**
- Connection state listener (network monitoring)
- Background sync workers (automatic retry on reconnection)
- Secure API client (certificate pinning, timeout handling)

## Admin Web Dashboard Architecture (7 Layers)

**1. Presentation & UI Layer**
- Real-time analytics dashboard
- Predictive premium heatmaps (geographical risk visualization)
- Claim review interface with explainable AI output
- Fraud graph visualizer (coordinated fraud ring detection)

**2. Ingestion & API Gateway Layer**
- Event-driven message broker (handles thousands of simultaneous claims)
- Primary delivery platform integration gateway (order verification)
- Decryption & payload parser (AES-256 decryption)

**3. Core Business & Orchestration Layer**
- Claim lifecycle manager (state machine: submitted → validating → scoring → approved/denied)
- Auditable decision engine (trust score routing)
- Dynamic trust profiler (adjusts thresholds based on worker history)

**4. Multi-Source Validation & OSINT Engine**
- Environmental API adapter (weather, flood, air quality)
- Infrastructure & traffic adapter (congestion, road closures)
- Government & municipal feed connector (curfews, election restrictions)
- Automated LLM OSINT scraper (news and social media monitoring)

**5. Deep Fraud Detection & ML Layer**
- Data authenticity checker (timestamp drift, EXIF integrity, ELA)
- GPS & telemetry analyzer (impossible jumps, map-matching, cell-tower cross-check)
- Multimedia OCR & reverse search (signboard verification, stock photo detection)
- Ensemble classifier model (gradient-boosted tree, fraud probability scoring)
- Fraud ring knowledge graph (detects coordinated fraud patterns)

**6. Financial & Policy Engine**
- Parametric automation trigger (instant claim processing)
- Weekly payout batch processor (bulk payment processing)
- Dynamic premium calculator (risk-based pricing adjustments)

**7. Data Storage & Compliance Layer**
- Immutable audit ledger (stores raw evidence, model versions, decision rationale)
- Encrypted blob storage (photos, videos, logs encrypted at rest)
- Privacy & minimization worker (auto-redacts sensitive data after claim closure)

## Storage and Compliance

All raw evidence, derived signals, model versions, and rule versions used for every decision are stored in an immutable audit ledger. A background privacy worker enforces data minimization — automatically purging high-frequency GPS logs and other sensitive data once a claim is closed, in compliance with data protection regulations.

**Compliance Features:**
- GDPR-compliant data retention policies
- Right to erasure (worker can request data deletion)
- Explainable AI decisions (top 3 reasons for approval/denial)
- Audit trail for regulatory review
- Encrypted storage (at rest and in transit)
- Role-based access control (RBAC) for admin users

## Key Architectural Principles

**Scalability**
- Event-driven architecture handles mass disruption events (thousands of simultaneous claims)
- Message broker prevents server overload
- Horizontal scaling for validation and fraud detection layers

**Security**
- End-to-end encryption (AES-256)
- Certificate pinning prevents man-in-the-middle attacks
- SHA-256 hashing for evidence integrity
- Rooted device detection
- Anti-tampering measures

**Reliability**
- Offline-first mobile architecture
- Automatic retry mechanisms
- Graceful degradation during API failures
- Redundant external data sources

**Privacy**
- On-device Edge AI for face/license plate blurring
- Automatic data minimization
- Encrypted local storage
- Privacy-preserving fraud detection

**Explainability**
- Transparent trust score calculation
- Top 3 reasons for every decision
- Audit trail for compliance
- Worker appeal process

**Performance**
- Background GPS tracking (minimal battery impact)
- Efficient data compression
- Lazy loading for large datasets
- Real-time dashboard updates

This architecture ensures GigShield can process thousands of claims simultaneously during major disruptions while maintaining security, privacy, and regulatory compliance. The separation of concerns across multiple layers enables independent scaling, testing, and maintenance of each component.
