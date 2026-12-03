# Agentic Volunteer Hours Distribution System
 
Final project for **Advanced Agentic AI Systems Engineering** - SDAIA Academy.
 
---
 
## Project Overview
 
**Problem:** A volunteer opportunity manager has to split each volunteer's total hours across the days of the opportunity, usually by hand in Excel. This is slow and error-prone (daily hours that don't add up to the total, days outside the allowed range).
 
**Solution:** A multi-agent system that reads the volunteers file, validates the data, distributes the hours in a balanced way, reviews the result independently, and produces an Excel report ready for the manager to review. **The final decision always stays with the manager**; there is no automatic approval.
 
**Why AI agents?** The process has distinct stages with different responsibilities (validation, distribution, review). Splitting them into specialized agents makes each part easier to test, keeps the review independent of the distribution (it does not trust its calculations), and lets the orchestrator change the plan based on the data. The agents here are rule-based by design: hour distribution is an exact arithmetic problem, where deterministic rules are more reliable and reproducible than a language model.
 
**Target users:** Volunteer opportunity managers and initiative coordinators who track volunteer hours.
 
**Rules enforced (configurable in `config.py`):**
 
| Rule | Value |
|---|---|
| Opportunity length | 14 days |
| Minimum hours per assigned day | 4 |
| Maximum hours per assigned day | 11 |
| Maximum total hours per volunteer | 112 |
| Daily hours | must add up to the recorded total |
| Hours | whole numbers only |
| National ID | 10 digits, no duplicates |
 
> **Note:** The distribution is a **mathematical proposal** based on total hours, not a record of actual attendance. All test data is fictional.
 
---
 
## Project Structure
 
```
volunteer_agents/
├── main.py                      # entry point (CLI)
├── orchestrator.py              # plan, decision point, retry loop
├── config.py                    # rules and settings
├── models.py                    # Record data model
├── security.py                  # suspicious-content detection and text sanitizing
├── logging_setup.py             # operation logging
├── requirements.txt
├── agents/
│   ├── validation_agent.py
│   ├── distribution_agent.py
│   └── review_agent.py
├── tools/
│   └── excel_tools.py           # read/write Excel
├── tests/
│   ├── test_system.py           # 18 tests
│   └── data/                    # fictional test files
├── docs/
│   ├── architecture.mermaid
│   └── workflow.mermaid
├── logs/                        # created at runtime
└── output/                      # generated reports
```
 
---
 
## Architecture Diagram
 
```mermaid
flowchart TB
    USER["Volunteer Opportunity Manager"]
    FILE_IN[("Volunteers Excel file")]
    FILE_OUT[("Excel report: proposed distribution")]
 
    subgraph SYS["Volunteer Hours Distribution System"]
        ORCH["Orchestrator<br/>Plan-and-Execute + Reflection"]
        VAL["Validation Agent"]
        DIST["Distribution Agent"]
        REV["Review Agent"]
    end
 
    subgraph TOOLS["External Tool"]
        XL["Excel Tools: excel.read / excel.write<br/>openpyxl"]
    end
 
    subgraph GUARD["Guardrails"]
        SEC["security.py<br/>suspicious content detection"]
        LIM["File size and row limits"]
        HUMAN["Human Approval"]
    end
 
    LOGS[("logs/system.log<br/>logs and timings")]
 
    USER -->|uploads file| FILE_IN
    FILE_IN --> XL
    XL --> ORCH
    ORCH --> VAL
    ORCH --> DIST
    ORCH --> REV
    VAL --- SEC
    XL --- LIM
    ORCH --> XL
    XL --> FILE_OUT
    FILE_OUT --> HUMAN
    HUMAN --> USER
    ORCH -.-> LOGS
```
 
---
 
## Workflow Diagram
 
```mermaid
flowchart TD
    A(["Start: Orchestrator builds the plan"]) --> B["1. Read file<br/>excel.read"]
    B --> C{"File valid?"}
    C -->|"No: corrupted or missing columns"| X(["Stop with error message<br/>failure is logged"])
    C -->|"Yes"| D["2. Validation Agent<br/>ID, name, hours, suspicious content"]
    D --> E{"3. Decision point<br/>Any valid records?"}
    E -->|"No"| F["Re-plan:<br/>drop distribution and review"]
    E -->|"Yes"| G["4. Distribution Agent<br/>balanced split"]
    G --> H["5. Review Agent<br/>independent check"]
    H --> I{"Review passed?"}
    I -->|"No, retries left"| J["Redistribute<br/>with a different number of days"]
    J --> H
    I -->|"No, retries exhausted"| K["Send to manual review"]
    I -->|"Yes"| L["Accepted record"]
    F --> R
    K --> R
    L --> R["6. Write report<br/>excel.write"]
    R --> S(["Awaiting manager approval<br/>no automatic approval"])
```
 
### Workflow explanation
 
1. **The orchestrator builds the plan first** (Plan-and-Execute): read, validate, decide, distribute, review, report.
2. **Read file:** if the file is corrupted or missing a required column, the system stops with a clear message and produces no report.
3. **Validation:** each record either passes or is sent to manual review with a reason.
4. **Decision point:** if no record is valid, the **plan is modified**: the distribution and review steps are removed.
5. **Distribution, then independent review.** If a distribution fails review, a **reflection loop** redistributes it using a different number of days (up to two retries). If it still fails, it goes to the manager for manual review.
6. **Report:** an Excel file with the status "awaiting manager approval".
 
---
 
## Agents and Their Roles
 
| Agent | Responsibility |
|---|---|
| **Orchestrator** | Builds and executes the plan step by step, modifies it at the decision point, runs the retry loop, and logs everything |
| **Validation Agent** | Checks the ID (10 digits, unique), name, hours (whole number between 4 and 112), and detects suspicious content |
| **Distribution Agent** | Picks the number of days closest to an 8-hour daily average and splits the hours so no two days differ by more than one hour |
| **Review Agent** | Independently re-checks every distribution: sum, daily limits, number of days, cap, balance |
 
**Why a multi-agent system?** To separate responsibilities, keep the review independent of the distribution, and make the system easy to test and extend (a new agent can be added without touching the others).
 
**Reasoning pattern:** Plan-and-Execute (an explicit plan that is adjusted during execution) combined with Reflection (review, then retry).
 
---
 
## Technologies & AI Tools Used
 
- **Python 3.10+** (standard library: `unittest`, `logging`)
- **openpyxl** to read and write Excel files (external tool: file reader/writer)
- **Google Colab** for running and demoing
- **Mermaid** for diagrams
 
**AI approach:** a multi-agent architecture with rule-based agents. No language model is used in the current version; see Future Improvements.
 
### Security & Guardrails
 
- **Input validation:** ID, name, and hours checks, plus file size (5 MB) and row count (5000) limits.
- **Suspicious-content detection:** Excel formulas, HTML/script tags, SQL-like text, and prompt-injection phrases. These are routed to manual review, never executed, and masked in the report.
- **Safe output:** text is written to Excel as plain text only and length-limited, so no cell can run as a formula.
- **Data privacy (PII):** names and IDs are never written to the logs.
- **Human approval:** every report is marked "awaiting manager approval".
 
### Monitoring & Logging
 
`logs/system.log` records: upload time and file size, number of volunteers, validation/distribution/review results, **tool calls** (`excel.read`, `excel.write`) with duration and outcome, retries, errors, and total execution time. Logs contain no names or IDs.
 
---
 
## Installation and Setup Instructions
 
```bash
git clone <your-repository-url>
cd volunteer_agents
pip install -r requirements.txt
```
 
---
 
## How to Run the Project
 
```bash
# run on the sample file
python main.py tests/data/sample_volunteers.xlsx -o output/report.xlsx
 
# run the tests
python -m unittest discover -s tests
```
 
**Input file columns:** `#`, `الهوية الوطنية` (National ID), `الاسم` (Name), `التاريخ` (Date), `إجمالي ساعات التطوع` (Total volunteer hours).
 
**Output report:** sheets `ملخص` (Summary), `التوزيع_المقترح` (Proposed distribution: hours per day, a live SUM formula, match check), and `تحتاج_مراجعة` (Needs review: the reason for each record). Sheet names and messages are in Arabic.
 
**On Google Colab:** upload `volunteer_agents_colab.ipynb` and run the cells in order.
 
### Testing
 
18 tests covering:
 
| Category | Examples |
|---|---|
| Normal | valid file; every total from 4 to 112 is distributed correctly and in balance |
| Invalid input | hours of 113/150/3/0/negative/text/decimal; missing, duplicate, or malformed IDs |
| Failure cases | missing column, corrupted file, missing file, wrong extension, empty file |
| Security | formula injection, prompt injection, script tag, SQL text, oversized text, no names or IDs in logs |
| Orchestration | retry loop, plan modification, tool-call logging |
 
---
 
## Future Improvements
 
- Add a language-model layer (for example, plain-language explanations of why a record needs review), with output filtering.
- Use real attendance records instead of a mathematical proposal.
- A web interface to upload, review, edit, and approve distributions.
- Rounding options for decimal hours instead of rejecting them.
- User roles (RBAC) and database storage.
- Additional distribution strategies (specific days, per-department daily capacity).
- Move the orchestrator to LangGraph to model the plan as a graph.
 
---
 
## SDAIA Academy GitHub Repository Link
 
<[add the SDAIA Academy repository link required by the project instructions](https://github.com/SDAIAAcademy)>
 <Fatimah Aljeaithen >
**My repository:** <[add your personal repository link](https://github.com/fatmabana311-oss/Agentic-Volunteer-Hours-Distribution-System)>
 
