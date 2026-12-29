# SWYNEX Task 2 — Deploy Demo 

## What This Project Is
This is a safe, practice demo for my SWYNEX Cloud Computing Internship (`SWX-2026-010554`). It is based on my Task 1 plan: [SWYNEX-Design-architecture](https://github.com/Jagandra/SWYNEX-Design-architecture).

I only used fake practice data (`practice-data.csv`, `mock-input.json`, `data-dictionary.csv`). No real passwords, cloud accounts, or personal info were used.

## How It Works (Simple Steps)
1. **Fake Login:** Uses a test role only (no real keys).
2. **Safety Check:** Runs safely on my computer (`localhost:8080`) and checks 5 details (`component`, `environment`, `requests`, `storage_gb`, `unit_cost`).
3. **Save Results:** Reads the 24 fake sample rows and saves the test log to `validation-output.csv`.

## Quick Numbers (From 24 Practice Rows)
- **Total requests:** 111,757
- **Total storage:** 164 GB
- **Estimated cost:** 4,409 units

## Files in This Folder
- `README.md` — Simple explanation of this project
- `demo-result.png` — Chart showing the practice results
- `validation-output.csv` — Table showing the 3 test results (`T01`–`T03`)

## Notes & Limits
- If a value is missing, it is flagged (not guessed).
- This is only a practice test, not a real live website.
