# Personal Finance Manager – Phase 2: Requirements Analysis & UML Modeling

**Course:** Software Engineering Tools and Practice (SEng5331)
**Project:** Personal Finance Manager (PFM)
**Description:** A desktop/web application that helps individuals record income and expenses, set budgets and savings goals, and view reports on their financial health.

---

## 1. Actors

| # | Actor | Type | Description |
|---|-------|------|-------------|
| 1 | **User** | Primary | A person who manages personal finances: registers, records transactions, sets budgets and goals, and views reports. |
| 2 | **Administrator** | Primary | Maintains the system: manages user accounts and backs up data. |
| 3 | **Notification Service** | External system (secondary) | Email/SMS/push service that delivers budget and goal alerts. |
| 4 | **Exchange Rate Service** | External system (secondary) | Supplies currency exchange rates for foreign-currency transactions. |

---

## 2. Functional Requirements

### 2.1 User Stories

| ID | Actor | User Story |
|----|-------|-----------|
| FR-01 | User | As a user, I want to **register an account** so that my financial data is stored privately. |
| FR-02 | User / Admin | As a user, I want to **log in and log out** securely so that only I can access my data. |
| FR-03 | User | As a user, I want to **manage my profile** (name, email, password, default currency). |
| FR-04 | User | As a user, I want to **manage financial accounts** (cash, bank, mobile money) with opening balances. |
| FR-05 | User | As a user, I want to **manage categories** (e.g., Food, Transport, Salary) to organize transactions. |
| FR-06 | User | As a user, I want to **record income and expense transactions** so my balance stays accurate. |
| FR-07 | User | As a user, I want to **edit or delete a transaction** to correct mistakes. |
| FR-08 | User | As a user, I want to **create a budget** for a category and period (weekly/monthly) with a spending limit. |
| FR-09 | User | As a user, I want to **monitor my budgets** and see how much I have spent versus the limit. |
| FR-10 | User | As a user, I want to **receive an alert** when I reach or exceed a budget limit. |
| FR-11 | User | As a user, I want to **set a savings goal** (target amount and date). |
| FR-12 | User | As a user, I want to **track savings-goal progress**. |
| FR-13 | User | As a user, I want to **generate reports** (income vs. expense, spending by category) for a date range. |
| FR-14 | User | As a user, I want to **export reports** to PDF or CSV. |
| FR-15 | User | As a user, I want to **convert foreign-currency amounts** using current exchange rates. |
| FR-16 | Administrator | As an administrator, I want to **manage users** (view, deactivate, reset passwords). |
| FR-17 | Administrator | As an administrator, I want to **back up system data** to prevent data loss. |

### 2.2 Non-Functional Requirements (summary)

- **Security:** Passwords stored as salted hashes; account locked after 5 failed logins.
- **Usability:** A transaction can be recorded in no more than 3 steps.
- **Reliability:** Daily automatic backup; account balances must remain consistent with transactions.
- **Performance:** Reports for one year of data are generated in under 5 seconds.

---

## 3. Use Case Diagram

One diagram for the entire system, showing all actors and their relationships to the use cases (including `«include»` and `«extend»`).

![Use Case Diagram](00_use_case_diagram.png)

*Note: all use cases except "Register Account" and "Login" require the actor to be authenticated.*

---

## 4. Behavioral Diagrams for Selected Use Cases

The four most important use cases were selected: **Login**, **Record Transaction**, **Create Budget**, and **Generate Report**.

### UC-1: Login

| Field | Description |
|-------|-------------|
| Actor | User, Administrator |
| Precondition | Actor has a registered, active account. |
| Main flow | 1. Actor enters username and password. 2. System validates input. 3. System finds the user and verifies the password hash. 4. System creates a session. 5. System displays the dashboard. |
| Alternative flows | Invalid input → error shown. Unknown user or wrong password → "Invalid credentials"; failed-attempt counter increases; at 5 failures the account is locked. |
| Postcondition | Actor is authenticated with an active session. |

**Activity Diagram**
![UC-1 Activity](UC1_login_activity.png)

**Sequence Diagram**
![UC-1 Sequence](UC1_login_sequence.png)

### UC-2: Record Transaction

| Field | Description |
|-------|-------------|
| Actor | User (secondary: Notification Service) |
| Precondition | User is logged in and has at least one account and category. |
| Main flow | 1. User selects "Add Transaction". 2. User enters type, amount, date, category, account, note. 3. System validates data. 4. System saves the transaction and updates the account balance. 5. System checks the category budget; if the limit is reached, an alert is sent. 6. System shows confirmation. |
| Alternative flows | Invalid data → validation errors shown, user re-enters. |
| Postcondition | Transaction stored; account balance updated; alert sent if the budget was exceeded. |

**Activity Diagram**
![UC-2 Activity](UC2_record_transaction_activity.png)

**Sequence Diagram**
![UC-2 Sequence](UC2_record_transaction_sequence.png)

### UC-3: Create Budget

| Field | Description |
|-------|-------------|
| Actor | User |
| Precondition | User is logged in and the category exists. |
| Main flow | 1. User selects "Create Budget". 2. User chooses category, period, and limit. 3. System validates data and checks no duplicate budget exists. 4. System saves the budget. 5. System computes current spending and displays progress. |
| Alternative flows | Invalid data → errors shown. Duplicate budget → "Budget already exists". |
| Postcondition | Budget is stored and monitored for the chosen period. |

**Activity Diagram**
![UC-3 Activity](UC3_create_budget_activity.png)

**Sequence Diagram**
![UC-3 Sequence](UC3_create_budget_sequence.png)

### UC-4: Generate Report

| Field | Description |
|-------|-------------|
| Actor | User |
| Precondition | User is logged in. |
| Main flow | 1. User selects report type and date range. 2. System validates the range and retrieves transactions. 3. System aggregates totals by category and computes income vs. expense. 4. System displays charts and tables. 5. (Optional) User exports to PDF/CSV. |
| Alternative flows | Invalid date range → error. No data → "No data available". |
| Postcondition | Report displayed; exported file downloaded if requested. |

**Activity Diagram**
![UC-4 Activity](UC4_generate_report_activity.png)

**Sequence Diagram**
![UC-4 Sequence](UC4_generate_report_sequence.png)

---

## 5. Suggested Work Division (Group of 5)

| Member | Task |
|--------|------|
| Member 1 | Actors, functional requirements, use case diagram |
| Member 2 | UC-1 Login: activity + sequence diagrams |
| Member 3 | UC-2 Record Transaction: activity + sequence diagrams |
| Member 4 | UC-3 Create Budget: activity + sequence diagrams |
| Member 5 | UC-4 Generate Report: activity + sequence diagrams; assemble and push `docs/` folder |

> Each member should commit their own files on their own branch with clear commit messages (e.g., "Add activity and sequence diagrams for Record Transaction").
