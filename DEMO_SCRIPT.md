# 5-Minute Product Demo Video Script
## OTT Content Licensing, Windowing, and Subscriber Revenue-Share Engine (PS-090)

- **Demo Video Recording**: 🎥 **[Watch on Google Drive](https://drive.google.com/file/d/1YCWTs1pxnydncB1sAaA-CSBqVfKKr01b/view?usp=drivesdk)**
- **Total Target Duration**: 5 minutes (00:00 – 05:00, 300 seconds)
- **Target Speaking Pace**: ~135 words per minute (~675 words total spoken dialogue)
- **Format**: Two-column production script (Screen Action / Visuals vs Spoken Voiceover / Audio)
- **Target Audience**: Technical evaluators, studio business affairs, streaming platform executives, financial auditors.

---

## Pre-Recording Setup Checklist

1. **Terminal Configuration**:
   - Clean terminal window, dark theme, font size 15pt+ for crisp 1080p/4K readability.
   - Working directory: `c:\Users\kisho\OneDrive\ドキュメント\projects\ott_engine` (or project root).
   - Shell: PowerShell, Bash, or Zsh.
2. **VS Code / Editor Layout**:
   - Split layout: Editor on left (showing `README.md` or architecture diagram), Terminal on right.
   - Clean git status, recent evaluation CSV deliverables pre-generated in `evaluation_outputs/`.
3. **Audio Setup**:
   - High-quality cardioid microphone, quiet room, conversational yet authoritative presenter tone.

---

## Timed Video Script

### ACT I: Executive Introduction & The Core Problem
**Timestamp**: 00:00 – 00:45 (Duration: 45s) | **Word Count**: ~105 words

| Timestamp | Visual Cue / On-Screen Action | Spoken Voiceover Narration |
|---|---|---|
| **00:00 – 00:15** | **Screen**: Title slide or VS Code showing the repository root with `README.md` open. Cursor highlights the project title: *OTT Content Licensing, Windowing, and Subscriber Revenue-Share Engine (PS-090)*.<br><br>**Visual**: High-level flow diagram showing `Input CSVs -> Engine -> 4 Relational Deliverables`. | *"Welcome! Today, we are demonstrating the **OTT Rights, Windowing, and Revenue-Share Settlement Engine** — an enterprise-grade financial and legal backend designed for global streaming platforms like Netflix, Hotstar, and Prime Video."* |
| **00:15 – 00:45** | **Screen**: Quick scroll to Section 1 of `README.md` and the Business Rules Matrix. Highlight rows for **BR-01 through BR-12** (holdbacks, midnight straddles, MG recoupment, payment caps, and withholding tax). | *"Managing digital content rights is notoriously complex. Global platforms deal with multi-territory windows across different timezones, strict 45-day theatrical holdbacks, 24-hour viewer deduplication, minimum guarantee advances, contractual payment caps, and international withholding taxes.<br><br>A single rounding error or midnight timezone glitch can trigger massive studio audits and contract disputes. Our engine solves this with mathematical precision down to the last paisa, pure Decimal arithmetic, and automated relational settlement."* |

---

### ACT II: System Architecture & Data Model
**Timestamp**: 00:45 – 01:45 (Duration: 60s) | **Word Count**: ~135 words

| Timestamp | Visual Cue / On-Screen Action | Spoken Voiceover Narration |
|---|---|---|
| **00:45 – 01:15** | **Screen**: Switch to VS Code explorer tree, expanding `database/`, `models/`, `engine/`, and `services/`. Highlight `models/` containing 20 relational entities.<br><br>**Terminal**: Run:<br>`python scripts/verify_schema.py` | *"Let’s look under the hood. The system is built on a clean, decoupled layered architecture.<br><br>At the data layer, we have a fully normalized 20-table relational schema managed via SQLAlchemy 2.0. It enforces foreign key constraints, check constraints, and Write-Ahead Logging. As you can see from our schema verification tool, all 20 tables are initialized with zero foreign key violations."* |
| **01:15 – 01:45** | **Screen**: Open `engine/licence_validation_engine.py` and `services/royalty_service.py` side-by-side. Briefly highlight `from decimal import Decimal` and the cleanly decoupled validation services. | *"The business logic is partitioned into five autonomous engines:<br>1. **Licence Validation**, enforcing window continuity and territorial exclusivity;<br>2. **Playback Eligibility**, translating UTC heartbeats into territory-local wall-clock time;<br>3. **View Metering**, handling qualifying thresholds and 24-hour subscriber deduplication;<br>4. **Revenue Allocation**, computing 60% SVOD and 55% AVOD pools; and<br>5. **Royalty Settlement**, orchestrating advances, caps, and co-licensor splits.<br><br>Notice that floating-point numbers are completely banned from all financial paths to guarantee zero accounting drift."* |

---

### ACT III: Live End-to-End Execution & Deliverables
**Timestamp**: 01:45 – 02:45 (Duration: 60s) | **Word Count**: ~135 words

| Timestamp | Visual Cue / On-Screen Action | Spoken Voiceover Narration |
|---|---|---|
| **01:45 – 02:15** | **Terminal**: Clear terminal. Type and run:<br>`python run_engine.py sample_data evaluation_outputs`<br><br>**Visual**: The console outputs the processing stream: loading 40 titles, 55 licences, 2,132 view events, executing commands, and writing the 4 deliverables. | *"Now let's run the complete end-to-end evaluation pipeline live.<br><br>We invoke `run_engine.py`, feeding it the official sample dataset containing 40 titles, 55 licence contracts, and over 2,100 playback telemetry events across India, the US, Singapore, and the UAE.<br><br>In just under two seconds, the engine processes all 134 command operations, checks playback entitlements, calculates monthly revenue pools, amortizes minimum guarantees, applies taxes, and writes our four mandatory evaluation deliverables."* |
| **02:15 – 02:45** | **Terminal**: Run PowerShell inspection commands:<br>`Get-Content evaluation_outputs\licence_validation.csv -Head 5`<br>`Get-Content evaluation_outputs\settlements.csv -Head 5`<br><br>**Screen**: Highlight the formatted columns: `gross_share`, `mg_paid`, `recouped`, `cap_retained`, `tds`, `net_payable`. | *"Let's inspect the generated outputs. In `licence_validation.csv`, all 55 licences are validated with precise rejection reasons and conflicting contract IDs.<br><br>And here in `settlements.csv`, you see the exact financial breakdown: gross earned shares, Minimum Guarantee advances, recoupment amounts, retained payment cap funds, domestic and treaty withholding taxes, and net payable amounts for every licensor."* |

---

### ACT IV: Deep-Dive into Planted Scenarios & Edge Cases
**Timestamp**: 02:45 – 04:00 (Duration: 75s) | **Word Count**: ~170 words

| Timestamp | Visual Cue / On-Screen Action | Spoken Voiceover Narration |
|---|---|---|
| **02:45 – 03:10** | **Terminal**: Run the planted scenario verifier:<br>`python tests/test_planted_scenarios.py`<br><br>**Screen**: The green `[PASS]` output prints for EC-01 through EC-08, and Traps 1, 2, 3. | *"To prove real-world resilience, the evaluation dataset planted eleven subtle edge cases and business rule traps. Let's run our dedicated verifier.<br><br>Every single scenario passes with 100% precision. Let's examine three of the most challenging ones."* |
| **03:10 – 03:35** | **Screen**: Highlight **EC-01 and EC-06** in the console output / code.<br>Show `engine/windowing_service.py` where UTC timestamps are converted to local time with the 4-hour midnight playback buffer. | *"First, **Timezone Midnight Straddles (EC-01 and EC-06)**. A user in India clicks play on `VW-001417` at 23:59:59 on the final window date. Under Rule BR-11, our engine grants a 4-hour grace buffer, allowing the viewer to finish their movie legally.<br><br>Furthermore, at that exact same UTC instant, view event 1418 in India is expired and denied, while view event 1419 in New York is still mid-afternoon local time and properly allowed."* |
| **03:35 – 04:00** | **Screen**: Highlight **EC-04, EC-05, and EC-07**.<br>Show `services/licensor_split_service.py` with the 1-paisa residue attribution. | *"Second, **Financial Precision & Zero Leakage (EC-07)**. When dividing Rs 151,593.74 among three co-licensors with a 33.33/33.33/33.34 split, standard division creates fractional paise.<br><br>Our engine floors each split to the nearest paisa and attributes the remaining 1-paisa residue to the majority rights holder, ensuring zero accounting leakage.<br><br>Finally, **EC-04 and EC-05** demonstrate exact Minimum Guarantee recoupment in September and contractual payment cap ceiling enforcement in August, with status automatically transitioning to `CAPPED`."* |

---

### ACT V: Operational Management CLI & Full Test Suite
**Timestamp**: 04:00 – 05:00 (Duration: 60s) | **Word Count**: ~130 words

| Timestamp | Visual Cue / On-Screen Action | Spoken Voiceover Narration |
|---|---|---|
| **04:00 – 04:30** | **Terminal**: Run interactive CLI commands:<br>1. `python cli/management_cli.py report calendar --title-id TTL-001`<br>2. `python cli/management_cli.py report settlement --licensor-id LIC-01 --month 2026-07`<br><br>**Screen**: Show clean ASCII tables of the Rights Calendar across AE/IN/US/SG, and licensor monthly payout summaries. | *"In addition to batch evaluation, operations teams get an interactive management CLI.<br><br>With a single command, administrators can generate a comprehensive Rights Calendar for any title across all global territories, inspect licensor settlement statements, or test real-time client playback entitlements at any arbitrary timestamp."* |
| **04:30 – 05:00** | **Terminal**: Run the complete test suite:<br>`python -m unittest discover -s tests -p "test_*.py"`<br><br>**Screen**: Watch all 146 unit tests execute in ~1.7 seconds, ending with `OK`.<br><br>**Visual**: Switch back to title slide with summary bullet points. | *"Finally, our full test suite executes 146 automated tests across all 10 architectural phases in under two seconds, covering unit rules, integration pipelines, and regression traps.<br><br>In summary, the PS-090 OTT Engine delivers uncompromising mathematical precision, rock-solid legal compliance, and production-ready relational architecture. Thank you!"* |

---

## Presenter Rehearsal Notes & Timing Markers

- **[00:00 - 00:45] Pace Tip**: Start with clear energy and poise. Frame the problem as a real-world multi-million dollar challenge for streaming platforms.
- **[00:45 - 01:45] Screen Tip**: Have your code windows pre-sized so you don't waste time dragging window borders during recording.
- **[01:45 - 02:45] Execution Tip**: Make sure `python run_engine.py` runs smoothly. Point out the row counts in `evaluation_outputs/` as concrete proof of full processing.
- **[02:45 - 04:00] Highlight Tip**: Deliver the edge-case section with authority. Evaluators specifically look for the 23:59:59 midnight straddle, 24h dedup, and 1-paisa zero leakage.
- **[04:00 - 05:00] Closing Tip**: Running the full 146-test suite at the end provides a memorable, punchy climax demonstrating enterprise quality.
