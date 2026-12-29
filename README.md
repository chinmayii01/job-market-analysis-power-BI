# Job Market Analysis Dashboard (Power BI)

An interactive 3-page Power BI report analyzing **742 job postings** across **343 companies**, **60 industries**, and **264 unique job titles** to explore hiring demand, salary benchmarks, seniority mix, and technical skill requirements[cite: 1, 2, 3, 4].

## Dashboard Walkthrough

### 1. Overview (Hiring & Market Footprint)
<img width="1212" height="695" alt="Screenshot 2026-12-29 132840" src="https://github.com/user-attachments/assets/915efa6c-8a21-4156-b011-17621a6aebd2" />

- Tracks headline volume (**742 postings**, **343 companies**, **60 industries**) with cross-page slicers for **State**, **Industry**, and **Job Title**
- Highlights geographic concentration via a state map, top hiring industries, and companies with the highest posting counts[cite: 1, 2]

### 2. Salary Analysis (Compensation & Education)
<img width="1206" height="685" alt="Screenshot 2026-12-29 132922" src="https://github.com/user-attachments/assets/58620448-968e-4cfc-bddc-2ece1f1a3a8d" />

- Summarizes average compensation (**$101.48K** overall; **$74.75K** average minimum; **$128.21K** average maximum)
- Compares state-level salary bands, high-paying titles, and degree-level pay differences[cite: 1, 3]

### 3. Skills & Insights (Role Demand & Seniority)
<img width="1217" height="687" alt="Screenshot 2026-12-29 132943" src="https://github.com/user-attachments/assets/7108a52f-9feb-4904-9198-b2768bc7e159" />

- Ranks core technical skill mentions (**Python**, **Excel**, **SQL**, **AWS**, **Spark**) and maps skill demand across job-title buckets
- Displays seniority distribution across the dataset[cite: 1, 4]

## Key Findings
- **Core stack dominance:** Python (392), Excel (388), and SQL (380) lead raw skill counts, while cloud and distributed tools like AWS (176) and Spark (167) appear most frequently in engineering-heavy postings
- **Industry concentration:** Biotech & Pharmaceuticals (112), Insurance Carriers (63), and Computer Hardware & Software (59) anchor the top of the market
- **Education & pay:** Postings associated with PhD ($116.0K avg) and Master's ($105.6K avg) credentials sit above unspecified records ($94.7K avg), though missing degree metadata is substantial[cite: 1, 2, 3, 4]

## Data Notes & Limitations
- **Geographic scope:** The dataset reflects US job-market postings and state abbreviations, used here as a comparative skill-and-compensation benchmarking exercise
- **Missing & noisy fields:** `Degree` (`na` in 383 rows) and `seniority_by_title` (`na` in 519 rows) have high missingness, and `job_title_sim` contains minor raw-label inconsistencies (such as `data analitics`)
- **Hourly rows:** A small subset of records are flagged as hourly (`Hourly = 1`), so salary averages should be interpreted alongside posting filters rather than as a strict annualized benchmark[cite: 1, 2, 3]
