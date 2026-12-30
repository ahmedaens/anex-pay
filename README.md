# ANEX PAY

<!-- ANEX-PAY-EXPANDED-README -->

---

## Engineering Scope

ANEX PAY is being developed as a realistic simulated financial application.
Its implementation focuses on software engineering principles, financial
integrity and application security.

### Core Functionality

The planned platform includes:

- Customer registration and management.
- Authentication and role-based access control.
- Personal and merchant accounts.
- Internal deposits, withdrawals and transfers (simulated).
- Double-entry financial ledger.
- Payment processing and refunds (simulated).
- Transaction history and account management.
- Administrative operations and risk controls.
- Audit trails and security monitoring.

### Architecture Principles

The initial implementation follows a modular monolith architecture.

- One Spring Boot backend application.
- One primary PostgreSQL database.
- React and TypeScript frontend.
- REST APIs for frontend/backend communication.
- Clearly separated business modules.
- Automated testing throughout development.

Financial operations will be validated and executed by the backend.
The database will preserve transaction consistency, and posted ledger
records will be treated as immutable.

### Security Engineering

Security is part of the development lifecycle.

The project will include practical assessment of:

- Authentication and authorization boundaries.
- Broken access control and IDOR.
- API input validation and injection vulnerabilities.
- Session and credential security.
- Financial business logic and transaction manipulation.
- Race conditions and concurrent operations.
- Database access and sensitive data exposure.
- Dependency vulnerabilities.
- Logging, auditing and security-relevant events.

Identified vulnerabilities will be documented, remediated and verified
through regression tests.

### Future Infrastructure Scope

After the application foundation is complete, development will expand
into its deployment environment:

- Linux server administration and hardening.
- Networking, firewalls and reverse proxies.
- HTTPS and TLS configuration.
- Docker and container security.
- Cloud infrastructure and IAM.
- CI/CD and software supply-chain security.
- Monitoring, backups and recovery.

### Documentation

Project documentation is maintained separately:

- `docs/ENVIRONMENT.md` — development environment requirements.
- `docs/DEVELOPMENT.md` — backend development order.
- `docs/FRONTEND.md` — frontend development order.

### Current Development Status

The project is under active development. The Spring Boot application
entry point is the first implemented backend component.

All other functionality described above remains planned until it has
actually been implemented and tested.

---

**Build it. Test it. Secure it.**
