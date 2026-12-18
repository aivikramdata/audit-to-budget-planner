# Audit-to-Budget Planner

**Prepared as on 12-12-2026 IFRS & US GAAP**

A browser app that builds next year's budget from three years of audited financial statements and an estimate for the current year. It shows the budget in both IFRS and US GAAP layouts: the same amounts, presented differently.

Capstone project by AiVi.

### ▶ [Open the app](https://aivikramdata.github.io/audit-to-budget-planner/)
Runs in your browser, with nothing to install.

## Try it
1. Open the app online at the link above, or download `AiVi-Audit-to-Budget.html` and double-click it. It works offline and needs nothing installed.
2. Click **▶ Watch how it works (2 min)** for a narrated tour, with sound on.
3. Or try it yourself: download the four sample files, upload them, and click **Prepare FY2027 budget**.

## What it does
- **Reads** three audited years and one estimate from Excel files. Each file holds the financial statements only, with no notes or schedules.
- **Builds** the next-year budget: profit or loss, financial position and cash flows. A monthly plan, three scenarios and a reliability back-test come with it.
- **Switches** between IFRS and US GAAP layouts.
- **Exports** an Excel budget with live formulas, and a printable PDF report.
- **Keeps your data private:** files are read in your browser, and nothing is sent to a server.

## Using your own company's accounts
The app cannot read PDFs. We recommend not uploading audited financial statements to any AI tool. Instead, download the blank Excel template from the app, or use `Sample files/Audited accounts template (blank).xlsx`. Copy in the figures from the signed accounts and upload the file. The template has four sheets: profit or loss, financial position, cash flows and changes in equity.

## Repository contents

| Path | What it is |
|---|---|
| `AiVi-Audit-to-Budget.html` | The app: one self-contained file, with the samples, template and narrated tour built in. |
| `index.html` | Opens the app, so the short link above works. |
| `Sample files/` | Four sample statement files for AiVi Trading Co., a fictional company (FY2023 to FY2025 audited, FY2026 estimate), and the blank template. |
| `Example outputs/` | The Excel budget and PDF report produced from the samples. |
| `python/` | The calculation engine and Excel reader/writer in Python, with tests. The HTML app uses the same calculations. |
| `Prompts.md` | The prompts used to build the project, and the tour narration script. |

## Running the Python tests
```
pip install -r requirements.txt
cd python
python test_budget.py
```

## Limits
- IFRS and US GAAP change the presentation only, not the amounts. The app is not a statement of compliance, and leases are not re-measured.
- IFRS changes were checked against the standards in issue at 30 September 2026. US GAAP changes were checked against published summaries.
- The sample company and all its figures are fictional.
- The tour voice is Microsoft Ava (neural), recorded with the edge-tts tool.
