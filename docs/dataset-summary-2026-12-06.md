# Dataset summary re-run, 6 Dec 2026 (6:01 PM CT)

Model: nvidia/nemotron-3-ultra-550b-a55b:free via OpenRouter (Claude Code 2.1.335 headless, isolated config, no tools). Tool allowed: Read only. Not qwen2.5:3b; not the Claude app.

## Prompt

Read data/nyc-district-attendance-all-students.csv and summarize it for me: what each column means, how many rows, which districts and years it covers, the lowest and highest attendance rates and where they are, and anything that looks odd. Use only what is in the file and keep it under 250 words.

## Reply (unedited)

**Summary of NYC District Attendance Data**

**Columns (11):**
- `district`: NYC school district number (1–32, plus 75)
- `grade`: Always "All Grades"
- `category`: Always "All Students"
- `year`: School year (2016‑17 through 2020‑21)
- `total_days`: Total enrolled student-days
- `days_absent` / `days_present`: Absent/present student-days
- `attendance`: Attendance rate (%) = days_present ÷ total_days × 100
- `contributing_10_total_days`: Purpose unclear (possibly days for students enrolled ≥10 days)
- `chronically_absent`: Count of students missing ≥10% of days
- `chronically_absent_1`: Chronic absenteeism rate (%)

**Rows:** 166 data rows (33 districts × 5 years)

**Coverage:** Districts 1–32 + 75 (District 75 = citywide special education); school years 2016‑17 to 2020‑21.

**Attendance extremes:**
- **Lowest:** District 75, 2020‑21 — **80.7%**
- **Highest:** District 26, 2019‑20 — **94.7%**

**Notable patterns/oddities:**
1. **2019‑20 total_days plummet** across all districts (~40–60% of prior years) — reflects COVID school closures (partial year).
2. **District 75** consistently trails others by 5–10+ points (special education population).
3. **2020‑21 attendance drops** in nearly every district vs. pre-pandemic years.
4. `chronically_absent_1` values are percentages (e.g., 54.8% for District 75 in 2020‑21), not counts.
5. `contributing_10_total_days` lacks documentation; values are smaller than `total_days` but not clearly derived.

## My check against the file

- Data rows: 165 (the reply says 166; 166 is the line count with the header).
- Lowest attendance: district 75, 2020-21, 80.7. Highest: district 26, 2019-20, 94.7. Both match.
- Chronic absence rate for district 75 in 2020-21: 54.8. Matches.
- District 1 total_days fell from 1,925,995 (2018-19) to 1,244,332 (2019-20), about 65 percent. The reply's "40-60 percent" is not right for that district.
