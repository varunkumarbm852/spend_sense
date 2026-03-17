# SpendSense — Project Structure Guide

## Folder Structure

```
spendsense/
│
├── client/                          # All frontend (HTML, CSS, JS)
│   ├── index.html                   # Single HTML entry point
│   └── assets/
│       ├── css/
│       │   └── styles.css           # All styles (unchanged)
│       └── js/
│           ├── auth.js              # Login, register, session logic
│           ├── utils/
│           │   ├── constants.js     # App-wide constants (CATS, FSS_GOALS, etc.)
│           │   └── helpers.js       # Shared functions (showToast, openMod, calcAge…)
│           └── modules/
│               ├── store.js         # State variables + initApp() + save()
│               ├── navigation.js    # showPage(), sidebar, keyboard shortcuts
│               ├── expenses.js      # addExpense(), deleteExpense(), filterExpenses()
│               ├── dashboard.js     # renderDashboard() and sub-renderers
│               ├── charts.js        # renderTrendChart(), renderDonutChart()
│               ├── budget.js        # renderBudget(), saveBudgets()
│               ├── reports.js       # renderReports() and report charts
│               ├── ai.js            # scanReceipt(), toggleVoice(), parseSMS(), getAIInsights()
│               ├── future.js        # Future Self Simulator (fssSimulate, etc.)
│               ├── profile.js       # renderProfilePage(), saveProfile(), avatar
│               └── settings.js      # Password, categories, notifications, export, logout
│
├── server/                          # All backend (Node + Express + MongoDB)
│   ├── server.js                    # Express app entry point
│   ├── config/
│   │   └── db.js                    # Mongoose connection
│   ├── models/
│   │   ├── User.js                  # User schema (bcrypt password hashing built-in)
│   │   ├── Expense.js               # Expense schema
│   │   └── Budget.js                # Budget schema (monthly + per-category)
│   ├── controllers/
│   │   ├── authController.js        # register, login, getMe
│   │   ├── expenseController.js     # getExpenses, addExpense, deleteExpense
│   │   ├── budgetController.js      # getBudget, updateBudget
│   │   └── profileController.js     # getProfile, updateProfile, changePassword, deleteAccount
│   ├── middleware/
│   │   └── authMiddleware.js        # JWT protect() middleware
│   └── routes/
│       ├── authRoutes.js            # POST /api/auth/register|login, GET /api/auth/me
│       ├── expenseRoutes.js         # GET|POST /api/expenses, DELETE /api/expenses/:id
│       ├── budgetRoutes.js          # GET|PATCH /api/budgets
│       └── profileRoutes.js         # GET|PATCH|DELETE /api/profile, PATCH /api/profile/password
│
├── .env.example                     # Environment variable template
├── .gitignore
├── package.json
└── README.md
```

---

## Script Load Order in index.html

Scripts must load in dependency order — each file relies on globals declared before it:

```html
<!-- 1. Constants (no deps) -->
<script src="assets/js/utils/constants.js"></script>

<!-- 2. Helpers (uses constants, no app state) -->
<script src="assets/js/utils/helpers.js"></script>

<!-- 3. Store + all feature modules FIRST — auth.js calls initApp()
        and applyProfileToUI() so everything must be defined before auth runs -->
<script src="assets/js/modules/store.js"></script>
<script src="assets/js/modules/navigation.js"></script>
<script src="assets/js/modules/expenses.js"></script>
<script src="assets/js/modules/charts.js"></script>
<script src="assets/js/modules/dashboard.js"></script>
<script src="assets/js/modules/budget.js"></script>
<script src="assets/js/modules/reports.js"></script>
<script src="assets/js/modules/ai.js"></script>
<script src="assets/js/modules/future.js"></script>
<script src="assets/js/modules/profile.js"></script>
<script src="assets/js/modules/settings.js"></script>

<!-- 4. Auth LAST — safe to call initApp() and render the app now -->
<script src="assets/js/auth.js"></script>
```

---

## API Endpoints (Backend)

| Method   | Endpoint                    | Description                    | Auth |
|----------|-----------------------------|--------------------------------|------|
| POST     | /api/auth/register          | Create new account             | No   |
| POST     | /api/auth/login             | Sign in, receive JWT           | No   |
| GET      | /api/auth/me                | Get current user               | Yes  |
| GET      | /api/expenses               | Get all user expenses          | Yes  |
| POST     | /api/expenses               | Add expense                    | Yes  |
| DELETE   | /api/expenses/:id           | Delete expense                 | Yes  |
| GET      | /api/budgets                | Get user budgets               | Yes  |
| PATCH    | /api/budgets                | Update monthly + category budgets | Yes |
| GET      | /api/profile                | Get profile                    | Yes  |
| PATCH    | /api/profile                | Update profile fields          | Yes  |
| PATCH    | /api/profile/password       | Change password                | Yes  |
| DELETE   | /api/profile                | Delete account + all data      | Yes  |

---

## Getting Started

```bash
# 1. Install dependencies
npm install

# 2. Set up environment variables
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret

# 3. Run in development
npm run dev

# 4. Open in browser
# http://localhost:5000
```

---

## Migrating from localStorage to MongoDB

Every client-side function that touches localStorage has a `// TODO (backend):` comment
pointing to its exact API replacement. The migration path per module is:

| Client module     | localStorage calls | Replace with            |
|-------------------|--------------------|-------------------------|
| store.js          | save()             | POST/PATCH /api/expenses + /api/budgets |
| expenses.js       | save()             | POST /api/expenses      |
| budget.js         | save()             | PATCH /api/budgets      |
| settings.js       | save(), saveUsers()| PATCH /api/profile, PATCH /api/profile/password |
| profile.js        | saveUsers()        | PATCH /api/profile      |
| auth.js           | getUsers/saveUsers | POST /api/auth/register + login |
