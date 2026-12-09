# hospital-patient-experience-dashboard
Interactive Excel dashboard and prompt kit for exploring 100 hospital patient-care interactions: negative-signal rates by department, shift, quarter and scenario.
<div align="center">

# 🏥 Hospital Patient Experience Dashboard

### 📊 From a 100-row CSV to an interactive Excel dashboard, with prompts to rebuild it anywhere

![Excel](https://img.shields.io/badge/Excel-2016%2B-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Where do negative patient experiences cluster? Which department owns them? How do they move through the year?**

[✨ Features](#-features) · [🚀 Quick start](#-quick-start) · [🔍 Insights](#-key-insights) · [⚠️ Caveats](#-read-this-before-training-a-model) · [🧠 Prompts](#-prompts) · [🛣️ Roadmap](#-roadmap)

<img src="docs/dashboard-preview.png" alt="Hospital dashboard preview" width="900">

</div>

---

## 📖 About

This project turns a simulated hospital dataset (100 patient-care interactions recorded in 2026) into a clean, **filter-driven Excel dashboard**. Pick a quarter, shift or priority level and every KPI, chart and table updates instantly.

It also ships a **paste-ready prompt kit**: one prompt to rebuild the dashboard with an AI assistant, and one few-shot prompt to classify patient feedback as Positive or Negative with a reason.

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🎛️ | **Interactive filters** | Quarter, Shift and Priority dropdowns, each with an "All" option |
| 📈 | **6 KPI tiles** | Interactions, negative signals, negative rate, high-priority share, average SLA target, weekend share |
| 📊 | **5 native Excel charts** | By department, quarter, shift, priority mix and monthly trend |
| 🗂️ | **Scenario table** | One row per scenario with in-cell data bars on the negative rate |
| 🧮 | **Live formulas** | COUNTIFS / SUMIFS / AVERAGEIFS, so rows pasted under the data are counted automatically |
| 🔒 | **Safe to open** | No macros, no add-ins, no external links |
| 🤖 | **Prompt kit** | Dashboard prompt and few-shot feedback classifier |

## 🚀 Quick start

### 👀 Option 1: just open the dashboard

1. Open `dashboard/Hospital_Dashboard.xlsx` in desktop Excel 2016 or later.
2. Click **Enable Editing** if Excel opens it in Protected View.
3. Use the **Quarter / Shift / Priority** dropdowns at the top of the `Dashboard` tab.

### 🛠️ Option 2: rebuild it from the CSV

```bash
git clone https://github.com/<your-username>/hospital-patient-experience-dashboard.git
cd hospital-patient-experience-dashboard
pip install -r requirements.txt
python src/build_dashboard.py
```

The workbook is written to `dashboard/Hospital_Dashboard.xlsx`. To use your own files:

```bash
python src/build_dashboard.py path/to/input.csv path/to/output.xlsx
```

## ⚙️ How it works

```mermaid
flowchart LR
    A[🗃️ CSV dataset] --> B[🐍 build_dashboard.py]
    B --> C[(📄 Data sheet<br/>Excel Table)]
    C --> D[🧮 Summary sheet<br/>COUNTIFS tables]
    E[🎛️ Dropdown filters] --> D
    D --> F[📊 Dashboard<br/>KPIs + charts]
    C --> G[🗂️ Scenario table]
    E --> G
```

Filter cells on the Dashboard feed criteria cells on the Summary sheet. Every table and chart reads from those formulas, so nothing is hard-coded.

## 📑 Workbook tabs

| Tab | What it does |
|---|---|
| 📊 **Dashboard** | Filters, KPI tiles, five charts and the scenario table |
| 🧮 **Summary** | Formula tables that feed the charts (department, quarter, shift, priority, month, weekday) |
| 🗃️ **Data** | Full dataset as an Excel Table with a frozen header and filter buttons |
| 📝 **Data Notes** | Data-quality findings and how the workbook works |

## 🔍 Key insights

📌 **55 of 100** interactions carry a negative signal (**55%**).

| 🏢 Department | Interactions | 🔴 Negative | Negative rate |
|---|---:|---:|---:|
| Nursing Operations | 20 | 5 | 25% |
| Patient Relations & Admin | 15 | 10 | 67% |
| Clinical Governance & HIM | 15 | 5 | 33% |
| Diagnostics & Lab | 10 | 10 | **100%** |
| Environmental Services | 10 | 10 | **100%** |
| Biomedical & Supply Chain | 10 | 5 | 50% |
| Care Coordination | 10 | 0 | **0%** |
| Food & Nutrition Services | 5 | 5 | **100%** |
| Pharmacy & Nursing | 5 | 5 | **100%** |

- ⏰ Morning is the busiest shift (50 interactions) with a 60% negative rate, against 40% in the afternoon and 60% in the evening.
- 🔴 Four departments are 100% negative, and Care Coordination has none.

## 🗃️ About the dataset

`data/Hospital_100_Patients_ML_Dataset.csv` has **100 rows x 29 columns**, covering 1 Jan to 24 Dec 2026, across 20 scenarios and 9 departments.

| Group | Columns |
|---|---|
| 🆔 Identity | `Patient_ID`, `Record_ID`, `Record_Origin` |
| 🕒 Time | `Interaction_Date`, `Month_Num`, `Quarter`, `Day_of_Week`, `Is_Weekend`, `Interaction_Hour`, `Shift` |
| 🩺 Event | `Scenario`, `Variant`, `Main_Domain`, `Sub_Category_1`, `Sub_Category_2`, `Issue_Summary_Text`, `Suggested_Follow_Up_Text` |
| 🏢 Ownership | `Responsible_Department`, `Priority_Level`, `Priority_Score`, `Target_SLA_Minutes` |
| 💬 Communication | `Nurse_Opening_Style`, `Doctor_Opening_Style`, `Dialogue_Word_Count`, `Issue_Word_Count`, `Patient_Informed_Flag`, `Structured_Handover_Flag` |
| 🎯 Outcome | `Patient_Experience_Signal`, `Target_Is_Negative` (1 = negative) |

## ⚠️ Read this before training a model

- 🧪 **The data is simulated and perfectly balanced:** 20 scenarios x 5 variants.
- 🔗 **Label leakage:** every scenario is either 5/5 negative or 0/5 negative, so `Target_Is_Negative` is fully determined by `Scenario`. `Patient_Experience_Signal` is identical to the target. A model that sees scenario, domain, category or text columns will score about 100% without learning anything useful.
- 🔁 **Redundant columns:** `Patient_Informed_Flag` and `Structured_Handover_Flag` are always 1, and `Priority_Score` only recodes `Priority_Level`.
- 🏷️ **Label consistency:** "Patient call-bell response" (call bell not answered promptly) is labelled `Neutral / operational`, while the few-shot prompt would call the same complaint Negative. Pick one rule first.
- 🔤 **`Sub_Category_2` contains the text `None`** on 90 rows. Read the CSV with `keep_default_na=False` so pandas does not treat it as missing.
- 📉 Differences by quarter, shift and priority mostly reflect which scenarios fall in each slice, not real effects.

## 🧠 Prompts

| Prompt | Use it to |
|---|---|
| [`prompts/dashboard_prompt.md`](prompts/dashboard_prompt.md) | Ask an AI assistant to build this dashboard from the CSV |
| [`prompts/few_shot_feedback_classification.md`](prompts/few_shot_feedback_classification.md) | Classify patient feedback as Positive or Negative with a reason, and lay out the results in Excel |

## 📁 Project structure

```
hospital-patient-experience-dashboard/
├── 📊 dashboard/    Hospital_Dashboard.xlsx
├── 🗃️ data/         Hospital_100_Patients_ML_Dataset.csv
├── 🧠 prompts/      dashboard_prompt.md, few_shot_feedback_classification.md
├── 🐍 src/          build_dashboard.py
├── 🖼️ docs/         dashboard-preview.png
├── requirements.txt
├── LICENSE
└── README.md
```

## 🛣️ Roadmap

- [ ] ⏱️ Add real response times against SLA targets
- [ ] 💬 Classify free-text patient feedback with the few-shot prompt and add it to the workbook
- [ ] 🔍 Audit the labels, then try a leakage-safe model with grouped cross-validation by scenario
- [ ] 🧩 Add a PivotTable and slicer edition of the dashboard

## 🤝 Contributing

Ideas and pull requests are welcome. Open an issue first if you plan a big change.

1. 🍴 Fork the repo
2. 🌿 Create a branch: `git checkout -b feature/my-idea`
3. 💾 Commit your changes
4. 🚀 Open a pull request

## 📄 License

Released under the [MIT License](LICENSE). The dataset is simulated and contains no real patient information.

---

<div align="center">

⭐ **If this helped you, give the repo a star!** ⭐

Made with ❤️ using Python, pandas and Excel

</div>
