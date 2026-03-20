# Weekly Premium Model & Payout Calculation Framework

## Overview

GigShield's financial model is built on two core principles: **fair compensation for genuine income loss** and **affordable weekly premiums aligned with gig workers' income cycles**. This document details the complete mathematical framework for calculating both weekly premiums and claim payouts.

---

## Table of Contents

1. [Core Concepts](#core-concepts)
2. [Expected Delivery Duration Calculation](#expected-delivery-duration-calculation)
3. [Lost Time Calculation by Disruption Type](#lost-time-calculation-by-disruption-type)
4. [Converting Lost Time to Lost Income](#converting-lost-time-to-lost-income)
5. [Anti-Overpayment Safeguards & Caps](#anti-overpayment-safeguards--caps)
6. [Complete Payout Formula](#complete-payout-formula)
7. [Weekly Premium Calculation](#weekly-premium-calculation)
8. [Payout Modes & Timing](#payout-modes--timing)
9. [Edge Cases & Special Scenarios](#edge-cases--special-scenarios)
10. [Quick Reference Summary](#quick-reference-summary)

---

## Core Concepts

### The Fundamental Equation

```
Lost Time = Actual Delivery Duration − Expected Delivery Duration
```

**Lost Time** is the extra time a worker spent on a delivery due to an external disruption. This is the foundation of all payout calculations.

**Key Principle:** We only compensate time that exceeds what the delivery should have taken under normal conditions. The challenge is accurately determining "normal conditions."

---

## Expected Delivery Duration Calculation

### Building the Baseline

The baseline is the most important number in the system. If it's wrong, we either overpay or underpay. We build it using multiple data layers:

| # | Factor | What It Captures | Data Source |
|---|--------|------------------|-------------|
| 1 | Historical Route Average | Avg time for this origin-destination pair over last 90 days | Delivery Platform API |
| 2 | Time of Day Slot | Rush hour (8-10 AM, 6-9 PM) vs. off-peak slots | Platform + Traffic API |
| 3 | Day of Week | Friday evenings vs. Tuesday mornings behave differently | Platform Historical Data |
| 4 | Real-Time Baseline Traffic | Normal traffic speed for that road at that exact moment (non-disruption) | Google Maps / TomTom API |
| 5 | Route Distance | Longer routes allow more natural variance; scale tolerance accordingly | GPS Trace |
| 6 | Worker's Personal Average | This worker's own average for similar routes (removes outlier workers) | Worker History DB |

### Anti-Overpayment Guard

The system takes the **HIGHER** of (platform average) or (worker's personal average) as the baseline. Slow workers cannot claim extra time that was due to their own pace.

### Baseline Blending Formula

```
Expected Duration = 0.5 × Route Historical Avg 
                  + 0.3 × Real-Time Normal Speed Estimate 
                  + 0.2 × Worker Personal Avg
```

The weights ensure the route history dominates, real-time conditions adjust it, and the worker's own pattern acts as a personal correction factor.

### Tolerance Buffer

A **15% natural variance buffer** is added to Expected Duration before calculating Lost Time. Small delays due to traffic lights, parking, or customer wait time are expected and not compensated.

```
Effective Expected Duration = Expected Duration × 1.15
```

**Lost Time is only counted if Actual Duration exceeds the Effective Expected Duration.** This prevents micro-claims for minor delays.

---

## Lost Time Calculation by Disruption Type

Lost Time is measured differently depending on the type of disruption. Each scenario has its own signals and safeguards.

### Infrastructure Disruptions (Traffic, Road Blocks, Construction)

**Signals Used:**
- GPS movement speed during delivery (from continuous GPS trace)
- Worker idle time — periods where the worker moved less than 100m in 15 minutes
- Traffic API data — confirmed congestion or road closure for that route at that time
- Actual route taken vs. app-suggested route (detour distance)
- Worker waiting time timestamps (start and end)

**Lost Time Calculation:**

| Time Component | How Measured |
|----------------|--------------|
| Extra Transit Time | Actual travel time minus expected travel time for that route segment |
| Idle / Stuck Time | GPS confirms worker stopped or near-stopped (< 5 km/h for > 5 minutes) |
| Detour Penalty Time | Extra distance from forced detour divided by normal speed for that area |
| Waiting Time at Blockage | Start timestamp to end timestamp of confirmed stop, verified by GPS |

**Example:** Route normally takes 18 min. Traffic jam caused it to take 44 min. Effective Expected = 18 × 1.15 = 20.7 min. Lost Time = 44 - 20.7 = 23.3 minutes compensable.

---

### Weather Disruptions (Flooding, Heavy Rain, Extreme Heat, Fog)

**Signals Used:**
- Weather API confirmation — severity level at worker's GPS coordinates at time of claim
- GPS speed reduction compared to the same route in normal weather conditions
- Worker's shift hours during the weather window vs. normal shift hours
- Air quality index (for pollution-based claims) — AQI threshold breach confirmation
- Flood hydrology data — GloFAS / local government flood feeds

**Weather Severity Tiers:**

| Tier | Condition Example | Speed Impact Expected | Lost Time Multiplier |
|------|-------------------|----------------------|---------------------|
| Tier 1 — Mild | Light rain, mild fog | 10–20% slower | 1.0x (standard calc) |
| Tier 2 — Moderate | Heavy rain, dense fog, AQI 200+ | 20–40% slower | 1.15x (partial shift credit) |
| Tier 3 — Severe | Flooding, cyclone, AQI 300+, snowfall | Work halted or unsafe | Full shift window credit |

**Anti-Overpayment Guard:** Tier 3 (full shift) only triggers if the weather API confirms the event at the worker's exact GPS zone AND the worker's GPS shows they stopped or moved to shelter — not simply stopped working by choice.

---

### Social Disruptions (Curfew, Strike, Bandh, Election Restrictions)

**Signals Used:**
- Government / municipal feed confirmation — official curfew or restriction order
- LLM OSINT scan — keyword spikes ('strike', 'bandh', 'curfew') geotagged to worker's area
- Peer corroboration — minimum 3 other workers reported the same disruption in the same zone
- Worker's GPS confirming they were in the affected geofence at the time
- Platform order data — orders were active in that zone (proves demand existed)

**Time Coverage Logic:**

| Scenario | Time Covered | Condition |
|----------|--------------|-----------|
| Worker was mid-delivery when curfew started | Time from curfew start to estimated delivery completion | GPS confirms worker in zone |
| Worker's full shift fell within curfew window | Entire blocked shift window (up to 8 hrs max) | Official confirmation required |
| Partial shift — curfew lifted mid-shift | Only the blocked portion confirmed by official timeline | End time from government feed |
| Worker claims but GPS shows they left zone before curfew | Zero — no compensation | GPS contradiction = denied |

---

## Converting Lost Time to Lost Income

### Step 1 — Missed Deliveries Count

Once we have the total Lost Time in minutes, we convert it to a number of deliveries the worker could have completed in that time.

```
Missed Deliveries = Lost Time (minutes) ÷ Avg Delivery Cycle Time (minutes)
```

**Avg Delivery Cycle Time** = worker's own average time per complete delivery (pickup to drop-off) over the last 30 days.

**Example:** Lost Time = 90 minutes. Worker's avg delivery cycle = 22 minutes. Missed Deliveries = 90 ÷ 22 = 4.09 → **rounded down to 4 deliveries**.

---

### Step 2 — Earnings Per Delivery

We use the worker's personal earnings rate, not a platform average. This makes payouts fair to both high-earning and low-earning workers.

| Earnings Component | Included? | Reason |
|-------------------|-----------|--------|
| Base delivery fee | Yes | Core income, always included |
| Surge / peak-hour bonus | Yes, if disruption was during surge window | Worker would have earned this |
| Customer tips | Partial — 70% of worker's tip average | Tips vary; 70% is a conservative proxy |
| Platform bonuses (streak rewards) | No | Conditional bonuses are not guaranteed |
| Vehicle fuel / maintenance cost | No | Platform covers this; not income loss |

```
Avg Earnings per Delivery = (Total Earnings last 30 days) ÷ (Total Deliveries last 30 days)
```

Calculated separately for **peak-hour slots** and **off-peak slots** to ensure accuracy when the disruption happens during a surge window.

---

### Step 3 — Raw Lost Income

```
Raw Lost Income = Missed Deliveries × Avg Earnings per Delivery
```

This is the uncapped amount before any fraud adjustments or caps are applied.

---

## Anti-Overpayment Safeguards & Caps

This section is critical. Without these rules, the system is vulnerable to abuse. Every cap has a clear reason.

### Cap 1 — Weekly Earnings Cap

A worker cannot receive a payout that exceeds their average weekly earnings.

```
Max Payout ≤ Worker's Average Weekly Earnings (last 4 weeks)
```

**Prevents a worker from profiting MORE from insurance than from working.** Insurance replaces lost income — it does not create new income.

---

### Cap 2 — Per-Disruption Time Cap

| Disruption Type | Max Compensable Time | Reason |
|----------------|---------------------|--------|
| Traffic / Road Block | 3 hours per incident | Longer delays suggest a different route was possible |
| Weather (Tier 1 & 2) | 4 hours per event | Worker should have paused operations after 4 hrs |
| Weather (Tier 3 — Severe) | Full active shift hours (max 8 hrs) | Truly dangerous conditions justify full shift cover |
| Social Disruption (Curfew) | Duration of official order (max 12 hrs) | Tied strictly to government-confirmed timeline |
| Infrastructure (Construction) | 2 hours per incident | Construction is usually predictable; lower tolerance |

---

### Cap 3 — Trust Score Adjustment

The Ensemble Classifier assigns a Trust Score (0 to 1) based on fraud signals. The payout is scaled by this score.

| Trust Score Band | Payout Multiplier | Action |
|-----------------|-------------------|--------|
| 0.85 – 1.00 (High Trust) | 100% of Raw Lost Income | Auto-approve + instant micro-payout available |
| 0.60 – 0.85 (Medium Trust) | 85% of Raw Lost Income | Human review queue; full payout after review |
| 0.30 – 0.60 (Low Trust) | 0% until additional evidence submitted | Request additional evidence; re-score |
| Below 0.30 (Denied) | 0% — Claim Denied | Fraud flag raised; worker notified with reasons |

---

### Cap 4 — Claim Frequency Limit

- Maximum **3 disruption claims per week** per worker
- Maximum **8 disruption claims per month** per worker
- Claims beyond these limits are flagged for mandatory human review
- Workers with claim frequency 2x above zone average are escalated to fraud review

---

### Cap 5 — Duplicate Event Prevention

- Each external disruption (e.g., a specific curfew) is assigned a unique **event_id**
- Multiple workers can claim against the same event — this is expected and valid
- A single worker cannot claim the same event_id more than once
- Two deliveries affected by the same traffic incident are treated as one claim window

---

### Cap 6 — Minimum Threshold

Claims where Raw Lost Income is below **₹50** are not processed individually. They are accumulated and included in the weekly batch payout automatically.

---

## Complete Payout Formula

### Step 1 — Lost Time

```
Lost Time = Actual Duration − (Expected Duration × 1.15)
```

Only positive values count. If Actual < Effective Expected, Lost Time = 0.

---

### Step 2 — Missed Deliveries

```
Missed Deliveries = Lost Time ÷ Avg Delivery Cycle Time [round down]
```

Always round DOWN to avoid overpaying fractional deliveries.

---

### Step 3 — Raw Lost Income

```
Raw Lost Income = Missed Deliveries × Avg Earnings per Delivery
```

Earnings rate splits into peak-hour and off-peak rates depending on disruption timing.

---

### Step 4 — Apply Caps

```
Capped Income = MIN(Raw Lost Income, Weekly Earnings Cap, Disruption Time Cap Amount)
```

All three caps are evaluated; the lowest value wins.

---

### Step 5 — Trust Score Adjustment

```
Final Payout = Capped Income × Trust Score Multiplier
```

Multiplier = 1.0 (score ≥ 0.85), 0.85 (score 0.60-0.85), 0 (score < 0.60 pending review).

---

## Complete Worked Example

| Parameter | Value |
|-----------|-------|
| Disruption Type | Traffic jam — road block (Infrastructure) |
| Expected Delivery Duration | 20 minutes (historical average for this route) |
| Effective Expected (with 15% buffer) | 20 × 1.15 = 23 minutes |
| Actual Delivery Duration | 58 minutes (confirmed by GPS trace) |
| Lost Time | 58 − 23 = 35 minutes |
| Traffic API Cap Check | 35 min < 180 min cap — within limits |
| Worker's Avg Delivery Cycle | 24 minutes per delivery |
| Missed Deliveries | 35 ÷ 24 = 1.45 → rounded down to 1 delivery |
| Avg Earnings per Delivery (peak slot) | ₹72 (base ₹55 + surge ₹10 + 70% of tip avg ₹10) |
| Raw Lost Income | 1 × ₹72 = ₹72 |
| Weekly Earnings Cap Check | ₹72 < worker's weekly avg of ₹3,400 — passes |
| Trust Score | 0.91 — High Trust band |
| Trust Score Multiplier | 1.00 |
| **FINAL PAYOUT** | **₹72 × 1.00 = ₹72.00** |

---

## Weekly Premium Calculation

The weekly premium is what the worker pays each week to stay insured. It adjusts dynamically based on individual and zone-level risk.

### Premium Base Rate

The base rate starts from the worker's average weekly earnings and applies a base insurance rate of **1.5%**.

```
Base Premium = Worker's Avg Weekly Earnings × 0.015 (1.5%)
```

**Example:** Worker earns ₹3,400/week on average. Base Premium = ₹3,400 × 0.015 = ₹51/week.

---

### Premium Adjustment Factors

| Factor | Adjustment | Direction |
|--------|-----------|-----------|
| High-risk zone (flood-prone, fog-heavy) | +10% to +30% of base | Increases Premium |
| Clean claims history (0 claims last 3 months) | −10% of base | Decreases Premium |
| Multiple fraud flags in history | +20% to +50% of base | Increases Premium |
| Veteran worker (> 12 months, consistent) | −15% of base | Decreases Premium |
| New worker (< 3 months on platform) | +10% of base | Increases Premium |
| Upcoming high-risk weather forecast (7-day) | +5% to +20% of base | Temporary increase that week |
| Worker operates in multiple zones | +5% of base per additional high-risk zone | Increases Premium |

---

### Final Weekly Premium

```
Final Premium = Base Premium × (1 + Sum of All Adjustment Factors)
```

Adjustment factors are summed additively and applied as a single multiplier to the base premium.

**Example:** Base = ₹51. Worker is in flood-prone zone (+20%), new worker (+10%), clean history (−10%). Total adjustment = +20%. Final Premium = ₹51 × 1.20 = ₹61.20/week.

---

### Premium Floor & Ceiling

| Limit | Value |
|-------|-------|
| Minimum Weekly Premium (floor) | ₹25 — ensures meaningful coverage is maintained |
| Maximum Weekly Premium (ceiling) | 3% of avg weekly earnings — prevents unaffordability |

---

## Payout Modes & Timing

| Mode | Trigger | Amount | Timing |
|------|---------|--------|--------|
| Instant Micro-Payout | Trust Score ≥ 0.85 + mandatory evidence submitted | Partial — up to 50% of Final Payout | Within minutes of approval |
| Standard Weekly Payout | All validated claims at end of week | Remaining balance of all claims | Every Friday/Saturday |
| Post-Review Payout | Human review completed for 0.60–0.85 score claims | Full Final Payout if approved | Within 48 hours of review |
| Reversed Payout (Clawback) | Fraud proven after payout was made | Full recovery from future payouts | Applied to next week's settlement |

---

## Edge Cases & Special Scenarios

### Multiple Disruptions in One Delivery

If a worker faces both a traffic jam and a curfew on the same delivery:
- Lost Time from each disruption is calculated separately using its own baseline
- Times do NOT stack additively if they overlap — the maximum of the two applies
- Each disruption is filed under its own event_id to prevent double-counting

---

### Disruption Starts Mid-Delivery

- The system timestamps the start of the disruption from the external API feed
- Only time AFTER the disruption start timestamp is counted as Lost Time
- Time before the disruption started is treated as normal delivery time

---

### Worker Abandons Delivery Due to Disruption

- If worker cannot complete the delivery at all (e.g., road fully blocked)
- Lost income = full earnings for that delivery (not just time lost)
- Requires platform confirmation that the order was cancelled due to the incident
- Subject to the same trust score and cap rules as any other claim

---

### Worker Was Already Running Late Before Disruption

**IMPORTANT:** If GPS shows the worker was already behind their personal average BEFORE the disruption started, only the additional delay caused by the disruption is compensated. Pre-existing lateness is not covered.

---

### Network Outage / App Downtime (Technology Disruption)

- Technology disruptions are compensated by the delivery platform, not GigShield
- If worker claims weather + app outage simultaneously, only the weather component is processed
- Platform downtime claims are flagged and forwarded to the platform for resolution

---

### No Historical Data for New Worker

- For workers with less than 14 days of data, the zone's average delivery time is used as the baseline
- A new worker flag is applied, and claims are automatically routed for human review for the first 30 days

---

## Quick Reference Summary

| Calculation | Formula / Rule |
|-------------|----------------|
| Effective Expected Duration | Expected Duration × 1.15 (includes 15% variance buffer) |
| Lost Time | Actual Duration − Effective Expected Duration (zero if negative) |
| Missed Deliveries | Lost Time ÷ Avg Cycle Time (round down always) |
| Avg Earnings / Delivery | (Base fee + surge if applicable + 70% of tip avg) |
| Raw Lost Income | Missed Deliveries × Avg Earnings per Delivery |
| Capped Income | MIN(Raw Lost Income, Weekly Earnings Cap, Disruption Time Cap Amount) |
| Final Payout | Capped Income × Trust Score Multiplier |
| Base Premium | Avg Weekly Earnings × 1.5% |
| Final Premium | Base Premium × (1 + Sum of Risk Adjustments) |
| Premium Floor / Ceiling | Min ₹25 / Max = 3% of weekly earnings |

---

**This framework ensures fair, fraud-resistant, and affordable income protection for food delivery workers while maintaining financial sustainability for the insurance platform.**
