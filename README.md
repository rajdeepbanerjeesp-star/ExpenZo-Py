# 💰 ExpenZo-Py — Student Expense Tracker (Python Edition)

> A simple and beginner-friendly command-line application for students to manage their income and expenses, built with Python and JSON storage.

## 📌 About the Project

**ExpenZo-Py** is the Python version of [ExpenZo](https://github.com/rana-tarafdar/ExpenZo), our web-based expense tracker built with HTML, CSS, and Vanilla JavaScript.

<<<<<<< HEAD
It is developed as a **Project-Based Learning (PBL)** project. It solves the same problem as the original: helping students keep track of their **income, expenses, available balance, and spending patterns** in one place—this time as an interactive terminal application using Python's standard library.
=======
It is developed as a **Project-Based Learning (PBL)** project. It solves the same problem as the original: helping students keep track of their **income, expenses, available balance, and spending patterns** in one place. This time we build it as a desktop application, using Python.
>>>>>>> origin/main

Building the same idea in two languages helps us compare how the same logic (CRUD, calculations, validation, data storage) is written in JavaScript and in Python.

---

## 🎯 Objectives

- Track personal income and expenses.
- Calculate the available balance.
<<<<<<< HEAD
- Organize expenses into categories and payment methods.
- Maintain persistent transaction records in JSON.
- Provide useful spending information through analytics and exports.
- Learn practical Python development and CLI programming.
=======
- Organize expenses into categories.
- Maintain transaction records.
- Provide useful spending information through analytics.
- Learn practical Python development and GUI programming.
>>>>>>> origin/main
- Compare the Python implementation with the JavaScript version.
- Learn how to work collaboratively using Git and GitHub.

---

## 👨‍🎓 Target Users

<<<<<<< HEAD
The primary target users are **students** who want a simple way to manage their day-to-day finances directly from the terminal, without needing a browser or internet connection.

---

## ✨ Features

### 🔐 User Access
- Access menu with **Login**, **Register**, and **Exit**.
- Stores user accounts in `users.json` (`username`, SHA-256 `password_hash`, and `created_at`).
- Validates credentials (`username >= 2` characters, `password >= 4` characters, up to 3 login attempts).
- Does **not** remember active sessions after closing—login is required on every startup.

### 💰 Income Management
- Add income with source, amount (`₹`), and date (`YYYY-MM-DD`, defaults to today).
- View all income records.
- Edit existing income records (keep current values by pressing Enter).
- Delete income records.

### 💸 Expense Management
- Add expenses with title, category (`Food`, `Travel`, `Books`, `Entertainment`, `Utilities`, `Other`, or custom), payment method (`Cash`, `UPI`, `Card`, `Bank Transfer`, `Other`, or custom), amount (`₹`), date (`YYYY-MM-DD`), and optional description.
- View all expense records.
- Edit existing expense records.
- Delete expense records.

### 🏠 Dashboard
- Total income, total expenses, and available balance (`Total Income - Total Expenses`).
- Displays the 5 most recent transactions across income and expenses.

### 📊 Analytics & Reports
- Income vs. expenses summary with net balance and spent ratio (`%` of income).
- Category-wise spending sorted from highest to lowest.
- Monthly (`YYYY-MM`) income and expenses summary.

### 💾 Data Management & Export
- Stores data locally in UTF-8 JSON files (`users.json`, `income.json`, `expenses.json`).
- Export all income and expense records to **JSON** (`expenzo_export.json`) or **CSV** (`expenzo_export.csv`).
- Clears and redraws the terminal screen cleanly after every menu choice.
=======
The primary target users are **students** who want a simple way to manage their day-to-day finances, without needing a browser or internet connection.

---

## ✨ Planned Features

### 🔐 User Access
- Simple login screen.
- Basic input checks for credentials.

### 💰 Income Management
- Add income with source, amount, and date.
- View income records.
- Edit income records.
- Delete income records.

### 💸 Expense Management
- Add expenses with amount, date, and description.
- Categorize expenses (Food, Travel, Books, Entertainment, etc.).
- Select payment method.
- Edit expenses.
- Delete expenses.

### 🏠 Dashboard
- Total income.
- Total expenses.
- Available balance.
- Recent transactions.
- Quick navigation to all features.

### 📊 Analytics & Reports
- Income vs. expenses summary.
- Category-wise spending.
- Monthly spending information.
- Simple charts (bar and pie) for spending visualization.

### 💾 Data Management
- Store data in local JSON files, so records persist between sessions.
- Export data to JSON or CSV.
- Future support for importing data from the JavaScript version.
>>>>>>> origin/main

---

## 🛠️ Technologies

- **Python 3** — Application logic
<<<<<<< HEAD
- **JSON** — Local data storage
- **CSV** — Data export
=======
- **Tkinter** — Graphical user interface (built into Python)
- **JSON** — Data storage
- **Matplotlib** *(optional)* — Charts and analytics
>>>>>>> origin/main
- **Git & GitHub** — Version control and team collaboration

---

## 📁 Project Structure

```
ExpenZo-Py/
│
<<<<<<< HEAD
├── Expense_Tracker.py       # Main CLI application
├── expenses.json            # Stored expense records
└── README.md                # Project documentation
=======
├── main.py                  # Entry point of the application
│
├── ui/
│   ├── login_window.py
│   ├── dashboard.py
│   ├── income_window.py
│   ├── expense_window.py
│   └── analytics_window.py
│
├── core/
│   ├── storage.py           # Read/write JSON data
│   ├── calculations.py      # Totals, balance, category sums
│   ├── validation.py        # Input checking
│   └── utils.py             # Helper functions
│
├── data/
│   ├── categories.json
│   └── transactions.json
│
├── README.md
├── requirements.txt
└── .gitignore
>>>>>>> origin/main
```

---

## ▶️ How to Run

<<<<<<< HEAD
1. Install Python 3.9 or above (no external packages required).
=======
1. Install Python 3.9 or above.
>>>>>>> origin/main
2. Clone the repository:
   ```bash
   git clone https://github.com/rana-tarafdar/ExpenZo-Py.git
   cd ExpenZo-Py
   ```
<<<<<<< HEAD
3. Run the application:
   ```bash
   python Expense_Tracker.py
   ```
4. First-time users can select **Register (`2`)** to create an account, then **Login (`1`)** to access the tracker.
=======
3. Install the optional dependencies (only needed for charts):
   ```bash
   pip install -r requirements.txt
   ```
4. Run the application:
   ```bash
   python main.py
   ```
>>>>>>> origin/main

---

## 🔄 ExpenZo (JavaScript) vs ExpenZo-Py (Python)

| Aspect | ExpenZo (JavaScript) | ExpenZo-Py (Python) |
| ------ | -------------------- | ------------------- |
<<<<<<< HEAD
| Type | Web application | CLI desktop application |
| Interface | HTML + CSS | Python Terminal / CLI |
| Logic | Vanilla JavaScript | Python |
| Data storage | Browser LocalStorage | Local JSON files (`users.json`, `income.json`, `expenses.json`) |
| Reports & Export | Browser-based visuals | Terminal Analytics + JSON/CSV Export |
| Runs on | Any web browser | Any system with Python 3 |
=======
| Type | Web application | Desktop application |
| Interface | HTML + CSS | Tkinter |
| Logic | Vanilla JavaScript | Python |
| Data storage | Browser LocalStorage | Local JSON files |
| Charts | Browser-based visuals | Matplotlib |
| Runs on | Any web browser | Any system with Python |
>>>>>>> origin/main

---

## 👥 Team

| Member            | Role        |
| ----------------- | ----------- |
| **Rana Tarafdar** | Team Leader |
| **Rajdeep**       | Team Member |
| **Taukir**        | Team Member |
| **Akanshu**       | Team Member |
| **Abhradeep**     | Team Member |

### GitHub Profiles

- [Rana Tarafdar](https://github.com/rana-tarafdar)
- [Rajdeep](https://github.com/rajdeepbanerjeesp-star)
- [Taukir](https://github.com/taukir666sabri)
- [Akanshu](https://github.com/akanshumallick2007-hash)
- [Abhradeep](https://github.com/Abhradeep1711)

---

## 🌱 Learning Goals

Through this project, the team aims to gain practical experience in:

- Python fundamentals
- Functions, modules, and project structure
<<<<<<< HEAD
- Lists, dictionaries, and JSON/CSV handling
- File handling and UTF-8 console support
- Password hashing (`hashlib`) and input validation
- CRUD operations
- Data calculations and terminal reporting
=======
- Lists, dictionaries, and JSON handling
- File handling
- GUI programming with Tkinter
- Input validation and error handling
- CRUD operations
- Data calculations and basic data visualization
>>>>>>> origin/main
- Git and GitHub
- Team-based software development

---

## 🚧 Project Status

<<<<<<< HEAD
**Active CLI Version Implemented.**

The core CLI application (`Expense_Tracker.py`) is complete with JSON-backed user registration/login, income & expense CRUD, dashboard, analytics, and JSON/CSV export.
=======
**Currently in development.**

The project is being built step by step: first the core logic (storage, calculations, validation), then the Tkinter screens, and finally analytics and export features.
>>>>>>> origin/main

---

## 📚 Project Type

**Project-Based Learning (PBL)**

This project is created for educational purposes to develop practical programming and teamwork skills.

---

## 📄 License

This project is developed for educational purposes.
