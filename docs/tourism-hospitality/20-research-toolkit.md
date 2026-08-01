[← 19 — Glossary](./19-glossary.md) · [Index](./README.md)

# 20 — Research Toolkit

Where tourism and hospitality data comes from, what each source is good for, and how to avoid the standard mistakes.

---

## 20.1 The source hierarchy

Treat these tiers differently. Most bad analysis in this sector comes from mixing them.

### Tier 1 — Intergovernmental and official

Authoritative for definitions, standards and macro aggregates.

| Source | Coverage | Notes |
| :--- | :--- | :--- |
| [**UN Tourism**](https://www.untourism.int/) | Arrivals, receipts, standards | The **World Tourism Barometer** is the definitive arrivals series. Statistical Annex has the detail |
| [**UN Statistics Division**](https://unstats.un.org/unsd/tourism/methodology.asp) | TSA and IRTS methodology | Where the definitions actually come from |
| [**ICAO**](https://www.icao.int/) | Aviation safety, environment, CORSIA | Regulatory authority |
| [**OECD**](https://www.oecd.org/) | *Tourism Trends and Policies* | Excellent policy comparison across members |
| [**Eurostat**](https://ec.europa.eu/eurostat) | European tourism statistics | Harmonised, comparable, free |
| **National statistics offices** | Domestic and inbound detail | Usually the best data for a single country |
| **National tourism boards** | Arrivals, campaigns, market intelligence | Promotional framing — read the numbers, discount the adjectives |
| **Central banks** | Balance of payments travel account | Independent cross-check on tourism receipts |

### Tier 2 — Company disclosure

The only fully auditable source for company economics.

| Source | Use |
| :--- | :--- |
| **SEC EDGAR** (10-K, 10-Q, 8-K) | US-listed hotel groups, OTAs, cruise lines, gaming, timeshare |
| **Annual reports** | Non-US listed companies |
| **Earnings calls and transcripts** | Management commentary on trends and forward view |
| **Investor day presentations** | Strategy and segment economics in unusual detail |

**Underused.** A hotel group's 10-K contains its exact franchised/managed/owned split, fee structures, loyalty liability, breakage assumptions and segment margins — all audited, all free. Most secondary reporting on these topics is a worse version of a document anyone can read.

### Tier 3 — Industry bodies

Reliable within their domain, with an advocacy interest.

| Source | Coverage |
| :--- | :--- |
| [**WTTC**](https://wttc.org/research/economic-impact) | Economic Impact Research — GDP, employment, spend, by country |
| [**IATA**](https://www.iata.org/) | Airline economics, traffic, forecasts |
| [**CLIA**](https://cruising.org/) | Cruise passengers, capacity, orderbook |
| [**GBTA**](https://gbta.org/) | Business travel spend index and forecasts |
| **AHLA, HOTREC, PATA, ETC** | Regional and national hospitality data |
| [**TEA**](https://www.teaconnect.org/) | Global Experience Index — theme park and attraction attendance |

**The advocacy caveat is real but manageable.** Industry bodies report total contribution rather than direct ([Part 01](./01-foundations.md)), which produces the largest defensible number. That is not dishonest, but it is a choice — and it is why WTTC's figures exceed UN Tourism's for what sounds like the same thing.

### Tier 4 — Commercial research and benchmarking

| Source | Coverage |
| :--- | :--- |
| **STR / CoStar** | The industry standard for occupancy, ADR, RevPAR and comp-set benchmarking |
| **HotStats** | GOPPAR and full P&L benchmarking — the profit side STR does not cover |
| **Lighthouse** (ex-OTA Insight) | Rate intelligence and forward-looking demand |
| **Phocuswright** | Travel technology and distribution research |
| **Arival** | Experiences and attractions — the only serious source for that segment |
| **Amadeus Demand360** | Forward-looking demand data |
| **JLL / CBRE / HVS / Cushman** | Hotel investment, valuation and transaction data |
| **Tourism Economics / Oxford Economics** | Forecasting and economic modelling |

Mostly paid, and mostly worth it if you work in the sector.

### Tier 5 — Trade press

| Source | Strength |
| :--- | :--- |
| **Skift** | Best all-round analytical coverage |
| **PhocusWire** | Travel technology and distribution |
| **Hospitality Net** | Operator and industry commentary |
| **HotelNewsNow / CoStar News** | Hotel performance and transactions |
| **Business Travel News** | Corporate travel |
| **Travel Weekly** | Trade and distribution |

Good for what is happening and what practitioners think. Always trace a statistic back to its origin before relying on it.

### Tier 6 — Academic

*Annals of Tourism Research*, *Tourism Management*, *Journal of Travel Research*, *International Journal of Hospitality Management*, *Cornell Hospitality Quarterly*.

Essential for anything contested — leakage, overtourism, mega-event impacts, tourism and development. This is where you find out whether an industry claim survives scrutiny. It usually lags by a year or more.

---

## 20.2 The standard mistakes

**1. Mixing direct and total contribution.** The most common error. A direct-contribution figure and a total-contribution figure are not comparable, and their ratio is meaningless. Always check which basis a "% of GDP" claim uses. [→ 01](./01-foundations.md)

**2. Constructing ratios from two providers.** Numerator from one market-sizing house, denominator from another, and the scope definitions differ. The result is noise. Use one source for both sides or don't compute the ratio.

**3. Treating arrivals as people.** Arrivals count trips. Comparing arrivals to population produces nonsense — several destinations "exceed 100% of their population" in arrivals, which means nothing.

**4. Ignoring domestic tourism.** It is roughly 2.8× international by spend. Any analysis built only on international arrivals is analysing the smaller, more volatile half. [→ 02](./02-macro-economics.md)

**5. Reading gross receipts as local benefit.** Leakage of 50–80% is normal in developing destinations. Gross tourism receipts can massively overstate retained value. [→ 15](./15-sustainability-and-impact.md)

**6. Using RevPAR as a profitability measure.** It is a revenue metric. RevPAR can rise while profit falls. [→ 05](./05-unit-economics.md)

**7. Confusing commission with take rate.** A property paying 15% commission and a platform reporting a 10.3% take rate are both accurate and describe different things. [→ 07](./07-distribution.md)

**8. Trusting round-number market sizing.** Commercial market-size reports vary by 30%+ on the same market. Treat them as magnitudes, and show the range.

**9. Comparing across countries without checking collection method.** A country with a single airport and one with open land borders measure arrivals very differently.

**10. Assuming recovery is uniform.** Global arrivals hit a record in 2025 while the US lost international visitors. Aggregates hide divergence, and the divergence is usually the story. [→ 17](./17-regions.md)

---

## 20.3 A practical workflow

**To size a market:**
1. Start with UN Tourism (volume) and WTTC (value), noting the basis
2. Get the national statistics office figure for the specific country
3. Cross-check against the central bank's balance-of-payments travel account
4. Only then consult commercial market-sizing, and report the range

**To understand a company:**
1. Read the most recent 10-K or annual report — segment disclosure first
2. Read the latest earnings call transcript for the forward view
3. Then read trade press for context and competitor comparison

**To assess a destination:**
1. National tourism statistics — arrivals, receipts, source markets, seasonality
2. Source-market concentration — the single best predictor of shock vulnerability
3. Accommodation supply and pipeline
4. Air connectivity and route development
5. Regulatory posture — taxes, licensing, capacity limits ([Part 16](./16-policy-regulation-and-risk.md))
6. Leakage and local ownership structure ([Part 15](./15-sustainability-and-impact.md))

**To evaluate a hotel:**
1. RevPAR **and** RGI against the comp set — absolute performance means little without the index
2. GOPPAR, not just RevPAR
3. Channel mix and distribution cost — check NRevPAR
4. Labour cost as a percentage of revenue
5. Capex history and deferred maintenance
6. Brand agreement terms and PIP exposure

---

## 20.4 Reading a claim critically

Five questions that catch most problems:

1. **What year is this?** Travel data ages fast and 2019 comparisons are still routine.
2. **Direct or total contribution?** [→ 01](./01-foundations.md)
3. **Who produced it, and what do they want?** A promotional body, an advocacy organisation and a statistics office have different incentives.
4. **What is the denominator?** Per capita, per visitor, per available room, per occupied room — these give very different answers from identical data.
5. **Is this measured or modelled?** Much sector data is modelled from samples. Modelled data is legitimate but carries wider error bars than a count.

---

## 20.5 Free sources worth bookmarking

| Source | Link |
| :--- | :--- |
| UN Tourism Barometer data | [untourism.int](https://www.untourism.int/un-tourism-world-tourism-barometer-data) |
| UN Tourism glossary | [untourism.int/glossary-tourism-terms](https://www.untourism.int/glossary-tourism-terms) |
| TSA methodological framework | [unstats.un.org](https://unstats.un.org/unsd/publication/SeriesF/SeriesF_80e.pdf) |
| WTTC Economic Impact Research | [wttc.org/research/economic-impact](https://wttc.org/research/economic-impact) |
| IATA economics and press | [iata.org](https://www.iata.org/) |
| ICAO CORSIA | [icao.int/CORSIA](https://www.icao.int/CORSIA/corsia-eligible-fuels) |
| CLIA research | [cruising.org/resource-list](https://cruising.org/resource-list) |
| GBTA research | [gbta.org](https://gbta.org/) |
| SEC EDGAR | [sec.gov/edgar](https://www.sec.gov/edgar) |
| Eurostat tourism | [ec.europa.eu/eurostat](https://ec.europa.eu/eurostat) |
| US Travel Association forecasts | [ustravel.org/research/travel-forecasts](https://www.ustravel.org/research/travel-forecasts) |

---

[← 19 — Glossary](./19-glossary.md) · [Index](./README.md)
