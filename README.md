# 💰 Smart Expense Tracker

An intelligent, full-stack financial management and analytics platform built to simplify budgeting, monitor cash flow, export detailed financial records, and deliver automated spending intelligence.

---

## 📌 Overview

**Smart Expense Tracker** empowers individuals to take full control of their personal finances. Combining a robust **MERN stack** (MongoDB, Express.js, React, Node.js) with real-time financial tracking and automated spending insights, the platform helps users manage day-to-day transactions, visualize trends, and make data-driven financial decisions.

---

## ✨ Core Features

- 🔐 **Secure Authentication & Authorization**
  - User registration and login powered by `bcryptjs` password hashing.
  - Stateless authentication and protected API routes using **JSON Web Tokens (JWT)**.

- 📊 **Dynamic Financial Dashboard**
  - Real-time calculations of **Total Balance**, **Total Income**, and **Total Expenses**.
  - High-level overview cards and quick financial health summaries.

- 💵 **Income & Expense Management**
  - Full CRUD functionality for tracking both earnings and expenditures.
  - Custom category and source tagging with integrated **Emoji Pickers**.
  - Precise date and timestamp tracking powered by `Moment.js`.

- 📥 **Excel Data Export (.xlsx)**
  - One-click export for all income and expense logs into downloadable Excel spreadsheets via `XLSX`.

- 📈 **Interactive Visual Analytics**
  - Dynamic charts and graphs powered by `Recharts`.
  - Category-based expenditure distribution and 30-day spending trends.
  - Recent transaction history with icon indicators.

- 🤖 **AI Spending Intelligence & Insights**
  - Automated analysis of spending behaviors and highest-expenditure categories.
  - Overspending detection and budget threshold alerts.
  - Smart monthly savings recommendations based on current spending velocity.

- 🎨 **Modern, Responsive UI**
  - Sleek interface built with **React 19**, **Vite**, and **Tailwind CSS**.
  - Interactive modal dialogs, alert confirmations, and instant toast notifications via `react-hot-toast`.

---

## 🛠️ Technology Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS, React Router DOM, Recharts, Axios, React Icons, React Hot Toast, Emoji Picker React, Moment.js |
| **Backend** | Node.js, Express.js (v5), MongoDB, Mongoose, Multer, XLSX (SheetJS) |
| **Security & Auth** | JSON Web Tokens (JWT), bcryptjs, CORS, Dotenv |
| **Intelligence** | Automated Spending Analysis Engine |

---

## 📂 Project Structure

```text
smart-expense-tracker/
├── Backend/
│   ├── config/
│   │   └── db.js                 # MongoDB connection handler
│   ├── controllers/
│   │   ├── authController.js      # User authentication logic
│   │   ├── incomeController.js    # Income CRUD & Excel export
│   │   ├── expenseController.js   # Expense CRUD & Excel export
│   │   ├── dashboardController.js # Aggregated metrics & overview
│   │   └── aiController.js        # Spending insights calculation
│   ├── middleware/
│   │   └── authMiddleware.js     # JWT token verification guard
│   ├── models/
│   │   ├── User.js               # User schema with password hashing
│   │   ├── Income.js             # Income entry schema
│   │   └── Expense.js            # Expense entry schema
│   ├── routes/
│   │   ├── authRoutes.js         # Authentication endpoints
│   │   ├── incomeRoutes.js       # Income endpoints
│   │   ├── expenseRoutes.js      # Expense endpoints
│   │   ├── dashboardRoutes.js    # Dashboard metrics endpoint
│   │   └── aiRoutes.js           # AI insights endpoint
│   ├── server.js                 # Express server configuration & entry point
│   ├── package.json              # Backend dependencies & scripts
│   └── .env                      # Environment configuration file
│
├── Frontend/
│   ├── public/                   # Static public assets
│   ├── src/
│   │   ├── assets/               # Local icons & images
│   │   ├── components/           # Reusable UI components
│   │   │   ├── Cards/            # Info cards & balance cards
│   │   │   ├── Charts/           # Custom Recharts components
│   │   │   ├── Dashboard/        # AI Insights & overview widgets
│   │   │   ├── Expense/          # Expense list & form components
│   │   │   ├── Income/           # Income list & form components
│   │   │   ├── layouts/          # Navbar & page wrapper layouts
│   │   │   ├── DeleteAlert.jsx   # Deletion confirmation modal
│   │   │   ├── EmojiPickerPopup.jsx # Custom emoji selection popup
│   │   │   └── Modal.jsx         # Accessible generic modal container
│   │   ├── context/
│   │   │   └── userContext.jsx   # Global user state management
│   │   ├── pages/
│   │   │   ├── Auth/             # Login & Signup pages
│   │   │   └── dashboard/        # Home, Income, and Expense pages
│   │   ├── utils/
│   │   │   ├── apiPaths.js       # Centralized API endpoint constants
│   │   │   ├── axiosInstance.js  # Configured Axios client with interceptors
│   │   │   └── helper.js         # Formatting and validation utilities
│   │   ├── App.jsx               # Application routing & toast provider
│   │   ├── main.jsx              # React application entry point
│   │   └── index.css             # Global stylesheet & Tailwind directives
│   ├── vite.config.js            # Vite build configuration
│   └── package.json              # Frontend dependencies & scripts
│
└── README.md                     # Project documentation
```

---

## 🚀 Getting Started

Follow these steps to set up and run the project locally on your machine.

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [npm](https://www.npmjs.com/) (bundled with Node.js)
- [MongoDB Atlas](https://www.mongodb.com/atlas) account or a local MongoDB database instance

---

### 2. Clone the Repository
```bash
git clone https://github.com/kashishbhardwaj/smart-expense-tracker.git
cd smart-expense-tracker
```

---

### 3. Backend Setup

1. Navigate to the `Backend` directory:
   ```bash
   cd Backend
   ```

2. Install backend dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the `Backend/` directory with the following variables:
   ```env
   PORT=8000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   CLIENT_URL=http://localhost:5173
   ```

4. Start the backend development server:
   ```bash
   npm run dev
   ```
   *The backend API will run at `http://localhost:8000`.*

---

### 4. Frontend Setup

1. Open a new terminal and navigate to the `Frontend` directory:
   ```bash
   cd Frontend
   ```

2. Install frontend dependencies:
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   *The frontend client will run at `http://localhost:5173`.*

---

## 🔌 API Reference

### 🔐 Authentication (`/api/v1/auth`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `POST` | `/api/v1/auth/register` | Register a new user account | No |
| `POST` | `/api/v1/auth/login` | Authenticate user credentials & receive JWT | No |
| `POST` | `/api/v1/auth/getUser` | Fetch authenticated user details | **Yes** |

---

### 📊 Dashboard (`/api/v1/dashboard`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `GET` | `/api/v1/dashboard` | Fetch aggregated balance, total income, total expense, and transaction histories | **Yes** |

---

### 💵 Income Management (`/api/v1/income`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `POST` | `/api/v1/income/add` | Add a new income record | **Yes** |
| `GET` | `/api/v1/income/get` | Retrieve all income records for the user | **Yes** |
| `GET` | `/api/v1/income/downloadExcel` | Download all income records as an `.xlsx` file | **Yes** |
| `DELETE` | `/api/v1/income/:id` | Delete a specific income entry by ID | **Yes** |

---

### 💳 Expense Management (`/api/v1/expense`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `POST` | `/api/v1/expense/add` | Add a new expense record | **Yes** |
| `GET` | `/api/v1/expense/get` | Retrieve all expense records for the user | **Yes** |
| `GET` | `/api/v1/expense/downloadExcel` | Download all expense records as an `.xlsx` file | **Yes** |
| `DELETE` | `/api/v1/expense/:id` | Delete a specific expense entry by ID | **Yes** |

---

### 🤖 AI Insights (`/api/ai`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `GET` | `/api/ai` | Compute spending patterns, category anomalies, and savings suggestions | No |

---

## ⚙️ Environment Variables Reference

| Variable | Description | Example / Default | Required |
| :--- | :--- | :--- | :---: |
| `PORT` | Port number for the Express server | `8000` | Yes |
| `MONGO_URI` | MongoDB Atlas / local connection string | `mongodb+srv://...` | Yes |
| `JWT_SECRET` | Secret key for signing JSON Web Tokens | `your_secret_token` | Yes |
| `CLIENT_URL` | Allowed origin for CORS requests | `http://localhost:5173` | Optional |

---

## 🔮 Roadmap

- [ ] 🎯 **Budget Limits & Alerts** — Set monthly category-wise spending thresholds.
- [ ] 📄 **PDF Financial Statements** — Export printable summary reports.
- [ ] 🔁 **Recurring Transactions** — Support scheduled recurring income and bills.
- [ ] 🌙 **Dark Mode Support** — Seamless theme toggling for enhanced UX.
- [ ] 💱 **Multi-Currency Support** — Real-time currency conversions.

---

## 👤 Author

**Kashish Bhardwaj**

---

## 📄 License

This project is open-source and available under the [ISC License](LICENSE).
