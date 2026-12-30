# ANEX PAY — Development Roadmap

> **Development principle:** Build → Connect → Expose through API → Test → Secure → Iterate.

Our objective is to develop ANEX PAY as a functional simulated digital banking and payment platform, using real software engineering practices.

---

## 01 — Bootstrap the Backend

**Objective:** Build the smallest functioning Spring Boot application.

### Components
1. Java project.
2. Maven configuration (`pom.xml`).
3. Spring Boot application entry point.
4. Application configuration.
5. Basic health-check endpoint.
6. First automated test.
7. Logging and error-handling foundation.

**Deliverable:** ANEX PAY starts successfully and responds to an HTTP request.

---

## 02 — Database Foundation

**Objective:** Connect the backend to PostgreSQL.

### Components
1. PostgreSQL database.
2. Database configuration.
3. Database connection.
4. Flyway migrations.
5. First database table.
6. Repository layer.
7. Persistence integration test.

**Deliverable:** ANEX PAY can reliably save and retrieve information from PostgreSQL.

---

## 03 — Customer Management

**Objective:** Build the first complete business component.

### Components
1. Customer entity.
2. Customer repository.
3. Customer service.
4. Customer controller.
5. Customer creation endpoint.
6. Customer retrieval endpoint.
7. Customer update endpoint.
8. Customer validation.
9. Customer tests.

**Deliverable:** A working customer-management API connected to PostgreSQL.

---

## 04 — Identity and Authentication

### Components
- Registration.
- Password hashing.
- Login.
- Authentication.
- Sessions.
- Logout.
- Password recovery.
- Roles and permissions.

**Deliverable:** A functioning identity system with protected access.

---

## 05 — Account Management

### Components
- Bank account creation.
- Account ownership.
- Account status.
- Currency.
- Balance representation.
- Account retrieval and management.

**Deliverable:** Customers can own and manage simulated bank accounts.

---

## 06 — Financial Ledger

### Components
- Chart of accounts.
- Ledger accounts.
- Journal entries.
- Debits and credits.
- Double-entry bookkeeping.
- Atomic posting.
- Balance calculations.
- Reconciliation.

**Deliverable:** A financially consistent ledger that records every posted transaction.

---

## 07 — Transaction Processing

### Components
- Deposits.
- Withdrawals.
- Internal transfers.
- Idempotency.
- Transaction validation.
- Concurrency handling.
- Reversals.

**Deliverable:** Reliable simulated financial transactions with integrity protections.

---

## 08 — Payments and Merchants

### Components
- Merchant registration.
- Payment requests.
- Payment processing.
- Merchant credentials.
- Webhooks.
- Refunds.

**Deliverable:** A functioning simulated merchant payment system.

---

## 09 — Risk, Administration and Audit

### Components
- Transaction limits.
- Suspicious activity flags.
- Account freezing.
- Administrative permissions.
- Investigation tools.
- Audit records.

**Deliverable:** Administrative oversight, risk controls and traceable system activity.

---

## 10 — Backend Integration and Security Assessment

### Components
- Test all modules together.
- Test authorization boundaries.
- Test business logic.
- Test database security.
- Test concurrent financial operations.
- Fix vulnerabilities.
- Add regression tests.
- Document findings.

**Deliverable:** An integrated, tested and security-hardened backend.

---

## Development Rules

1. Implement functionality incrementally.
2. Integrate REST API endpoints as modules are developed.
3. Test each component before expanding it.
4. Apply security controls throughout development.
5. Preserve financial integrity and data consistency.
6. Document important architectural decisions and security findings.
7. Avoid unnecessary complexity and premature microservices.

---

**Next major milestone:** Build the React + TypeScript frontend and integrate it with the backend REST API.

