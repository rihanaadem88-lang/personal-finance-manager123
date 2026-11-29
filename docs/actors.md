# Actors: Personal Finance Manager

An actor is a role or external system that interacts with the system from outside it.

## Primary Actors

| Actor | Description | Main Goals |
|---|---|---|
| User | A person who manages their own personal finances | Register and log in, record income and expenses, set budgets and savings goals, view reports |
| Admin | A person who maintains the system | Manage user accounts, manage expense categories, configure system settings |

## Secondary Actors

| Actor | Description | Interaction with the System |
|---|---|---|
| Bank / Payment Service | External financial system | Provides transaction data and account balances |
| Notification Service | External email/SMS provider | Receives requests to send budget alerts and bill reminders |
| Currency Exchange Service | External rates provider | Supplies exchange rates for multi-currency transactions |

## Summary

| Actor | Type |
|---|---|
| User | Primary |
| Admin | Primary |
| Bank / Payment Service | Secondary |
| Notification Service | Secondary |
| Currency Exchange Service | Secondary |
