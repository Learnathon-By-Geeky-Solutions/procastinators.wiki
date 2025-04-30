Throughout the development of the Finance Tracker Application, several technical and architectural challenges emerged. Each presented opportunities for growth, better decision-making, and improved system design.

---

## 🧱 1. Architectural Decision-Making
**Challenge:**  
Choosing between a monolithic vs. microservices architecture, especially considering future scalability.

**Resolution:**  
We adopted a **Monolithic + Clean Architecture** approach, enabling clear separation of concerns (Domain, Application, Infrastructure, API) while keeping the system manageable for a single-team deployment.

---

## 🔁 2. Command/Query Separation
**Challenge:**  
Implementing **CQRS** with **Mediator** without over-complicating the codebase.

**Resolution:**  
By structuring all write/read operations using **MediatR** and organizing them under `Commands` and `Queries`, we maintained modularity and made the business logic easier to test and debug.

---

## 💾 3. Data Consistency Across Wallets
**Challenge:**  
Handling fund transfers between wallets while maintaining transactional integrity.

**Resolution:**  
We implemented **transaction-safe operations** using the Unit of Work pattern and EF Core's transaction scopes to ensure atomic fund transfers.

**Additional Challenge:**  
Initially, we implemented **multi-currency support**, but this introduced added complexity in the codebase and created **transaction conflicts**, especially during fund transfers and analytics calculations.

**Resolution:**  
To reduce this complexity and prevent inconsistencies, we **standardized all transactions to a single currency (BDT)** across the platform, simplifying wallet operations and improving reliability.

---

## 🔍 4. Borrowing/Lending Loan Transactions & Wallet Integration
**Challenge:**  
Complexities in managing loan disbursements, installments and seamless integration with user wallets for accurate fund transfers and balance updates, ensuring consistency between loan and wallet balances.

**Resolution:**  
We used optimized LINQ queries and deferred execution to keep analytics responsive and accurate even with growing data.

---

## 🧪 5. Testing Mediator Pipelines
**Challenge:**  
Unit testing Mediator pipelines (handlers + validators + repositories) with minimal boilerplate.

**Resolution:**  
For a more efficient solution to managing loan disbursements, installments and wallet integration, directly link loan and installment events to wallet transactions via foreign keys and utilize database-level triggers or stored procedures to ensure immediate, consistent balance updates, minimizing application-level transaction management overhead.

---

## 🌐 6. Frontend-Backend Sync
**Challenge:**  
Keeping the frontend state in sync with the backend during complex operations like fund transfers, batch deletions, and analytics reloads.

**Resolution:**  
Implemented a **centralized state management** solution on the frontend (Redux/Context API) and followed RESTful principles consistently to ensure data integrity.

**Additional Challenge:**  
While setting the current **UTC time** during data entry, we encountered an issue where the retrieved timestamps appeared current time than expected stored time. This occurred due to a **mismatch between UTC storage and local display without proper conversion**.

**Resolution:**  
Fixed this issue by using a **conversion utility/class** to handle correct timezone adjustments.

---

## 📝 7. Documentation & Developer Onboarding
**Challenge:**  
Ensuring that new developers can understand and contribute to the project quickly.

**Resolution:**  
We created comprehensive **developer documentation**, including architectural diagrams, folder structures, and README instructions. We also added **unit tests and sample data seeds** to help with onboarding.
