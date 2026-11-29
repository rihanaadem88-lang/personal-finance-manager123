# Functional Requirements: Personal Finance Manager

Actors used here match `actors.md`: User, Admin, Bank / Payment Service, Notification Service, Currency Exchange Service.

## 1. User Stories

### Account Management
| ID | Actor | User Story |
|---|---|---|
| FR-01 | User | As a user, I want to register an account so that I can use the system. |
| FR-02 | User | As a user, I want to log in and log out so that my data stays secure. |
| FR-03 | User | As a user, I want to reset my password so that I can recover my account. |
| FR-04 | User | As a user, I want to update my profile and preferred currency. |

### Income and Expense Tracking
| ID | Actor | User Story |
|---|---|---|
| FR-05 | User | As a user, I want to add an income record so that I can track my earnings. |
| FR-06 | User | As a user, I want to add an expense record with a category, amount, and date. |
| FR-07 | User | As a user, I want to edit or delete a transaction to correct mistakes. |
| FR-08 | User | As a user, I want to search and filter transactions by date, category, or amount. |
| FR-09 | User | As a user, I want to import transactions from my bank so that I don't enter them manually. |

### Budgets and Goals
| ID | Actor | User Story |
|---|---|---|
| FR-10 | User | As a user, I want to set a monthly budget per category so that I can control spending. |
| FR-11 | User | As a user, I want to be alerted when I approach or exceed a budget. |
| FR-12 | User | As a user, I want to create and track savings goals. |
| FR-13 | User | As a user, I want to set bill reminders so that I never miss a payment. |

### Reports
| ID | Actor | User Story |
|---|---|---|
| FR-14 | User | As a user, I want to view a summary of income, expenses, and balance for a period. |
| FR-15 | User | As a user, I want to view charts of spending by category. |
| FR-16 | User | As a user, I want to export reports as PDF or CSV. |

### Multi-Currency
| ID | Actor | User Story |
|---|---|---|
| FR-17 | User | As a user, I want transactions in foreign currencies converted automatically using current exchange rates. |

### Administration
| ID | Actor | User Story |
|---|---|---|
| FR-18 | Admin | As an admin, I want to view, deactivate, or delete user accounts. |
| FR-19 | Admin | As an admin, I want to manage default expense categories. |
| FR-20 | Admin | As an admin, I want to configure system settings such as notification options. |

### External Services
| ID | Actor | Requirement |
|---|---|---|
| FR-21 | Bank / Payment Service | The system shall retrieve transaction data and balances from the bank service. |
| FR-22 | Notification Service | The system shall send budget alerts and bill reminders by email or SMS. |
| FR-23 | Currency Exchange Service | The system shall fetch exchange rates from the currency service. |

## 2. Use Case List

| ID | Use Case | Primary Actor | Secondary Actor(s) |
|---|---|---|---|
| UC-01 | Register Account | User | |
| UC-02 | Login | User | |
| UC-03 | Reset Password | User | Notification Service |
| UC-04 | Manage Profile | User | |
| UC-05 | Add Income | User | |
| UC-06 | Add Expense | User | Currency Exchange Service |
| UC-07 | Edit / Delete Transaction | User | |
| UC-08 | Search Transactions | User | |
| UC-09 | Import Bank Transactions | User | Bank / Payment Service |
| UC-10 | Set Budget | User | |
| UC-11 | Receive Budget Alert | User | Notification Service |
| UC-12 | Manage Savings Goals | User | |
| UC-13 | Set Bill Reminder | User | Notification Service |
| UC-14 | View Reports | User | |
| UC-15 | Export Report | User | |
| UC-16 | Manage Users | Admin | |
| UC-17 | Manage Categories | Admin | |
| UC-18 | Configure System Settings | Admin | |

## 3. Suggested Use Cases for Activity and Sequence Diagrams

These are the most important, covering different parts of the system:

1. **Login** (UC-02)
2. **Add Expense** (UC-06)
3. **Set Budget and Receive Alert** (UC-10 / UC-11)
4. **Import Bank Transactions** (UC-09)

## 4. Non-Functional Requirements (brief)

- **Security:** passwords are stored hashed; users can only see their own data.
- **Usability:** a new user can record a transaction within three steps.
- **Performance:** reports load within 3 seconds for up to 10,000 transactions.
- **Reliability:** data is backed up daily.
