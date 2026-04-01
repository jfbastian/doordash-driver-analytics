# DoorDash Driver Analytics

A personal end-to-end data analytics project analyzing my own DoorDash
delivery earnings in Surrey, BC (Dec 2025 – Mar 2026).

## Live dashboards
| Dashboard         | Tool           | Link        |
|-------------------|----------------|-------------|
| Earnings overview | Tableau Public | coming soon |
| Store breakdown   | Tableau Public | coming soon |
| Interactive app   | R Shiny        | coming soon |

## The 5 business questions I answer
1. What is my real effective hourly rate?
2. Which day and time combination earns the most per hour?
3. Which restaurants are actually worth picking up from?
4. What is the true cost of out-of-zone deliveries?
5. Can I predict whether an order will have a good tip?

## My data sources
| Source                 | Date range          | What it contains                       |
|------------------------|---------------------|----------------------------------------|
| Delivery CSV           | Dec 2025 – Mar 2026 | All orders, timestamps, store names    |
| Weekly earnings emails | Dec.15 – Mar.30     | Net pay, km, mileage pay, engaged mins |
| Per-order earnings     | Feb.23 – Mar.30     | Base pay + tip per order               |
| Monthly totals         | Dec – Mar           | Net pay per month                      |

## Tools used
| Layer            | Tool            |
|------------------|-----------------|
| Language         | Python          |
| Data cleaning    | pandas, numpy   |
| Local database   | MySQL           |
| Cloud database   | Google BigQuery |
| Notebooks        | Jupyter         |
| Dashboards       | Tableau Public  |
| Interactive app  | R Shiny         |
| Maps             | folium, leaflet |
| Machine learning | scikit-learn    |
| Version control  | Git, GitHub     |

## Project status
| Phase | What                    | Status      |
|-------|-------------------------|-------------|
| 1     | Setup + data collection | in progress |
| 2     | Cleaning + SQL analysis | not started |
| 3     | Tableau dashboards      | not started |
| 4     | R Shiny app             | not started |
| 5     | BigQuery + ML model     | not started |

## Key findings
> Updated as each phase completes.
- Real hourly rate: TBD
- Best day + time: TBD
- Most efficient restaurant: TBD
- Out-of-zone cost finding: TBD
- Top tip predictor: TBD

## How to run locally
```bash
git clone https://github.com/jfbastian/doordash-driver-analytics.git
cd doordash-driver-analytics
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows
pip install -r requirements.txt
jupyter notebook
```

## About
Graduate student — Analytics, Applied Machine Intelligence.
[LinkedIn](https://www.linkedin.com/in/jfbastian/)
