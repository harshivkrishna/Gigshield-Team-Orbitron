# Mobile App — Workflow & Architecture

The mobile app is the data collection and submission engine of GigShield. It runs silently in the background throughout every shift, building a tamper-evident evidence trail before the worker even files a claim. The app is built offline-first — GPS data, device logs, and media evidence are cached, hashed, and encrypted locally, then transmitted the moment connectivity is restored.

## Workflow

![Mobile App Workflow Phases](./mobile_app_workflow_phases.svg)

### Phase 1 — Background Operations

**Tech:** React Native · GPS Foreground Service · SQLCipher · WorkManager · AES-256

The app begins collecting data the moment the worker starts a shift. A persistent foreground service captures continuous high-frequency GPS traces (latitude, longitude, speed, route, timestamps) without interruption. Simultaneously, the hardware diagnostics scanner queries OS-level flags for root/jailbreak status, screen on/off timeline, and mock location injection. All data is written to an AES-256 encrypted local database via SQLCipher. If the network drops, WorkManager background threads cache everything and sync automatically upon reconnection — zero data loss.

### Phase 2 — Issue Initiation

**Tech:** Android Floating Window API · Android Voice API (SpeechRecognizer) · SOS widget

When a disruption occurs, the worker can trigger a claim in three ways:

- **AI chatbot** — the primary flow, accessed from the main app screen
- **Voice command** — hands-free trigger for dangerous situations (severe weather, active unrest)
- **Floating SOS widget** — a persistent, system-level overlay button that remains visible and tappable even when the app is minimized or the worker is inside another app

Upon initiation, the app immediately timestamps the event and captures the current GPS position and delivery status logs.

### Phase 3 — AI Chatbot Triage & Dynamic Form Generation

**Tech:** On-device NLP · SpeechRecognizer + NLP transcription · Form state machine

The AI chatbot replaces static forms entirely. It analyzes the worker's reported situation and generates a minimal, adaptive form requesting only the fields relevant to that specific disruption type. For example, a curfew claim prompts for a location statement and peer corroboration, while a traffic jam claim prompts for waiting time and route deviation. The chatbot supports multilingual voice notes — regional language input is transcribed and translated into the standardized text format required by the validation pipeline.

### Phase 4 — Mandatory Evidence Collection

**Tech:** CameraX API · TensorFlow Lite (edge AI) · EXIF Manager · SHA-256

The app guides the worker to capture the exact proof required for the disruption type. All media must be geotagged and timestamped. The on-device Edge AI pipeline intercepts the raw camera buffer before saving — TensorFlow Lite models run locally to identify and blur faces and license plates in real time, protecting third-party privacy without sending data to any server. The EXIF Manager embeds camera timestamp, hardware GPS coordinates, device ID, and orientation directly into the media file. A SHA-256 hash is computed immediately upon capture, establishing an immutable chain of custody before the file is saved anywhere.

### Phase 5 — Submission & Payout Processing

**Tech:** OkHttp · Certificate pinning · AES-256 · Parametric payout trigger

Once the worker completes the chatbot interaction and confirms submission, the app compiles the full evidence packet: GPS trace snippet, waiting time data, media file hashes, and chatbot transcript. This is encrypted into a single secure payload and transmitted to the Admin Web Dashboard via OkHttp with certificate pinning (preventing man-in-the-middle attacks). If the trust score assigned by the Ensemble Classifier comes back at ≥ 0.85, an instant parametric micro-payout is triggered within minutes. The remaining balance is settled in the standard weekly payout.

---

## Architecture

![Mobile App Architecture Layers](./mobile_app_architecture_layers.svg)

The mobile app is structured across six distinct layers, each with strict separation of concerns.

### Layer 1 — Presentation & UI

**Tech:** React Native (cross-platform iOS & Android)

| Component | Responsibility |
|-----------|----------------|
| SOS overlay | Persistent system-level floating button via Window overlay API; visible even when app is minimized |
| Chatbot UI | Conversational view engine; dynamically re-renders based on payloads from the business logic layer |
| Voice & AR | SpeechRecognizer captures voice input; Camera2/CameraX AR viewfinder renders real-time camera guidance overlays |

### Layer 2 — Business Logic

**Tech:** Kotlin (Android) / Swift (iOS)

| Component | Responsibility |
|-----------|----------------|
| Form state machine | Evaluates chatbot's situational analysis; determines which fields and evidence are required next; iteratively generates the requirements payload sent to the UI |
| Validation engine | Enforces all pre-submission rules locally; blocks submission if mandatory evidence (photo, EXIF, GPS) is missing or inconsistent |

### Layer 3 — OS & Sensor

**Tech:** Android LocationManager / iOS CoreLocation · Android SensorManager

| Component | Responsibility |
|-----------|----------------|
| GPS daemon | Persistent background service that interfaces directly with hardware GPS; captures latitude, longitude, speed, and route continuously |
| Device scanner | Queries OS environment variables to detect rooted/jailbroken status and logs screen on/off timeline; flags anomalies |
| Anti-spoofing monitor | Listens for OS developer flags indicating a mock location is being injected; raises high-confidence spoofing alerts instantly |

### Layer 4 — Media Processing

**Tech:** CameraX API · TensorFlow Lite · EXIF library · SHA-256

| Component | Responsibility |
|-----------|----------------|
| Camera controller | Manages raw image and video capture buffers via CameraX |
| Edge AI pipeline | Intercepts raw camera buffer pre-save; runs on-device TFLite models to blur faces and license plates before the file is written |
| EXIF + hashing | Embeds timestamp, GPS, device ID, and orientation into media file metadata; computes SHA-256 hash immediately upon capture for chain of custody |

### Layer 5 — Local Storage

**Tech:** SQLCipher (AES-256 encrypted SQLite) · Android Scoped Storage

| Component | Responsibility |
|-----------|----------------|
| Encrypted DB | Structured local datastore for GPS traces, device logs, and chatbot transcripts; AES-256 encrypted at rest via SQLCipher |
| Blob storage | Writes captured photos and videos to the device's isolated storage sandbox using Android Scoped Storage |
| Cache eviction | Enforces strict retention policies; automatically purges local data once server sync confirmation is received |

### Layer 6 — Network & Sync

**Tech:** OkHttp · WorkManager · Android ConnectivityManager

| Component | Responsibility |
|-----------|----------------|
| Network watcher | Listens to OS-level NetworkCallback broadcasts; detects transitions from offline to cellular/Wi-Fi |
| Sync workers | WorkManager background threads that spin up on connectivity restore; query the local DB for unsynced payloads and assemble the encrypted packet |
| Secure API client | Manages all HTTP requests to the Admin Web Dashboard; handles retries, timeouts, chunked upload for large media, and certificate pinning to prevent MITM attacks |

---

## Key Security Properties

| Property | Implementation |
|----------|----------------|
| GPS anti-spoofing | OS-level mock location flag + cell tower cross-reference on server |
| Media integrity | SHA-256 hash computed on-device before any transmission |
| EXIF preservation | EXIF Manager prevents stripping or modification of metadata |
| Offline resilience | SQLCipher + Scoped Storage + WorkManager ensure zero data loss |
| Transmission security | AES-256 payload + OkHttp certificate pinning |
| Privacy by design | TFLite face/plate blur runs locally; no raw faces leave the device |
| Data minimization | Cache eviction manager purges GPS logs after confirmed sync |
