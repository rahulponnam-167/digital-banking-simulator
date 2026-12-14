# Project Documentation – Vault Bank Simulator

## 1. Problem Statement
Learning and demonstrating core banking operations (accounts, deposits, withdrawals, transfers, statements) usually requires a full banking stack. This project provides a lightweight, self-contained simulator with a modern UI and a clean REST backend.

## 2. Overview
A React single-page app (`fintech-vision`) calls a Spring Boot REST API (`banking-simulator`) on port 8081. The backend applies business rules (balance checks, inactive-account checks, duplicate-account checks), persists data with JPA to an H2 file database, and generates PDF reports with iText7.

## 3. Requirements
**Functional:** account creation and activation/deactivation; deposit, withdraw, transfer; transaction history; low-balance alerts; PDF statements and bank summary.
**Non-functional:** input validation, centralized exception handling, persistent storage, OpenAPI documentation, unit/repository tests.

## 4. Architecture
- **Frontend:** React + TypeScript, API layer in `src/lib/api.ts`
- **Controllers:** `AccountController`, `TransactionController`, `ReportController`
- **Services:** `AccountService`, `TransactionService`, `ReportService`, `AlertService`
- **Persistence:** Spring Data JPA repositories → H2 (file-based)
- **Cross-cutting:** `GlobalExceptionHandler`, `SecurityConfig`, `MailConfig`

## 5. Possible future work
JWT authentication and user registration, MySQL/PostgreSQL profile, Docker setup, CI pipeline.
