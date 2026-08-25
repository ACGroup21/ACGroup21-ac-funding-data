# ac-funding-data

**Single source of truth for apprenticeship-funding constants** across every Arthur Curtis / Fundable app.

Today the constants live twice — in the website (`engine.js` → `AC.RULES`) and in the Levy-Calculator / Fundable app (`RULEBOOK`) — and they have **drifted** (e.g. the site has the £2,000 hiring payment and the whole incentives calculator; Fundable has the 80/20 draw split and the QAR benchmark). This repo ends that: both apps fetch **`funding-rules.json`**, map it into their own shape, and keep a baked-in copy as an offline fallback.

> **Scope: constants only.** This unifies the *numbers*, not the *calculation logic*. Shared constants get both engines to the same answer on standard cases; deep logic-parity is a separate, later job.

## Hosting

Static JSON served on GitHub Pages (`https://acgroup21.github.io/ac-funding-data/funding-rules.json`). Pages sends `access-control-allow-origin: *`, so both apps fetch it cross-origin. Bust cache with `?v=<meta.version>`.

## Schema

Grouped by area. Every **funding figure** is a rich leaf `{ value, source, asOf, note }` — the `source`/`asOf` feed the **source-trace** layer (the next build). Structural/derived values (boundary key, ages, draw split ordering) are plain.

```
meta        version, asOf, verifiedOn, primarySource, consumers
levy        rate, allowance, topUp
expiry      monthsFrom(12), monthsBefore(24), changed, boundaryMonthKey
coInvest    employerBefore(.05), employerFrom(.25), govNonLevy(.95), fullyFundedAges
ni          employerRate, secondaryThreshold, apprenticeUpperThreshold, exemptUnderAge
incentives  employerPayment(1000), hiringPayment(2000,+from), careLeaverBursary(3000), learningSupportMonthly(150)
level7      fundedMaxAge(21), careLeaverEhcpMaxAge(24), changed
delivery    drawTraining(.80), drawEpa(.20), transferCapPct(.50), apprenticeshipMinMonths(8)
benchmarks  nationalAchievementRate(.654, 2024/25)
headline    avgApprenticeCost(9000)   ← indicative only, NOT for per-programme costing
units       coInvest, m1, m2, minHours, maxHours
```

## How an app consumes it

1. On load, `fetch()` the JSON (with `?v=`).
2. Pass it through a thin **adapter** that maps it into the app's existing shape — **no downstream code changes**.
3. On any failure (offline, CORS, bad JSON), fall back to the constants baked into the app. Never break a calculation.

### Adapter A — website (`AC.RULES`)

| `AC.RULES` key | ← canonical path |
|---|---|
| `levyRate` | `levy.rate.value` |
| `allowance` | `levy.allowance.value` |
| `topUp` | `levy.topUp.value` |
| `expiryMonths` / `expiryMonthsPrev` | `expiry.monthsFrom.value` / `expiry.monthsBefore.value` |
| `expiryChanged` | `expiry.changed` |
| `avgApprenticeCost` | `headline.avgApprenticeCost` |
| `ni.employerRate` / `ni.ust` / `ni.secondaryThreshold` / `ni.underAge` | `ni.employerRate.value` / `ni.apprenticeUpperThreshold.value` / `ni.secondaryThreshold.value` / `ni.exemptUnderAge` |
| `l7.fundedMaxAge` / `l7.careLeaverEhcpMaxAge` | `level7.fundedMaxAge` / `level7.careLeaverEhcpMaxAge` |
| `coInvest.govNonLevy` / `coInvest.employer` | `coInvest.govNonLevy.value` / `coInvest.employerBefore.value` |
| `incentive` | `incentives.employerPayment.value` |
| `hiringPayment` / `hiringPaymentFrom` | `incentives.hiringPayment.value` / `incentives.hiringPayment.from` |
| `careLeaverBursary` | `incentives.careLeaverBursary.value` |
| `learningSupportMonthly` | `incentives.learningSupportMonthly.value` |

### Adapter B — Fundable (`RULEBOOK`)

| `RULEBOOK` key | ← canonical path |
|---|---|
| `version` / `asOf` / `source` | `meta.version` / `meta.asOf` / `meta.primarySource` |
| `boundaryMk` | `expiry.boundaryMonthKey` |
| `topUpRate` / `levyRate` / `levyAllowance` | `levy.topUp.value` / `levy.rate.value` / `levy.allowance.value` |
| `ni.empRate` / `ni.secThreshold` / `ni.aust` | `ni.employerRate.value` / `ni.secondaryThreshold.value` / `ni.apprenticeUpperThreshold.value` |
| `draw.training` / `draw.epa` | `delivery.drawTraining.value` / `delivery.drawEpa.value` |
| `transferCapPct` | `delivery.transferCapPct.value` |
| `coInvest.before` / `coInvest.from` | `coInvest.employerBefore.value` / `coInvest.employerFrom.value` |
| `expiryMonths.before` / `expiryMonths.from` | `expiry.monthsBefore.value` / `expiry.monthsFrom.value` |
| `apprenticeshipMinMonths` | `delivery.apprenticeshipMinMonths` |
| `achievementBenchmark` | `benchmarks.nationalAchievementRate.value` |
| `unit.*` | `units.*` |
| **(new)** incentives block | `incentives.*` — Fundable *gains* the £1k / £2k / £3k / learning-support figures it was missing |

## Updating

Change a value **here**, bump `meta.version`, commit. Both apps pick it up on next load. Keep each app's baked-in fallback roughly in sync on major changes. Later, the **gov-data sync** job will update this file automatically.

## Parity test

Before shipping either adapter: feed both engines the same pay bill / age / salary and assert identical levy, NI, incentives and expiry. That equality is the whole point.
