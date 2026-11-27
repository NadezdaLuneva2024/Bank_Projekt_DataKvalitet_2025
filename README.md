Bank Project – Data Quality (2025)
School group project from the Data Manager programme at TUC Yrkeshögskola. It is a small banking domain model in Python, stored in PostgreSQL, with a data quality check on transaction data using Great Expectations.

What it does
Models a bank's core entities as Python classes: Bank, Customer, Account and Transaction.
Stores everything in PostgreSQL. The schema (create_db.sql) has four tables, banks, customers, accounts and transactions, with primary keys, unique constraints (bank number, SSN, account number) and defaults.
Calculates balances from the transaction log instead of storing them, so the balance always matches the transactions.
Applies business rules in code. Deposits must be positive. A withdrawal is blocked if it would exceed balance plus credit. Every new customer gets a personal account.
Validates transaction data with Great Expectations (validate-transactions.ipynb). The data is loaded with pandas, validated against an expectation suite (amounts must be between 0.01 and 100 000), and a validation report is printed.
Data flow
app.py (usage examples)
   └─> Bank / Customer / Account / Transaction classes
          └─> db.py (one shared psycopg2 connection, singleton)
                 └─> PostgreSQL: banks, customers, accounts, transactions

transactions.csv ─> pandas ─> Great Expectations suite ─> validation report
How to run
Create a PostgreSQL database named bank and run create_db.sql.
Set the connection details in db.py.
Install the dependencies: pip install psycopg2-binary pandas great_expectations.
Run python app.py. It creates a bank, a customer and accounts, then runs deposits and withdrawals, including blocked overdraws.
Open validate-transactions.ipynb and run it to validate data/transactions.csv.
My contribution
What I would improve next
Move database credentials to environment variables instead of keeping them in code.
Add more expectations (no nulls, unique transaction IDs, valid account numbers, timestamps not in the future) and run them automatically on every load.
Add unit tests with pytest for the business rules (overdraw, negative deposit).
Implement the planned roles (Officer, Manager) and interest calculation.
Replace raw SQL with SQLAlchemy and manage schema changes with Alembic migrations.
Orchestrate the load and the validation as one scheduled pipeline (Prefect or Airflow).
