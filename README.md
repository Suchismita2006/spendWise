# SpendWise

A command-line personal finance and expense management application built with **Python** and **MySQL**.

---

## Features

- **User Authentication (`cli/auth_menu.py`, `services/auth_service.py`)**
  - User registration and login with hidden password input (`getpass`).
  - Passwords hashed securely with `bcrypt` (`bcrypt.hashpw` / `bcrypt.checkpw`).
- **Transaction Management (`cli/transaction_menu.py`, `services/transaction_service.py`)**
  - Add income and expense entries with category, amount, description, and date (defaults to today if left blank).
  - View all transactions sorted by date, update existing entries, or delete transactions with confirmation.
- **Monthly Budgets (`cli/budget_menu.py`, `services/budget_service.py`)**
  - Set or update category-wise monthly budgets (`ON DUPLICATE KEY UPDATE`).
  - View budgets for a specific month and year, or delete a budget.
- **Savings Goals (`cli/goal_menu.py`, `services/goal_service.py`)**
  - Create savings goals with a target amount and optional target date.
  - View saved vs. remaining amounts, update saved amounts, and delete goals.
- **Analytics & Summaries (`cli/main_menu.py`, `services/analytics_service.py`)**
  - **Monthly Summary**: Total income, total expenses, and net balance for a selected month and year.
  - **Category Summary**: Category-wise expense breakdown ordered from highest to lowest spend.
- **Input Validation (`utils/validators.py`)**
  - Validates names (minimum 2 characters), email format, password length (minimum 6 characters), positive amounts, `YYYY-MM-DD` dates, months (`1–12`), and years (`2000–2100`).

---

## Tech Stack

- **Language**: Python 3
- **Database**: MySQL
- **Database Driver**: `mysql-connector-python`
- **Password Hashing**: `bcrypt`

---

## Project Structure

```text
SpendWise/
├── main.py                        # Application entry point (auth_menu -> main_menu)
├── config.py                      # MySQL connection configuration (DB_CONFIG)
├── cli/
│   ├── auth_menu.py               # Register, Login, Exit menu
│   ├── main_menu.py               # Dashboard, Monthly & Category Summaries
│   ├── transaction_menu.py        # Income & Expense CRUD menus
│   ├── budget_menu.py             # Monthly Budget menus
│   └── goal_menu.py               # Savings Goals menus
├── database/
│   ├── db_connection.py           # MySQL connection helper (get_connection)
│   └── schema.sql                 # SQL schema for spendwise database & tables
├── services/
│   ├── auth_service.py            # Registration, login & bcrypt hashing
│   ├── transaction_service.py     # Transaction database operations
│   ├── budget_service.py          # Budget database operations
│   ├── goal_service.py            # Savings goals database operations
│   └── analytics_service.py       # Monthly & category summary queries
└── utils/
    └── validators.py              # Input validation helpers
```

---

## Database Schema

The database schema in [`database/schema.sql`](database/schema.sql) creates the `spendwise` database with four tables:

1. `users` — Stores `user_id`, `name`, `email` (unique), `password_hash`, and `created_at`.
2. `transactions` — Stores `transaction_id`, `user_id` (FK to `users`), `type` (`'income'` / `'expense'`), `category`, `amount`, `description`, `transaction_date`, and `created_at`.
3. `budgets` — Stores `budget_id`, `user_id` (FK to `users`), `category`, `amount`, `month`, `year`, and `created_at` with a unique constraint on `(user_id, category, month, year)`.
4. `savings_goals` — Stores `goal_id`, `user_id` (FK to `users`), `goal_name`, `target_amount`, `saved_amount`, `target_date`, and `created_at`.

---

## Setup & Usage

### 1. Prerequisites
- Python 3.x
- MySQL Server

### 2. Clone the Repository
```bash
git clone https://github.com/Suchismita2006/spendWise.git
cd spendWise
```

### 3. Install Dependencies
Create and activate a virtual environment (recommended), then install the required packages:
```bash
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

pip install mysql-connector-python bcrypt
```

### 4. Set Up the MySQL Database
Run the schema script in MySQL to create the `spendwise` database and tables:
```bash
mysql -u root -p < database/schema.sql
```

Update [`config.py`](config.py) with your MySQL credentials if needed:
```python
DB_CONFIG = {
    "host": "localhost",
    "user": "root",
    "password": "your_mysql_password",
    "database": "spendwise"
}
```

### 5. Run the Application
```bash
python main.py
```
