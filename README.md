## Inspiration

India has 15+ million gig delivery workers on platforms like Zomato and Swiggy. A single day of heavy rain in Mumbai can wipe out 30–40% of a food-delivery worker's weekly income — and they have zero safety net. No employer. No paid leave. No insurance. We were inspired by the question: *what if the rain itself could trigger a payout, before the worker even has to ask?*

That is parametric insurance — and that is what **GigShield AI** is built to do. We focus exclusively on **food delivery partners (Zomato / Swiggy)** as our persona because they represent the largest, most weather-sensitive, and most financially vulnerable segment of the gig economy.

---

## What it does

GigShield AI is an AI-powered parametric income insurance platform designed exclusively for food delivery partners. Workers pay a small **weekly premium** (₹49–₹99/week, dynamically priced based on their zone's historical risk) and receive automatic income replacement payouts when verified external disruptions — heavy rain, red-alert weather, city-wide curfews — prevent them from working.

**No claim forms. No waiting. No middlemen.** When the weather API confirms a red-alert event in a worker's registered zone, GigShield's AI engine cross-validates the claim, assigns a Trust Score, and triggers a UPI payout — all within minutes.

Key features:
- **Dynamic weekly premium** — ML model prices risk per hyper-local pincode zone (₹49–₹99/week)
- **Parametric auto-triggers** — weather APIs, AQI feeds, government curfew data, and platform order-volume drops
- **Trust Mesh fraud engine** — multi-signal GPS spoofing detection (see Adversarial Defense section below)
- **Worker dashboard** — live coverage status, earnings protected, weekly payout history
- **Insurer dashboard** — loss ratios, fraud heatmaps, next-week disruption forecast

---

## How we built it

**Persona & Problem Research**: We mapped the weekly earnings cycle of Zomato/Swiggy delivery partners and identified the 5 highest-impact external disruptions: IMD red-alert rainfall, AQI > 300 (severe pollution), cyclone warnings, unplanned curfews, and platform-level service outages.

**Platform**: Web-first (React.js frontend, Python/FastAPI backend) with a mobile-optimised PWA, because delivery partners access claim status on mobile but onboarding and admin happens on web.

**AI/ML Pipeline**:
- **Premium engine**: XGBoost model trained on pincode-level historical weather data, claim frequency, and platform order-volume density. Workers in chronically flooded zones (e.g., Kurla, Andheri East during monsoon) are priced higher; zones with strong drainage infrastructure are priced lower.
- **Fraud detection**: Multi-signal Trust Mesh (detailed below in Adversarial Defense)
- **Predictive disruption forecasting**: 7-day weather and AQI forecast feeds into the insurer dashboard so the risk pool can be pre-provisioned

**Tech Stack**:
- Frontend: React.js + Tailwind CSS (PWA)
- Backend: Python / FastAPI
- ML: scikit-learn, XGBoost, pandas
- Weather triggers: OpenWeatherMap API (free tier) + IMD alerts feed
- AQI: CPCB AQI API (free)
- Payments: Razorpay test mode (UPI simulation)
- Database: PostgreSQL + Redis (real-time trigger cache)
- Hosting: AWS EC2 (free tier) + S3

---

## Adversarial Defense & Anti-Spoofing Strategy

> *This section addresses the GPS spoofing syndicate attack vector identified in the Phase 1 Market Crash scenario.*

### 1. The Differentiation — How we separate genuine workers from bad actors

A genuine worker stranded in a red-alert weather zone behaves very differently from a bad actor sitting at home running a GPS spoofer. Our **Trust Mesh** assigns every claim a Trust Score (0–100) by fusing five independent signal streams. GPS coordinates are just one input — not the decision.

| Signal | What it detects |
|---|---|
| **GPS ↔ Cell tower delta** | GPS spoofers override the GPS chip but cannot spoof the cell tower triangulation. A mismatch > 800m is a strong fraud indicator. |
| **Accelerometer / gyroscope pattern** | A worker stuck on a flooded road shows micro-vibration (engine idle, rain impact). A worker at home shows a flat stationary pattern. Spoofing apps cannot fake IMU sensor data. |
| **Platform app cross-reference** | We verify: is the worker's Zomato app showing them as "offline / unavailable"? Are they receiving zero order requests in that period? A genuine disruption reflects in the platform's own data. |
| **Peer density anomaly** | If 400+ workers all claim from the same 3 pincodes simultaneously, that is a statistical impossibility for genuine stranded workers (who would be spread across dozens of zones). Our ML model flags coordinated claim spikes as ring behavior. |
| **Battery drain signature** | GPS spoofing apps run continuously and produce anomalous battery drain patterns inconsistent with a phone sitting idle at home. We compare against the worker's 30-day battery baseline. |

**Trust Score thresholds**:
- **Score 75–100**: Auto-approved. Instant payout via UPI. No friction.
- **Score 40–74**: Provisional 50% payout released immediately. Remaining 50% released after 48-hour passive re-verification (no action required from the worker unless they choose to appeal).
- **Score 0–39**: Claim flagged. Worker is notified via WhatsApp with a simple re-verification option (one selfie with location timestamp). Human ops reviews within 24 hours.

### 2. The Data — Beyond GPS coordinates

Our system ingests and correlates the following data points for every claim:

**Environmental verification (ground truth)**:
- `openweathermap.org` — real-time rainfall intensity at pincode level
- CPCB AQI API — confirmed severe pollution alerts
- IMD district-level red/orange alert bulletins
- Google Maps traffic API — area-wide traffic halts (proxy for flooding or curfew)

**Behavioral signals (device-side)**:
- GPS coordinates (timestamped, sampled every 5 minutes)
- Cell tower IDs and signal strength (triangulated independently)
- Accelerometer variance over the claim window
- Screen-on / app-open events (battery + screen drain signature)
- Network SSID pattern (home WiFi SSID detected during claimed "outdoor" disruption = strong fraud signal)

**Platform signals (API / mock)**:
- Worker's online/offline status on delivery platform during disruption window
- Order acceptance rate drop in that pincode during the event
- Aggregate delivery completion rate across the zone (if ALL workers in a zone show zero completions, disruption is verified at zone level)

**Social graph signals**:
- Claim filing time clustering (did 300 workers file within a 4-minute window? Ring behavior.)
- Device ID deduplication (same device submitting multiple worker IDs)
- Historical claim-to-weather correlation per worker (first-time claimer in a verified weather event = low risk; chronic claimer with low weather correlation = high risk)

### 3. The UX Balance — Protecting honest workers

We are acutely aware that genuine gig workers can have unreliable networks, low-end phones, and no time to navigate an appeals process during a storm. Our UX is designed so that **honest workers feel zero friction, even when flagged**.

**The "Grace First" principle**: For any worker with a Trust Score above 40, we release a partial payout immediately. We never hold 100% of a genuine-looking claim pending investigation. The provisional payout covers the worker's immediate need (groceries, rent). The review is silent — it happens in the background.

**Network drop tolerance**: If a worker's GPS signal was lost for up to 90 minutes during the disruption window (common in heavy rain / flooded areas with poor signal), we do not penalize this. We use the last-known location and the weather API ground truth to infer their likely position.

**First-strike protection**: A worker's first-ever flag results in a warning only and full payout after 48 hours. The Trust Score penalty only accumulates from repeat behavioral anomalies.

**Simple re-verification**: If a claim is fully flagged, re-verification is a single WhatsApp message with a timestamped selfie. Not a 10-step form. Not a call center. One message.

**Transparent communication**: The worker's app shows a plain-language status: "Your claim is under a quick check — we've released ₹350 now and will release the rest by [date]." No technical jargon. No anxiety.

---

## Challenges we ran into

The hardest design challenge was **calibrating the Trust Score threshold** so that the false-positive rate (flagging honest workers) stays below 5% while catching coordinated fraud rings. Setting it too high lets bad actors through; too low and we penalize workers during the exact moments they are most vulnerable — in a storm, with low signal, on a cheap phone.

Our solution is a **zone-level calibration** approach: the threshold adapts based on historical fraud rates per pincode. High-fraud zones (historically exploited) have stricter thresholds; clean zones are more lenient by default.

---

## Accomplishments that we're proud of

- Designed a **5-signal Trust Mesh** that detects spoofing without relying on GPS alone
- Built a **weekly premium model** (₹49–₹99) that is economically viable: at ₹75/week average, a pool of 1,000 workers generates ₹75,000/week in premium, sufficient to cover a 15% simultaneous disruption event (150 workers × ₹350 average payout = ₹52,500)
- Designed a **zero-friction UX** for flagged claims that protects honest workers from the anxiety of an opaque fraud review

---

## What we learned

Parametric insurance is only as trustworthy as its trigger verification. The moment a single exploit drains the liquidity pool, trust collapses for every honest worker on the platform. Anti-spoofing is not a feature — it is the foundation.

---

## What's next for GigShield AI

- **Phase 2**: Full working prototype with live weather API triggers, dynamic premium calculator, and simulated UPI payouts
- **Phase 3**: Advanced ML fraud model trained on synthetic fraud ring datasets, full insurer analytics dashboard, and Razorpay sandbox integration
- **Future**: Expand beyond food delivery to e-commerce (Amazon/Flipkart) and Q-commerce (Zepto/Blinkit) personas; explore social disruption triggers (curfews, bandhs) via government open data APIs

---

## Built with

`Python` · `FastAPI` · `React.js` · `XGBoost` · `scikit-learn` · `PostgreSQL` · `Redis` · `OpenWeatherMap API` · `CPCB AQI API` · `Razorpay (test mode)` · `AWS EC2` · `Tailwind CSS`
