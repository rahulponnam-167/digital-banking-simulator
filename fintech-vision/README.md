# 🎨 Vault Bank – Frontend (Fintech Vision)

The frontend of **Vault Bank Simulator**, a digital banking application built using React and TypeScript. It provides an interactive dashboard for account management, transaction tracking, and financial reporting.

---

## 🛠️ Tech Stack

- **Framework:** [React 18](https://react.dev/) with [Vite](https://vite.dev/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **UI Components:** [shadcn/ui](https://ui.shadcn.com/)
- **Icons:** [Lucide React](https://lucide.dev/)
- **State Management & Data Fetching:** [TanStack Query](https://tanstack.com/query/latest)
- **Charts:** [Recharts](https://recharts.org/)
- **Animations:** [Framer Motion](https://motion.dev/)

---

## 🚀 Local Development

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- npm (Node Package Manager)

### Setup Instructions

**1. Navigate to the frontend directory**

```bash
cd fintech-vision
```

**2. Install dependencies**

```bash
npm install
```

**3. Start the development server**

```bash
npm run dev
```

The application will typically be available at:

`http://localhost:8080`

The development server configuration is defined in `vite.config.ts`.

---

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the application for production |
| `npm run preview` | Previews the production build |

---

## 🏗️ Key Modules

| File | Description |
|---|---|
| `src/pages/Dashboard.tsx` | Main dashboard displaying account information and financial charts |
| `src/pages/Payments.tsx` | Interface for deposits, withdrawals, and transfers |
| `src/pages/Reports.tsx` | Interface for generating and downloading PDF statements |
| `src/lib/api.ts` | Centralized API communication with the backend |

---

## 🔗 API Integration

The frontend communicates with the Spring Boot backend through REST APIs.

**Backend API Base URL:**

`http://localhost:8081/api`

**Important:** Ensure that the Spring Boot backend is running before performing banking operations.

---

## 📁 Project Structure

```text
fintech-vision/
├── public/
├── src/
│   ├── components/
│   ├── contexts/
│   ├── hooks/
│   ├── lib/
│   │   └── api.ts
│   ├── pages/
│   │   ├── Dashboard.tsx
│   │   ├── Payments.tsx
│   │   └── Reports.tsx
│   ├── App.tsx
│   └── main.tsx
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

**Part of the Vault Bank – Digital Banking Simulator project.**