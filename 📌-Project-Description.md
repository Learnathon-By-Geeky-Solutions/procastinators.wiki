# Key Features
* Wallet Management : 
Maintain multiple wallets, track balances, and transfer funds among them.
* Category Management :
Add, edit or delete categories to track and classify your income and expenses
* Income & Expense Tracking : 
Add, edit or delete transactions (amount, additional note, date/time), link them to with relevant categories and wallets
* Analytics & Reports :
View category-wise breakdowns and trend charts to understand your income and spending over time.


# Architectural Overview
* Deployment Model: Monolith Architecture
* Code Organiztion: Clean Architecture
* Design Patterns: Mediator, CQRS, Repository

# Repository Structure

```text
FinanceTracker.sln
backend/
├── src
│   ├── FinanceTracker.Api/
│   │   └── Controllers/
│   ├── FinanceTracker.Application/
│   │   └── [any-entity]/
│   │       ├── Commands/
│   │       ├── Queries/
│   │       └── Dtos/
│   ├── FinanceTracker.Domain/
│   │   ├── Constants/
│   │   ├── Entities/
│   │   └── Exceptions/
│   └── FinanceTracker.Infrastructure/
│       ├── Persistence/
│       ├── Migrations/
│       └── Repositories/
└── tests/
    ├── FinanceTracker.Api.Tests/
    └── FinanceTracker.Application.Tests/
frontend/
└── finance-tracker/
```