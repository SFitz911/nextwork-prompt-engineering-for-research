# Source of the dataset in this folder

Saved 6 Dec 2026 (6:00 PM CT) so a model could summarize a real file.

- Dataset: "2016-17 - 2020-21 District End-of-Year Attendance and Chronic Absenteeism Data", NYC Department of Education, published on NYC Open Data (dataset id `hags-jh3e`).
- Fetched with: `https://data.cityofnewyork.us/resource/hags-jh3e.csv?$limit=50000` (2,475 rows).
- My only change: kept the rows where `grade` = "All Grades" and `category` = "All Students" (165 rows: districts 1-32 plus 75, five school years). Columns are unchanged.
- This is NOT the fictional 12-school four-day-week data in my research question. That data does not exist. This file only stands in as a real attendance table for the summarize-a-dataset step.
