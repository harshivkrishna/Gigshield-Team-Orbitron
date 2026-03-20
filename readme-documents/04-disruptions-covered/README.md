# Disruptions Covered

GigShield provides income protection coverage for external disruptions that prevent food delivery workers from earning their regular income. Our platform focuses exclusively on events beyond the worker's control that make delivery work impossible, unsafe, or significantly restricted.

## Coverage Philosophy

We insure INCOME LOSS ONLY—not health issues, accidents, or vehicle repairs. Our parametric triggers automatically detect these disruptions and initiate claims without requiring workers to file complex paperwork.

## 1. Environmental & Weather Disruptions 🌦️

Weather-related events that make outdoor delivery work dangerous or impossible.

**Covered Events:**

*Heavy Rainfall & Flooding*
- Rainfall exceeding 50mm in 24 hours
- Waterlogging that blocks delivery routes
- Flash floods in low-lying areas
- River overflow affecting urban zones

*Extreme Heat*
- Temperature exceeding 42°C during working hours
- Heat wave advisories issued by IMD (India Meteorological Department)
- Dangerous outdoor working conditions

*Severe Air Pollution*
- AQI (Air Quality Index) exceeding 400 (Severe category)
- Government advisories restricting outdoor activities
- Visibility reduction affecting safe driving

*Strong Winds & Storms*
- Wind speeds exceeding 40 km/h
- Thunderstorm warnings
- Cyclone alerts in coastal regions
- Dust storms affecting visibility

*Cold Weather (Region-Specific)*
- Dense fog reducing visibility below 50 meters (North India)
- Heavy snowfall (Jammu & Kashmir, Himachal Pradesh)
- Extreme cold affecting vehicle operation

**Parametric Triggers:**
- Weather API monitoring (OpenWeatherMap, IMD)
- Real-time rainfall, temperature, AQI, wind speed data
- Government weather advisories and warnings
- Automatic claim initiation when thresholds are breached

**Validation Requirements:**
- GPS location confirmation in affected zone
- Photo evidence of weather conditions (optional for parametric triggers)
- Cross-reference with multiple weather data sources
- Timestamp verification during disruption period

**Example Scenario:**
Rajesh is working in Koramangala, Bangalore. At 2 PM, rainfall exceeds 60mm/hour, causing severe waterlogging. GigShield's parametric system detects this automatically, sends Rajesh a notification, and initiates a claim. Rajesh submits a photo of the flooded street. The system validates using weather APIs, traffic data showing road closures, and his GPS location. Claim approved within 2 hours, payout processed by evening.

---

## 2. Social & Political Disruptions 🚧

Events arising from societal, political, or administrative situations that restrict movement or prevent normal delivery operations.

**Covered Events:**

*Law & Order Restrictions*
- Unplanned curfews (Section 144 imposed)
- Communal tensions requiring area restrictions
- Riot control measures
- Police cordons and restricted zones

*Strikes & Protests (Bandh)*
- City-wide or area-specific strikes
- Political protests blocking major roads
- Transportation strikes affecting delivery routes
- Market closures due to bandh calls

*Election-Related Restrictions*
- Movement restrictions during election days
- VIP security protocols blocking routes
- Campaign-related road closures
- Polling day restrictions in sensitive areas

*Government Administrative Orders*
- Sudden traffic restriction orders (odd-even vehicle rules)
- Emergency lockdowns or containment zones
- Festival-related area restrictions
- Special event road closures

**Parametric Triggers:**
- Government advisory monitoring (official websites, Twitter feeds)
- News API tracking for curfew/strike announcements
- Traffic API detecting unusual road closures
- Social media sentiment analysis for real-time disruption detection

**Validation Requirements:**
- Official government notifications or news reports
- GPS tracking showing worker in affected area
- Photo evidence of restrictions (police barricades, closed shops)
- Cross-verification with other workers in the same zone
- Delivery platform data showing order cancellations in the area

**Example Scenario:**
A sudden bandh is called in Mumbai due to a political protest. At 11 AM, major roads in Andheri are blocked. GigShield's OSINT (Open Source Intelligence) system detects news reports and government advisories. Rajesh, working in Andheri, receives a notification. He submits a photo of the closed market and blocked road. The system validates using news APIs, traffic data, and social media reports. Claim approved for 4 hours of lost income.

---

## 3. Infrastructure Disruptions 🏗️

Urban infrastructure problems and road network issues that prevent efficient delivery operations.

**Covered Events:**

*Severe Traffic Congestion*
- Traffic jams exceeding 2 hours in delivery zone
- Accidents causing major route blockages
- Highway closures affecting city access
- Bridge or flyover closures

*Road Construction & Maintenance*
- Sudden road digging or repair work
- Metro construction blocking major routes
- Pipeline laying causing diversions
- Pothole repairs during peak hours

*Infrastructure Damage*
- Collapsed roads or bridges
- Damaged traffic signals causing gridlock
- Fallen trees blocking routes
- Building collapse affecting area access

*Public Transport Disruptions*
- Metro/train breakdowns affecting feeder routes
- Bus strikes impacting traffic flow
- Railway crossing closures

**Parametric Triggers:**
- Traffic API monitoring (Google Maps, TomTom)
- Real-time congestion level tracking
- Government infrastructure advisory feeds
- Delivery platform route deviation analysis

**Validation Requirements:**
- GPS tracking showing extended delivery times
- Traffic API confirmation of congestion levels
- Photo evidence of blocked routes or construction
- Delivery app data showing route diversions
- Multiple workers reporting same issue in the area

**Example Scenario:**
A major water pipeline bursts in Whitefield, Bangalore, causing road closures and diversions. Rajesh's usual delivery zone becomes inaccessible. GigShield detects traffic API showing severe congestion and government advisory about the pipeline repair. Rajesh submits a photo of the blocked road. The system validates using traffic data, news reports, and GPS showing he couldn't access his normal zone. Claim approved for 3 hours of lost income.

---

**IMPORTANT NOTE:** The Below disruptions are compensated by the delivery platform (Zomato, Swiggy), NOT by GigShield insurance. We list them here for completeness and to clarify coverage boundaries.

## 4. Technology & Platform Disruptions 💻

**Platform Responsibility (Not Covered by GigShield):**

*App & System Outages*
- Zomato/Swiggy server crashes
- App login failures
- Order assignment system failures
- Payment processing errors

*GPS & Navigation Failures*
- Google Maps service outages
- GPS signal loss in specific areas
- Incorrect location mapping
- Navigation system bugs

*Cyberattacks*
- DDoS attacks on delivery platforms
- Data breaches affecting operations
- Ransomware incidents

**Why Platform Compensates:**
These are internal platform failures, not external disruptions. Delivery platforms have service-level agreements (SLAs) with workers and should compensate for their own technical failures. GigShield focuses on external, uncontrollable events.

---

## 5. Accessibility Disruptions 📍

Situations where workers cannot access pickup or drop locations due to external factors.

**Covered Events:**

*Physical Barriers*
- Gated communities refusing entry
- Building security restrictions
- Locked gates or closed access roads
- Restricted residential areas

*Customer-Related Issues (Limited Coverage)*
- Customer unavailable after multiple attempts
- Customer not answering calls (verified attempts)
- Dangerous customer behavior requiring worker safety

*Address & Location Issues*
- Incorrect GPS coordinates (platform error)
- Incomplete addresses in restricted areas
- Wrong location pins in inaccessible zones

**Validation Requirements:**
- Call logs showing multiple contact attempts
- GPS tracking showing arrival at location
- Photo evidence of physical barriers
- Merchant/restaurant confirmation
- Delivery platform support ticket
- Other workers reporting same issue at the location

**Coverage Limitations:**
- Single-instance customer issues are NOT covered (one-off problems)
- Systematic accessibility issues in specific areas ARE covered
- Must show pattern of multiple workers facing same issue
- Platform must confirm the issue is external, not worker error

**Example Scenario:**
A new gated community in Pune has strict security that refuses delivery worker entry, forcing them to wait 30-45 minutes per delivery. Multiple workers report this issue. GigShield validates using GPS data showing extended wait times, call logs, and reports from other workers. The platform confirms this is a systematic issue. Workers receive compensation for extended delivery times until the community resolves access procedures.

---

## Coverage Summary Table

| Disruption Category | Coverage Status | Trigger Type | Validation Method | Typical Payout Time |
|---------------------|----------------|--------------|-------------------|---------------------|
| Heavy Rain/Flooding | ✅ Covered | Parametric (Auto) | Weather API + GPS | 2-4 hours |
| Extreme Heat | ✅ Covered | Parametric (Auto) | Temperature API + IMD | 2-4 hours |
| Air Pollution (AQI >400) | ✅ Covered | Parametric (Auto) | AQI API + Advisory | 2-4 hours |
| Strong Winds/Storms | ✅ Covered | Parametric (Auto) | Weather API + GPS | 2-4 hours |
| Curfews/Section 144 | ✅ Covered | Manual + OSINT | Gov Advisory + Photo | 4-8 hours |
| Strikes/Bandh | ✅ Covered | Manual + OSINT | News API + Photo | 4-8 hours |
| Election Restrictions | ✅ Covered | Manual + OSINT | Gov Advisory + GPS | 4-8 hours |
| Traffic Congestion | ✅ Covered | Parametric (Auto) | Traffic API + GPS | 2-4 hours |
| Road Construction | ✅ Covered | Manual | Photo + Traffic API | 4-8 hours |
| Infrastructure Damage | ✅ Covered | Manual + OSINT | News + Photo + GPS | 4-8 hours |
| Platform Outages | ❌ Not Covered | N/A | Platform Responsibility | N/A |
| GPS/Navigation Failures | ❌ Not Covered | N/A | Platform Responsibility | N/A |
| Systematic Access Issues | ✅ Covered (Limited) | Manual | Multi-worker Reports | 8-24 hours |
| One-off Customer Issues | ❌ Not Covered | N/A | Normal Platform Process | N/A |

---

## Geographic Coverage

**Phase 1 Launch Cities (High Disruption Frequency):**
- Bangalore (Monsoon, traffic congestion)
- Mumbai (Monsoon, floods, traffic)
- Chennai (Cyclones, floods, heat)
- Kolkata (Floods, political strikes)
- Hyderabad (Heat, air pollution)

**Phase 2 Expansion (6-12 months):**
- Delhi NCR (Fog, air pollution, heat)
- Pune (Monsoon, traffic)
- Ahmedabad (Heat, air pollution)
- Jaipur (Heat, dust storms)
- Kochi (Monsoon, floods)

**Region-Specific Adaptations:**
- North India: Fog and cold weather triggers
- Coastal regions: Cyclone and heavy rainfall focus
- Central India: Extreme heat and dust storm coverage
- Metro cities: Traffic and infrastructure disruption emphasis

---

## Exclusions & Non-Covered Events

**Explicitly NOT Covered:**
- Personal health issues (illness, injury)
- Vehicle breakdowns or accidents
- Traffic violations or fines
- Personal errands during work hours
- Voluntary time off
- Platform account suspension (policy violations)
- Criminal activities
- Self-inflicted disruptions
- Normal traffic conditions (not severe congestion)
- Minor weather (light rain, moderate heat)

**Why These Are Excluded:**
GigShield focuses exclusively on external, uncontrollable disruptions that affect income. Personal issues, platform violations, and normal working conditions are outside our coverage scope. This keeps premiums affordable and prevents moral hazard.

---

## Disruption Detection Technology

**Parametric Automation (60% of Claims):**
- Real-time API monitoring every 15 minutes
- Automatic threshold detection
- Instant worker notifications
- Pre-approved claim initiation
- No manual filing required

**OSINT-Powered Detection (30% of Claims):**
- News API scraping for breaking events
- Government website monitoring
- Social media sentiment analysis
- Traffic feed analysis
- LLM-based event extraction

**Worker-Initiated Claims (10% of Claims):**
- Manual reporting through chatbot
- Photo evidence submission
- AI-powered validation
- Multi-source corroboration
- 4-8 hour processing time

**Multi-Layered Validation:**
1. External data source verification (weather, traffic, news)
2. GPS location confirmation
3. Photo evidence analysis (EXIF, metadata, AI verification)
4. Cross-reference with other workers in the area
5. Delivery platform data correlation
6. Fraud detection screening
7. Final AI decision with explainability

This comprehensive disruption coverage framework ensures food delivery workers are protected against genuine income loss while maintaining system integrity through robust validation and fraud prevention.
