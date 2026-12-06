# Banking System (Option C)

**Project chosen: Option C – Banking System**

A command-line banking simulator built with Python, Object-Oriented Programming and SQLite. It manages customer accounts, enforces balance rules, and logs every transaction in a local database file (`bank.db`).

## Features
- Create an account (Savings/Checking) with an initial deposit, and view account details
- Deposit and withdraw money (amounts must be positive; withdrawals cannot exceed the balance)
- Transfer money between two accounts in one atomic operation
- Every deposit, withdrawal and transfer is logged in a separate `transactions` table
- Print a statement for any account
- Extras: list all accounts, rename the holder (UPDATE), close an empty account (DELETE)

## Files
| File | Description |
|---|---|
| `Banking_System.ipynb` | The full project: code, markdown explanations, demo and interactive menu |
| `README.md` | This file |

## How to run
1. Make sure Python 3.8+ and Jupyter are installed (`pip install notebook`). No other packages are needed — only the standard library (`sqlite3`, `dataclasses`, `datetime`).
2. Open the notebook:
   ```
   jupyter notebook Banking_System.ipynb
   ```
3. Choose **Run → Run All Cells**. This runs an automated demo (section 7) on a temporary in-memory database, showing deposits, withdrawals, a transfer, statements and the error handling.
4. To use the interactive menu, go to the last code cell (section 8), change `RUN_APP = False` to `RUN_APP = True`, and run that cell. Type a menu number and press Enter. Choose `0` to exit.

Your data is stored in `bank.db`, which is created automatically in the same folder, so accounts are still there the next time you run the notebook. Delete `bank.db` to start fresh.

## Database design
- `accounts(account_number, holder_name, account_type, balance, created_at)`
- `transactions(transaction_id, account_number, action, amount, timestamp, direction, counterparty, balance_after)`

Tables are created with `CREATE TABLE IF NOT EXISTS`, and all queries are parameterized (`?` placeholders).
