This document outlines the database schema for the **Finance Tracker** project, detailing the tables, their columns, relationships and important design considerations.

---

## 1️⃣ Database Overview

The Finance Tracker system uses a relational database to manage user accounts, wallets, transactions and loans. The core entities of the schema include:

**Key Entities**:
- **User**: Stores user profile data and authentication details.
- **Wallet**: Tracks different types of user wallets with balances and currencies.
- **Personal Transaction**: Logs all user transactions, categorized by type and purpose.
- **Personal Category**: Allows users to create custom categories for their transactions.
- **Loan**: Manages lending and borrowing between users.
- **Installment**: Records partial payments of loans.

---

## 2️⃣ Database Schema

### 🔐 User Table

| Column Name      | Data Type   | Description                                     |
|------------------|-------------|-------------------------------------------------|
| user_id          | INT         | Primary Key, unique identifier for each user.  |
| username         | VARCHAR     | Unique username of the user.                   |
| email            | VARCHAR     | Email address of the user.                     |
| password_hash    | VARCHAR     | Encrypted password for authentication.         |
| registered_at    | TIMESTAMP   | Registration date and time.                    |

---

### 💼 Wallet Table

| Column Name  | Data Type | Description                                 |
|--------------|-----------|---------------------------------------------|
| wallet_id    | INT       | Primary Key, unique wallet identifier.      |
| type         | VARCHAR   | Type of wallet (e.g., cash, bank).          |
| name         | VARCHAR   | Name/label of the wallet.                   |
| balance      | DECIMAL   | Current wallet balance.                     |
| currency     | VARCHAR   | Currency type (e.g., USD, EUR).             |
| user_id      | INT       | Foreign Key, references `user(user_id)`.    |

---

### 📑 Personal_Transaction Table

| Column Name       | Data Type | Description                                      |
|-------------------|-----------|--------------------------------------------------|
| transaction_id    | INT       | Primary Key, unique identifier for transaction. |
| transaction_type  | VARCHAR   | Type (e.g., income, expense).                   |
| amount            | DECIMAL   | Transaction amount.                             |
| timestamp         | TIMESTAMP | Date and time of the transaction.              |
| note              | TEXT      | Optional transaction note.                      |
| wallet_id         | INT       | Foreign Key, references `wallet(wallet_id)`.    |
| category_id       | INT       | Foreign Key, references `personal_category(category_id)`. |
| user_id           | INT       | Foreign Key, references `user(user_id)`.        |

---

### 🗂 Personal_Category Table

| Column Name              | Data Type | Description                                        |
|--------------------------|-----------|----------------------------------------------------|
| category_id              | INT       | Primary Key, unique identifier for category.       |
| title                    | VARCHAR   | Name/title of the category.                        |
| default_transaction_type | VARCHAR   | Default type for transactions in this category.    |
| user_id                  | INT       | Foreign Key, references `user(user_id)`.           |

---

### 🤝 Loan Table

| Column Name             | Data Type | Description                                       |
|-------------------------|-----------|---------------------------------------------------|
| loan_id                 | INT       | Primary Key, unique loan ID.                      |
| amount                  | DECIMAL   | Total loan amount.                                |
| note                    | TEXT      | Optional loan note.                               |
| issued_at               | TIMESTAMP | Date and time loan was issued.                    |
| due_date                | DATE      | Due date for loan repayment.                      |
| status                  | VARCHAR   | Status of the loan (e.g., active, completed).     |
| lender_id               | INT       | Foreign Key, references `user(user_id)`.          |
| is_borrower_registered  | BOOLEAN   | Indicates if the borrower is registered.          |
| borrower_id             | INT       | Foreign Key, references `user(user_id)`.          |

---

### 💳 Installment Table

| Column Name     | Data Type | Description                                    |
|------------------|-----------|------------------------------------------------|
| installment_id   | INT       | Primary Key, unique ID for installment.       |
| loan_id          | INT       | Foreign Key, references `loan(loan_id)`.      |
| timestamp        | TIMESTAMP | Date and time installment was paid.          |
| amount           | DECIMAL   | Amount paid in the installment.               |
| note             | TEXT      | Optional note for the installment.            |

---

## 3️⃣ Relationships Between Tables

- **User - Wallet**
  - A user can have multiple wallets.
  - A wallet belongs to one user.
  - **One-to-Many** relationship.

- **Wallet - Personal_Transaction**
  - A wallet can have many transactions.
  - Each transaction is associated with one wallet.
  - **One-to-Many** relationship.

- **User - Personal_Category**
  - A user can define many categories.
  - A category is user-specific.
  - **One-to-Many** relationship.

- **Personal_Category - Personal_Transaction**
  - Each transaction can belong to one category.
  - A category can contain many transactions.
  - **One-to-Many** relationship.

- **User - Personal_Transaction**
  - A user can make many transactions.
  - Each transaction is made by one user.
  - **One-to-Many** relationship.

- **User - Loan**
  - A user can be a lender or borrower in multiple loans.
  - **Self-referencing One-to-Many** relationships for `lender_id` and `borrower_id`.

- **Loan - Installment**
  - A loan can have multiple installments.
  - Each installment belongs to one loan.
  - **One-to-Many** relationship.

---

## 4️⃣ Normalization and Design Decisions

- The schema follows **3rd Normal Form (3NF)** to eliminate redundancy.
- All relationships are implemented with **foreign key constraints** to maintain data integrity.
- Support for **custom categories**, **multi-wallets**, and **peer-to-peer lending** is provided through flexible entity design.

---

## 5️⃣ ERD Diagram

The Entity-Relationship (ER) diagram above visually represents the database schema and relationships between tables.
