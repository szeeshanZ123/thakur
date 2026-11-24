# ⚓ Captain's Treasure Ledger

An automated financial management system, dividend distribution engine, and immutable treasury audit platform tailored to pirate economics.

---

## 🏴‍☠️ Project Overview

**Captain's Treasure Ledger** serves as the authoritative source of truth for maritime treasure expeditions. Built with high precision, it ensures absolute financial transparency, eliminates floating-point rounding errors, protects against fraud via an append-only immutable audit ledger, and enables fair, deterministic dividend sharing for pirate crews.

### Key Capabilities
- **Exact Integer Financial Precision:** All monetary amounts are recorded in **integer minor units (paise)** where $₹1.00 = 100\text{ paise}$. Zero floating-point math anywhere in canonical accounting.
- **Proportional Integer Dividend Engine:** Ranks are configured with integer share units ($100\text{ units} = 1.0\times\text{ share}$, $200 = 2.0\times$, $50 = 0.5\times$). Payouts strictly guarantee that $\sum \text{payouts} = \text{Distributable Profit}$ with deterministic remainder tie-breaking (no lost paise).
- **Append-Only Immutable Ledger:** `TransactionLog` is strictly append-only. Historical transactions are never mutated or deleted; corrections are handled via explicit `REVERSAL` or `CORRECTION` postings.
- **Historical Snapshot Preservation:** Finalized payouts record historical `share_weight_units_used` snapshots, ensuring future crew promotions or rank changes do not distort historical records.
- **Treasury Analytics & KPIs:** High-performance analytics computing margins, expense distributions in basis points ($10000\text{ bps} = 100.00\%$), voyage profitability rankings, and lifetime crew earnings.
- **Exportable Voyage Manifests:** One-click read-only JSON & CSV manifest exports with built-in spreadsheet formula injection defense (`=`, `+`, `-`, `@` sanitization).
- **Hardened Security & CORS:** Configurable CORS origins, server-side role-based authorization (`admin`, `captain`, `crew`), and safe error handling.

---

## 🏗 System Architecture

```text
       ┌────────────────────────────────────────────────────────┐
       │             Frontend Clients (Web / Chart.js)          │
       └──────────────────────────┬─────────────────────────────┘
                                  │ JSON REST APIs
                                  ▼
       ┌────────────────────────────────────────────────────────┐
       │                  FastAPI Backend Gateway               │
       │   - Configurable CORS Middleware                       │
       │   - Server-Side Role Guards (admin, captain, crew)     │
       │   - Pydantic v2 Request / Response Validation          │
       └───────┬────────────────────────────────────────┬───────┘
               │                                        │
               ▼                                        ▼
┌──────────────────────────────┐        ┌──────────────────────────────┐
│   Core Financial Services    │        │  Treasury Analytics & Export │
│ - Financial Engine (Paise)   │        │ - KPI & Margin Aggregators   │
│ - Append-Only Ledger Posting │        │ - Category Basis Points      │
│ - Zero-Loss Dividend Engine  │        │ - Read-Only JSON / CSV Safe  │
│ - Snapshot & Remainder Match │        │ - Time-Series Projections    │
└──────────────┬───────────────┘        └──────────────┬───────────────┘
               │                                        │
               └───────────────────┬────────────────────┘
                                   │
                                   ▼
       ┌────────────────────────────────────────────────────────┐
       │            SQLAlchemy 2.0 Relational Layer             │
       │  - SQLite (PRAGMA foreign_keys=ON) / PostgreSQL        │
       │  - Tables: Rank, CrewMember, Voyage, Expense,          │
       │            TransactionLog, Payout                      │
       └────────────────────────────────────────────────────────┘
```

---

## 🛠 Tech Stack

- **Backend Framework:** FastAPI (Python 3.10+)
- **Database ORM:** SQLAlchemy 2.0
- **Validation & Schemas:** Pydantic v2
- **Data Engine & Analysis:** Pandas, NumPy
- **Database Engine:** SQLite (Local development) / PostgreSQL compatible
- **Testing & Verification:** Pytest
- **Documentation:** OpenAPI / Swagger UI

---

## 📋 Financial & Mathematical Invariants

### 1. Integer Minor Units (Paise)
```text
₹100.00   = 10,000 paise
₹150.75   = 15,075 paise
₹1,000.00 = 100,000 paise
```

### 2. Profit Reconciliation Invariant
$$\text{Net Profit} = \text{Effective Revenue} - \text{Effective Expenses}$$
$$\text{Distributable Profit} = \max(\text{Net Profit}, 0)$$

### 3. Exact Zero-Loss Dividend Allocation
For each active crew member with weight $w_i$:
$$\text{base\_payout}_i = \left\lfloor \frac{\text{Distributable Profit} \times w_i}{\sum w} \right\rfloor$$
$$\text{remainder} = \text{Distributable Profit} - \sum \text{base\_payout}$$
The remainder paise are deterministically awarded 1 paise each to crew sorted by descending fractional remainder, with crew ID ascending as the tie-breaker.
$$\sum_{i} \text{payout}_i = \text{Distributable Profit}$$

---

## 🚀 Getting Started

### 1. Prerequisites
- Python 3.10, 3.11, 3.12, 3.13, or 3.14
- `pip` package manager

### 2. Clone & Setup Virtual Environment
```bash
# Clone the repository
git clone <repo-url>
cd Thakur

# Create and activate virtual environment
python -m venv .venv

# On Windows:
.venv\Scripts\activate
# On Linux / macOS:
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Environment Configuration
Create a `.env` file in the root directory:
```bash
cp .env.example .env
```
Default local settings:
```ini
BACKEND_HOST=0.0.0.0
BACKEND_PORT=8000
BACKEND_URL=http://localhost:8000
ENVIRONMENT=development
DEBUG=True

CORS_ORIGINS=http://localhost:3000,http://localhost:5173,http://localhost:8000,http://127.0.0.1:3000,http://127.0.0.1:5500
FRONTEND_URL=http://localhost:3000

DATABASE_URL=sqlite:///./data/treasure_ledger.db
```

---

## ⚓ Seeding Demo Data

To populate the database with realistic pirate economics data (standard ranks, crew members, completed voyages, categorized expenses, and finalized dividends):

```bash
python -m backend.seed_demo
```

Output:
```text
==================================================
CAPTAIN'S TREASURE LEDGER - DEMO DATA SEEDER
==================================================
[1/5] Seeding standard pirate ranks with integer share weights...
     + Rank: Captain         | Weight: 200 units (2.00x)
     + Rank: Quartermaster   | Weight: 150 units (1.50x)
     + Rank: First Mate      | Weight: 150 units (1.50x)
     + Rank: Gunner          | Weight: 100 units (1.00x)
     + Rank: Deckhand        | Weight:  50 units (0.50x)
     + Rank: Powder Monkey   | Weight:  25 units (0.25x)

[2/5] Seeding crew roster (active and inactive)...
[3/5] Seeding Voyage 1: 'The Spanish Galleon Raid' (Completed & Finalized)...
[4/5] Seeding Voyage 2: 'Isla de Muerta Expedition' (Completed & Finalized)...
[5/5] Seeding Voyage 3: 'Siren's Cove Voyage' (In Progress)...
==================================================
[SUCCESS] DEMO SEEDING COMPLETED SUCCESSFULLY!
==================================================
```

---

## 🏃 Running the Application

### Start Backend API Server
```bash
python -m backend.main
# or
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

### Interactive API Documentation (Swagger / OpenAPI)
Open your browser and navigate to:
- **Swagger UI:** [http://localhost:8000/docs](http://localhost:8000/docs)
- **ReDoc:** [http://localhost:8000/redoc](http://localhost:8000/redoc)
- **Health Check:** [http://localhost:8000/health](http://localhost:8000/health)

---

## 🧪 Running the Test Suite

Run the full automated test suite (all 10 test modules covering models, schemas, CRUD, financial engine, dividend engine, analytics, exports, and end-to-end integration):

```bash
pytest
# or with Python executable directly:
python -m pytest
```

---

## 📡 API Reference Overview

| Router Prefix | Tag | Description |
| :--- | :--- | :--- |
| `/api/ranks` | **Ranks** | Manage rank hierarchy and integer share weight units ($100 = 1.0\times$). |
| `/api/crew` | **Crew** | Manage crew members, rank assignments, active status, and running balances. |
| `/api/voyages` | **Voyages** | Track expeditions, post gross loot revenue, and check financial summaries. |
| `/api/expenses` | **Expenses** | Record categorized operational debits (provisions, ammunition, repairs). |
| `/api/transactions` | **Transactions** | Append-only ledger audit trail, debit/credit postings, reversals, corrections. |
| `/api/payouts` | **Payouts** | Dividend previews, zero-loss dividend finalization, historical snapshots. |
| `/api/analytics` | **Analytics** | Treasury KPIs, expense basis points, voyage profitability, time-series. |
| `/api/exports` | **Exports** | Read-only JSON & formula-safe CSV voyage manifest downloads. |
| `/api/ai/*` | **AI** | Contextual LLM generation with fallback mock support. |
| `/api/ml/*` | **ML** | Tabular machine learning training and batch prediction. |

---

## 🔒 Security & Audit Guarantees

1. **Immutable Ledger:** No `UPDATE` or `DELETE` endpoints exist on transaction logs. Corrections require explicit reversing entries.
2. **Formula Injection Defense:** All CSV exports sanitize potential spreadsheet formula execution triggers (`=`, `+`, `-`, `@`).
3. **Strict Authorization:** Crew members are strictly prohibited from revenue postings, expense records, dividend finalizations, and ledger corrections.
4. **Isolated Environments:** Database sessions and transactions rollback automatically on any intermediate failure.

---

## 📜 License & Compliance

Built for transparency, accountability, and fair treasure distribution. All rights reserved by the Captain's Treasury Fleet.
P r o j e c t   m a i n t e n a n c e   u p d a t e  
 