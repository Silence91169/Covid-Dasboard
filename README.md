# Covid-19 Dashboard (Tableau)

An interactive Tableau dashboard for exploring COVID-19 trends in India across cases, deaths, testing, vaccination, demographics, and lab infrastructure.

The project combines multiple public-health datasets into a single dashboard for quick visual analysis at the state and national level.

## Live Dashboard

View on Tableau Public: [Open Interactive Dashboard](https://public.tableau.com/app/profile/shitanshu.singh/viz/Covid_Dashboard_17772391336200/Dashboard1?publish=yes)

## Dashboard Preview

![Covid-19 Dashboard Overview](screenshots/overveiw.png)

## Project Structure

```text
Covid-19-Dashboard/
├── README.md
├── dashboard/
│   └── Covid Dashboard.twbx
├── dataset/
│   ├── StatewiseTestingDetails.csv
│   ├── covid_19_india.csv
│   └── covid_vaccine_statewise.csv
└── screenshots/
    └── overveiw.png
```

## Datasets Used

Files included directly in this repository:

- `dataset/covid_19_india.csv`
  Core daily case data with confirmed, cured, and death counts by state or union territory.
- `dataset/StatewiseTestingDetails.csv`
  State-level testing data with total samples, negative results, and positive results.
- `dataset/covid_vaccine_statewise.csv`
  Vaccination progress data including total doses, first dose, second dose, and demographic splits.

Additional sources packaged inside the Tableau workbook:

- `AgeGroupDetails.csv`
- `IndividualDetails.csv`
- `ICMRTestingLabs.csv`
- `India_State_Boundary.shp`

## Dashboard Coverage

The workbook includes views for:

- COVID cases by state
- Total deaths by state on a map
- Statewise testing details
- Doses administered by vaccine
- First dose vs second dose administration
- Gender distribution of cases
- Age group analysis
- ICMR testing labs by state

## Tools Used

- Tableau Desktop / Tableau Public
- CSV datasets
- Packaged Tableau workbook (`.twbx`)

## How to Open Locally

1. Install Tableau Desktop or Tableau Public Desktop.
2. Open `dashboard/Covid Dashboard.twbx`.
3. The workbook should load with its packaged extracts and assets.
4. If you want to reconnect data manually, use the CSV files in the `dataset/` folder.

## Key Insights Supported

- Compare confirmed, cured, and death counts across states
- Track testing activity by state
- Analyze vaccine rollout progress
- View demographic patterns by age group and gender
- Explore testing lab distribution and state-level geographic patterns

## Author

Created by Divyanshu Singh.
