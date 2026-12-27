# Laytime Calculator

A web app that works out how long a cargo ship was allowed to stay in port, how long it actually stayed, and who owes money for the difference. It then sends the result through a company approval process.

I built it as a Full Stack Engineer trainee at **ArcelorMittal Nippon Steel India (AM/NS India)**, as my final-year industrial training project for a B.Tech in Computer Engineering (December 2023 to June 2024).

**Stack:** React · Ant Design · Django · Django REST Framework · PostgreSQL

## Contents

1. [Background: what is laytime?](#1-background-what-is-laytime)
2. [The problem](#2-the-problem)
3. [The objective](#3-the-objective)
4. [How the app solves it](#4-how-the-app-solves-it)
5. [Features](#5-features)
6. [Workflow from start to finish](#6-workflow-from-start-to-finish)
7. [How the calculation works](#7-how-the-calculation-works)
8. [How approvals work](#8-how-approvals-work)
9. [Tools used, and why](#9-tools-used-and-why)
10. [Architecture](#10-architecture)
11. [Database design](#11-database-design)
12. [API endpoints](#12-api-endpoints)
13. [Project structure](#13-project-structure)
14. [Running it locally](#14-running-it-locally)
15. [Testing](#15-testing)
16. [Known limitations](#16-known-limitations)
17. [Future improvements](#17-future-improvements)
18. [Common questions](#18-common-questions)

---

## 1. Background: what is laytime?

When a company hires a ship, the contract gives it a fixed amount of time to load or unload the cargo. That time is called **laytime**.

| Situation | What happens | Name |
|---|---|---|
| The work takes **longer** than allowed | The company pays the ship owner for the extra time | **Demurrage** |
| The work finishes **early** | The company earns money for the time saved | **Despatch** |

Not every hour in port counts. Depending on the contract, time lost to rain, fog, breaks or surveys may be left out or only partly counted. That is what makes the calculation difficult.

Other terms used in the app:

| Term | Meaning |
|---|---|
| **NOR** (Notice of Readiness) | The ship's formal notice that it is ready to load or unload |
| **B/L date** | Date of the Bill of Lading, the receipt for the cargo |
| **Turn time** | Grace period after the NOR before laytime starts counting |
| **NTC / TNTC** | (Time) not to count |
| **BRM** | Bulk Raw Material, the department that handles this cargo |

## 2. The problem

AM/NS India brings in raw material and ships out finished steel by sea, through several ports. Laytime was calculated **by hand**, which caused these problems:

- **Slow:** every ship meant paperwork and manual arithmetic.
- **Easy to get wrong:** one wrong date or percentage changes the amount owed.
- **Inconsistent:** there was no standard method, which could lead to disputes with shipping companies.
- **Hard to track:** it was difficult to see the status of a calculation or who had approved it.
- **Hard to analyse:** past records were not stored in one place.

## 3. The objective

Build one system that:

1. Calculates laytime, demurrage and despatch automatically and the same way every time.
2. Lets users record each stage of a ship's time in port, and choose how much of it counts.
3. Stores every record in a central database.
4. Sends each result to the right approvers and keeps a history of their decisions.
5. Produces PDF and Excel reports.

## 4. How the app solves it

| Problem | Solution in the app |
|---|---|
| Slow manual work | Enter the details, click **Calculate**, and get the time and amount |
| Calculation mistakes | One tested formula on the server, plus checks on dates and required fields |
| No standard method | Everyone uses the same form, stage names and formula |
| No visibility | A status dashboard and a step-by-step view of the approval chain |
| Unclear responsibility | Every approval or rejection is saved with the approver and their remarks |
| Scattered records | Central PostgreSQL database with search, filters and Excel export |

## 5. Features

- **Ship details form** with input checks and date and time pickers
- **Allowed time** filled in automatically from the cargo quantity and the loading or discharge rate
- **Flexible stages:** add as many as needed, choose whether each one counts, and by what percentage
- **Cost split** between ports (Hazira, Vizag and Paradip) based on cargo quantity
- **Multi-level approval** that adds senior approvers for larger amounts
- **Approve from a link**, without going through the normal login
- **Bulk approval** of several records at once
- **Dashboard** showing how many records are pending, approved or rejected
- **Search, filters and status filter** on the list screen
- **PDF and Excel export**
- **Role-based access**, so approvers see the records waiting for them
- **Activity logs** for requests, users, exports and approvals

## 6. Workflow from start to finish

```mermaid
flowchart TD
    A[Log in] --> B[Dashboard]
    B --> C[Create a new record]
    C --> D[Enter ship details]
    D --> E[Allowed time is filled in]
    E --> F[Add stages with dates and percentages]
    F --> G[Click Calculate]
    G --> H{Actual time more than allowed?}
    H -- Yes --> I[Demurrage: company pays]
    H -- No --> J[Despatch: company earns]
    I --> K[Split the amount between ports, if needed]
    J --> K
    K --> L[Save as Draft]
    L --> M[Initiate approval]
    M --> N{Approver decides}
    N -- Approve --> O{More approvers left?}
    O -- Yes --> N
    O -- No --> P[Approved]
    N -- Reject --> Q[Rejected]
    P --> R[Download PDF or Excel]
```

**Step by step:**

1. **Log in.** The dashboard shows a chart of records by status.
2. **Create a record.** Enter the vessel, cargo, ports, rates, NOR date, and the start and end times.
3. **Get the allowed time.** The app calculates it once the quantity and rate are filled in.
4. **Add stages.** Examples are "Waiting for berth", "Discharging" and "Rain delay". Tick **Count** if the stage uses up laytime, and set its percentage.
5. **Calculate.** The app shows the allowed time, actual time, difference and amount. Despatch is shown in green and demurrage in red.
6. **Split the quantity (optional).** If the cargo is shared between ports, each port gets its share of the amount.
7. **Save.** The record is stored as a **Draft** and can still be edited.
8. **Initiate approval.** The record is locked and goes to the first approver.
9. **Approve or reject.** Approvers add remarks and decide. The record moves up the chain until it is approved or rejected.
10. **Report.** Download the record as a PDF or Excel file.

## 7. How the calculation works

```text
Allowed time (days) = Cargo quantity ÷ Loading or discharge rate per day

Stage time          = (End − Start) × Percentage ÷ 100      only if "Count" is ticked
Actual time (days)  = Sum of all stage times

Difference          = |Allowed time − Actual time|

If Actual > Allowed:   Demurrage = Difference × Demurrage rate per day
Otherwise:             Despatch  = Difference × Despatch rate per day

Port's share        = (Port's quantity ÷ Total quantity) × Amount
```

### Worked example

The numbers below are made up. A ship carries **50,000 tonnes**, the discharge rate is **10,000 tonnes a day**, and demurrage is **$12,000 a day**.

**Allowed time** = 50,000 ÷ 10,000 = **5 days**

| Stage | Duration | Count? | Percentage | Time used |
|---|---|---|---|---|
| Waiting for berth | 2 days | Yes | 50% | 1.0 day |
| Discharging | 5 days | Yes | 100% | 5.0 days |
| Rain delay | 0.5 day | No | 100% | 0 days |
| Discharging | 0.5 day | Yes | 100% | 0.5 day |
| **Actual time** | | | | **6.5 days** |

The ship went over by 6.5 − 5 = **1.5 days**, so the company owes 1.5 × $12,000 = **$18,000 demurrage**.

If 30,000 tonnes were for Hazira and 20,000 for Paradip, Hazira would carry $10,800 and Paradip $7,200.

### Checks

- A stage must end after it starts.
- A stage must fall between the operation's start and end times.
- Quantities, rates and required fields are checked in the form.

The main calculation is in [`laytime_details/services.py`](laytime_details/services.py).

## 8. How approvals work

Large payments need more senior approval, so the approval chain depends on the amount. The app converts the amount from US dollars to rupees and applies these rules:

| Amount | Extra approver |
|---|---|
| ₹1 crore (10 million) or more | CEO |
| ₹5 crore (50 million) or more | CFO as well |

The approval groups are Section Head BRM, Head BRM, Head Chartering, Unit Finance, Director Operation, CPO, CFO and CEO. Their order is set up in the company's workflow engine, not in this repository.

If the cargo is split between ports, the **Unit Finance** step involves the finance approver for each port.

Approvers can respond in three ways:

- **In the app:** open the record from the approvals list.
- **From an approval link:** a unique link opens that one request without the normal login.
- **In bulk:** select several records and approve or reject them together.

## 9. Tools used, and why

React and Django were a natural fit because AM/NS India already had shared internal packages for both. These handled login, permissions, list screens and approvals, so I could focus on the laytime logic.

### Frontend

| Tool | Used for | Why it suits this project |
|---|---|---|
| **React** | User interface | The form has many parts that update each other, and components keep them manageable |
| **Ant Design** | Forms, tables, date pickers, pop-ups | Ready-made business components with built-in form checks |
| **React Router** | Moving between screens | Changes screens without reloading the page |
| **Apache ECharts** | Dashboard chart | Interactive charts with little code |
| **jsPDF + AutoTable** | PDF reports | Creates PDFs with tables in the browser |
| **Moment.js / Day.js** | Dates and times | The whole calculation depends on handling dates correctly |

### Backend

| Tool | Used for | Why it suits this project |
|---|---|---|
| **Python** | Server-side language | Easy to read, with strong libraries for data and Excel |
| **Django** | Backend framework | Includes user accounts, security features and database tools |
| **Django REST Framework** | API | Turns database records into JSON and checks incoming data |
| **PostgreSQL** | Database | Reliable for linked records such as a ship, its stages and its port splits |
| **pandas + XlsxWriter** | Excel export | Turns records into formatted spreadsheets |

### Internal company packages

| Package | Provides |
|---|---|
| `swfrontend` | Login page, app layout, list screens and shared helpers |
| `django-swfbackend-amns` | Shared API tools, role permissions and the approval workflow engine |

These belong to the company and are **not included** in this repository.

## 10. Architecture

```mermaid
flowchart LR
    U[User's browser] --> R[React app]
    R -->|JSON over HTTP| V[API views]
    V --> S[Services: calculations and business rules]
    S --> M[Models]
    M --> DB[(PostgreSQL)]
    V --> W[Approval workflow engine]
    W --> DB
    S --> X[Excel files]
    R --> P[PDF files]
```

Each layer has one job:

- **React** shows the screens and collects input.
- **Views** receive requests, check that the user is logged in and return responses.
- **Services** hold the calculations and business rules.
- **Models** define what is stored in the database.
- **The workflow engine** decides who approves next.

## 11. Database design

```mermaid
erDiagram
    SHIPPING_DETAIL ||--o{ SHIPPING_STAGE : "has stages"
    SHIPPING_DETAIL ||--o{ SPLIT_QUANTITY : "is split between ports"
    SHIPPING_DETAIL ||--o| LAYTIME_CALCULATOR : "has one result"

    SHIPPING_DETAIL {
        int id
        string vessel
        string cargo
        float cargo_qty
        float discharge_rate
        float allowed_time
        decimal demurrage_rate_per_day
        decimal despatch_rate_per_day
        string status
    }
    SHIPPING_STAGE {
        string stage_name
        datetime start_date_time
        datetime end_date_time
        int percentage
        boolean count
    }
    SPLIT_QUANTITY {
        string port_name
        float cargo_quantity
        float amount
    }
    LAYTIME_CALCULATOR {
        float allowed_time
        float actual_time
        float total_time_difference
        float amount
        boolean is_time_saved
    }
```

The `masters` app also stores reference data: raw material stock, stock at other locations, target sheets and user profiles.

## 12. API endpoints

All paths start with `/LAYTIME_UAT_API/laytime/`.

| Method | Path | Purpose |
|---|---|---|
| POST | `create/` | Save a new record with its stages and splits |
| GET, PATCH, DELETE | `detail/<model>/<id>/` | View, update or delete a record |
| GET | `list/` | List records, with search, filters and pages |
| POST | `calculate-allowed-time/` | Work out the allowed time |
| POST | `calculate-time/` | Work out the actual time and amount |
| POST | `initiate-approval/<id>/` | Start the approval process |
| POST | `bulkApproval/` | Approve or reject several records |
| GET | `dashboard/` | Number of records by status |
| GET | `pdf/<model>/<id>/` | Data for the PDF report |
| POST | `form-excel-export/` | Export one record to Excel |
| POST | `excel-export/` | Export records to Excel |

## 13. Project structure

```text
├── src/                      React frontend
│   ├── Laytime/Screens/      Dashboard, list and calculator screens
│   ├── components/           Form sections, approval view, PDF generator
│   ├── Utils/ApiHelper.js    Sends requests to the backend
│   ├── ScreenRouters.js      Links web addresses to screens
│   └── App.js                Starting point: login, app or approval link
├── laytime_details/          Main Django app
│   ├── models/               Database tables
│   ├── services.py           Calculations and business rules
│   ├── views.py              API endpoints
│   ├── serializers.py        Converts records to and from JSON
│   ├── workflowtrigger.py    Starts and updates approvals
│   ├── workflowmails.py      Prepares approval emails
│   └── management/commands/  Reminder command for pending approvals
├── masters/                  Reference data
├── laytime_calculator/       Django settings and main URLs
├── templates/                Email templates
├── config/, scripts/         Frontend build setup
├── External_Packages/        Python requirements
└── backend.env.example       Template for backend secrets
```

## 14. Running it locally

> **Important:** the app needs the two internal AM/NS packages listed in [section 9](#internal-company-packages). Without them you can read the code, but you can't run the app.

**You need:** Python 3.10, Node.js 18 or newer, PostgreSQL, and the internal packages.

### Backend

1. Create a PostgreSQL database called `laytime_db`.

2. Create and activate a virtual environment:

   ```powershell
   py -3.10 -m venv venv
   ```
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

3. Install the requirements, then the internal Python packages:

   ```powershell
   pip install -r External_Packages/requirements.txt xlsxwriter
   ```

4. Copy the secrets template, then fill in `DJANGO_SECRET_KEY` and `DB_PASSWORD`:

   ```powershell
   Copy-Item backend.env.example backend.env
   ```

5. Create the tables and start the server:

   ```powershell
   python manage.py migrate
   ```
   ```powershell
   python manage.py runserver
   ```

The API runs at `http://localhost:8000`. Users must belong to groups such as `admin`, `requester` or one of the approval groups. The approval order also has to be set up in the workflow engine.

### Frontend

1. Put `swfrontend-0.3.5.tgz` in the project folder.

2. Create a file called `.env.development`:

   ```text
   REACT_APP_SERVER_PROTOCOL=http
   REACT_APP_SERVER_URL=localhost
   REACT_APP_SERVER_PORT=8000
   REACT_APP_API_PREFIX=LAYTIME_UAT_API
   REACT_APP_TOKEN_PREFIX=LAYTIME_UAT_API
   REACT_APP_PROJECT_ROUTE=/app
   REACT_APP_PROJECT_NAME=Laytime Calculator
   ```

   The `swfrontend` package may need a few more settings of its own.

3. Install and start:

   ```powershell
   npm install
   ```
   ```powershell
   npm start
   ```

Open `http://localhost:3000/app`.

Never commit `backend.env` or `.env` files. They are already listed in `.gitignore`.

## 15. Testing

The app was tested by hand using 14 test cases, and all of them passed. They covered login and logout, the dashboard, creating and updating records, demurrage and despatch calculations, PDF and Excel export, starting and completing approvals, email notifications, search and filters.

There is no working automated test suite yet (see below).

## 16. Known limitations

- **Emails are prepared but not sent.** This version builds the approval email, but sending is not connected and the recipient is a placeholder.
- **The exchange rate is fixed** at ₹83.94 to the dollar.
- **Turn time is recorded but not applied automatically.** Users account for it when adding stages.
- **Approval links point to `localhost`** and need a real address before deployment.
- **Settings are for development.** Debug mode is on and any website can call the API. Both must be changed before going live.
- **Automated tests are missing.** The one starter test does not run because a testing package is not installed.

## 17. Future improvements

- Connect approved records to the accounts payable process
- Fetch live exchange rates
- Apply turn time automatically
- Add automated tests, starting with the calculation
- Send emails and reminders on a schedule
- Improve the screens based on user feedback

## 18. Common questions

**Why not just use Excel?**
Excel can do the sums, but it doesn't enforce one method, control who can see or change a record, or manage approvals. This app does all three, and still exports to Excel.

**Why is the calculation done on the server?**
So every user gets the same result from the same formula, and the saved amount is recalculated instead of trusting what the browser sends.

**Why do stages have a percentage?**
Contracts sometimes count only part of a period. For example, a stage set to 50% uses up half its actual time.

**Why can a record only be edited as a draft?**
So the numbers can't be changed in the form while people are approving them.

**What did I learn?**
How to turn a real business process into software: understanding the shipping rules, designing the database, building the API and interface, and working within a company's existing systems.

---

**Author:** Shalin Bhavsar ([@Shalin056](https://github.com/Shalin056))

This project was built for AM/NS India during industrial training and is shared for learning and portfolio purposes. Company names and internal packages belong to their owners.
