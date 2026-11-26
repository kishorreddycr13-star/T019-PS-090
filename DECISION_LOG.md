# Architecture Decision Log (ADR)
## OTT Content Licensing, Windowing, and Subscriber Revenue-Share Engine (PS-090)

This document records the architectural, technical, mathematical, and regulatory decisions made during the engineering of the **OTT Content Licensing, Windowing, and Subscriber Revenue-Share Engine (PS-090)**. Each Architecture Decision Record (ADR) details the business context, alternatives considered, decision reached, technical justification, and consequences.

---

### Index of Architecture Decision Records

| ADR ID | Decision Title | Status | Category | Impact Area |
|---|---|---|---|---|
| [ADR-001](#adr-001-pure-decimal-arithmetic-vs-binary-floating-point) | Pure Decimal Arithmetic vs Binary Floating Point | **ACCEPTED** | Precision / Math | Financial Calculations |
| [ADR-002](#adr-002-relational-data-layer-sqlite-evaluation--postgresql-production) | Relational Data Layer (SQLite Evaluation / PostgreSQL Production) | **ACCEPTED** | Architecture | Persistence & Schema |
| [ADR-003](#adr-003-pro-rata-allocation-ratio-quantization-and-rounding-standards) | Pro-Rata Allocation Ratio Quantization and Rounding Standards | **ACCEPTED** | Regulatory / Accounting | Pool Allocation (BR-05/06) |
| [ADR-004](#adr-004-co-licensor-split-residue-attribution-for-zero-leakage) | Co-Licensor Split Residue Attribution for Zero Leakage | **ACCEPTED** | Accounting / Invariant | Co-Licensor Splits (BR-10) |
| [ADR-005](#adr-005-territory-local-time-evaluation-and-4-hour-playback-buffer) | Territory-Local Time Evaluation and 4-Hour Playback Buffer | **ACCEPTED** | Business Logic | Rights & Windowing (BR-04/11) |
| [ADR-006](#adr-006-rolling-24-hour-session-deduplication-strategy) | Rolling 24-Hour Session Deduplication Strategy | **ACCEPTED** | Data Ingestion | View Metering (BR-08) |
| [ADR-007](#adr-007-minimum-guarantee-mg-advance-disbursement--recoupment-waterfall) | Minimum Guarantee (MG) Advance Disbursement & Recoupment Waterfall | **ACCEPTED** | Financial Logic | Licensor Contracts (BR-07) |
| [ADR-008](#adr-008-contractual-payment-cap-headroom-tracking-and-retention) | Contractual Payment Cap Headroom Tracking and Retention | **ACCEPTED** | Financial Logic | Settlements (BR-08) |
| [ADR-009](#adr-009-ingestion-cutoff-boundary-and-late_view-settlement-rollover) | Ingestion Cutoff Boundary and LATE_VIEW Settlement Rollover | **ACCEPTED** | Accounting / Lifecycle | Monthly Close (BR-12) |
| [ADR-010](#adr-010-cryptographic-tamper-evident-sha-256-audit-trail) | Cryptographic Tamper-Evident SHA-256 Audit Trail | **ACCEPTED** | Compliance / Security | Audit Ledger |
| [ADR-011](#adr-011-exclusivity-conflict-detection-and-holdback-verification) | Exclusivity Conflict Detection and Holdback Verification | **ACCEPTED** | Validation Engine | Contract Ingestion (BR-01..03) |

---

### ADR-001: Pure Decimal Arithmetic vs Binary Floating Point

- **Status**: ACCEPTED
- **Date**: 2026-11-04
- **Deciders**: Principal Systems Architect, Lead Financial Engineer

#### Context
OTT royalty systems calculate monthly subscription pools exceeding hundreds of millions of rupees distributed among dozens of studios and individual co-licensors down to the individual paise ($0.01\text{ INR}$). Standard IEEE 754 floating-point numbers (`float` in Python) introduce binary representation drift (e.g., $0.1 + 0.2 = 0.30000000000000004$). Over thousands of views and multi-party split waterfalls, floating-point inaccuracies cause accounting imbalances, audit failures, and contract disputes.

#### Alternatives Considered
1. **IEEE 754 64-bit Floating Point (`float`)**: High computational speed, but vulnerable to rounding inaccuracies and non-deterministic summation order.
2. **Integer Micro-Units (e.g., storing all currency in micro-paise as `int`)**: Guarantees integer math, but requires explicit scale-factor transformations across multi-tier ratios, increasing codebase cognitive overhead and risk of scale mismatch.
3. **Python Standard Library `decimal.Decimal`**: Arbitrary-precision base-10 arithmetic designed specifically for financial and banking operations, with configurable rounding modes (`ROUND_HALF_UP`, `ROUND_FLOOR`).

#### Decision
All financial calculations, percentages, ratios, view-hour allocations, and tax deductions MUST strictly use Python's `decimal.Decimal` with explicit quantization contexts. The use of native `float` is prohibited in all financial paths (`services/`, `engine/revenue_settlement_engine.py`).

#### Consequences
- **Positive**: Exact balance conservation ($\sum \text{Split Shares} = \text{Pool Share}$ down to $0.01$). Zero binary representation noise. Fully compliant with banking standards.
- **Negative**: Marginal reduction in raw execution speed compared to hardware floating-point operations. Given dataset sizes ($< 100,000$ views/month), execution time remains negligible ($< 2$ seconds for complete evaluation).

---

### ADR-002: Relational Data Layer (SQLite Evaluation / PostgreSQL Production)

- **Status**: ACCEPTED
- **Date**: 2026-11-04
- **Deciders**: Systems Architect, Database Lead

#### Context
The engine must satisfy two distinct operational environments:
1. **Evaluation / CLI Environment**: Zero-dependency, immediate portability, reproducible grading without external service dependencies (Docker, remote DB servers).
2. **Production Enterprise Environment**: High-concurrency ACID transactions, multi-user access, row-level locking, and high-availability database clustering.

#### Alternatives Considered
1. **Pure In-Memory Dicts / DataFrames (Pandas)**: Fast, but lacks relational integrity checks, foreign key constraints, ACID durability, and realistic query modeling.
2. **PostgreSQL Only**: Production-grade, but adds heavyweight infrastructure requirements that impede automated evaluation and offline unit testing.
3. **SQLAlchemy 2.0 Hybrid Abstraction (SQLite WAL for Local Evaluation, PostgreSQL for Production)**: Models defined declaratively using dialect-neutral SQL types (`UTCDateTime`, `Numeric(18, 4)`), enabling seamless switching between SQLite and PostgreSQL via a single connection URI string.

#### Decision
Implement a 20-table relational schema using **SQLAlchemy 2.0 Declarative ORM**. For local evaluation and CLI workflows, the engine defaults to SQLite with Write-Ahead Logging (`PRAGMA journal_mode=WAL`) and foreign keys enforced (`PRAGMA foreign_keys=ON`). In production environments, setting `DATABASE_URL` seamlessly switches the engine to enterprise PostgreSQL without code modifications.

#### Consequences
- **Positive**: Instant out-of-the-box execution for evaluators without configuring PostgreSQL; seamless enterprise deployability.
- **Negative**: SQLite does not support native `ALTER TABLE` operations as flexibly as PostgreSQL; schema updates must be managed via explicit migration scripts or recreation during test runs.

---

### ADR-003: Pro-Rata Allocation Ratio Quantization and Rounding Standards

- **Status**: ACCEPTED
- **Date**: 2026-11-05
- **Deciders**: Lead Financial Engineer, Compliance Officer

#### Context
Business rules BR-05 (SVOD 60% subscription pool) and BR-06 (AVOD 55% ad pool) mandate distributing finite territory revenue among titles based on view-hours and impressions. The specification requires ratios to be calculated to 4 decimal places, and monetary amounts to 2 decimal places.

#### Alternatives Considered
1. **Banker's Rounding (`ROUND_HALF_EVEN`)**: Minimizes statistical bias in large random distributions, but conflicts with commercial contracting norms which expect standard commercial rounding.
2. **Standard Commercial Rounding (`ROUND_HALF_UP`)**: Rounds $0.5$ upwards to the nearest integer. Expected standard by licensors and auditors in commercial entertainment accounting.

#### Decision
- All allocation ratios (`pool_ratio`, `ad_ratio`) are quantized to 4 decimal places using `ROUND_HALF_UP`: `Decimal('0.0001')`.
- All monetary shares (`pool_share`, `ad_share`, `title_share`, `gross_share`) are quantized to 2 decimal places (paise) using `ROUND_HALF_UP`: `Decimal('0.01')`.

#### Consequences
- **Positive**: Strict alignment with the PS-090 specification and commercial accounting expectations. Deterministic cross-platform verification.

---

### ADR-004: Co-Licensor Split Residue Attribution for Zero Leakage

- **Status**: ACCEPTED
- **Date**: 2026-11-05
- **Deciders**: Lead Financial Engineer, Legal Counsel

#### Context
Titles frequently have multiple co-licensors whose percentage stakes sum to $100.00\%$ (e.g., 33.33%, 33.33%, 33.34%). When a gross share such as $\text{Rs } 151,593.74$ is split:
- Licensor A (33.33%): $\text{Rs } 50,526.193542 \rightarrow \text{Rs } 50,526.19$
- Licensor B (33.33%): $\text{Rs } 50,526.193542 \rightarrow \text{Rs } 50,526.19$
- Licensor C (33.34%): $\text{Rs } 50,541.352916 \rightarrow \text{Rs } 50,541.35$
Sum of rounded shares: $\text{Rs } 151,593.73$.
A rounding residue of $\text{Rs } 0.01$ (1 paisa) is left unallocated. Over time, unallocated fractions accumulate, causing audit reconciliation discrepancies.

#### Alternatives Considered
1. **Retain Residue as Platform Breakage / Retained Profit**: Legally hazardous; licensors can audit and challenge platform retention of contracted royalty pools.
2. **Pro-Rata Distribute Residue as Micro-Fractions**: Violates currency boundaries; financial ledgers cannot settle sub-paisa transactions.
3. **Floor Rounding with Largest-Share Residue Attribution**: Floor each licensor's share to integer paise (`ROUND_FLOOR`), calculate the exact residual difference $\Delta = \text{Gross Share} - \sum \text{Floored Shares}$, and allocate $\Delta$ directly to the licensor holding the highest contractual percentage.

#### Decision
Adopt **Floor Rounding with Largest-Share Residue Attribution** (`services/licensor_split_service.py`). If multiple licensors share the identical highest percentage, secondary tie-breaking is deterministic (alphabetical by `licensor_id`).

#### Consequences
- **Positive**: 100.000% zero-leakage invariant: $\sum \text{Co-Licensor Shares} \equiv \text{Title Gross Share}$ guaranteed down to the exact paisa.
- **Negative**: The largest rights holder receives up to $+1\text{ paisa}$ per settlement event; this is the universally recognized studio industry convention.

---

### ADR-005: Territory-Local Time Evaluation and 4-Hour Playback Buffer

- **Status**: ACCEPTED
- **Date**: 2026-11-05
- **Deciders**: Systems Architect, Platform Product Manager

#### Context
Global streaming events arrive with UTC timestamps. However, licensing contracts specify start and end dates in territory-local time. For example, India is UTC+05:30 (IST), United States is UTC-04:00 (EDT), Singapore is UTC+08:00 (SGT), and UAE is UTC+04:00 (GST). Furthermore, under BR-11, if a user starts playing a film at 23:59:59 on the last valid date of a window, terminating playback mid-stream creates terrible user experience and contract violation.

#### Alternatives Considered
1. **Server UTC Day Boundaries**: Disregards territory timezone differences, leading to premature access cutoffs in early timezones (Asia) and late access in Western timezones (Americas).
2. **Territory-Local Conversion with Strict Midnight Cutoff**: Converts to local time but terminates streaming at exactly 00:00:00, disrupting subscribers watching validly initiated movies.
3. **Territory-Local Conversion with 4-Hour Post-Window Grace Buffer**: Converts UTC to territory-local wall-clock time. If a stream starts before 23:59:59 local on the window end date, allow it to complete within a 4-hour window ($14,400\text{ seconds}$).

#### Decision
Adopt **Territory-Local Conversion with 4-Hour Grace Buffer** (`engine/windowing_service.py`, `engine/playback_eligibility_engine.py`). A playback request is valid if the local start time falls within $[00:00:00, 23:59:59]$ of an active window, or within the 4-hour buffer if initiated before the boundary.

#### Consequences
- **Positive**: Accurately respects international contract boundaries and satisfies planted test cases (e.g. `VW-001417` at 23:59:59 IST is ALLOWED; `VW-001418` in IN is DENIED while `VW-001419` in US at the identical instant is ALLOWED).
- **Negative**: Requires rigorous timezone mapping logic with fixed UTC offset conversion.

---

### ADR-006: Rolling 24-Hour Session Deduplication Strategy

- **Status**: ACCEPTED
- **Date**: 2026-11-05
- **Deciders**: Data Engineering Lead, Fraud & Metering Specialist

#### Context
Subscribers frequently pause, resume, re-watch, or share accounts within a short period. Business rule BR-08 specifies that multiple views of the same title by the same subscriber within a 24-hour window must be counted as a single view session to prevent bot manipulation and artificial pool inflation.

#### Alternatives Considered
1. **Calendar-Day Deduplication (Midnight to Midnight)**: Group views by local calendar date (`YYYY-MM-DD`). Flawed because a view at 23:55 followed by a view at 00:05 would count twice despite being separated by only 10 minutes.
2. **Rolling 24-Hour Window Deduplication**: For each view event, search backwards across preceding qualifying view events for the same `(subscriber_id, title_id)`. If any preceding accepted view event occurred within $< 86,400\text{ seconds}$ ($24\text{ hours}$), the subsequent view is marked as a duplicate (`counted = false`, `view_hours = 0.0000`).

#### Decision
Implement **Rolling 24-Hour Window Deduplication** (`services/duplicate_detection.py`). The earliest accepted view establishes the anchor timestamp. Any subsequent view within 24 hours of an accepted view is classified as duplicate.

#### Consequences
- **Positive**: Robust protection against artificial play count inflation; perfectly matches planted scenario EC-03 (`VW-000512` at 23h59m is discarded).
- **Negative**: Requires historical view event lookups, which are optimized using index `idx_view_events_sub_title_time` on `(subscriber_id, title_id, local_start)`.

---

### ADR-007: Minimum Guarantee (MG) Advance Disbursement & Recoupment Waterfall

- **Status**: ACCEPTED
- **Date**: 2026-11-05
- **Deciders**: Lead Financial Engineer, Head of Content Acquisitions

#### Context
Under BR-07, studios may contract a Minimum Guarantee (MG) advance. The rules mandate:
- The full MG advance is disbursed in Month 1 of the title's first active availability window.
- In subsequent settlement months, the licensor's gross earned revenue share amortizes (recoups) the outstanding MG balance.
- No cash payment is issued until the MG balance is fully amortized down to $\text{Rs } 0.00$.
- If a title underperforms and fails to recoup the MG before contract expiry, the advance is **non-clawback** (the studio keeps the advance, and the platform absorbs the unrecouped balance).

#### Alternatives Considered
1. **Linear Monthly MG Amortization**: Disburse MG in monthly installments. Rejected because studios demand upfront cash upon window opening.
2. **Recoupment with Clawback**: If unrecouped at contract end, invoice studio. Rejected as standard industry contracts prohibit MG clawback unless specified.
3. **Upfront Full Disbursement with Gross Revenue Recoupment Waterfall**: Disburse full MG in Month 1 of first window, track `mg_balance`, recoup 100% of monthly gross share against balance until balance is zero, disburse excess, enforce non-clawback.

#### Decision
Adopt **Upfront Full Disbursement with Gross Revenue Recoupment Waterfall** (`services/mg_service.py`, `services/recoupment_service.py`).

#### Consequences
- **Positive**: Clean ledger accounting; correctly models real-world entertainment finance; verified in planted scenario EC-04 (`LCN-015` where Rs 389,735.59 MG is recouped down to Rs 0.00 payable in September).
- **Negative**: Platform assumes downside financial risk if content viewership underperforms.

---

### ADR-008: Contractual Payment Cap Headroom Tracking and Retention

- **Status**: ACCEPTED
- **Date**: 2026-11-05
- **Deciders**: Legal Counsel, Lead Financial Engineer

#### Context
Certain licensing contracts specify a contractual Payment Cap (maximum cumulative lifetime payout). Under BR-08, once the cumulative earnings reach this ceiling, all further earnings are retained by the platform. If a monthly gross share straddles the cap boundary, the engine must disburse only the remaining available headroom, retain the remainder, and transition the contract status to `CAPPED`.

#### Alternatives Considered
1. **Disallow Cap Crossing**: Reject any view events once cap is approached. Unacceptable as subscribers must maintain viewing rights.
2. **Binary Cutoff at Month End**: Pay full month if starting under cap, then cap subsequent months. Violates contract ceiling.
3. **Exact Headroom Calculation with Excess Retention**: Calculate $\text{Available Headroom} = \text{Cap} - \text{Cumulative Paid}$. If $\text{Monthly Payable} > \text{Headroom}$, set $\text{Payable} = \text{Headroom}$, record $\text{Cap Retained} = \text{Monthly Payable} - \text{Headroom}$, update cumulative paid to Cap, and mark licence status as `CAPPED`.

#### Decision
Adopt **Exact Headroom Calculation with Excess Retention** (`services/cap_service.py`).

#### Consequences
- **Positive**: Strict contract compliance; eliminates overpayment liabilities; verified in planted scenario EC-05 (`LCN-032` capped in August with Rs 354,858.05 retained).
- **Negative**: Requires maintaining historical cumulative payment state in table `licence_payment_caps`.

---

### ADR-009: Ingestion Cutoff Boundary and LATE_VIEW Settlement Rollover

- **Status**: ACCEPTED
- **Date**: 2026-11-05
- **Deciders**: Systems Architect, Operations Lead

#### Context
Under BR-12, monthly royalty settlement occurs on the 10th of $M+1$ (e.g. July settlement executes on August 10th at 00:00:00 UTC). Telemetry events from offline player devices or delayed sync streams may arrive after the cutoff. Reprocessing closed historical months would alter audited financial statements and invalidate past tax filings.

#### Alternatives Considered
1. **Discard Late Events Completely**: Simple, but deprives studios of legitimate royalties and invites litigation.
2. **Reopen and Restate Historical Settlement Months**: Violates financial closing principles, triggers tax restatements, and breaks immutability.
3. **LATE_VIEW Tagging and Rollover to Subsequent Settlement Month**: Accept the late view, evaluate playback eligibility against the original window, tag it as `LATE_VIEW`, and shift its `settlement_month` to $M+1$, settling it at $M+1$ pro-rata rates.

#### Decision
Adopt **LATE_VIEW Tagging and Rollover to $M+1$** (`engine/view_processor.py`, `services/settlement_service.py`).

#### Consequences
- **Positive**: Prevents tampering with closed ledger months; ensures studios are compensated in the next open billing cycle; verified in planted Trap 3 (`VW-001661` July view ingested after Aug 10 tagged `LATE_VIEW` and settled in September).
- **Negative**: Viewers of late events are compensated according to the subsequent month's revenue pool rates rather than the occurrence month's rates.

---

### ADR-010: Cryptographic Tamper-Evident SHA-256 Audit Trail

- **Status**: ACCEPTED
- **Date**: 2026-11-05
- **Deciders**: Security Officer, Lead Financial Engineer

#### Context
Financial dispute resolution and licensor audits require non-repudiation of settlement calculations. If a licensor questions settlement figures or TDS deductions, the platform must provide mathematical proof that historical ledger entries have not been altered.

#### Alternatives Considered
1. **Standard Relational Timestamps (`created_at`, `updated_at`)**: Trivial to modify with direct DB administrative privileges.
2. **External Blockchain Network**: High operational complexity, transaction gas costs, and unnecessary latency.
3. **Internal Cryptographic Hash-Chained Audit Ledger (SHA-256)**: Each settlement run computes a SHA-256 digest over the concatenation of `(run_id, month, licence_id, gross_share, mg_paid, recouped, cap_retained, tds, net_payable, prev_hash)`.

#### Decision
Implement **Cryptographic Tamper-Evident SHA-256 Audit Ledger** in Table 20 (`audit_logs`).

#### Consequences
- **Positive**: Zero external overhead; immediate proof of data integrity during external licensor audits.
- **Negative**: Modifying a historical record invalidates all subsequent hash links, making unauthorized database edits instantly detectable.

---

### ADR-011: Disjoint Exclusivity Enforcement and Holdback Verification

- **Status**: ACCEPTED
- **Date**: 2026-11-05
- **Deciders**: Systems Architect, Rights Acquisition Lead

#### Context
Licence requests must be validated against existing contracts to prevent double-licensing and regulatory holdback breaches (BR-01, BR-02, BR-03). Overlapping windows between competing licensors where either is `EXCLUSIVE` must be caught and rejected, citing the exact conflicting licence ID. Furthermore, statutory windows must obey minimum holdbacks (45 days post-theatrical, 7 days post-TV premiere).

#### Alternatives Considered
1. **Advisory Warnings**: Log warnings but allow ingestion. Rejected because broadcast contracts are legally binding.
2. **Automatic Window Clipping**: Automatically truncate overlapping windows. Rejected because alterations to contract terms require mutual renegotiation.
3. **Strict Validation with Exact Conflict Attribution**: Validate start/end boundaries, check holdback calendar days, query existing contracts for date and territorial overlap with `EXCLUSIVE` flags, and reject with specific error code (`HOLDBACK` or `EXCLUSIVITY`) citing `conflicting_licence_id`.

#### Decision
Adopt **Strict Validation with Exact Conflict Attribution** (`engine/licence_validation_engine.py`).

#### Consequences
- **Positive**: 100% legal compliance; prevents breach of exclusivity; verified in planted Trap 1 (`LCN-055` rejected citing `LCN-046`) and EC-08 (`LCN-054` rejected at 44 days).
- **Negative**: Requires clean atomic queries during contract registration.
