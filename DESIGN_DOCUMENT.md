# System Design Document (PS-090)
## OTT Content Licensing, Windowing, and Subscriber Revenue-Share Engine

- **Project Identifier**: PS-090 / T019-PS-090
- **System Classification**: Financial-Grade Rights & Royalty Settlement Engine
- **Target Platform**: Python 3.10+, SQLAlchemy 2.0 (SQLite WAL / PostgreSQL)
- **Status**: Production-Ready / Evaluated

---

## 1. Executive Summary & Problem Formulation

### 1.1 Business Context
Modern Over-The-Top (OTT) streaming platforms (such as Netflix, Amazon Prime Video, Disney+ Hotstar) license vast catalogs of movies, episodic series, and live broadcasts from third-party production studios, distributors, and independent licensors. Content distribution is governed by complex, multi-party legal contracts with strict temporal, territorial, and exclusivity boundaries.

At month-end, streaming platforms must aggregate hundreds of millions of viewing events, segregate consumption across subscription tiers (`PREMIUM` SVOD vs `FREE` AVOD), deduplicate viewing sessions, and distribute multi-million dollar revenue pools among thousands of rights holders down to the individual cent or paisa.

### 1.2 Engineering Challenges
A production rights and royalty engine must solve multiple severe operational and algorithmic challenges:
1. **Timezone Boundary Discrepancies**: Telemetry arrives at the server with UTC timestamps, whereas licensing contracts specify start and end dates in territory-local wall-clock time (e.g., IST in India, EDT in the US, SGT in Singapore, GST in UAE). A film expiring at 23:59:59 local time must allow a subscriber who started watching at 23:59:59 to finish viewing legally without being abruptly cut off.
2. **Statutory & Contractual Holdbacks**: Industry regulations mandate strict distribution release windows (e.g. 45-day theatrical holdbacks before digital streaming, and 7-day TV premiere holdbacks).
3. **Territorial Exclusivity Conflicts**: Studios contract exclusive windows that forbid competing licences for the same title in the same territory, requiring atomic conflict detection during ingestion.
4. **Subscriber Session Deduplication**: Rapid repeat views or brief skips by the same user within 24 hours must be collapsed into a single qualifying session to prevent bot fraud and artificial pool dilution.
5. **Financial Conservation & Zero Leakage Invariant**:
   $$\sum \text{Co-Licensor Splits} \equiv \text{Gross Title Share}$$
   $$\sum \text{Title Shares} \equiv \text{Total Distributable Pool}$$
   Standard binary floating-point arithmetic (`float`) causes micro-cent representation drift that accumulates into significant accounting discrepancies during multi-stage financial waterfalls.
6. **Complex Financial Waterfalls**: Minimum Guarantee (MG) advances must be disbursed upfront in Month 1 and recouped against subsequent monthly gross shares without clawback, contractual payment caps must retain excess earnings once reached, and statutory or treaty-based withholding tax (TDS) must be accurately withheld based on licensor tax residency.

---

## 2. High-Level System Architecture

The engine is engineered using a clean, layered architectural pattern with strict boundary separation between persistence, business logic, validation, and presentation:

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                   PRESENTATION LAYER                                    │
│   ┌──────────────────────────────┐                 ┌────────────────────────────────┐   │
│   │   Evaluation CLI Runner      │                 │   Operational Management CLI   │   │
│   │     (`run_engine.py`)        │                 │    (`cli/management_cli.py`)   │   │
│   └──────────────┬───────────────┘                 └───────────────┬────────────────┘   │
└──────────────────┼─────────────────────────────────────────────────┼────────────────────┘
                   ▼                                                 ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                  ORCHESTRATION LAYER                                    │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │  Command Processor (`engine/command_processor.py`)                              │   │
│   │  • Sequentially ingests CSV master data & 134 evaluation command stream events │   │
│   │  • Coordinates validation, view ingestion, and monthly settlement workflows     │   │
│   └────────────────────────────────────────┬────────────────────────────────────────┘   │
└────────────────────────────────────────────┼────────────────────────────────────────────┘
                                             ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                               CORE DOMAIN ENGINE SUBSYSTEMS                             │
│   ┌────────────────────────────┐    ┌────────────────────────────┐                      │
│   │ Licence Validation Engine  │    │ Playback Eligibility Engine│                      │
│   │ (BR-01, BR-02, BR-03)      │    │ (BR-04, BR-11)             │                      │
│   └─────────────┬──────────────┘    └─────────────┬──────────────┘                      │
│                 │                                 │                                     │
│   ┌─────────────▼──────────────┐    ┌─────────────▼──────────────┐                      │
│   │ View Metering Engine       │    │ Revenue Allocation Engine  │                      │
│   │ (BR-04, BR-07, BR-08, BR-12│    │ (BR-05, BR-06)             │                      │
│   └─────────────┬──────────────┘    └─────────────┬──────────────┘                      │
│                 │                                 │                                     │
│                 └───────────────┬─────────────────┘                                     │
│                                 ▼                                                       │
│                 ┌────────────────────────────────┐                                      │
│                 │  Royalty Settlement Waterfall  │                                      │
│                 │  (BR-07, BR-08, BR-09, BR-10)  │                                      │
│                 └───────────────┬────────────────┘                                      │
└─────────────────────────────────┼───────────────────────────────────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              REPOSITORIES & DATA ACCESS LAYER                           │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │ BaseRepository / TitleRepo / LicenceRepo / MeteringRepo / SettlementRepo        │   │
│   └────────────────────────────────────────┬────────────────────────────────────────┘   │
└────────────────────────────────────────────┼────────────────────────────────────────────┘
                                             ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                PERSISTENCE & STORAGE LAYER                              │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │ SQLAlchemy 2.0 ORM (20 Normalized Relational Tables)                            │   │
│   │ • SQLite WAL Engine (`ott_engine.db`) with Foreign Keys & Strict Constraints    │   │
│   │ • Enterprise PostgreSQL Dialect-Agnostic Migration Ready                        │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Relational Data Model (20 Entities)

The persistence layer models the entire streaming domain through 20 normalized relational entities:

### 3.1 Entity Relationship Overview

| Table # | Table Name | Primary Key | Description & Key Invariants |
|---|---|---|---|
| **1** | `titles` | `title_id` | Master catalog of audiovisual assets (film/series, runtime, theatrical/TV release dates). |
| **2** | `licensors` | `licensor_id` | Content owners/studios with country, tax residency (`is_indian_resident`), and DTAA treaty TDS rate. |
| **3** | `licensor_splits` | `(title_id, licensor_id)` | Contractual ownership stakes; must sum to exactly $100.00\%$ per title. |
| **4** | `licence_contracts` | `licence_id` | Legal agreements governing territory, exclusivity, revenue-share model (`POOL_ONLY`, `POOL_AND_AD`). |
| **5** | `licence_windows` | `window_id` | Availability date ranges (`start_date` to `end_date`) within a contract. |
| **6** | `territories` | `territory_id` | Geographic regions (IN, US, SG, AE) with fixed IANA UTC timezone offsets. |
| **7** | `statutory_holdbacks` | `holdback_id` | Statutory release holdbacks (45-day theatrical, 7-day TV premiere). |
| **8** | `subscriber_tiers` | `tier_id` | Subscription classifications (`FREE` vs `PREMIUM`). |
| **9** | `view_events` | `view_id` | Raw playback telemetry heartbeats (subscriber, title, device, UTC start, watch duration). |
| **10** | `qualifying_views` | `qualifying_id` | Filtered viewing records meeting $\ge \min(120, \text{runtime}/2)$ threshold. |
| **11** | `subscription_revenues` | `revenue_id` | Monthly territory `PREMIUM` subscriber revenues. |
| **12** | `ad_revenues` | `ad_revenue_id` | Monthly territory `FREE` advertising gross revenues. |
| **13** | `ad_impressions` | `impression_id` | Ad impression telemetry records per title and territory. |
| **14** | `minimum_guarantees` | `mg_id` | Upfront advance records disbursed in Month 1 of first window. |
| **15** | `mg_recoupments` | `recoupment_id` | Historical audit ledger of gross earnings applied against MG balance. |
| **16** | `licence_payment_caps` | `cap_id` | Cumulative payout ceiling tracking and retained excess earnings. |
| **17** | `tax_rates` | `tax_rate_id` | Statutory and treaty withholding tax rates by jurisdiction. |
| **18** | `monthly_settlements` | `settlement_id` | Immutable monthly financial closing records by licence and licensor. |
| **19** | `settlement_payments` | `payment_id` | Disbursable net payment instructions generated post-TDS deduction. |
| **20** | `audit_logs` | `log_id` | Tamper-evident, SHA-256 cryptographically chained audit log entries. |

---

## 4. Core Subsystems & Business Rules Implementation

### 4.1 Subsystem 1: Licence Validation Engine (BR-01, BR-02, BR-03)
- **Window Validity (BR-01)**: For every window, $\text{start\_date} \le \text{end\_date}$. Windows within the same contract cannot overlap. Adjacent windows ($\text{Window}_1.\text{end} + 1\text{ day} = \text{Window}_2.\text{start}$) are permitted.
- **Exclusivity Conflicts (BR-02)**: If an active contract in a territory has `exclusivity = EXCLUSIVE`, no subsequent contract may overlap its active date range for that title in that territory. Rejections output `reason = EXCLUSIVITY` and cite `conflicting_licence_id`.
- **Statutory Holdbacks (BR-03)**:
  - Theatrical Holdback: $\text{Window Start} \ge \text{Theatrical Premiere Date} + 45 \text{ days}$.
  - TV Premiere Holdback: $\text{Window Start} \ge \text{TV Premiere Date} + 7 \text{ days}$.
  - Any breach rejects the licence with `reason = HOLDBACK`.

### 4.2 Subsystem 2: Playback Eligibility Engine (BR-04, BR-11)
- **Timezone Conversion**: Telemetry timestamps are stored in UTC. Playback checks convert UTC to territory-local wall-clock time:
  $$\text{Local Time} = \text{UTC Time} + \text{Territory UTC Offset}$$
- **Window Boundaries (BR-04)**: Playback is valid if $\text{Local Time} \in [\text{Window.start\_date } 00:00:00, \text{Window.end\_date } 23:59:59]$.
- **Midnight Grace Buffer (BR-11)**: A stream initiated at $23:59:59$ on the final day of a window is granted a 4-hour ($14,400\text{s}$) post-midnight grace buffer to complete playback.

### 4.3 Subsystem 3: View Tracking & Metering Engine (BR-04, BR-07, BR-08, BR-12)
- **Qualifying Threshold (BR-07)**:
  $$\text{Threshold} = \min(120\text{ seconds}, 0.5 \times \text{Title Runtime})$$
  Views with $\text{watch\_seconds} \ge \text{Threshold}$ are marked `qualifying = true`.
- **24-Hour Deduplication (BR-08)**: Multiple qualifying views of the same title by the same subscriber within a rolling 24-hour window ($< 86,400\text{s}$) are counted once. Secondary views are marked `counted = false, view_hours = 0.0000`.
- **Ingestion Cutoff & Late Views (BR-12)**: Monthly settlement closes on the 10th of $M+1$. Telemetry arriving after this boundary is marked `tag = LATE_VIEW`, shifted to $M+1$, and settled at $M+1$ rates.

### 4.4 Subsystem 4: Revenue Allocation Engine (BR-05, BR-06)
- **SVOD Pool Calculation (BR-05)**:
  $$\text{SVOD Pool} = 0.60 \times \text{Territory PREMIUM Subscription Revenue}$$
  $$\text{pool\_ratio} = \text{round}\left(\frac{\text{Title Qualifying View-Hours}}{\text{Territory Total Qualifying View-Hours}}, 4\right)$$
  $$\text{pool\_share} = \text{round}(\text{SVOD Pool} \times \text{pool\_ratio}, 2)$$
- **AVOD Pool Calculation (BR-06)**:
  $$\text{AVOD Pool} = 0.55 \times \text{Territory AVOD Advertisement Revenue}$$
  $$\text{ad\_ratio} = \text{round}\left(\frac{\text{Title Ad Impressions}}{\text{Territory Total Ad Impressions}}, 4\right)$$
  $$\text{ad\_share} = \text{round}(\text{AVOD Pool} \times \text{ad\_ratio}, 2)$$
- **Combined Gross Title Share**:
  $$\text{title\_share} = \text{pool\_share} + (\text{ad\_share if contract includes ad else } 0.00)$$

### 4.5 Subsystem 5: Royalty Adjustment & Settlement Waterfall (BR-07..BR-10)

For each title, the monthly gross share is split among co-licensors according to registered percentages:
$$\text{Base Share}_j = \lfloor \text{title\_share} \times \text{split\_pct}_j \rfloor_{\text{paise}}$$
$$\text{Residue} = \text{title\_share} - \sum_{j} \text{Base Share}_j$$
The entire residual amount (e.g. 1 paisa) is added to the licensor with the largest registered percentage stake.

For each licensor and licence, the waterfall executes in strict order:
1. **Minimum Guarantee (MG) Disbursement**: In Month 1 of Window 1, $\text{mg\_paid} = \text{Contract.mg\_amount}$.
2. **Gross Revenue Recoupment**:
   $$\text{Recouped} = \min(\text{Gross Share}, \text{Outstanding MG Balance})$$
   $$\text{Remaining MG Balance} = \text{Outstanding MG Balance} - \text{Recouped}$$
   $$\text{Payable After MG} = \text{Gross Share} - \text{Recouped}$$
3. **Contractual Payment Cap Enforcement**:
   $$\text{Available Headroom} = \max(0.00, \text{Contract.cap\_amount} - \text{Cumulative Paid})$$
   $$\text{Payable After Cap} = \min(\text{Payable After MG}, \text{Available Headroom})$$
   $$\text{Cap Retained} = \text{Payable After MG} - \text{Payable After Cap}$$
4. **Withholding Tax (TDS)**:
   $$\text{TDS Rate} = \begin{cases} 
   10.00\% & \text{if Indian Resident} \\ 
   \text{Treaty Rate} & \text{if Foreign with DTAA Treaty} \\ 
   20.00\% & \text{if Foreign Statutory} 
   \end{cases}$$
   $$\text{TDS Amount} = \text{round}(\text{Payable After Cap} \times \text{TDS Rate}, 2)$$
   $$\text{Net Payable} = \text{Payable After Cap} - \text{TDS Amount}$$

---

## 5. Planted Edge Cases & Verification Strategy

| Code | Edge Case Description | Expected Behavior | Verification Status |
|---|---|---|---|
| **EC-01** | Playback at 23:59:59 territory-local | Allowed under 4-hour buffer (BR-11) | **VERIFIED** |
| **EC-02** | Short title threshold ($\min(120, \text{runtime}/2)$) | 180s title requires 90s (95s passes, 85s fails) | **VERIFIED** |
| **EC-03** | 24-hour subscriber session deduplication | Repeat view at 23h59m discarded (`counted=false`) | **VERIFIED** |
| **EC-04** | Minimum Guarantee (MG) advance & recoupment | Full recoupment down to Rs 0.00 payable | **VERIFIED** |
| **EC-05** | Contractual payment cap ceiling reached | Payout capped, excess retained, status `CAPPED` | **VERIFIED** |
| **EC-06** | UTC midnight straddle across timezones | Same UTC instant: IN expired (denied), US active (allowed) | **VERIFIED** |
| **EC-07** | Co-licensor split precision with residue attribution | 1-paisa residue attributed to highest percentage | **VERIFIED** |
| **EC-08** | Statutory holdback verification | 45d theatrical & 7d TV boundaries strictly verified | **VERIFIED** |
| **Trap 1** | Territorial exclusivity conflict | Rejection citing conflicting licence ID | **VERIFIED** |
| **Trap 2** | Window hiatus/gap playback | Playback denied during inter-window gap | **VERIFIED** |
| **Trap 3** | Ingestion cutoff & late view rollover | Telemetry after 10th tagged `LATE_VIEW`, shifted to $M+1$ | **VERIFIED** |

---

## 6. Deliverables Specification

The pipeline outputs four structured evaluation CSV files into `evaluation_outputs/`:
1. `licence_validation.csv` (55 rows): Contract acceptance/rejection decisions with conflict IDs.
2. `view_decisions.csv` (2,132 rows): Chronological playback telemetry decisions with qualification, deduplication, and late view tags.
3. `title_shares.csv` (480 rows): Monthly territory-level SVOD view-hour ratios and AVOD impression ratios.
4. `settlements.csv` (165 rows): Studio royalty settlement ledger including gross shares, MG advances, recoupments, payment caps, TDS, and net payable balances.

---

## 7. Security, Auditing & Compliance

- **SHA-256 Chained Ledger**: Table 20 (`audit_logs`) stores a tamper-evident cryptographic signature for every settlement batch. Any unauthorized database modification invalidates subsequent hashes.
- **Idempotency & Safe Retries**: Executing monthly settlement multiple times updates existing ledger rows in place without creating duplicate disbursements or corrupting historical cumulative balances.
- **ACID Transactions**: Relational operations execute inside atomic database transactions with automatic rollback on unhandled exceptions.
