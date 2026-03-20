# Fraud Detection and Validation System

A comprehensive guide to our multi-layered fraud detection and validation mechanisms for delivery disruption claims.

---

## Table of Contents

1. [Data Authenticity & Tampering Checks](#1-data-authenticity--tampering-checks)
   - [Clock Sync Validation](#11-clock-sync-validation)
   - [Live-Only Capture & Metadata Verification](#12-live-only-capture--metadata-verification-zero-spoof-camera)
   - [Cryptographic Chain of Custody](#13-cryptographic-chain-of-custody-tamper-proof-evidence-vault)
   - [Screen Recapture Attack Prevention](#14-screen-recapture-attack-prevention-analog-hole-defense)

2. [Location Spoofing Detection](#2-location-spoofing-detection)
   - [Mock-Location & Developer Flag Detection](#21-mock-location--developer-flag-detection)
   - [High-Frequency GPS Trace Analysis](#22-high-frequency-gps-trace-analysis-anti-teleportation)
   - [Cell-Tower & Network Cross-Check](#23-cell-tower--network-cross-check)
   - [Satellite & Space-Time Correlation](#24-satellite--space-time-correlation)

3. [Device & App-Behavior Validation](#3-device--app-behavior-validation)
   - [Delivery App Status Sequence Validation](#31-delivery-app-status-sequence-validation)
   - [Deep Device Diagnostics & Screen Activity](#32-deep-device-diagnostics--screen-activity)
   - [Screenshot OCR & API Authenticity Check](#33-screenshot-ocr--api-authenticity-check)

4. [Multimedia Verification (Photo & Short Video)](#4-multimedia-verification-photo--short-video)
   - [Geotag & Timestamp Verification](#41-geotag--timestamp-verification)
   - [Optical Character Recognition (OCR) on Photos](#42-optical-character-recognition-ocr-on-photos)
   - [Visual Scene Matching](#43-visual-scene-matching)

5. [Cross-Entity Corroboration](#5-cross-entity-corroboration)
   - [Crowd-Sourced Peer Verification](#51-crowd-sourced-peer-verification-other-delivery-reports)
   - [Route Deviation Analysis](#52-route-deviation-analysis-platform-vs-actual-route)
   - [Third-Party Traffic & Incident Corroboration](#53-third-party-traffic--incident-corroboration)

6. [External Public-Source Corroboration](#6-external-public-source-corroboration)
   - [Government Advisories & City Feeds](#61-government-advisories--city-feeds)
   - [News & Social Media Signals](#62-news--social-media-signals)
   - [Municipal Orders & RTI Feeds](#63-municipal-orders--rti-feeds)

7. [Statistical / Behavioral Anomaly Detection](#7-statistical--behavioral-anomaly-detection)
   - [Historical Claim Frequency Monitoring](#71-historical-claim-frequency-monitoring)
   - [Peer-to-Peer Shift Comparison](#72-peer-to-peer-shift-comparison)
   - [Worker-Customer Collusion Detection](#73-worker-customer-collusion-detection-manufactured-failure-prevention)

8. [Duplicate & Double-Claim Checks](#8-duplicate--double-claim-checks)
   - [Centralized Event Deduplication](#81-centralized-event-deduplication)
   - [Order-Level Duplicate Prevention](#82-order-level-duplicate-prevention)

---


![Architecture](fraud_detection_full_overview.svg)


## 1. Data Authenticity & Tampering Checks

### 1.1. Clock Sync Validation

#### The Threat
Workers manually changing their phone's settings to fake the exact time a disruption (like a sudden heavy downpour) occurred.

#### Our Solution
We completely bypass the device's internal clock. The exact millisecond a worker hits "Capture" on their evidence, our system pings a secure Network Time Protocol (NTP) server. If the phone's local time drifts from the verifiable global time by more than 120 seconds, the claim is instantly flagged.

---

### 1.2. Live-Only Capture & Metadata Verification (Zero-Spoof Camera)

#### The Threat
Fraudsters using fake GPS apps, Android emulators, virtual cameras, or uploading old, pre-saved photos from Google Images.

#### Our Solution
We enforce a strict "No Gallery Uploads" rule. All visual evidence must be captured live within our app's camera interface. Our engine secures the process by:

##### Reading the Hidden Digital Footprint (EXIF Data)
Every smartphone photo secretly carries hidden information called EXIF data. We extract this invisible tag at the moment of capture, which includes the exact camera timestamp, hardware GPS coordinates, the specific device ID, and how the phone was held (orientation).

##### Detecting Virtual Cameras & Emulators
Our app's Hardware Camera Controller connects directly to the raw image buffers, blocking third-party virtual cameras. We also run OS-level hardware diagnostics to detect rooted or jailbroken devices, which are commonly used to spoof camera feeds.

##### Orientation & Physical Sensor Matching
A desktop emulator doesn't have physical gravity sensors. We verify human authenticity by matching the photo's EXIF orientation tag against the live tilt readings from the phone's physical accelerometer/gyroscope at the exact moment the picture is taken.

---

### 1.3. Cryptographic Chain of Custody (Tamper-Proof Evidence Vault)

#### The Threat
Tech-savvy fraudsters altering images while they upload to the server, or manipulating evidence in the database after the fact.

#### Our Solution
We lock the evidence using cryptographic hashing. The exact moment a photo is captured, the mobile app instantly generates a unique SHA-256 digital fingerprint to establish a chain of custody. When the server receives the file, it recalculates the hash—if even a single pixel was changed during transit, the claim is flagged. This original hash is then stored in an audit trail, mathematically proving to the insurance company that the evidence was never tampered with.

---

### 1.4. Screen Recapture Attack Prevention (Analog Hole Defense)

#### The Threat
This is a real-world attack vector called a "screen recapture" or "analog hole" attack. A fraudster displays a fake or pre-recorded video on one device's screen, then uses another phone to capture that screen as if it were live evidence. This bypasses traditional metadata checks because the capturing device genuinely believes it's filming a real scene.

#### Our Solution
The most reliable defense is to prevent the attack before it happens. The mobile app enforces that media can only be captured through the hardware camera API directly—no gallery picker, no file imports. At the moment of capture, the app also runs a liveness prompt: an AR overlay that asks the worker to briefly tilt the phone or zoom in slightly. A flat screen cannot respond to depth-based prompts, so this defeats the attack cleanly.

---

## 2. Location Spoofing Detection

### 2.1. Mock-Location & Developer Flag Detection

#### The Threat
Workers using fake GPS apps to pretend they are stuck in a flood or curfew zone when they are actually at home.

#### Our Solution
Our app actively scans the phone's operating system for developer settings and mock-location flags. If a fake GPS app is injecting coordinates into the device, we catch it instantly.

---

### 2.2. High-Frequency GPS Trace Analysis (Anti-Teleportation)

#### The Threat
Fraudsters manipulating their location data to instantly "jump" across the city or drawing fake routes straight through buildings.

#### Our Solution
We track high-frequency movement speed and ensure the route strictly follows actual roads. If the system detects impossible acceleration, teleportation, or off-road driving patterns, it immediately flags the claim.

---

### 2.3. Cell-Tower & Network Cross-Check

#### The Threat
Advanced spoofers bypassing basic GPS checks by feeding fake satellite coordinates directly to the app.

#### Our Solution
We cross-check the phone's GPS coordinates against the physical telecom cell-tower it is connected to. If there is a large mismatch between the GPS pin and the network tower, it is a guaranteed spoofing indicator.


---

## 3. Device & App-Behavior Validation

### 3.1. Delivery App Status Sequence Validation

#### The Threat
Workers trying to claim compensation for a delivery issue without actually attempting the trip.

#### Our Solution
We strictly validate the chronological sequence of the delivery app's status logs, checking that the order went from accepted, to en route, to arrived, to attempted. If any of these steps are missing or contradict the timeline, the claim is instantly flagged.

---

### 3.2. Deep Device Diagnostics & Screen Activity

#### The Threat
Tech-savvy fraudsters using hacked phones to bypass security layers or claiming they were actively stuck in a disruption while they were actually inactive.

#### Our Solution
We run OS-level diagnostics to check the device's operating system version and instantly detect rooted or jailbroken devices, which carry a much higher fraud risk. We also analyze the screen on/off timeline to see if the device was simply asleep during the exact incident window.

---

### 3.3. Screenshot OCR & API Authenticity Check

#### The Threat
Workers uploading screenshots of old, cancelled orders or digitally altering the text to fake an active delivery disruption.

#### Our Solution
We use Optical Character Recognition (OCR) to read the text directly off the submitted app screenshots. We extract details like the Order ID, ETA, and merchant name, and cross-check them against the live platform API records to ensure the content is 100% consistent and real.

---

## 4. Multimedia Verification (Photo & Short Video)

### 4.1. Geotag & Timestamp Verification

#### The Threat
Workers taking photos from another location or time and claiming they are currently stuck at a specific disruption site.

#### Our Solution
We extract the photo's EXIF data to ensure its embedded location falls strictly inside the declared geofence of the disruption. If this hidden data is stripped or missing, the system automatically demands alternate evidence to proceed.

---

### 4.2. Visual Scene Matching

#### The Threat
A worker finding a permanently blocked road or a closed gate near their house and physically driving there every single day to take a new "live" photo, repeatedly exploiting the same location for daily payouts.

#### Our Solution
We run an AI image similarity check against historical photos submitted for that same address or area. Even if the photo is captured live, if the system detects the worker repeating the exact same physical scene across multiple claims, it flags the behavior as highly suspicious.

also traffic api's data past days can be used for validation

---

## 5. Cross-Entity Corroboration

### 5.1. Crowd-Sourced Peer Verification (Other Delivery Reports)

#### The Threat
A worker falsely claiming a major disruption (like a protest or flood) blocks their path, hoping the system will just take their word for it.

#### Our Solution
We use real-time crowd-sourced cross-referencing to check if other couriers reported the exact same issue at the same time and location. If a worker claims a road is completely impassable, but our system sees that three other delivery partners just successfully drove down that exact street, the fake claim is instantly downweighted.

---

### 5.2. Route Deviation Analysis (Platform vs. Actual Route)

#### The Threat
A worker taking a massive, unjustified detour to run personal errands, and then faking a "roadblock" to cover up why the delivery was delayed.

#### Our Solution
We compare the GPS path the worker actually drove against the optimized route suggested by the delivery platform. If the system detects that the courier deviated massively from the app-suggested route without a valid cause right before the "incident," it flags the claim as a likely invented event used as an excuse.

---

### 5.3. Third-Party Traffic & Incident Corroboration

#### The Threat
A worker snapping a photo of a minor, 2-minute traffic jam and trying to claim an hour of lost income by lying that the road was completely shut down.

#### Our Solution
We don't just trust the photo; we pull live data from external traffic APIs like Waze or HERE. We mathematically confirm if there is an official road closure, severe congestion, or active incident that perfectly overlaps with the worker's exact route and reported time.

---

## 6. External Public-Source Corroboration

### 6.1. Government Advisories & City Feeds

#### The Threat
Workers falsely claiming a sudden government lockdown, VIP movement, or official curfew has blocked their route to get paid for not working.

#### Our Solution
We automatically pull live data from official government advisories and city feeds. If an official curfew, lockdown, or road closure bulletin perfectly overlaps with the worker's reported time and zone, it provides an incredibly strong corroboration signal to instantly validate the claim.

---

### 6.2. News & Social Media Signals

#### The Threat
A worker uploading an old photo of a riot or local strike ("bandh") and claiming it is happening right now in a neighborhood that is actually completely peaceful.

#### Our Solution
We act as a real-time intelligence engine by scanning local news and social media signals. We look for massive, geotagged spikes in keywords like "curfew", "bandh", or "strike" in that exact zone and time. We also apply credibility scoring to the news sources so the system isn't fooled by unverified rumors.

---

### 6.3. Municipal Orders & RTI Feeds

#### The Threat
Workers exploiting confusing situations or fake WhatsApp rumors of administrative closures to claim lost income.

#### Our Solution
We tap directly into formal Municipal Orders or Police/RTI (Right to Information) feeds whenever they are available. This data acts as our highest-confidence proof, instantly validating legitimate administrative disruptions with undeniable legal backing.

---

## 7. Statistical / Behavioral Anomaly Detection

### 7.1. Historical Claim Frequency Monitoring

#### The Threat
A worker discovers a loophole to game the system and starts submitting fake disruption claims every single day to artificially boost their weekly income.

#### Our Solution
We constantly monitor the individual worker's historical claim rate. If the system detects an unusual spike in their behavior—such as submitting more than three times their normal weekly average—it automatically halts instant payouts and triggers a deeper review.

---

### 7.2. Peer-to-Peer Shift Comparison

#### The Threat
A worker claiming they lost hours of work due to severe water logging, even though every other delivery partner in that exact neighborhood is working perfectly fine.

#### Our Solution
We compare the worker's claim patterns directly against their peers who are operating in the exact same zone during the exact same shift. If one worker's disruption rate is a massive outlier compared to everyone else driving the same streets, their claim is instantly flagged.

---

### 7.3. Worker-Customer Collusion Detection (Manufactured Failure Prevention)

#### The Threat
Imagine a delivery worker B and his friend A who is a customer. They notice there's a flood or a protest blocking a road nearby. A places a food order to an address on that blocked road, making sure B gets assigned as the delivery worker. B rides toward the disruption, takes a photo as evidence, files a claim saying he couldn't deliver, and gets compensated for lost income. Then A places another order and they do it again. Since the disruption is real, the photo is real, and the GPS is real, the system sees nothing suspicious. They are essentially gaming the insurance by manufacturing a situation they already knew would fail, just to collect the payout.

#### Our Solution
The fix is simple—once worker B has been assigned to customer A's order and a disruption claim was filed, the system should never assign B to A's order again during a disruption window. The next time A orders, the system assigns a different worker, say C. If C can deliver successfully, no claim is possible and the fraud dies. If A keeps cancelling orders until B gets assigned, that cancellation behavior itself becomes a red flag. The whole scheme only works if B and A can control who gets assigned—and this rule takes that control away from them entirely.

---

## 8. Duplicate & Double-Claim Checks

### 8.1. Centralized Event Deduplication

#### The Threat
A worker experiences a genuine disruption, like a morning curfew, but submits five separate claims throughout the day hoping the system gets confused and pays them multiple times for the exact same event.

#### Our Solution
We map every single real-world disruption to a unique, centralized Event ID (for example, "Curfew_Chennai_2026-03-07"). This strictly prevents our system from issuing multiple payouts to the same worker for the exact same event beyond their allowed policy limits.

---

### 8.2. Order-Level Duplicate Prevention

#### The Threat
A worker gets compensated for an order that was ruined by a severe storm, and then tries to submit that exact same canceled order ID again the next week to sneak another payout.

#### Our Solution
We lock the claim directly to the delivery platform's data. Our system strictly prevents repeated claims from being filed under the exact same Order ID or within the exact same timestamp window. Once an order is compensated, it is permanently retired from the system.

---


![Workflow](fraud_detection_workflow_full.svg)

## Summary

This comprehensive fraud detection system combines multiple layers of validation—from device-level security to external data corroboration—to ensure that only legitimate disruption claims are compensated. Each layer works independently while reinforcing the others, creating a robust defense against fraudulent activities while maintaining a smooth experience for honest delivery workers.
