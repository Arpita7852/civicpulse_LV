# CivicPulse: complaints analytics for Kshipra Jal Seva Ltd (Ujjain)

Question: which zones miss the leak-repair target most often, and is it getting better or worse (Nov 2025 to Oct 2026)?

## How to run
1. Put the 12 monthly CSVs and the targets file in `data/raw/` (never committed).
2. Run `notebooks/01_profiling.ipynb` (load and clean, saves to `data/staging/`).
3. Run `notebooks/02_analysis_and_insights.ipynb` (measures, charts, findings).

## Findings
- 89.3% of closed leak complaints were fixed within 24 working hours.
- Zone 4 (19% missed) and Zone 9 (16% missed) miss the target most often, clearly worse than other zones.
- Slightly worse over the year: 90.3% (Nov to Apr) to 88.6% (May to Oct). The slowest repairs got slower (90th percentile 22.5 h to 30 h).

## Data handling
Names and phone numbers are dropped when files are read. Raw data is not in this repository.
