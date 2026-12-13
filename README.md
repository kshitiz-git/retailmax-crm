# RetailMax CRM

A retail CRM built for the **HCLTech Career Shaper Programme** (industry project, Digital-Data-AI / AIML track, 28 Aug to 3 Oct 2026). It groups customers with RFM segmentation, predicts who is about to churn, runs campaigns, tracks loyalty points and records consent under India's DPDP Act 2023.

**[Open the live demo](https://kshitiz-git.github.io/retailmax-crm/)** · runs fully in the browser, no sign-up

![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-build-646CFF?logo=vite&logoColor=white)
![Python](https://img.shields.io/badge/Python-scikit--learn-3776AB?logo=python&logoColor=white)
![Churn model](https://img.shields.io/badge/churn%20model-ROC--AUC%200.81-2b6cb0)

![RetailMax CRM dashboard](docs/figures/app/01-dashboard.png)

A Python pipeline cleans the provided `dataset.csv`, extends it to 4,961 rows and trains the churn model (logistic regression, ROC-AUC 0.81 and recall 0.73 on 993 held-out rows). The app loads the data and the trained model straight into the browser.

| Customer 360 | Churn prediction |
|---|---|
| ![Customer 360](docs/figures/app/04-customer-360.png) | ![Churn prediction](docs/figures/app/06-churn.png) |

| Campaign wizard | Privacy and consent |
|---|---|
| ![Campaign wizard](docs/figures/app/17-campaign-wizard-audience.png) | ![Privacy console](docs/figures/app/10-privacy.png) |

## Modules

| Route | Module | What it does |
|---|---|---|
| `/` | Dashboard | KPIs (revenue, AOV, churn rate, active customers, consent share), segment, region, recency and tier charts, top customers, customers needing attention |
| `/funnel` | Sales Funnel | Customer lifecycle funnel (all → repeat → regular → frequent → high value → retained) with filters, region breakdown and campaign funnel |
| `/customers` | Customers | Search, filter (segment, region, age, tier, risk, consent), sort, paginate, export CSV |
| `/customers/:id` | Customer 360 | Value, RFM scores, churn probability with per-feature explanation, next best action, points, consent, notes, timeline |
| `/segments` | RFM Segments | Quintile RFM scoring, 5 segments with strategy, R×F heatmap, dataset-label vs computed agreement |
| `/churn` | Churn Prediction | Model card (accuracy, precision, recall, F1, ROC-AUC, confusion matrix, LR vs Random Forest), risk list, what-if simulator |
| `/campaigns` | Campaigns | 3-step wizard, live audience with consent gate, schedule/launch, simulated delivery → conversion results |
| `/loyalty` | Loyalty | Tier rules, points liability, near-next-tier nudges, bulk awards, transaction ledger |
| `/data` | Data Import / Export | Validated CSV upload (merge or replace), full and enriched export, data-quality summary |
| `/privacy` | Privacy & Consent | Consent register, consent and audit logs, right to erasure |

## Run it

```bash
npm install
npm run dev        # http://localhost:5190
npm run build      # type-check + production build into dist/
npm run preview    # serve the build on http://localhost:5191
```

Requires Node.js 20 or newer. No database, server or API key is needed: the dataset is bundled from
`src/data/customers.csv`, the trained model from `src/data/churn-model.json`, and every change you
make in the demo (campaigns, points, consent, notes, imports) is kept in the browser's localStorage.
"Reset data" in the top bar clears it.

## Data and machine-learning pipeline (Python)

See [`analysis/README.md`](analysis/README.md).

```
data/dataset_original.csv  (500 rows from HCL)
        │  analysis/generate_dataset.py   +4,500 synthetic rows, ~15% churn, ~3% labelled faults
        ▼
data/dataset_raw_combined.csv
        │  analysis/clean_dataset.py      duplicates, missing and out-of-range values
        ▼
data/dataset.csv  ──copy──▶ src/data/customers.csv
        │  analysis/train_churn_model.py  Logistic Regression + Random Forest (scikit-learn)
        ▼
src/data/churn-model.json  (coefficients + metrics, scored in the browser)
```

`analysis/eda.ipynb` holds the exploratory analysis with its charts; the charts are also saved in
`docs/figures/`.

## Architecture

```mermaid
flowchart LR
  subgraph Offline["Offline (Python)"]
    A[dataset.csv] --> B[Clean + extend] --> C[Train churn model]
  end
  C -->|churn-model.json| D
  B -->|customers.csv| D
  subgraph Browser["Browser (React SPA)"]
    D[Data layer: parse + validate CSV] --> E[Derive: RFM scores, segments, tiers, churn probability]
    E --> F[Pages: Dashboard, Customers, Segments, Churn, Campaigns, Loyalty, Funnel, Data, Privacy]
    F <--> G[(localStorage: campaigns, points, consent, notes, audit)]
  end
```

Stack: React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), Recharts, React Router ·
Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter.

## RFM method

Recency = `last_purchase_days` (lower is better), Frequency = `purchase_freq`,
Monetary = `purchase_freq × avg_order_value`. Each is scored 1–5 by quintile; the segment comes from
R and F:

| Rule | Segment |
|---|---|
| R ≥ 4 and F ≥ 4 | Champion |
| R ≥ 3 and F ≥ 3 | Loyal |
| R ≥ 4 and F ≤ 2 | New |
| R ≤ 2 and F ≥ 3, or R = 3 and F ≤ 2 | At Risk |
| R ≤ 2 and F ≤ 2 | Lost |

## Ethics and DPDP Act 2023

- Customers are identified only by anonymised IDs (`C00001`); no names, phone numbers or emails exist in the data.
- Campaigns reach only customers with marketing consent; the wizard shows how many were excluded.
- Every consent change and every erasure is logged; the Privacy console supports the right to erasure.
- AI assistance (Claude) was used to build this project and is disclosed in the report appendix.

## Project documents

- [`docs/PROJECT_REPORT.md`](docs/PROJECT_REPORT.md): project report
- [`docs/SYNOPSIS.md`](docs/SYNOPSIS.md): filled synopsis template
- [`data/data_dictionary.csv`](data/data_dictionary.csv): column descriptions
- [`docs/DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md): the 1 min 50 s demo script (the recorded demo video will be added here)
- [`docs/figures/app/`](docs/figures/app/): 25 screenshots of the live app
- `docs/build/`: scripts that build the Word report, the filled synopsis and the ethics declaration
  into `submission/` (for example `python docs/build/build_report_docx.py`; needs `python-docx`)
- The original HCL brief and synopsis template are kept out of this public repository.

---

Built by [Kshitiz Saxena](https://kshitizsaxena.dev).
