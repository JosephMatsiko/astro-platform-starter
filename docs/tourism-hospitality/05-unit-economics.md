[← 04 — Accommodation](./04-accommodation.md) · [Index](./README.md) · Next: [06 — Real estate & capital →](./06-real-estate-and-capital.md)

# 05 — Unit Economics and Revenue Management

The metric chain, the cost structure, the operating leverage that defines the sector's financial behaviour, and the pricing discipline built to manage it.

---

## 5.1 The KPI chain

Hotel performance measurement builds in layers, each fixing a blind spot in the one before.

| Metric | Formula | Captures | Blind spot |
| :--- | :--- | :--- | :--- |
| **Occupancy** | Rooms sold ÷ rooms available | Volume | No price — fill at any rate |
| **ADR** | Room revenue ÷ rooms **sold** | Price achieved | No volume — high rate, empty hotel |
| **RevPAR** | ADR × occupancy, or room revenue ÷ rooms **available** | Price *and* volume | Rooms only; no other revenue, no cost |
| **TRevPAR** | Total revenue ÷ rooms available | All revenue streams | Still revenue-only |
| **NRevPAR** | Room revenue **net of distribution cost** ÷ rooms available | True revenue after channel cost | Rooms only |
| **GOPPAR** | Gross operating profit ÷ rooms available | Actual operating profitability | Harder to benchmark |
| **CPOR** | Total cost ÷ rooms **occupied** | Cost efficiency | Cost only |
| **EBITDAR / room** | Earnings before rent ÷ rooms | Comparable across lease structures | Ignores capital structure |

### Technical points that trip people up

- **ADR uses rooms *sold*; RevPAR uses rooms *available*.** That denominator swap is the entire difference. ADR also excludes complimentary, staff-use and house-use rooms.
- **RevPAR is a revenue metric that is widely mistaken for a performance metric.** It became standard because it collapses price and volume into one comparable number. But it is silent on cost and non-room revenue, and the relationship between RevPAR and profit is **non-linear and volatile**.
- **A hotel can grow RevPAR and lose profit** — by discounting into high-commission channels, or by driving volume that inflates variable and distribution cost faster than rate. NRevPAR exists precisely to expose this.

This is where the owner/brand conflict from [Part 04](./04-accommodation.md) becomes concrete. The brand's fee is indexed to gross room revenue — a RevPAR-shaped quantity. The owner is paid out of GOPPAR. **The metric the brand optimises is not the metric the owner banks.**

### Benchmarking indices

Performance is assessed against a **competitive set** ("comp set") of nominated rival hotels:

| Index | Meaning | Interpretation |
| :--- | :--- | :--- |
| **MPI** (Market Penetration Index) | Your occupancy ÷ comp set occupancy × 100 | >100 = winning more than fair share of volume |
| **ARI** (Average Rate Index) | Your ADR ÷ comp set ADR × 100 | >100 = achieving premium rate |
| **RGI** (Revenue Generation Index) | Your RevPAR ÷ comp set RevPAR × 100 | >100 = outperforming overall |

RGI is the single most-watched number in hotel management, because it strips out market conditions and isolates relative performance. A hotel whose RevPAR fell 10% in a market that fell 15% is *winning*, and only the index shows it.

---

## 5.2 Cost structure

### The department P&L

Hotels report on the **Uniform System of Accounts for the Lodging Industry (USALI)**, which structures the P&L in a specific and important way:

```
Rooms revenue                          Departmental revenues
F&B revenue
Other operated departments
Miscellaneous income
────────────────────────────────
Less: departmental expenses            Direct costs of each department
────────────────────────────────
= Total departmental profit
────────────────────────────────
Less: undistributed operating expenses
      · Administrative & general
      · Information & telecom
      · Sales & marketing
      · Property operations & maintenance
      · Utilities
────────────────────────────────
= GROSS OPERATING PROFIT (GOP)   ← the operator's accountability line
────────────────────────────────
Less: management fees
Less: fixed charges (property tax, insurance, rent)
────────────────────────────────
= EBITDA
Less: FF&E reserve (typically 4–5% of revenue)
Less: debt service
────────────────────────────────
= Owner's cash flow
```

**GOP is the line that matters operationally** because it is what a manager controls. Everything below it is a function of ownership and capital structure. This is why incentive management fees are struck on GOP, and why GOPPAR is the operator's true scorecard.

### Typical cost shares

| Cost | Typical share |
| :--- | :--- |
| **Labour** | 30–40% of total hotel expenses; benchmark target <35% of total revenue |
| **Fixed costs overall** | ~80% of total operating costs |
| **Variable cost per additional occupied room** | US$10–20 |
| **Distribution cost** | Highly variable; commonly 10–20% of room revenue blended |
| **FF&E reserve** | 4–5% of revenue |

Departmental margin varies enormously:

| Department | Typical departmental margin | Why |
| :--- | :--- | :--- |
| **Rooms** | 70–80% | Almost no cost of goods |
| **F&B** | 25–35% | Real COGS plus heavy labour |
| **Spa / other** | 20–40% | Labour-intensive |

This is the core reason the development pipeline favours select-service ([Part 04](./04-accommodation.md)): **rooms are the high-margin product, and everything else dilutes.**

---

## 5.3 Operating leverage — the defining characteristic

Put the cost facts together:

- Fixed costs are roughly **80%** of total operating costs.
- The variable cost of selling one more room is roughly **US$10–20**.

> **Above breakeven occupancy, almost every incremental dollar of room revenue drops to profit. Below it, almost every lost dollar comes straight out of profit.**

Hence the rule of thumb that **for every unit of revenue a hotel loses, EBITDA can fall by roughly two units.**

### A worked example

A 200-room hotel. Fixed costs US$8m/year. Variable cost US$15 per occupied room. ADR US$180.

| Occupancy | Rooms sold/yr | Room revenue | Variable cost | Contribution | Profit vs fixed |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 50% | 36,500 | $6.57m | $0.55m | $6.02m | **−$1.98m** |
| 60% | 43,800 | $7.88m | $0.66m | $7.22m | **−$0.78m** |
| **66%** | **48,180** | **$8.67m** | **$0.72m** | **$7.95m** | **~breakeven** |
| 70% | 51,100 | $9.20m | $0.77m | $8.43m | **+$0.43m** |
| 80% | 58,400 | $10.51m | $0.88m | $9.63m | **+$1.63m** |
| 90% | 65,700 | $11.83m | $0.99m | $10.84m | **+$2.84m** |

Note what happens between 70% and 80% occupancy: revenue rises 14%, but profit rises **279%**. That is operating leverage, and it runs identically in reverse.

*Illustrative model using the benchmark ranges cited above; not a specific property.*

### What this explains

**Why hotels discount hard into weak demand.** At US$15 variable cost, a room sold at US$60 contributes US$45 toward fixed costs. An empty room contributes nothing. Discounting is rational until it damages future rate integrity — which is the entire discipline of revenue management.

**Why downturns are violent and recoveries lucrative.** Leverage cuts both ways with equal force. 2020–2022 was the most extreme demonstration on record.

**Why owners fixate on breakeven occupancy.** It is the single number determining survivability through a shock.

**Why labour discipline dominates operations.** Labour is the largest genuinely controllable cost, which is why staffing is flexed against occupancy forecasts rather than held constant ([Part 13](./13-people-and-operations.md)).

**Why distribution cost matters so much.** On a US$200 room with US$15 variable cost, contribution is US$185. A 15% OTA commission takes US$30 — **16% of the contribution margin, on a booking whose cost of service was only 7.5% of the rate** ([Part 07](./07-distribution.md)).

---

## 5.4 Revenue management

Revenue management is the discipline of selling **perishable, fixed capacity** at the **right price** to the **right customer** at the **right time** through the **right channel**. Imported from airlines after deregulation, it is now standard practice across lodging.

### The core problem

Every night, the hotel must decide: accept this booking at this rate now, or hold the room for a possible higher-rated booking later? Accepting too readily leaves money on the table; holding too long leaves the room empty. Since the room is worthless at midnight, both errors are costly and asymmetric.

### The toolkit

| Tool | What it does |
| :--- | :--- |
| **Demand forecasting** | Predicts pickup by segment, date and channel from history, pace and market signals |
| **Dynamic pricing** | Rates move continuously with forecast demand |
| **Length-of-stay controls** | Minimum stays, closed-to-arrival — protects high-value multi-night patterns over peaks |
| **Overbooking** | Deliberately selling beyond capacity against forecast no-shows and cancellations |
| **Displacement analysis** | Whether accepting a group at a discount displaces higher-rated transient business |
| **Rate fences** | Conditions (advance purchase, non-refundable, membership) that legitimately separate price tiers |
| **Open pricing** | Pricing each segment and channel independently rather than in fixed relation to BAR |
| **Channel management** | Steering demand toward lower-cost channels |
| **Total revenue management** | Optimising across rooms, F&B, spa and meetings rather than rooms alone |

### Rate structure

- **Rack rate** — the published maximum; largely notional today
- **BAR (Best Available Rate)** — the standard publicly available rate, varying dynamically
- **Corporate / negotiated** — volume-based, fixed for a contract period
- **Group rates** — block bookings, discounted for volume and lead time
- **Opaque / discount channels** — rate hidden until purchase, protecting public rate integrity
- **Member rates** — direct-channel discount available only to loyalty members ([Part 07](./07-distribution.md))

**Rate fences are the load-bearing concept.** Price discrimination is only sustainable if the conditions attached to a cheap rate genuinely deter customers willing to pay more. A non-refundable advance-purchase rate is cheaper because it transfers risk to the guest — that is a legitimate fence. An unfenced discount simply cannibalises full-rate demand.

### The perennial failure modes

- **Optimising RevPAR while ignoring channel cost** — growing revenue through expensive channels while NRevPAR falls
- **Chasing occupancy** — discounting to fill when demand is genuinely absent, destroying rate for no volume gain
- **Ignoring displacement** — accepting a large group that blocks higher-rated transient demand
- **Over-fencing** — so many restricted rates that the offer becomes incomprehensible
- **Neglecting non-room revenue** — optimising rooms in isolation when a lower-rated conference guest may deliver far more total profit through banqueting

---

## 5.5 Sector-specific variations

The same logic, differently calibrated:

| Sub-sector | Perishable unit | Distinctive feature |
| :--- | :--- | :--- |
| **Airlines** | Seat on a departure | Origin of the discipline; extreme fare stratification; network displacement effects |
| **Cruise** | Berth on a sailing | Very long booking curve; onboard spend can exceed ticket margin |
| **Restaurants** | Table-hour | Emerging discipline — dynamic pricing, deposits, covers-per-hour optimisation |
| **Attractions** | Timed-entry slot | Timed ticketing is capacity management as much as pricing |
| **Car rental** | Vehicle-day | Fleet is redeployable between locations — a lever hotels lack |
| **Short-term rental** | Property-night | Elastic supply undermines pricing power at market level |

---

## Sources

- [AltexSoft — RevPAR, occupancy rate, ADR and other hotel metrics](https://www.altexsoft.com/blog/revpar-occupancy-rate-adr-hotel-metrics/)
- [Hospitality Net — Why the hotel industry has been optimizing the wrong metric](https://www.hospitalitynet.org/opinion/4133075/why-the-hotel-industry-has-been-optimizing-the-wrong-metric)
- [RevPARGenius — RevPAR, GOPPAR, RGI and MPI explained](https://revpargenius.com/insights/revpar-goppar-rgi-mpi-hotel-metrics)
- [Conduit — Hotel operating costs breakdown](https://www.conduit.ai/blog/hotel-operating-costs-breakdown)
- [AxisRooms — Break-even occupancy rate for hotels](https://blog.axisrooms.com/break-even-occupancy-rate-for-hotels-everything/)
- [The Tourism Institute — Operating leverage and business risk](https://thetourism.institute/accounting-and-finance-for-managers/operating-leverage-business-risk/)

---

[← 04 — Accommodation](./04-accommodation.md) · [Index](./README.md) · Next: [06 — Real estate & capital →](./06-real-estate-and-capital.md)
