# 💰 Smart Expense Tracker

An intelligent, full-featured financial management platform designed to streamline personal budgeting, monitor cash flow, and deliver automated spending intelligence powered by Google Gemini AI.

---

## 📌 Overview

**Smart Expense Tracker** empowers individuals to take charge of their personal finances. By combining an intuitive MERN-stack architecture with AI analytics, the application delivers real-time tracking of cash inflows and outflows alongside smart financial advice to optimize saving habits.

---

## ✨ Core Highlights

- 🔐 **Secure User Management** — Full authentication pipeline featuring signup, login, password hashing with `bcryptjs`, and stateless authorization via `JSON Web Tokens (JWT)`.
- 📊 **Dynamic Financial Dashboard** — Instant high-level summary of total earnings, aggregate spending, and net balance.
- 💵 **Income & Expense Management** — Comprehensive CRUD operations to record, modify, categorize, and remove financial entries effortlessly.
- 📈 **Visual Analytics & Metrics** — Interactive visual representations and trend charts powered by `Recharts` for intuitive spending breakdowns.
- 🤖 **AI-Driven Advisory** — Deep spending analysis and customized financial optimization tips integrated through the `Google Gemini API`.
- 📱 **Adaptive UI/UX** — Modern, clean, and mobile-friendly interface crafted with React and Tailwind CSS.
- ⚡ **Robust REST Architecture** — Modular Express.js endpoints backed by a scalable MongoDB Atlas database.

---

## 🛠️ Technology Ecosystem

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Frontend** | React.js (Vite), Tailwind CSS, React Router, Recharts, Axios, React Icons, React Hot Toast |
| **Backend** | Node.js, Express.js, MongoDB Atlas, Mongoose, Multer, XLSX |
| **Security & Auth** | JSON Web Tokens (JWT), bcryptjs, CORS, Dotenv |
| **Artificial Intelligence** | Google Gemini API |

---

## 📂 Repository Layout

```text
smart-expense-tracker/
├── Backend/
│   ├── config/              # Database connections & environment configurations
│   ├── controllers/         # Request handling & core business logic
│   ├── middleware/          # Authentication guards & file upload handlers
│   ├── models/              # MongoDB Mongoose schemas
│   ├── routes/              # Express API endpoint declarations
│   ├── utils/               # Helper utilities & AI integrations
│   ├── server.js            # Server entry point
│   └── package.json         # Server dependencies & scripts
│
├── Frontend/
│   ├── public/              # Static assets & icons
│   ├── src/                 # React components, pages, hooks & styles
│   ├── index.html           # HTML template root
│   ├── vite.config.js       # Vite build configuration
│   └── package.json         # Client dependencies & scripts
│
└── README.md                # Project documentation
```

---

## 🚀 Quickstart Guide

### 1. Prerequisites
Make sure the following tools are installed on your workstation:
- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [MongoDB Atlas](https://www.mongodb.com/atlas) account or a local MongoDB instance
- [Google AI Studio](https://aistudio.google.com/) API Key (for Gemini integration)

---

### 2. Clone the Repository
```bash
git clone https://github.com/kashishbhardwaj/smart-expense-tracker.git
cd smart-expense-tracker
```

---

### 3. Server Configuration & Launch

1. Navigate to the backend directory:
   ```bash
   cd Backend
   ```

2. Install backend dependencies:
   ```bash
   npm install
   ```

3. Configure environment settings by creating a `.env` file in the `Backend/` folder:
   ```env
   PORT=8000
   MONGO_URI=your_mongodb_atlas_connection_string
   JWT_SECRET=your_jwt_secret_token
   GEMINI_API_KEY=your_gemini_api_key
   ```

4. Start the backend service in development mode:
   ```bash
   npm run dev
   ```
   *The server will initialize at `http://localhost:8000`.*

---

### 4. Client Setup & Launch

1. In a separate terminal, move to the frontend folder:
   ```bash
   cd Frontend
   ```

2. Install frontend packages:
   ```bash
   npm install
   ```

3. Launch the Vite development server:
   ```bash
   npm run dev
   ```
   *Access the web application at `http://localhost:5173` (or the port specified in terminal).*

---

## ⚙️ Environment Variables Summary

| Variable | Description | Required |
| :--- | :--- | :---: |
| `PORT` | Network port for the Express backend server (e.g., `8000`) | Yes |
| `MONGO_URI` | Connection URI string for MongoDB Atlas database | Yes |
| `JWT_SECRET` | Secret key used for signing and verifying JSON Web Tokens | Yes |
| `GEMINI_API_KEY` | API token for Google Gemini AI financial analysis | Yes |

---

## 🔮 Roadmap & Upcoming Features

- [ ] 🎯 **Custom Budget Thresholds** — Set custom monthly caps per category with spending alerts.
- [ ] 📑 **Exportable Financial Reports** — Generate downloadable PDF & CSV statements.
- [ ] 🔄 **Recurring Transactions** — Automate recurring subscriptions, bills, and paychecks.
- [ ] 🔔 **Automated Email Notifications** — Periodic spending summaries and budget warnings.
- [ ] 🌙 **Dark / Light Theme Toggle** — Seamless visual customization for user preference.
- [ ] 💱 **Multi-Currency Support** — Real-time currency conversions for international tracking.

---

## 👤 Author

**Kashish Bhardwaj**

---

## 📄 License & Acknowledgments

This project is developed for educational and personal finance management purposes. Feedback, suggestions, and contributions are warmly welcomed!
