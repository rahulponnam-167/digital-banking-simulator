# 🏦 Vault Bank – Banking Transaction Simulator

A full-stack banking simulator built with **Spring Boot** and **React (Vite + TypeScript)**. It supports account management, deposits, withdrawals, transfers, a live dashboard, and PDF statement/report generation.

## 📁 Structure

| Folder | Description |
|---|---|
| `banking-simulator/` | Backend – Java 17, Spring Boot 3, Spring Data JPA, H2, iText7, Springdoc (Swagger) |
| `fintech-vision/` | Frontend – React 18, TypeScript, Vite, Tailwind, shadcn/ui, TanStack Query, Recharts |
| `data/` | H2 file database (created at runtime, git-ignored) |
| `reports/` | Generated PDFs (created at runtime, git-ignored) |

## 🚀 Getting started

**Prerequisites:** JDK 17+, Node.js 18+

```bash
# Backend  → http://localhost:8081
cd banking-simulator
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run

# Frontend → http://localhost:8080 (or the port Vite prints)
cd fintech-vision
npm install
npm run dev
```

Swagger UI: `http://localhost:8081/swagger-ui.html` · H2 console: `http://localhost:8081/h2-console`

## ✨ Features

- Create accounts (Savings / Checking / Current) and activate/deactivate them
- Deposit, withdraw, and transfer between accounts
- Transaction history and balance-trend dashboard
- Low-balance alerts (threshold configurable in `application.properties`)
- PDF account statements and bank summary reports

## 🔌 API overview

- `/api/accounts` – create, list, get, balance, summary, activate/deactivate
- `/api/transactions` – deposit, withdraw, transfer, history
- `/api/reports` – generate/list/download PDF reports, low-balance alerts

## 🙏 Acknowledgements

Built and maintained by **Rahul**. The initial version was developed with Team 4 (Batch 13) during the Infosys Virtual Internship 6.0; this repository continues that work.

## 📄 License

MIT
