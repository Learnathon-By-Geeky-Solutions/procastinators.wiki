# 🧩 System Architecture: Finance Tracker

This system is designed to help users manage personal transactions and track loans using categorized wallets. Below is the high-level architecture based on the core entities in the ERD.

---

## 👤 User Module

**Entity: `User`**

- Each user can:
  - Own multiple **wallets**
  - Define personal **categories** for transactions
  - Make **transactions**
  - **Lend** or **borrow** loans

### Key Attributes
- `User_ID` (PK)
- `Username`
- `Email`
- `Password_Hash`
- `Registered_At`

---

## 💼 Wallet Module

**Entity: `Wallet`**

- Represents different types of user wallets (e.g., cash, bank account).
- A user can have multiple wallets.
- A wallet is the source or destination of transactions.

### Key Attributes
- `Wallet_ID` (PK)
- `Type` (e.g., cash, bank, digital)
- `Name`
- `Balance`
- `Currency`
- `User_ID` (FK)

---

## 🔁 Personal Transaction Module

**Entity: `Personal_Transaction`**

- Logs each transaction made by a user.
- Transactions belong to a **wallet** and are categorized.

### Key Attributes
- `Transaction_ID` (PK)
- `Transaction_Type` (e.g., debit, credit)
- `Amount`
- `Timestamp`
- `Note`
- `Wallet_ID` (FK)
- `Category_ID` (FK)
- `User_ID` (FK)

---

## 🗂️ Category Module

**Entity: `Personal_Category`**

- Custom tags for organizing user transactions.
- Helps group transactions into meaningful segments.

### Key Attributes
- `Category_ID` (PK)
- `Title`
- `Default_Transaction_Type`
- `User_ID` (FK)

---

## 💸 Loan Management Module

**Entity: `Loan`**

- Represents a loan between two users: lender and borrower.
- Tracks loan lifecycle from issue to repayment.

### Key Attributes
- `Loan_ID` (PK)
- `Amount`
- `Note`
- `Issued_At`
- `Due_Date`
- `Status` (e.g., pending, paid)
- `Lender_ID` (FK to User)
- `Borrower_ID` (FK to User)
- `Is_Borrower_Registered`

**Entity: `Installment`**

- Used to log loan repayments in parts.
- Each installment is associated with one loan.

### Key Attributes
- `Installment_ID` (PK)
- `Loan_ID` (FK)
- `Timestamp`
- `Amount`
- `Note`

---

## 🔗 Entity Relationships Summary

- A `User` owns multiple `Wallets`.
- A `Wallet` contains multiple `Personal_Transactions`.
- A `User` defines multiple `Personal_Categories`.
- A `Personal_Transaction` is categorized using `Personal_Category`.
- A `User` can lend or borrow multiple `Loans`.
- A `Loan` is repaid in multiple `Installments`.

---

## 🏛️ System Layers Overview

### 1. **Presentation Layer**
- User Interface (Next.js Frontend)
- Communicates with API for user actions: login, manage wallets, record transactions, track loans.

### 2. **Application Layer (API - ASP.NET Core)**
- Manages user authentication and session.
- Validates and processes transactions, loans, installments.
- Maps front-end data to relational entities.

### 3. **Domain and Infrastructure Layer**
- EF Core handles communication between API and SQL Server.
- Entity relationships map directly to normalized relational tables.

---

## 📌 Design Decisions

- All transaction and loan data is user-specific and access-controlled.
- Categorical abstraction (`Personal_Category`) adds flexibility in organizing financial data.
- Loans and Installments are decoupled to handle partial repayments.
- Reusability and modularity are promoted through a clean separation of concerns across layers.

---
## 📌 Basic System Diagram

``` text
┌───────────────────────────────────────────────────────────────────────────────┐
│                        PERSONAL FINANCE MANAGER SYSTEM                        │
├───────────────────────────────┬───────────────────────────────┬───────────────┤
│          Client Layer         │         Server Layer          │  Data Layer   │
│        (Next.js Frontend)     │      (ASP.NET Core API)       │ (SQL Server)  │
├───────────────────────────────┼───────────────────────────────┼───────────────┤
│                               │                               │               │
│ ┌─────────────────────────┐   │ ┌─────────────────────────┐   │  ┌─────────┐  │
│ │      User Interface     │   │ │      API Endpoints      │   │  │  Users  │  │
│ │                         │   │ │                         │   │  │         │  │
│ │ - Dashboard             │   │ │ - /api/auth             │────▶|         │  │
│ │ - Wallet Management     │◀─── │ - /api/wallets          │  │  └─────────┘  │
│ │ - Transaction Forms     │   │ │ - /api/transactions     │───┼──▶ Wallets│  │
│ │ - Loan Tracking         │   │ │ - /api/loans            │   │  └─────────┘  │
│ └─────────────────────────┘   │ └─────────────────────────┘   │  ┌─────────┐  │
│                               │                               │  │Transactions│
│ ┌─────────────────────────┐   │ ┌─────────────────────────┐   │  └─────────┘  │
│ │   React Components:     │   │ │    Business Logic:      │   │  ┌─────────┐  │
│ │                         │   │ │                         │   │  │Category │  │
│ │ - TransactionList       │   │ │ - Transaction Service   │───┼──▶         │ │
│ │ - LoanStatusCard        │   │ │ - Loan Management       │   │  └─────────┘  │
│ │ - CategorySelector      │   │ │ - Balance Calculator    │   │  ┌─────────┐  │
│ └─────────────────────────┘   │ └─────────────────────────┘   │  │  Loans  │  │
│                               │                               │  └─────────┘  │
│                               │ ┌─────────────────────────┐   │  ┌─────────┐  │
│                               │ │      Middleware:        │   │  │Install- │  │
│                               │ │                         │   │  │ ments   │  │
│                               │ │ - Authentication        │────▶           │  │
│                               │ │ - Request Validation    │   │  └─────────┘  │
│                               │ └─────────────────────────┘   │               │
└───────────────────────────────┴───────────────────────────────┴───────────────┘

```

✅ This architecture ensures **scalability**, **extensibility**, and **user-level customization** of financial data.

