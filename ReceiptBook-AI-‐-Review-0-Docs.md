# ReceiptBooks AI: Review 0

**Project-Based Learning | Financial Accounting and Business Analytics**

| | |
|---|---|
| **Project title** | ReceiptBooks AI: A Guardrailed AI Accounting Copilot for Small Businesses |
| **Team** | Gokul R (24CB0014), Sairam S (24CB0302) |
| **Subject** | Financial Accounting and Business Analytics |
| **Guide** | TBD |
| **Review** | Review 0 (idea, design, and planning) |
| **Status** | Idea finalized, design and plan complete. Prototype build starts for Review 1. |

---

## 1. Summary of Work Done in Review 0

- [x] Explored and shortlisted project ideas in financial accounting and business analytics
- [x] Selected and refined the final idea (from a receipt-OCR bot to an AI accounting copilot)
- [x] Defined problem statement, research gap, and objectives
- [x] Designed system architecture and the guardrail (rules engine) approach
- [x] Designed the accounting model (chart of accounts, double-entry rules, GST handling)
- [x] Designed the database schema and mock data strategy
- [x] Chose the technology stack
- [x] Defined the evaluation plan and success metrics
- [x] Prepared the business case (pricing and break-even)
- [x] Prepared the project plan, risks, and a detailed prototype build specification
- [x] Prepared the Review 0 presentation (8 slides)

---

## 2. Problem Statement

Small businesses and freelancers record transactions in UPI and bank statements, chat messages, and spreadsheets. As a result, their books are late, incorrect, or missing. This causes delayed financial visibility, reconciliation errors, GST and tax mistakes, and poor cash-flow decisions. Hiring an accountant for daily entry is too costly, and full accounting software is too complex.

**Research question:** How can AI automate bookkeeping while guaranteeing accounting correctness?

### Research gap

| Approach | Strength | Weakness |
|---|---|---|
| Traditional accounting software | Correct, rule-based | Manual entry, no intelligence |
| LLM-only bookkeeping tools | Flexible with unstructured input | Hallucination-prone, no accounting guarantees |
| **ReceiptBooks AI (ours)** | LLM flexibility **plus** deterministic accounting validation | Prototype stage |

---

## 3. Idea Evolution

| Stage | Idea | Decision |
|---|---|---|
| 1 | General financial analysis topics | Too common |
| 2 | Automated financial health reports for small businesses | Found too routine |
| 3 | Receipt-to-books bot (OCR based) | Useful but just another OCR project |
| 4 | **ReceiptBooks AI**: an AI accounting copilot with a rules-engine guardrail, reconciliation, analytics, forecasting, and natural-language queries | **Selected** |

---

## 4. Proposed Solution

**Core principle: AI proposes, accounting rules dispose.**

1. An AI agent parses inputs (bank/UPI statement lines, plain messages, optional receipts) into a structured journal-entry proposal.
2. A deterministic rules engine validates every proposal.
3. Valid, high-confidence entries post automatically. Everything else goes to a human approval queue.

### Objectives

1. Automate posting of journal entries from unstructured inputs
2. Guarantee a balanced, append-only ledger (debits = credits)
3. Auto-reconcile bank statements with the ledger
4. Answer natural-language business questions grounded in ledger data
5. Forecast cash flow and explain monthly variances
6. Detect anomalies and duplicates
7. Build a viable business case for the product

---

## 5. System Architecture

```mermaid
flowchart TD
  A["Inputs: bank/UPI CSV, messages, optional receipt"] --> B["Ingestion and normalization"]
  B --> C["AI Agent: proposes journal entry (structured JSON)"]
  C --> D{"Rules Engine V1 to V9"}
  D -- "valid and confident" --> E["Ledger: SQLite, append-only"]
  D -- "fails or low confidence" --> F["Human approval queue"]
  F -- "approved or edited" --> E
  E --> G["Bank reconciliation"]
  E --> H["Financial statements and ratios"]
  E --> I["Anomaly monitor"]
  E --> J["Forecast and what-if"]
  E --> K["Ask Your Books"]
  E --> L["Audit log: hash chain"]
  G --> M["Streamlit dashboard and chat"]
  H --> M
  I --> M
  J --> M
  K --> M
  L --> M
```

### Rules engine (guardrail)

| Rule | Check | Severity |
|---|---|---|
| V1 | Debits equal credits | BLOCK |
| V2 | Accounts exist and are active | BLOCK |
| V3 | At least 2 lines, one side per line, positive amounts | BLOCK |
| V4 | GST split is correct | BLOCK |
| V5 | Accounting period open, date not in the future | BLOCK |
| V6 | Duplicate check (same amount and party within 3 days) | REVIEW |
| V7 | Payment mode consistent with credit side | REVIEW |
| V8 | Confidence at or above threshold (0.80) | REVIEW |
| V9 | Amount sanity versus category history | REVIEW |

---

## 6. Planned Modules

| Module | Technique |
|---|---|
| AI posting agent | LLM with structured (JSON) output, validated by pydantic; offline mock provider for demos |
| Approval queue | Human-in-the-loop with a learning loop from corrections |
| Bank reconciliation | Amount, date, and fuzzy-text scoring (rapidfuzz) with one-to-one Hungarian matching (SciPy) |
| Financial statements | Income statement, balance sheet, cash flow, ratio analysis, Excel export |
| Period close | Checklist, depreciation adjustment, period locking |
| Anomaly detection | Isolation Forest, IQR rule, duplicate detector |
| Variance analysis | Budget vs actual with commentary and a numeric-consistency guard |
| Forecast and what-if | SARIMAX / Exponential Smoothing with backtest; price, payment-delay, and cost scenarios |
| Ask Your Books | Natural language to read-only SQL with an authorizer, approved views, and cited ledger entries |
| Audit trail | SHA-256 hash chain for tamper evidence |

---

## 7. Accounting Design

- **Double-entry bookkeeping** with a starter chart of accounts (assets, liabilities, equity, income, expenses)
- **Append-only ledger:** corrections are made only through reversal entries
- **Money stored as integer paise** to avoid floating-point errors
- **GST handling:** input credit and output payable (illustrative rates, configurable)
- **Reports:** ledger, trial balance, income statement, balance sheet, cash flow, GST summary
- **Accounting equation check:** Assets = Liabilities + Equity for every month

---

## 8. Technology Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 |
| Database | SQLite (transactions, triggers, views, read-only mode) |
| Data and analysis | pandas, NumPy, SciPy |
| ML and forecasting | scikit-learn, statsmodels |
| Text matching | rapidfuzz |
| Validation | pydantic v2 |
| UI and charts | Streamlit, Plotly |
| Export | openpyxl |
| AI provider | Mock (default, offline), optional Gemini or Claude API |
| Testing | pytest |

---

## 9. Data Strategy (Mocked)

- Demo business: **Brew & Bites Cafe**, Chennai (fictional)
- 12 months of simulated data (Dec 2025 to Nov 2026), deterministic with `SEED=42`
- About 900 bank lines and 220 owner messages, plus ground-truth labels
- Seeded faults for measurable evaluation: duplicates, reconciliation mismatches, outlier expenses, ambiguous narrations, and typo messages
- History is processed through the real pipeline, and the last month is left raw for a live demo

---

## 10. Evaluation Plan

Three modes are compared on the same data: **Rules-only**, **LLM-only** (no validation), and **Hybrid** (ours).

| Metric | Method |
|---|---|
| Posting correctness | Match against ground-truth accounts and amounts |
| Ledger error rate | Invalid or wrong entries that reach the ledger (target: 0 invalid for Hybrid) |
| Auto-post and review rate | Share auto-posted versus queued |
| Reconciliation precision and recall | Against seeded matches and mismatches |
| Anomaly precision, recall, F1 | Against seeded outliers and duplicates |
| Forecast error | MAPE and sMAPE versus a naive baseline on the last 30 days |
| Ask Your Books accuracy | 30 questions with independently computed answers |
| Month-close time | Manual baseline versus system time |

An error-rate sweep (0, 5, 10, and 20 percent injected LLM errors) will show the guardrail effect. All results are labeled as produced with a simulated LLM.

---

## 11. Business Case

| Plan | Price (assumption) |
|---|---|
| Free | Rs 0, limited entries |
| Starter | Rs 299 per month |
| Accountant | Rs 999 per month |

**Break-even (illustrative):** fixed cost Rs 20,000 per month divided by contribution margin Rs 239 per user (Rs 299 price minus Rs 60 variable cost) gives about **84 paying users**.

Target users are small shop owners, freelancers, student startups, and small accounting practices. These figures are assumptions to be validated with market research.

---

## 12. Project Plan

| Phase | Focus |
|---|---|
| 1 | Schema, ledger, audit chain, rules engine, tests |
| 2 | Mock data generator, ground truth, seeded faults |
| 3 | AI providers, ingestion pipeline, approval queue |
| 4 | Reconciliation, statements, ratios, period close |
| 5 | Anomaly detection, variance analysis, forecast, what-if |
| 6 | Ask Your Books with guardrails |
| 7 | Streamlit app (13 pages) and demo controls |
| 8 | Evaluation harness and business case page |
| 9 | Documentation, screenshots, final QA |

---

## 13. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| LLM errors or hallucination | Rules-engine guardrail, approval queue, error-rate testing |
| Scope too large | Phased build with P0 and P1 priorities; mock data and offline mode |
| Unsafe generated SQL | Read-only connection, SELECT-only authorizer, approved views, row limit, timeout |
| Privacy of financial data | Mock data only in the prototype; production would need encryption and access control |
| Results look overstated | All simulated results are clearly labeled |

---

## 14. Deliverables of Review 0

- Problem statement, research gap, and objectives
- System architecture and rules specification
- Prototype build specification (detailed, hand-off ready)
- Technical overview and code guide
- Review 0 presentation (8 slides)

---

## 15. Next Steps (Review 1)

- [ ] Working prototype with mocked data (ledger, rules engine, AI pipeline, approval queue)
- [ ] Reconciliation, statements, and dashboard
- [ ] Anomaly detection, forecast, and Ask Your Books
- [ ] Evaluation results (simulated LLM) and demo

---

## 16. Team

| Member | Roll Number |
|---|---|
| Gokul R | 24CB0014 |
| Sairam S | 24CB0302 |