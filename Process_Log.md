# Process Log

## 6 Dec 2026: Setup
- Downloaded ADP "All measures" CSV (MBIE).
- Created repo + README. Raw data not stored (too large).

## 7 Dec 2026: Cleaning (Power Query)
- Kept **RTO level only** to avoid double counting across area levels.
- Filtered to **Dunedin + Queenstown** and **5 key measures**.
- Changed Value to a number. **120 "Confidentialised" values → null** (not 0, to avoid skewing averages).
- Removed unneeded columns and tidied area names.
- Loaded **5,390 rows** (checked: 2 areas × 7 types × 5 measures × 77 months ✅).
