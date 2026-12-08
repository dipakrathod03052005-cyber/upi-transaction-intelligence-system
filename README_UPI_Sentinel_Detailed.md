# UPI Sentinel — UPI Transaction Intelligence System

> **A beginner-friendly project guide, setup manual, architecture reference, and learning roadmap.**

UPI Sentinel is a modular Python application that analyzes UPI transaction data, assigns explainable risk scores, detects suspicious VPA money-flow patterns, monitors bank/PSP payment-rail health, and presents the results in a browser-based dashboard.

The project uses **Python 3.13**, **SQLite**, and the Python standard library for its runtime. The browser dashboard uses HTML, CSS, and JavaScript. The documented runtime does not require third-party Python packages.

---

# Table of Contents

1. [Project at a Glance](#1-project-at-a-glance)
2. [What Problem Does It Solve?](#2-what-problem-does-it-solve)
3. [Important Terms for Beginners](#3-important-terms-for-beginners)
4. [Technology Stack](#4-technology-stack)
5. [How the Complete System Works](#5-how-the-complete-system-works)
6. [Architecture Diagram](#6-architecture-diagram)
7. [Project Folder Structure](#7-project-folder-structure)
8. [Core Data Models](#8-core-data-models)
9. [Step 1 — Generate or Import Transaction Data](#9-step-1--generate-or-import-transaction-data)
10. [Step 2 — Store Data in SQLite](#10-step-2--store-data-in-sqlite)
11. [Step 3 — Coordinate the Engines with the Pipeline](#11-step-3--coordinate-the-engines-with-the-pipeline)
12. [Step 4 — Analyze Transactions with the Risk Engine](#12-step-4--analyze-transactions-with-the-risk-engine)
13. [Step 5 — Analyze VPA Connections with the Graph Analyzer](#13-step-5--analyze-vpa-connections-with-the-graph-analyzer)
14. [Step 6 — Calculate Bank, PSP, and Spend Analytics](#14-step-6--calculate-bank-psp-and-spend-analytics)
15. [Step 7 — Create and Manage Alert Cases](#15-step-7--create-and-manage-alert-cases)
16. [Step 8 — Serve the REST API](#16-step-8--serve-the-rest-api)
17. [Step 9 — Explore the Web Dashboard](#17-step-9--explore-the-web-dashboard)
18. [Installation and First Run](#18-installation-and-first-run)
19. [Command Reference](#19-command-reference)
20. [REST API Reference](#20-rest-api-reference)
21. [CSV Import and Export](#21-csv-import-and-export)
22. [Testing the Project](#22-testing-the-project)
23. [Understanding the Detection Metrics](#23-understanding-the-detection-metrics)
24. [Beginner Learning Roadmap](#24-beginner-learning-roadmap)
25. [Interview-Ready Project Explanation](#25-interview-ready-project-explanation)
26. [Troubleshooting](#26-troubleshooting)
27. [Important Scope and Limitations](#27-important-scope-and-limitations)

---

# 1. Project at a Glance

| Item | Details |
|---|---|
| Project name | UPI Sentinel |
| Full name | UPI Transaction Intelligence System |
| Main language | Python 3.13 |
| Database | SQLite |
| Backend/API | Python `http.server` and `ThreadingHTTPServer` |
| Frontend | HTML, CSS, JavaScript |
| Data format | Python objects, SQLite, CSV, JSON |
| Runtime dependencies | Python standard library |
| Main purpose | UPI transaction intelligence and simulated fraud detection |
| Dashboard | Five interactive tabs |
| Testing | Python `unittest` |

## Main capabilities

- Generates synthetic Indian UPI transaction data.
- Imports transaction records from CSV.
- Stores transactions, risk assessments, and alert cases in SQLite.
- Evaluates transactions using behavioral and rule-based risk signals.
- Analyzes connections between Virtual Payment Addresses (VPAs).
- Detects configured circular, funnel, and bidirectional money-flow patterns.
- Calculates bank and Payment Service Provider (PSP) performance metrics.
- Summarizes merchants, categories, recurring payments, and time-based activity.
- Exposes information through REST API endpoints.
- Displays the results in a browser-based dashboard.
- Supports analyst case-status updates.

**Important:** This is a project/simulation environment. Its generated fraud examples are synthetic. The documented project does not establish a connection to live UPI or bank systems.

---

# 2. What Problem Does It Solve?

Digital payment systems create large amounts of transaction data. Reviewing every transaction manually can be difficult.

UPI Sentinel organizes this information and highlights records that match configured risk conditions.

For example, imagine that a payer normally makes small payments. A new transaction is unusually large and is sent to a payee that the payer has never used before. The system can evaluate these signals and assign a higher risk score.

The application also looks beyond one transaction. It can examine whether multiple VPAs form suspicious money-flow structures.

The project has four broad goals:

1. **Transaction intelligence:** Understand transaction activity and patterns.
2. **Risk analysis:** Identify transactions that match suspicious behavioral rules.
3. **Network analysis:** Identify suspicious relationships between VPAs.
4. **Operational analytics:** Understand bank/PSP reliability and spending patterns.

The output is intended to support analysis. A risk score is not proof that a person committed fraud.

---

# 3. Important Terms for Beginners

| Term | Simple meaning |
|---|---|
| UPI | Unified Payments Interface; a system for digital payments in India |
| Transaction | One payment or payment-related event |
| Payer | The person/account sending money |
| Payee | The person/account receiving money |
| VPA | Virtual Payment Address, such as `name@bank` |
| P2P | Person-to-person transaction |
| P2M | Person-to-merchant transaction |
| COLLECT | A payment request sent to another user |
| AUTOPAY | A recurring/mandated payment |
| PSP | Payment Service Provider app, such as PhonePe or BHIM |
| Issuer bank | Bank associated with the payer side of a payment |
| Fraud pattern | A labeled example of suspicious activity |
| Synthetic data | Artificially generated data used for testing |
| Risk score | A numerical estimate produced by configured rules |
| Risk tier | A category such as LOW, MEDIUM, HIGH, or CRITICAL |
| API | A defined interface through which software systems communicate |
| REST API | An API style commonly using HTTP methods such as GET and POST |
| SQLite | A lightweight database stored in a local file |
| CSV | A plain-text tabular data format |
| JSON | A structured format used to exchange data |
| Pipeline | A sequence that coordinates multiple processing steps |
| Graph | A structure representing entities and their connections |
| Node | An entity in a graph; here, a VPA |
| Edge | A connection between graph nodes; here, a money transfer |
| Precision | Of the records flagged, how many were actually labeled positive |
| Recall | Of all labeled positive records, how many were detected |

---

# 4. Technology Stack

## 4.1 Python

Python contains the core application logic:

- generating sample transactions;
- calculating risk scores;
- building VPA graphs;
- computing analytics;
- reading and writing CSV files;
- communicating with SQLite;
- serving the API.

## 4.2 SQLite

SQLite stores application data in a local database file:

```text
data/upi_intel.db
```

It is useful for this project because it does not require a separately managed database server.

## 4.3 HTML

HTML defines the dashboard's page structure, such as headings, tables, tabs, cards, and modal areas.

## 4.4 CSS

CSS controls the visual appearance, including layout, colors, spacing, badges, tables, and responsive styling.

## 4.5 JavaScript

JavaScript makes the dashboard interactive. It communicates with the API, updates displayed information, renders charts, and supports the VPA graph explorer.

## 4.6 REST API

The API exposes application information and actions through HTTP endpoints. The browser dashboard uses these endpoints to request data and submit updates.

---

# 5. How the Complete System Works

The following is the high-level processing sequence.

1. Transaction data is generated by the synthetic generator or supplied through CSV import.
2. The storage module saves transaction records in SQLite.
3. The pipeline coordinates the processing services.
4. The graph analyzer examines VPA relationships.
5. The risk engine evaluates transaction-level risk signals.
6. The analytics module calculates bank, PSP, merchant, recurring-payment, and time-series metrics.
7. Alert cases are created for transactions that meet the configured case threshold.
8. The REST API makes the results available to the dashboard or other API clients.
9. An analyst can inspect records and update case statuses.

## Simplified flow

```text
Synthetic Generator / CSV Import
              |
              v
        SQLite Storage
              |
              v
       UPI Intelligence Pipeline
              |
       +------+------+------+
       |             |      |
       v             v      v
   Graph         Risk    Analytics
  Analyzer       Engine   Engine
       |             |      |
       +------+------+------+
              |
              v
       Risk Results & Cases
              |
              v
           REST API
              |
              v
       Browser Dashboard
```

---

# 6. Architecture Diagram

```text
+----------------------------+      +-----------------------------+
| Synthetic Data Generator   |      | CSV Import                  |
| generator.py               |      | parse_csv_transactions()    |
+-------------+--------------+      +--------------+--------------+
              |                                    |
              +----------------+-------------------+
                               |
                               v
                 +-----------------------------+
                 | SQLite Persistence          |
                 | storage.py                  |
                 | data/upi_intel.db           |
                 +--------------+--------------+
                                |
                                v
                 +-----------------------------+
                 | Orchestration / Pipeline    |
                 | pipeline.py                 |
                 | UPIIntelligenceService      |
                 +--------------+--------------+
                                |
             +------------------+------------------+
             |                  |                  |
             v                  v                  v
    +----------------+  +----------------+  +----------------+
    | Graph Analyzer |  | Risk Engine    |  | Analytics      |
    | graph_analyzer |  | risk_engine.py |  | analytics.py   |
    +----------------+  +----------------+  +----------------+
             |                  |                  |
             +------------------+------------------+
                                |
                                v
                 +-----------------------------+
                 | Results, Metrics, Cases     |
                 +--------------+--------------+
                                |
                    +-----------+-----------+
                    |                       |
                    v                       v
             +-------------+       +----------------------+
             | CLI         |       | REST API + Static UI |
             | cli.py      |       | server.py            |
             +-------------+       +----------+-----------+
                                               |
                                               v
                                     +----------------------+
                                     | Browser Dashboard   |
                                     | HTML/CSS/JavaScript |
                                     +----------------------+
```

---

# 7. Project Folder Structure

The documented repository is organized as follows:

```text
upi-transaction-intelligence-system/
|
|-- app.py
|-- pyproject.toml
|-- README.md
|-- .gitignore
|
|-- data/
|   |-- sample_upi_transactions.csv
|   |-- upi_intel.db
|
|-- outputs/
|
|-- src/
|   |-- upi_intel/
|       |-- __init__.py
|       |-- models.py
|       |-- generator.py
|       |-- storage.py
|       |-- graph_analyzer.py
|       |-- risk_engine.py
|       |-- analytics.py
|       |-- pipeline.py
|       |-- server.py
|       |-- cli.py
|       |
|       |-- static/
|           |-- index.html
|           |-- styles.css
|           |-- app.js
|
|-- tests/
    |-- test_intelligence.py
    |-- test_server.py
```

## What does each file do?

| File | Responsibility |
|---|---|
| `app.py` | Root entry point; adds `src/` to the Python import path and invokes the CLI |
| `pyproject.toml` | Project metadata, script entry point, and pytest configuration |
| `models.py` | Defines the main data structures |
| `generator.py` | Creates synthetic UPI transactions and labeled scenarios |
| `storage.py` | Manages SQLite storage and CSV parsing/export |
| `graph_analyzer.py` | Builds and analyzes the VPA transaction graph |
| `risk_engine.py` | Calculates behavioral risk scores and evaluates detection results |
| `analytics.py` | Calculates bank, PSP, merchant, mandate, and time-series metrics |
| `pipeline.py` | Coordinates storage and analysis services |
| `server.py` | Runs the REST API and serves static dashboard files |
| `cli.py` | Defines terminal commands |
| `index.html` | Defines the dashboard structure |
| `styles.css` | Defines dashboard styling |
| `app.js` | Handles dashboard interactions, API calls, charts, and graph rendering |
| `test_intelligence.py` | Tests core logic and storage-related behavior |
| `test_server.py` | Tests HTTP server and API integration |

---

# 8. Core Data Models

The project defines its main models as Python dataclasses in:

```text
src/upi_intel/models.py
```

A dataclass is a convenient way to define an object that holds related data.

## 8.1 Transaction

A `Transaction` represents one UPI event.

Important fields:

| Field | Meaning |
|---|---|
| `tx_id` | Unique transaction identifier |
| `timestamp` | Date and time of the event |
| `payer_vpa` | VPA sending the payment |
| `payee_vpa` | VPA receiving the payment |
| `merchant_name` | Merchant name, when applicable |
| `merchant_category` | Merchant's category |
| `payer_bank` | Payer-side bank |
| `payee_bank` | Payee-side bank |
| `psp_app` | UPI app/provider |
| `tx_type` | P2M, P2P, COLLECT, AUTOPAY, or REFUND |
| `amount_inr` | Transaction amount in rupees |
| `status` | SUCCESS, FAILED, PENDING, or REVERSED |
| `failure_reason` | Reason for a failed transaction |
| `latency_ms` | Processing time in milliseconds |
| `device_id` | Device identifier in the synthetic record |
| `city` | City associated with the event |
| `is_new_device` | Whether the device is marked as new |
| `is_new_payee` | Whether the payee is marked as new |
| `fraud_pattern` | Ground-truth synthetic pattern label |

## 8.2 RiskAssessment

Stores the result of evaluating a transaction.

| Field | Meaning |
|---|---|
| `tx_id` | Transaction being assessed |
| `risk_score` | Calculated risk value |
| `risk_tier` | LOW, MEDIUM, HIGH, or CRITICAL |
| `decision` | Suggested action from the configured decision matrix |
| `triggered_rules` | Rules that matched |
| `feature_contributions` | Contribution of individual signals |
| `explanation` | Human-readable reason |
| `anomaly_zscore` | Statistical anomaly value |
| `graph_risk` | Risk associated with VPA graph analysis |

## 8.3 Other Models

| Model | Purpose |
|---|---|
| `BankHealthMetric` | Bank transaction success and latency metrics |
| `PspMetric` | PSP transaction volume, success, and latency metrics |
| `MerchantInsight` | Merchant-level spend and risk summary |
| `RecurringMandate` | Detected recurring payment stream |
| `NetworkCluster` | Group of VPAs matching a configured graph pattern |
| `AlertCase` | Investigation record for an alert |

---

# 9. Step 1 — Generate or Import Transaction Data

**File:** `src/upi_intel/generator.py`

The system needs transaction records before it can analyze them.

The generator creates synthetic records. Alternatively, the CSV import feature can load records supplied by a user.

## 9.1 What is synthetic data?

Synthetic data is artificially created data. It is useful when developing and testing an application without using real customer transaction records.

The generator function documented by this project is:

```python
generate_upi_dataset(
    num_transactions=1200,
    seed=42,
    days=30,
    fraud_ratio=0.055
)
```

Parameters:

| Parameter | Meaning |
|---|---|
| `num_transactions` | Number of transactions to generate |
| `seed` | Random seed for repeatable generation |
| `days` | Time span represented by the generated records |
| `fraud_ratio` | Configured proportion of labeled fraud examples |

## 9.2 Simulated ecosystem

The generator includes:

- 8 banks: SBI, HDFC, ICICI, Axis, Kotak, Yes Bank, Paytm Payments Bank, and PNB.
- 6 PSP apps: PhonePe, GPay, Paytm, CRED, Amazon Pay, and BHIM.
- 12 payer profiles.
- 21 merchants.
- Categories such as Food & Dining, Groceries, Transport, Fuel, E-Commerce, Healthcare, Travel, Telecom & Utilities, and Entertainment.

## 9.3 Simulated recurring payments and rail incident

The dataset includes periodic AUTOPAY examples such as Netflix India, Airtel Fiber, Jio Prepaid, and BESCOM Power.

It also simulates a six-hour degraded payment-rail period affecting SBI and Paytm Payments Bank, with elevated `BANK_DOWNTIME` failures and higher latency values.

## 9.4 Labeled test scenarios

The generator injects five labeled patterns for testing detection behavior:

| Pattern | High-level description |
|---|---|
| `micro_probing` | Small test payment followed by a much larger payment to the same payee |
| `velocity_burst` | Several rapid transactions in a short period |
| `account_takeover` | New device, unusual location/time, and high-value activity |
| `collect_phishing` | High-value COLLECT request from an unfamiliar VPA |
| `mule_ring` | Circular and funnel-like VPA money-flow pattern |

These are synthetic test cases, not instructions for carrying out fraud.

## 9.5 Example command

```powershell
python app.py generate --count 2000 --seed 99 --days 45
```

This requests 2,000 generated transactions over a 45-day period, using seed 99.

---

# 10. Step 2 — Store Data in SQLite

**File:** `src/upi_intel/storage.py`

The storage layer manages the local SQLite database.

Default database:

```text
data/upi_intel.db
```

## 10.1 Main database tables

| Table | Purpose |
|---|---|
| `transactions` | Stores transaction records |
| `risk_assessments` | Stores calculated risk results |
| `alert_cases` | Stores analyst investigation cases |

## 10.2 Why separate tables?

Each table has a different responsibility:

- `transactions` contains the original transaction information.
- `risk_assessments` contains analysis results.
- `alert_cases` contains investigation workflow information.

This separation makes the stored information easier to manage.

## 10.3 Indexes

The documented storage layer creates indexes on fields including:

- `timestamp`
- `payer_vpa`
- `payee_vpa`

An index helps the database find matching records more efficiently for supported queries.

## 10.4 CSV support

The storage module includes:

- `parse_csv_transactions()` — reads CSV text and converts rows into transaction records.
- `transactions_to_csv()` — serializes scored transactions into CSV.

The parser supports the standard project columns and several common column aliases.

## 10.5 Case preservation

When cases are synchronized after re-scoring, the storage layer preserves existing analyst case statuses and notes.

---

# 11. Step 3 — Coordinate the Engines with the Pipeline

**File:** `src/upi_intel/pipeline.py`

The main service is:

```python
UPIIntelligenceService
```

The pipeline is the coordinator of the application.

Think of it as a manager:

- it works with the storage layer;
- it loads and filters transaction records;
- it invokes graph analysis;
- it invokes risk scoring;
- it obtains analytics;
- it creates or synchronizes cases;
- it supports dataset regeneration and CSV import;
- it supports live single-transaction simulation.

The documented service also provides thread-safe loading and case updates.

## Why do we need a pipeline?

Without a coordinating layer, the API or CLI would need to manage each engine separately. The pipeline gives the application a central service through which these operations can be organized.

---

# 12. Step 4 — Analyze Transactions with the Risk Engine

**File:** `src/upi_intel/risk_engine.py`

Main class:

```python
UPIRiskEngine
```

The risk engine evaluates transactions chronologically and calculates a risk score using configured rules and payer behavior.

## 12.1 Behavioral baseline

The engine maintains a `PayerProfile` for each payer VPA.

The profile tracks:

- normal spending mean;
- normal spending standard deviation;
- known devices;
- known payees;
- recent transactions in a rolling three-hour window.

Micro-probes of ₹20 or less and failed attempts are excluded from normal-spending calculations.

When fewer than three normal samples exist, the documented defaults are:

- mean: ₹1,500;
- standard deviation: ₹1,400.

## 12.2 What is a z-score?

A z-score indicates how far a value is from the average, measured in standard deviations.

In simple terms:

- a value near the payer's usual spending may have a low z-score;
- a value much higher than the usual spending may have a high z-score.

The project uses a high-amount rule when the z-score is at least 2.6 and the transaction amount is at least ₹6,000.

## 12.3 Configured risk rules

| Rule | What it checks |
|---|---|
| `HIGH_AMOUNT_ZSCORE` | Amount unusually high compared with payer behavior |
| `VELOCITY_BURST` | Several previous transactions in a short period |
| `MICRO_PROBE_ESCALATION` | Small earlier payment to the same payee followed by a larger payment |
| `ACCOUNT_TAKEOVER` | Unrecognized device combined with a new payee or recent city change |
| `ODD_HOUR_NEW_PAYEE` | Unusual-hour payment to a new payee |
| `COLLECT_PHISHING` | High-value COLLECT request from an unseen payee |
| `MULE_NETWORK_LINK` | Payer or payee has a high graph-risk value |
| `HIGH_RISK_CATEGORY` | Unseen payee in the configured Crypto & Gaming category |

## 12.4 Rule conditions

The following table summarizes the conditions documented in the project.

| Rule | Documented condition |
|---|---|
| `HIGH_AMOUNT_ZSCORE` | z-score ≥ 2.6 and amount ≥ ₹6,000 |
| `VELOCITY_BURST` | At least 2 prior transactions in 15 minutes OR at least 5 in 60 minutes |
| `MICRO_PROBE_ESCALATION` | Prior payment ≤ ₹10 to same payee within 45 minutes before a payment ≥ ₹5,000 |
| `ACCOUNT_TAKEOVER` | Unrecognized device and either unseen payee or city change within 12 hours |
| `ODD_HOUR_NEW_PAYEE` | 00:00–05:00, unseen payee, and amount ≥ ₹5,000, when ATO did not trigger |
| `COLLECT_PHISHING` | COLLECT, unseen payee, and amount ≥ ₹2,000 |
| `MULE_NETWORK_LINK` | Either party has graph risk ≥ 45 |
| `HIGH_RISK_CATEGORY` | Crypto & Gaming, unseen payee, and amount ≥ ₹4,000 |

The ATO rule receives additional weight for activity during 00:00–05:00 and for amounts of at least ₹15,000.

## 12.5 Risk score and decision matrix

The project combines triggered-rule contributions into a score in the range 0–99.5.

| Risk score | Risk tier | Configured decision |
|---:|---|---|
| 0.0–37.9 | LOW | `ALLOW` |
| 38.0–64.9 | MEDIUM | `STEP_UP_OTP` |
| 65.0–84.9 | HIGH | `CHALLENGE_HOLD` |
| 85.0–100.0 | CRITICAL | `BLOCK` |

These are application-level simulated decisions. They do not themselves control a real bank or UPI payment.

## 12.6 Alert threshold

The project creates alert cases for transactions with:

```text
risk_score >= 60.0
```

The engine also calculates detection-performance metrics against the synthetic ground-truth labels.

---

# 13. Step 5 — Analyze VPA Connections with the Graph Analyzer

**File:** `src/upi_intel/graph_analyzer.py`

Main function:

```python
analyze_vpa_graph(transactions)
```

A normal transaction view looks at one payment at a time. A graph view examines relationships among many VPAs.

## 13.1 Graph basics

In this project:

- each VPA is a **node**;
- each non-FAILED transaction is a directed **edge**;
- the edge points from the payer VPA to the payee VPA.

Conceptual example:

```text
VPA A  ------->  VPA B
       payment
```

## 13.2 Configured graph patterns

### A. MULE_RING

The analyzer searches for configured three-hop and four-hop circular P2P patterns. Its documented bounded search uses a maximum depth of four and requires each qualifying edge to be at least ₹1,000.

### B. FAN_IN_MULE_HUB

The analyzer identifies a VPA that receives qualifying transfers from at least four unique senders, has at least ₹20,000 inbound volume, and forwards a configured proportion of that volume to no more than two exit VPAs.

### C. ROUND_TRIP_PAIR

The analyzer checks for bidirectional P2P transfers between two VPAs. Both directions must meet the minimum amount condition, and the two volumes must be sufficiently symmetrical.

## 13.3 Graph risk

The analyzer assigns graph-risk values to VPAs and produces:

- suspicious network clusters;
- graph nodes;
- graph edges;
- neighboring VPA information for visualization.

The dashboard uses this information in the VPA Network Graph tab.

---

# 14. Step 6 — Calculate Bank, PSP, and Spend Analytics

**File:** `src/upi_intel/analytics.py`

This module summarizes transaction data from operational and spending perspectives.

## 14.1 Bank rail health

Function:

```python
compute_bank_health()
```

It calculates metrics per payer-side bank:

- total transactions;
- successful transactions;
- failed transactions;
- pending transactions;
- success rate;
- average latency;
- P95 latency;
- most common failure reason.

### Health classification

| Status | Condition |
|---|---|
| `CRITICAL` | Success rate < 88% OR P95 latency ≥ 2,200 ms |
| `DEGRADED` | Success rate < 94% OR P95 latency ≥ 1,400 ms |
| `HEALTHY` | Neither critical nor degraded condition applies |

## 14.2 What is latency?

Latency is the time taken to process a transaction, measured here in milliseconds.

For example, 1,000 ms equals one second.

## 14.3 What is P95 latency?

P95 latency is the 95th-percentile latency. It describes a point at or below which approximately 95% of the measured observations fall, according to the percentile calculation used.

It helps show slower transaction experiences that an average alone might hide.

## 14.4 PSP performance

Function:

```python
compute_psp_metrics()
```

It compares PSP apps using:

- transaction count;
- successful transaction volume;
- success rate;
- average latency.

## 14.5 Merchant and category intelligence

Functions:

```python
compute_merchant_insights()
compute_category_breakdown()
```

They summarize spending by merchant and category.

Merchant insights include:

- transaction count;
- successful transaction volume;
- average ticket size;
- success rate;
- flagged-risk rate;
- share of total volume.

## 14.6 Recurring mandate detection

Function:

```python
detect_recurring_mandates()
```

The project identifies AUTOPAY streams and periodic P2M payments.

For qualifying P2M streams, it looks for at least three payments with sufficiently consistent amounts.

It estimates:

- payment cadence in days;
- average amount;
- projected monthly spend;
- most recent payment date.

## 14.7 Time series and heatmap

Function:

```python
compute_time_series()
```

It produces:

- daily transaction volume;
- daily INR volume;
- daily flagged transaction counts;
- a seven-day moving-average volume projection;
- a 7 × 24 weekday-by-hour activity matrix.

---

# 15. Step 7 — Create and Manage Alert Cases

Alert cases are investigation records created from transactions meeting the configured risk threshold.

The `AlertCase` model includes:

- case ID;
- transaction ID;
- creation time;
- severity;
- status;
- title;
- payer and payee VPAs;
- transaction amount;
- risk score;
- reasons;
- analyst notes.

## Case statuses

| Status | Meaning |
|---|---|
| `OPEN` | Case has been created |
| `INVESTIGATING` | Analyst is reviewing the case |
| `CONFIRMED_FRAUD` | Case has been marked as confirmed fraud |
| `FALSE_POSITIVE` | Case has been marked as a false positive |

The dashboard provides case-disposition actions. Existing case status and analyst notes are preserved during case synchronization after re-scoring, as documented by the storage module.

---

# 16. Step 8 — Serve the REST API

**File:** `src/upi_intel/server.py`

The project uses Python's HTTP server functionality to expose REST-style endpoints and serve static dashboard files.

The server communicates with the pipeline service.

## HTTP methods used

- `GET` requests retrieve information.
- `POST` requests submit information or request an operation.

The API returns JSON for its data endpoints, while the server also serves the dashboard's static files.

---

# 17. Step 9 — Explore the Web Dashboard

The dashboard contains five tabs.

## Tab 1: Overview & Spend

Displays:

- KPI cards;
- daily transaction volume;
- flagged transaction counts;
- category spending;
- top merchants;
- recurring AutoPay mandates;
- weekday/hour activity heatmap;
- seven-day projection.

**Purpose:** Understand overall transaction activity and spending patterns.

## Tab 2: Fraud & Alert Queue

Displays:

- LOW, MEDIUM, HIGH, and CRITICAL risk counters;
- detection-performance metrics;
- per-pattern recall;
- alert case queue;
- case review and status actions;
- transaction detail modal.

**Purpose:** Review risk results and manage investigation cases.

## Tab 3: VPA Network Graph

Displays:

- interactive HTML5 Canvas graph;
- directed connections;
- suspicious VPA nodes;
- risk indicators;
- draggable nodes;
- node details;
- suspicious cluster cards.

**Purpose:** Understand how VPAs are connected through transactions.

## Tab 4: Bank & PSP Rail Health

Displays:

- issuer bank health;
- bank success and latency metrics;
- PSP comparison;
- failure-reason breakdown.

**Purpose:** Understand payment-rail reliability and performance.

## Tab 5: Live Simulator & Explorer

Includes:

- transaction risk simulator;
- preset scenarios: Normal, ATO Attack, Collect Phish, Mule VPA;
- optional persistence to the ledger;
- CSV upload;
- CSV text paste;
- append or replace import behavior;
- searchable transaction explorer;
- filtering and sorting;
- transaction details and feature contributions.

**Purpose:** Test the scoring flow and explore individual transaction records.

---

# 18. Installation and First Run

## 18.1 Requirements

- Windows, macOS, or Linux environment capable of running the project.
- Python 3.13.
- The complete project folder.
- A terminal such as PowerShell, Command Prompt, or a shell.

The documented runtime uses Python standard-library modules. No separate Python package installation is required for the normal runtime commands.

## 18.2 Open the project folder

In Windows PowerShell, change directory to the project root:

```powershell
cd "C:\path\to\upi-transaction-intelligence-system"
```

Replace the example path with the actual folder location on your computer.

## 18.3 Check Python

```powershell
python --version
```

Expected major/minor version:

```text
Python 3.13.x
```

If the `python` command is not available or points to a different installation, use the full path to your Python 3.13 executable.

## 18.4 Start the dashboard

```powershell
python app.py serve --port 8080
```

Then open:

```text
http://127.0.0.1:8080
```

Keep the terminal running while using the dashboard.

## 18.5 Generate a dataset

Open a second terminal in the project folder and run:

```powershell
python app.py generate --count 2000 --seed 99 --days 45
```

This requests a dataset containing 2,000 synthetic transactions across 45 days.

## 18.6 Analyze the dataset

```powershell
python app.py analyze
```

For JSON output:

```powershell
python app.py analyze --json
```

## 18.7 Export scored transactions

```powershell
python app.py export --out outputs/upi_scored.csv
```

The export contains transaction data and scoring fields such as risk score, risk tier, decision, and triggered rules.

---

# 19. Command Reference

Run commands from the repository root.

| Command | Purpose |
|---|---|
| `python app.py serve --port 8080` | Start the dashboard/API server |
| `python app.py analyze` | Print an intelligence summary |
| `python app.py analyze --json` | Print the overview as JSON |
| `python app.py generate --count 2000 --seed 99 --days 45` | Generate synthetic data |
| `python app.py export --out outputs/upi_scored.csv` | Export scored transaction records |
| `python -m unittest discover -s tests -v` | Run the built-in test suite |

## Useful server options

Run with a custom database path:

```powershell
python app.py --db data/custom.db serve --host 127.0.0.1 --port 8080 --no-browser
```

The `--no-browser` option prevents automatic browser opening.

---

# 20. REST API Reference

The following endpoints are documented by the project.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Check server health and transaction count |
| GET | `/api/overview` | Retrieve dashboard overview and analytics |
| GET | `/api/transactions` | Retrieve filtered/paginated transactions |
| GET | `/api/transactions/<tx_id>` | Retrieve one transaction and its assessment |
| GET | `/api/graph` | Retrieve graph clusters, nodes, and edges |
| GET | `/api/cases` | Retrieve alert cases |
| GET | `/api/export/csv` | Download scored transaction CSV |
| POST | `/api/transactions/score` | Simulate and score one transaction |
| POST | `/api/dataset/regenerate` | Regenerate the synthetic dataset |
| POST | `/api/dataset/import-csv` | Import CSV transaction data |
| POST | `/api/cases/<case_id>/status` | Update an alert case |

## 20.1 Health endpoint

```http
GET /api/health
```

Documented response shape:

```json
{
  "status": "ok",
  "transactions": 1200
}
```

The transaction count above is an illustrative example, not a guaranteed response value.

## 20.2 Overview endpoint

```http
GET /api/overview
```

Optional filters include:

- `bank`
- `psp`
- `category`
- `tx_type`

The overview includes KPI data, risk tiers, evaluation metrics, bank/PSP health, merchant/category insights, mandates, time series, clusters, and top cases.

## 20.3 Transactions endpoint

```http
GET /api/transactions?limit=40&offset=0
```

Documented filters and options include:

- `limit`
- `offset`
- `bank`
- `psp`
- `category`
- `tx_type`
- `risk_tier`
- `search`
- `sort_by`
- `order`

Supported sort fields:

- `timestamp`
- `risk_score`
- `amount_inr`

Supported order values:

- `asc`
- `desc`

## 20.4 Single transaction endpoint

```http
GET /api/transactions/<tx_id>
```

Returns a transaction, its assessment, and payer-baseline details such as transaction count, average amount, known cities, and known devices.

## 20.5 Graph endpoint

```http
GET /api/graph
```

Returns graph clusters, nodes, and edges.

## 20.6 Cases endpoint

```http
GET /api/cases
```

An optional `status` parameter can filter cases.

## 20.7 Score one transaction

```http
POST /api/transactions/score
```

The documented JSON input fields include:

- `payer_vpa`
- `payee_vpa`
- `amount_inr`
- `tx_type`
- `merchant_category`
- `city`
- `is_new_device`
- `is_new_payee`
- `persist`

The response contains the simulated transaction and its risk assessment.

## 20.8 Regenerate the dataset

```http
POST /api/dataset/regenerate
```

Documented parameters:

- `num_transactions` (100–5000)
- `seed`
- `days` (7–90)
- `fraud_ratio` (0.01–0.25)

## 20.9 Import CSV

```http
POST /api/dataset/import-csv
```

Documented JSON fields:

- `csv_text`
- `append`

## 20.10 Update a case

```http
POST /api/cases/<case_id>/status
```

Supported statuses:

- `OPEN`
- `INVESTIGATING`
- `CONFIRMED_FRAUD`
- `FALSE_POSITIVE`

An optional `analyst_notes` field can be supplied.

---

# 21. CSV Import and Export

## Import

The dashboard supports CSV file upload or pasted CSV text.

The import operation supports:

- appending records;
- replacing the current dataset.

The parser recognizes the standard project columns and common aliases such as:

- `transaction_id`
- `date`
- `created_at`
- `from_vpa`
- `upi_id`
- `to_vpa`
- `merchant_vpa`
- `merchant`
- `category`
- `psp`
- `type`
- `amount`

The exact required fields and validation behavior should be checked in `storage.py`.

## Export

Use:

```powershell
python app.py export --out outputs/upi_scored.csv
```

The scored export appends:

- `risk_score`
- `risk_tier`
- `decision`
- `triggered_rules`

The triggered rules are represented as a pipe-delimited field.

---

# 22. Testing the Project

The project includes tests in the `tests/` directory.

## 22.1 Run all built-in tests

```powershell
python -m unittest discover -s tests -v
```

## 22.2 Test file responsibilities

### `tests/test_intelligence.py`

The documented coverage includes:

- synthetic scenario generation;
- graph pattern detection;
- scoring and detection metrics;
- live single-transaction scoring;
- bank health analytics;
- recurring mandate detection;
- SQLite case updates;
- CSV round-trip behavior.

### `tests/test_server.py`

The documented coverage includes:

- starting a local HTTP server on an available ephemeral port;
- serving the dashboard root;
- health endpoint;
- overview endpoint;
- transaction listing and detail endpoints;
- transaction scoring endpoint;
- case listing and status update endpoints.

## 22.3 What does a passing test mean?

A passing test means the tested behavior matched the test's expected result in that run. It does not prove that every possible real-world fraud event can be detected.

---

# 23. Understanding the Detection Metrics

The project calculates Precision, Recall, F1, False Positive Rate, and per-pattern recall.

These metrics compare system predictions with the synthetic `fraud_pattern` labels.

| Metric | Beginner explanation |
|---|---|
| True Positive (TP) | A labeled positive transaction correctly flagged |
| False Positive (FP) | A transaction flagged even though it is not labeled positive |
| False Negative (FN) | A labeled positive transaction that was not flagged |
| True Negative (TN) | A non-positive transaction correctly left unflagged |
| Precision | TP / (TP + FP) |
| Recall | TP / (TP + FN) |
| F1 score | Harmonic mean of precision and recall |
| False Positive Rate | FP / (FP + TN) |

A high recall means the system detected a large share of labeled positive examples. A high precision means a large share of flagged examples were labeled positive.

The project's benchmark uses `risk_score >= 38.0` as the prediction threshold and `fraud_pattern != "none"` as the positive ground-truth condition.

Results depend on the generated dataset, configured rules, and evaluation method.

---

# 24. Beginner Learning Roadmap

If you are new to Python, SQL, APIs, and dashboards, study the project in this order.

## Stage 1 — Understand the project

Learn:

- what UPI is;
- what a transaction is;
- what fraud detection means;
- what a VPA is;
- what the project is designed to analyze.

Goal: Explain the project's purpose in your own words.

## Stage 2 — Learn the Python foundations

Before reading all project files, understand:

1. variables;
2. strings, integers, floats, and booleans;
3. lists and dictionaries;
4. `if` / `else`;
5. `for` loops;
6. functions;
7. classes and objects;
8. imports and modules;
9. exceptions;
10. reading and writing files.

Goal: Read a simple function and explain what it does.

## Stage 3 — Read the project models

Open:

```text
src/upi_intel/models.py
```

Learn how a transaction and its assessment are represented.

Goal: Understand the fields in a transaction record.

## Stage 4 — Study the generator

Open:

```text
src/upi_intel/generator.py
```

Learn how synthetic transactions are created and how the labels are assigned.

Goal: Understand where the sample data comes from.

## Stage 5 — Learn SQLite and storage

Open:

```text
src/upi_intel/storage.py
```

Study:

- database connection;
- table creation;
- insert operations;
- select operations;
- update operations;
- CSV parsing and export.

Goal: Understand how transaction data is saved and retrieved.

## Stage 6 — Understand the pipeline

Open:

```text
src/upi_intel/pipeline.py
```

Trace how the service coordinates storage, graph analysis, scoring, analytics, and case updates.

Goal: Explain how the modules work together.

## Stage 7 — Study risk scoring

Open:

```text
src/upi_intel/risk_engine.py
```

Study one rule at a time. For each rule, identify:

1. the input fields it checks;
2. the condition;
3. the contribution to risk;
4. the explanation produced;
5. the resulting risk tier and decision.

Goal: Explain why a transaction received its score.

## Stage 8 — Study graph analysis

Open:

```text
src/upi_intel/graph_analyzer.py
```

Learn nodes, edges, directed graphs, cycles, and clusters.

Goal: Explain how the system analyzes relationships between VPAs.

## Stage 9 — Study analytics

Open:

```text
src/upi_intel/analytics.py
```

Learn aggregation, success rate, latency, merchant analysis, recurring payments, and time series.

Goal: Explain the dashboard's operational and spending metrics.

## Stage 10 — Study the API

Open:

```text
src/upi_intel/server.py
```

Learn:

- HTTP request and response;
- GET and POST;
- URL paths;
- JSON request bodies;
- status codes at a general level;
- how the server calls the pipeline.

Goal: Explain how the browser gets information from Python.

## Stage 11 — Study the frontend

Read these files in order:

1. `src/upi_intel/static/index.html`
2. `src/upi_intel/static/styles.css`
3. `src/upi_intel/static/app.js`

Goal: Understand the dashboard structure, design, API calls, and interactions.

## Stage 12 — Run and test the complete project

Run the dashboard, generate data, analyze it, export a CSV, and execute the test suite.

Goal: Demonstrate the project and explain its output.

---

# 25. Interview-Ready Project Explanation

## Short explanation

"UPI Sentinel is a Python-based UPI Transaction Intelligence System. It uses synthetic transaction data and SQLite storage to analyze transaction behavior, assign explainable risk scores, identify suspicious VPA network patterns, and calculate bank and PSP performance metrics. It provides a REST API and an interactive five-tab dashboard for transaction exploration and alert-case management."

## Main modules

If an interviewer asks about the architecture, explain:

- `generator.py` creates synthetic UPI data.
- `models.py` defines the application's data structures.
- `storage.py` stores and retrieves information using SQLite.
- `pipeline.py` coordinates the processing modules.
- `risk_engine.py` evaluates transaction risk.
- `graph_analyzer.py` analyzes VPA relationships.
- `analytics.py` calculates operational and spending metrics.
- `server.py` exposes the REST API and dashboard files.
- `cli.py` provides terminal commands.

## Questions to prepare

1. What is UPI Sentinel?
2. Why did you use Python?
3. Why did you use SQLite?
4. What is synthetic data?
5. What is a VPA?
6. What is the difference between P2P and P2M?
7. What is a risk score?
8. How does the risk engine work?
9. What is a behavioral baseline?
10. What is a z-score?
11. What is a directed graph?
12. What are graph nodes and edges?
13. What is a REST API?
14. What is the difference between GET and POST?
15. What is the purpose of CSV import/export?
16. What are Precision and Recall?
17. What does the dashboard display?
18. How are alert cases managed?
19. How do you run the unit tests?
20. What are the limitations of the project?

Only describe features you have personally run, inspected, or can explain confidently.

---

# 26. Troubleshooting

## Problem: Python command is not recognized

Check the installed Python version:

```powershell
python --version
```

If the command does not work, use the full path to the installed Python 3.13 executable.

## Problem: Dashboard page does not open

Check:

1. Did the server command finish starting?
2. Is the terminal still running?
3. Are you opening `http://127.0.0.1:8080`?
4. Is another application already using port 8080?
5. Does the terminal show an error?

## Problem: Module import error

Make sure:

- you are running the command from the project root;
- the `src/upi_intel/` folder exists;
- the project files have not been moved or renamed.

The root `app.py` is documented as adding `src/` to the Python import path.

## Problem: Database or data is missing

The default database path is:

```text
data/upi_intel.db
```

Check whether the `data/` directory exists and whether the application has permission to write to it. The database is documented as being created on first run.

## Problem: CSV import fails

Check:

- the CSV header row;
- column names;
- date/time values;
- numeric amount values;
- whether required transaction fields are present.

For the exact accepted schema and validation rules, inspect `storage.py`.

## Problem: Tests fail

Run:

```powershell
python -m unittest discover -s tests -v
```

Read the first failing test and its error message. Confirm that you are using the expected Python version and running the command from the repository root.

---

# 27. Important Scope and Limitations

1. **Synthetic data:** The generator creates artificial transaction records and labeled test scenarios.
2. **Rule-based scoring:** The documented risk engine uses configured behavioral rules and score contributions. Do not describe it as a trained machine-learning model unless the actual code contains one.
3. **No confirmed live bank integration:** The documented architecture does not establish a connection to live UPI rails, bank accounts, or payment-provider systems.
4. **Simulated decisions:** `ALLOW`, `STEP_UP_OTP`, `CHALLENGE_HOLD`, and `BLOCK` are application outputs, not proof that a real payment has been authorized, challenged, held, or blocked.
5. **Risk is not proof:** A flagged transaction is a lead for review, not a definitive finding of fraud.
6. **Benchmark scope:** Precision and recall are measured against the synthetic labels in the generated dataset.
7. **Forecast scope:** The seven-day projection is a moving-average-based estimate, not a guarantee of future transaction volume.
8. **Production readiness:** A production payment-risk platform would require additional security, privacy, access control, monitoring, operational, compliance, and real-provider integration work.

---

## Final Summary

UPI Sentinel follows a modular design:

- **Generator** creates or supplies transaction data.
- **Storage** saves the data in SQLite.
- **Pipeline** coordinates the application's services.
- **Risk Engine** evaluates individual transactions.
- **Graph Analyzer** examines relationships between VPAs.
- **Analytics** summarizes payment-rail health and spending.
- **Alert Cases** support review and case-status tracking.
- **REST API** exposes the application's data and operations.
- **Dashboard** presents the results to the user.

The best way to understand this project is to follow the data from its creation, through storage and analysis, to the API and dashboard. Study one file at a time and run the related command or test before moving to the next module.
