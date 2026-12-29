# Factory Downtime Analysis with Power BI

> **Disclaimer:** All data in this project is **synthetic** (AI-generated) and was created for practice, with errors planted on purpose. It does not come from any real company, factory, machine or person. All names are fictional, and no result here should be read as a real operational finding.

## Overview
This project takes a messy log of production stoppages and turns it into a clean, analysis-ready table using **Power Query**.

**Tools:** Power BI Desktop, Power Query (M), DAX

## Dataset
| File | Rows | Description |
|---|---|---|
| `fact_downtime.csv` | 1,540 | Raw stoppage events, including errors and duplicates |
| `dim_machines.csv` | 12 | Machines and production lines |
| `dim_reasons.csv` | 7 | Downtime reasons and types (planned or unplanned) |

## Data cleaning
| Issue | Action |
|---|---|
| 40 duplicate rows | Removed, leaving 1,500 unique events |
| Inconsistent machine IDs and reason codes | Standardized |
| Unknown reason code (14 events) | Labelled `Unknown` |
| Technician names with mixed case, extra spaces or "Last, First" order | Standardized; blanks labelled `Unknown` |
| Repair costs stored as text, or negative | Converted to numbers; negatives treated as entry errors |
| Missing end time (34 events) | Kept and flagged |
| End time before start time (20 events) | Kept and flagged |
| Duration over 24 hours (13 events) | Kept and flagged |

Flagged events have no duration, so they are excluded from downtime totals and averages.

## Calculated columns
**Downtime_Minutes**
```m
if [End_Time] = null then null
else
    let m = Duration.TotalMinutes([End_Time] - [Start_Time])
    in if m < 0 or m > 1440 then null else m
```

**Time_Check**
```m
if [End_Time] = null then "Missing end"
else if [End_Time] < [Start_Time] then "End before start"
else if Duration.TotalMinutes([End_Time] - [Start_Time]) > 1440 then "Over 24 hours"
else "OK"
```

## DAX measures
```dax
Total Downtime Min = SUM(Downtime[Downtime_Minutes])

Avg Downtime Min = AVERAGE(Downtime[Downtime_Minutes])

Unplanned % =
DIVIDE(
    CALCULATE([Total Downtime Min], Downtime[Downtime_Type] = "Unplanned"),
    [Total Downtime Min]
)
```

## Screenshots
<img width="1297" height="731" alt="image" src="https://github.com/user-attachments/assets/1e3b0c79-55b3-4faa-b1fc-15e559afee89" />

<img width="1297" height="722" alt="image" src="https://github.com/user-attachments/assets/b52afc06-be24-4f10-8ca9-b83d11cf0752" />



## How to reproduce
1. Download the three CSV files.
2. In Power BI Desktop, use **Get Data → Text/CSV** to load them.
3. Apply the cleaning steps above in Power Query.
4. Add the measures and build the visuals.

## Author
**Muhammed A. Mahmoud** · [GitHub](https://github.com/muteufit)
