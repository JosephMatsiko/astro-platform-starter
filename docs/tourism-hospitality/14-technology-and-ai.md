[← 13 — People & operations](./13-people-and-operations.md) · [Index](./README.md) · Next: [15 — Sustainability & impact →](./15-sustainability-and-impact.md)

# 14 — Technology and AI

The full technology stack, and the genuinely unresolved question of what AI agents do to travel distribution.

---

## 14.1 The stack

### Core operating systems

| System | Function | Notable vendors |
| :--- | :--- | :--- |
| **PMS** | Property Management System — reservations, folios, housekeeping status, rates, night audit. The operational system of record | Oracle Opera, Mews, Cloudbeds, Apaleo, Agilysys, protel |
| **CRS** | Central Reservation System — brand-level inventory and rate distribution | Sabre SynXis, Amadeus, brand-proprietary |
| **RMS** | Revenue Management System — forecasting and dynamic pricing | IDeaS, Duetto, RoomPriceGenie, Atomize |
| **Channel manager** | Availability and rate synchronisation across channels | SiteMinder, D-EDGE, RateGain |
| **Booking engine** | Direct booking on brand.com | Numerous |
| **POS** | Point of sale for F&B and retail | Oracle Simphony, Toast, Lightspeed |
| **CRM / CDP** | Guest profile, segmentation, campaigns | Salesforce, Revinate, Cendyn |
| **PMS-adjacent operations** | Housekeeping, maintenance, task management | HotSOS, Quore, Flexkeeping |
| **Guest messaging** | Pre-arrival, in-stay and post-stay communication | Whistle, Zingle, Akia |
| **Reputation management** | Review aggregation and response | TrustYou, ReviewPro |
| **Business intelligence** | Benchmarking and analytics | STR/CoStar, HotStats, Lighthouse |

### The legacy problem

**PMS modernisation is the sector's most persistent technical debt.** A large installed base still runs on-premise systems, often decades old, with weak or absent APIs. This matters far beyond IT convenience:

- It is the reason hotels cannot easily expose clean, machine-readable inventory to new channels — which is precisely the capability the agentic transition requires (§14.4)
- It fragments guest data across systems, undermining personalisation
- It makes integration projects expensive and slow, which entrenches incumbency

Cloud-native PMS vendors (Mews, Apaleo, Cloudbeds) built API-first specifically to solve this, and the migration is real but slow — replacing a PMS is a high-risk operation on a system that cannot go down.

---

## 14.2 The established AI layer

Three things were already load-bearing before the current wave, and it is worth being precise that these are not new:

**Revenue management systems** have used machine learning for demand forecasting and price optimisation for years. This is the discipline that operationalises the operating-leverage arithmetic in [Part 05](./05-unit-economics.md), and it is now table stakes rather than a differentiator.

**Personalisation and CRM** convert guest data into targeted offers and direct-booking advantage — the mechanism that makes loyalty programmes commercially effective ([Part 07](./07-distribution.md)).

**Demand forecasting at destination and portfolio level** — increasingly using alternative data such as flight bookings, search volume and card spend.

### The current generative wave

| Application | Maturity | Notes |
| :--- | :--- | :--- |
| **Guest-facing chat and messaging** | Deployed | Handles routine enquiries; quality varies widely |
| **Content generation** | Widely deployed | Listings, descriptions, translations, marketing copy |
| **Review analysis and response** | Deployed | Sentiment extraction at scale; drafted responses |
| **Trip planning assistance** | Mainstream | The largest genuine consumer behaviour change so far |
| **Call centre augmentation** | Deploying | Summarisation, real-time assistance, deflection |
| **Back-office automation** | Deploying | Invoice processing, night audit, scheduling, forecasting |
| **Operational prediction** | Emerging | Anticipating disruption from weather, flight and passenger-flow signals |
| **Dynamic personalisation in-stay** | Emerging | Shifting from "what offer should we send?" to "how should the experience adapt now?" |

---

## 14.3 Review platforms and the ranking economy

An under-analysed but commercially decisive layer.

Online review scores drive OTA ranking algorithms, which drive visibility, which drives occupancy and rate. This makes review score a direct financial variable rather than a soft metric — and it creates a feedback loop with the labour problem: **understaffing degrades service, which degrades reviews, which degrades ranking, which degrades revenue** ([Part 13](./13-people-and-operations.md)).

It also creates a persistent integrity problem. Fake reviews — both positive self-dealing and negative competitor attacks — are an ongoing enforcement burden for platforms, and regulators in several jurisdictions have begun treating review manipulation as a consumer-protection offence.

---

## 14.4 The agentic question

The genuinely open strategic question in 2026 is whether AI agents become a **new intermediation layer** — and if so, who owns it.

### Where adoption actually is

| Measure | Value | Source |
| :--- | :--- | :--- |
| Travellers using LLMs integrated into travel sites to plan and book (early 2026) | **~37%** | Industry research |
| Travellers who would let an AI agent **complete a purchase** on their behalf | **~2%** | Skift |
| Same measure, alternative survey | **~8%** | Expedia Group |

**The gap between those numbers is the whole story.** Planning assistance is already mainstream. Delegated purchasing is not — and the constraint is trust, not capability.

### Why this matters so much to this specific sector

Return to [Part 07](./07-distribution.md): hotels pay 15–25% commission because OTAs own discovery and comparison. If discovery and comparison migrate to AI agents, the only question is *which* agent, and what it charges.

### Three scenarios

**1. Disintermediation.** Agents query suppliers directly via APIs; the OTA's aggregation advantage erodes. This is the outcome the supply side wants. It requires hotels to expose clean, machine-readable inventory, rates and availability — which, per §14.1, most currently cannot.

**2. Re-intermediation at a new layer.** The agents are built by, or route through, the incumbents — OTAs and search platforms — who already hold inventory coverage, transaction infrastructure, payment rails and brand trust. Commission survives, possibly at a new rate, with another layer stacked on top.

**3. Bifurcation.** Large brands with API-first distribution capture agent-mediated direct demand; independents without that capability become *more* OTA-dependent, not less.

### Which is most likely

*Interpretation, clearly labelled as such.*

**Scenario 2 is what incumbent structure favours, and scenario 3 is most consistent with how the last distribution shift actually played out.**

The 1990s precedent is directly instructive ([Part 01](./01-foundations.md)): everyone predicted the internet would disintermediate travel by connecting suppliers to customers directly. Instead, aggregation and comparison turned out to be *more* valuable online, and the result was **re-intermediation at a new layer by new incumbents** — the OTAs. The structural reason was that fragmented supply cannot aggregate itself, and the customer wants comparison. Neither of those facts has changed.

The strategic mandate now being pressed on hotels — adopt API-first distribution architecture immediately — is essentially a bet on avoiding scenario 3. It is sound advice regardless of which scenario materialises, which is a good sign that it is the right move.

**The honest summary:** this is a real structural question with a genuinely unresolved answer, and anyone claiming confidence about the outcome is guessing. The 2% purchase-delegation figure suggests the timeline is considerably longer than the discourse implies. Expect planning-side AI to be ubiquitous well before transaction-side AI is material.

### What would change the picture

Watch for these specific signals rather than general commentary:

- **Purchase delegation rising above ~15–20%** — the point at which agent-mediated booking stops being a rounding error
- **Payment and liability resolution** — who is responsible when an agent books wrongly is currently unclear, and is a hard blocker on delegation
- **Whether major OTAs launch their own agents** or are bypassed by general-purpose assistants
- **Whether hotel groups actually ship API-first distribution** at scale, rather than announcing it
- **Ranking and ordering economics** — if agents rank options, whoever influences that ranking captures the value the OTA captures today

---

## 14.5 Operational technology

| Technology | Status |
| :--- | :--- |
| **Mobile check-in and digital keys** | Mainstream in branded hotels; reduces front-desk labour |
| **Self-service kiosks** | Common in select-service and airports |
| **Robotics** | Delivery robots in some hotels; cleaning automation in public areas. Narrow application — housekeeping is not close to automatable |
| **IoT / smart rooms** | Occupancy-linked HVAC (significant energy savings), smart controls, predictive maintenance |
| **Biometrics** | Airport and border processing at scale; hotel check-in in some markets, with real privacy constraints |
| **Energy management systems** | Both cost and reporting driver ([Part 15](./15-sustainability-and-impact.md)) |
| **Kitchen display and production systems** | Standard in scaled F&B |
| **Workforce management** | Forecast-linked scheduling ([Part 13](./13-people-and-operations.md)) |

---

## 14.6 Data and payments

**Payments** matter more in travel than in most sectors: multi-currency, high fraud exposure, high chargeback rates, complex refund and cancellation flows, and split settlement between suppliers and intermediaries. Virtual card numbers became the standard mechanism for OTA and TMC settlement, solving both fraud and reconciliation.

**Data protection** is a live compliance burden — GDPR and equivalents, with hotels holding passport data, payment details and (in some jurisdictions) mandatory guest registration data reported to police. Cross-border data transfer rules complicate global loyalty programmes in particular.

**Cyber security** is a first-order risk, treated in full in [Part 16](./16-policy-regulation-and-risk.md).

---

## Sources

- [IDC — Agentic AI will redefine travel and hospitality in 2026](https://www.idc.com/resource-center/blog/agentic-ai-will-redefine-travel-and-hospitality-in-2026/)
- [AltexSoft — Will agentic AI remove OTAs from hotel distribution?](https://www.altexsoft.com/blog/agentic-ai-vs-ota-hospitality/)
- [Hospitality Upgrade — AI in hospitality: the 2025 reality and the 2026 horizon](https://www.hospitalityupgrade.com/magazine-articles/ai-in-hospitality-the-2025-reality-and-the-2026-horizon)
- [Hospitality Net — The 2026 AI disruption map](https://hospitalitynet.org/opinion/4130102.html)
- [Hotel Online — Google's agentic shift and the reality of distribution](https://www.hotel-online.com/news/the-one-weve-all-been-waiting-for-googles-agentic-shift-and-the-reality-of-distribution)
- [Hospitality Today — Agentic AI reshapes hotel response to travel disruption](https://www.hospitality.today/article/agentic-ai-reshapes-hotel-response-to-travel-disruption)

*Vendor listings in §14.1 are illustrative of each category, not exhaustive or ranked.*

---

[← 13 — People & operations](./13-people-and-operations.md) · [Index](./README.md) · Next: [15 — Sustainability & impact →](./15-sustainability-and-impact.md)
