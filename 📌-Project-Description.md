## 🔑 Key Features

### 💼 Wallet Management  
Create and manage **multiple wallets** tailored to your financial goals. Monitor real-time balances, track transaction histories and perform **fund transfers** securely between wallets. Each transaction updates wallet states instantly, maintaining high data consistency.

### 📂 Category Management  
Define, customize and manage your own **income and expense categories**. Organize your financial records with precise categorization for granular insights and better budgeting. Categories can be edited, merged or deleted as your financial needs evolve.

### 💸 Income & Expense Tracking  
Easily **add, edit or remove transactions** with support for detailed descriptions, notes and accurate timestamps. Each transaction can be **linked to specific wallets and categories**, helping you maintain a comprehensive and searchable financial history.

### 📊 Analytics & Reports  
Gain deep insights into your financial habits with **visual breakdowns and trends**. Track your spending patterns over time with interactive charts and graphs. Analyze your data by wallet, category or time period to identify areas for financial improvement.

### 🏦 Loan Management  
Track and manage **loans seamlessly within the app**. You can:
- **Send loan requests** to other users or entities.
- **Accept or reject incoming loan requests** with full transparency.
- **Claim or repay loans** with installments.
- Maintain a **clear ledger of active, pending and closed loans** to prevent financial miscommunication.

This feature ensures smooth coordination between lenders and borrowers and integrates directly into your wallet and transaction history for complete financial visibility.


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
