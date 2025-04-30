## 🚀 Key Features

- **💼 Wallet Management**  
  Create and manage multiple wallets, monitor balances in real-time, and transfer funds between wallets with ease.

- **📂 Category Management**  
  Define and organize your own categories to effectively classify and track income and expenses.

- **💸 Income & Expense Tracking**  
  Add, update, or remove transactions with support for notes and timestamps. Associate each transaction with a relevant category and wallet.

- **📊 Analytics & Reports**  
  Visualize your financial activity with category-wise breakdowns and trend charts to better understand spending and income patterns.

---

## 🏗️ Architectural Overview

- **Deployment Model**: Monolithic Architecture  
- **Code Organization**: Clean Architecture Principles  
- **Design Patterns Used**:
  - Mediator
  - CQRS (Command Query Responsibility Segregation)
  - Repository Pattern

---

## 📁 Application Architecture

<div align="center">
  <img src="https://github.com/user-attachments/assets/7ee546e8-9ef7-4438-8e87-f933cb67dfa0" alt="Centered Image"/>
</div>

---

## 📁 Repository Structure

```
FinanceTracker.sln
├── backend/
│   ├── src/
│   │   ├── FinanceTracker.Api/
│   │   │   └── Controllers/                 # API endpoints
│   │   ├── FinanceTracker.Application/
│   │   │   └── [EntityName]/
│   │   │       ├── Commands/               # Create/Update/Delete operations
│   │   │       ├── Queries/                # Read operations
│   │   │       └── Dtos/                   # Data Transfer Objects
│   │   ├── FinanceTracker.Domain/
│   │   │   ├── Constants/                  # Static values and keys
│   │   │   ├── Entities/                   # Core domain models
│   │   │   └── Exceptions/                 # Custom domain exceptions
│   │   └── FinanceTracker.Infrastructure/
│   │       ├── Persistence/                # Database context and configuration
│   │       ├── Migrations/                 # EF Core migrations
│   │       └── Repositories/               # Data access logic
│
├── tests/
│   ├── FinanceTracker.Api.Tests/           # Unit & integration tests for API
│   └── FinanceTracker.Application.Tests/   # Unit tests for application logic
│
└── frontend/
    └── finance-tracker/                    # Frontend project (e.g., React/Vite)
```
