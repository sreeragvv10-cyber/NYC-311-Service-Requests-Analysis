
# NYC 311 Service Requests Analysis

An analysis of 72,771 non-emergency complaints made to New York City from **1 to 7 November 2026**, using Python and Power BI.

## Objectives

- Find the most common complaint types
- Compare complaints across boroughs
- Study patterns by day and hour
- Compare closing times between agencies
- See how people report complaints

## Dataset

- **Source:** NYC Open Data, [311 Service Requests](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9/about_data)
- **Raw size:** 72,771 rows, 44 columns
- **Used:** 10 columns, plus 3 new ones (`day`, `hour`, `closing_hours`)

## Tools

Python (pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook and Power BI Desktop.

## Data Cleaning

- Selected the 10 relevant columns
- Filled missing `descriptor` and `incident_zip` values with "Unknown"
- Converted date columns to datetime
- Checked for duplicate IDs (none found)
- Excluded 30 negative closing times from the closing-time analysis
- Kept missing `closed_date` values blank (5,500 rows)

## Key Findings

- **Illegal Parking** was the most common complaint (18.3%), followed by Residential Noise (10.2%)
- **Brooklyn** had the most complaints (32.0%); Staten Island had the fewest of the five boroughs (3.5%)
- **Monday** was the busiest day and Saturday the quietest
- Complaints peaked at **11 AM**
- **91.5%** of requests were closed, with a median closing time of 6.25 hours
- **NYPD** median closing time was about 1.4 hours, compared with about 8 days for DOHMH
- **55.4%** of complaints were made online

## Dashboard

The Power BI report has two pages:

- **Overview:** summary cards, top complaints, boroughs, daily and hourly patterns
- **Detailed Analysis:** closing time by agency and reporting channels

## How to Run

1. Download the CSV for 1–7 November 2026 from the source above and save it as `erm2-nwe9.csv` in the project folder.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn notebook`
3. Open the notebook and run all cells.

The source data may be updated over time, so a new download can give slightly different numbers.

## Limitations

- Covers only one week, so it cannot show seasonal trends
- Unclosed requests are left out of closing times
- Borough counts are not adjusted for population
- Includes only reported problems

## Future Scope

- Analyse several months of data
- Map complaint hotspots
- Group all noise complaints together
- Compare boroughs per 100,000 people
- Predict whether a request will close within 24 hours

## Author

Sreerag
