# Constraints & Scope Boundaries

## Coverage scope — what GigShield insures

GigShield covers **income loss only**. The sole question the system answers is: *"Did this worker lose earning time due to an external disruption outside their control?"* If the answer is yes and the claim is valid, the worker is compensated for the income they would have earned in that time.

**Covered:**

| Category | Examples |
|---|---|
| Weather / environmental disruptions | Heavy rain, flooding, extreme heat, severe pollution (AQI > 200), dense fog, cyclone, snowfall |
| Social disruptions | Unplanned curfews, local strikes/bandh, election restrictions, VIP movement road closures |
| Infrastructure disruptions | Heavy traffic congestion, road closures, route blockages, forced detours due to construction |

---

## What GigShield explicitly does NOT cover

| Excluded category | Reason |
|---|---|
| Health issues or medical bills | Out of scope per hackathon constraints — not income loss |
| Life insurance or accidental death | Out of scope per hackathon constraints |
| Road accidents or injuries | Not income loss from external disruption |
| Vehicle repair or maintenance costs | The platform compensates for this, not income insurance |
| App / platform outages (Zomato/Swiggy down) | Compensated by the delivery platform, not GigShield |
| Customer unavailability | Not an external disruption; worker can attempt re-delivery |
| Incorrect or incomplete address | Not an external disruption |
| Time the worker chose not to work | Insurance replaces lost income — it does not create new income |
| Pre-existing lateness | If the worker was already behind before the disruption, only the additional delay caused by the disruption is compensated |

---

## Financial model constraints

| Rule | Detail |
|---|---|
| Weekly pricing only | Premiums must be charged on a weekly basis — no monthly, quarterly, or annual plans |
| Minimum weekly premium | Rs. 25 — ensures meaningful coverage is maintained |
| Maximum weekly premium | 3% of worker's average weekly earnings — prevents unaffordability |
| Maximum payout cap | Cannot exceed worker's average weekly earnings over the last 4 weeks |
| Per-disruption time cap | Traffic: 3 hrs · Weather Tier 1/2: 4 hrs · Weather Tier 3: 8 hrs · Social: 12 hrs |
| Claim frequency cap | Max 3 claims per week; max 8 claims per month |
| Minimum claim threshold | Claims below Rs. 50 are accumulated into the weekly batch payout |
| No payout stacking | If a delivery is affected by two disruptions simultaneously, only the higher Lost Time value is used — not both added |

---

## Technical constraints (hackathon scope)

| Constraint | Approach |
|---|---|
| Delivery platform API | Simulated mock API — real platform APIs are not publicly accessible |
| Payment gateway | Razorpay test mode / Stripe sandbox — no real money moves |
| Weather and traffic APIs | Free tier usage for hackathon (OpenWeatherMap free, TomTom free tier) |
| Government / RTI feeds | Simulated mock data where live feeds are not available |
| ML model training data | Synthetic dataset generated for hackathon demonstration |
| Mobile app | Prototype / demo build — not a production Play Store or App Store release |

---

## Persona constraint

GigShield is built specifically for **food delivery workers on Zomato and Swiggy**. The platform is not generalised to all delivery categories. This constraint ensures the disruption parameters, premium model, and payout calculations are calibrated for the specific patterns (shift lengths, order cycle times, earnings rates, and common disruption types) of urban food delivery in India.
