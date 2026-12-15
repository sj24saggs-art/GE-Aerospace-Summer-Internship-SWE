# ✈️ GE Aerospace — Summer Internship (Software Engineering)
 
A public-safe write-up of the work I did during my summer internship at **GE Aerospace (GE India Industrial Pvt. Ltd.)**, John F. Welch Technology Centre, Bangalore, from **8 June 2026 to 31 July 2026**. I worked on the **DTE (Digital Technology Enterprise)** applications, on two pieces of work:
 
1. **AI-assisted repository scaffolding** on three DTE projects: MyOwnership, MyTask and Datalake.
2. **Investigation of a user-reported issue** in the DTE MyOwnership application, traced to a SQL NULL-handling problem, with the remediation steps documented and a Python script built to validate the proposed fix at scale.
 
> **Confidentiality note:** This repository is a high-level summary. Internal code, URLs, data and architecture details are not included, and the application is described only in general terms.
 
---
 
## Contents
 
| File | Description |
| :--- | :--- |
| [`Work-Area-1-Scaffolding.md`](./Work-Area-1-Scaffolding.md) | Case study: AI-assisted repository scaffolding and the 5-phase SOP |
| [`Work-Area-2-Investigation.md`](./Work-Area-2-Investigation.md) | Case study: issue investigation, root cause analysis and data validation |
| [`GE_Aerospace_Internship_Certificate.jpeg`](./GE_Aerospace_Internship_Certificate.jpeg) | Internship certificate issued by GE India Industrial Pvt. Ltd. |
| [`Media/scaffolding-architecture.png`](./Media/scaffolding-architecture.png) | Diagram of the scaffolding layers and the 5-phase process |
| [`Media/python-validation-output.png`](./Media/python-validation-output.png) | Console output of the validation script (shown in Work Area 2) |
 
```text
.
├── README.md
├── Work-Area-1-Scaffolding.md
├── Work-Area-2-Investigation.md
├── GE_Aerospace_Internship_Certificate.jpeg
├── .gitignore
└── Media/
    ├── scaffolding-architecture.png
    └── python-validation-output.png
```
 
---
 
## Work Area 1: AI-Assisted Repository Scaffolding
 
AI coding assistants such as GitHub Copilot can produce out-of-context code when a repository gives them no clear guidance. I set up a standardised, SOP-based scaffolding layer, applied across MyOwnership, MyTask and Datalake, so that both developers and AI tools can see how each repository is organised.
 
The scaffolding has three layers (shown in the diagram below):
 
* **Root guidance:** entry files at the repository root (`AGENTS.md` and Copilot instructions) with top-level conventions.
* **Scoped guidance:** per-folder rules and overrides for specific parts of the repository.
* **Cross-folder contracts:** documented interfaces between components, plus shared naming standards.
 
It was rolled out through a **5-phase SOP**:
 
| Phase | What it covered |
| :--- | :--- |
| 01 Plan | Define scope and approach; study existing folder rules, startup configuration and conventions |
| 02 Build | Write the instruction files for each part of the repository |
| 03 Index | Add them to the root guidance |
| 04 Integrate | Document cross-folder contracts and naming conventions |
| 05 Sign-off | Review, commit, push and merge |
 
Intended outcomes: better context for AI tools, faster onboarding for new contributors, more consistent development, and better maintainability. (No quantitative measurements are recorded in this repository.)
 
![Scaffolding architecture](Media/scaffolding-architecture.png)
 
Full write-up: [`Work-Area-1-Scaffolding.md`](./Work-Area-1-Scaffolding.md)
 
---
 
## Work Area 2: Issue Investigation and Validation
 
A data-visibility issue had been reported on the DTE MyOwnership application, relating to how records were discovered and how ownership was handled under certain production conditions. Starting from incomplete user signals, I helped turn it into a structured problem statement, carried out a root cause analysis, and documented the remediation steps. The work covered diagnosis, solution planning and handover; it did not include deploying a fix to production.
 
**Root cause analysis** looked at three areas:
 
1. Query behaviour and database filters, inspecting the data in **DBeaver**
2. Application logic and code flow, including how missing associations and null values are handled
3. Search and sync pipelines
 
**Root cause:** a SQL **NULL-handling** issue. In SQL, a comparison against a `NULL` value does not evaluate to true, so records with a `NULL` in the relevant field were silently excluded from query results. **Proposed fix:** make the query logic null-safe by handling `NULL` values explicitly.
 
**Validation script.** To check the proposed change at scale, I wrote a Python script that compares the existing records against the output of the proposed null-safe logic, flags duplicates and gaps, and writes the missing records to an Excel report (`missing_records.xlsx`). Results from the run:
 
| Metric | Value |
| :--- | ---: |
| New rows processed | 1,921,867 |
| Unique keys in new file | 1,921,829 |
| Duplicate rows in new file | 38 |
| Existing rows processed | 826,698 |
| Matched rows | 826,688 |
| Missing records found | 10 |
| Output | 1 Excel workbook (1 missing-records sheet) |
 
The investigation notes, solution summary and scripts were packaged as a handover for the team that would continue the work.
 
Full write-up: [`Work-Area-2-Investigation.md`](./Work-Area-2-Investigation.md)
 
---
 
## Tools and Skills Evidenced in This Repository
 
* **SQL** (NULL handling) and **DBeaver** for inspecting and comparing data
* **Python** for the large-data validation script, with Excel (`.xlsx`) report output
* **GitHub Copilot** and `AGENTS.md`-style instruction files for AI-assisted development
* **Git** workflow (commit, push, merge) as part of the sign-off phase
* Root cause analysis, SOP-based process design, technical documentation and handover
 
