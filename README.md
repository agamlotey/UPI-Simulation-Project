# UPI-Simulation-Project
# Payees — UPI Demo

> A desktop UPI-style payments app built in Python with a Tkinter interface. Create accounts, log in securely, send money, split bills, and track transaction history — all running locally as a simulation.

Payees is an object-oriented programming project that models a simplified Unified Payments Interface (UPI). It demonstrates clean separation between data models, business logic, persistence, and the user interface.

---

## Disclaimer

Payees is a **learning project and a simulation — it is not a real payment system.** No real money is involved, it does not connect to any bank or the actual UPI network, and it should not be used to handle real funds. All data is stored locally in a plain JSON file.

---

## Features

- **Accounts & authentication** — sign up with a name, email/UPI ID, and password; passwords are hashed with PBKDF2-SHA256 (never stored in plain text).
- **Send money** — transfer funds from one account to another, with balance checks to prevent overdrafts.
- **Split bills** — divide a total amount evenly among several participants and execute the transfers in one step.
- **Transaction history** — every send and split is recorded with an ID, timestamp, amount, and status.
- **Balance tracking** — each user gets a starting balance of 1000 and can check it anytime.
- **Export** — save the full transaction history to a JSON file.
- **Local persistence** — all users and transactions are saved to `upi_data.json` and reloaded on startup.
- **Modern GUI** — a clean, card-based Tkinter interface with login, dashboard, and dedicated screens for sending, splitting, and viewing transactions.

---

## Architecture

The project is organized into four layers, each in its own file:

| File | Layer | Responsibility |
|------|-------|----------------|
| `model.py` | Data models | `Entity`, `Account`, `User`, and `Transaction` classes — the object-oriented core. |
| `system.py` | Business logic | `UPISystem` — registration, login, transfers, bill splitting, and saving/loading data. |
| `gui.py` | Interface | `PayeesGUI` — the Tkinter windows, screens, and event handlers. |
| `main.py` | Entry point | Launches the app and locates the GUI class. |
| `upi_data.json` | Storage | Local JSON file holding all users and transactions. |

This separation means the data models know nothing about the UI, and the business logic can be tested independently of Tkinter.

---

## Object-oriented design

- **Abstraction & inheritance** — `Entity` is a base class carrying a shared `entity_id` and `created_at`; `Account` and `User` build on it.
- **Encapsulation** — `Account` keeps its `_balance` internal and only changes it through `deposit()` and `withdraw()`, which enforce the rules (positive amounts, no overdrafts).
- **Behaviour on objects** — a `Transaction` knows how to `process_transaction()` itself: withdraw from the sender, deposit to the receiver, and update its own status.
- **Serialization** — every model has `to_dict()` / `from_dict()` methods so objects can be saved to and restored from JSON.

---

## Requirements

- **Python 3.7+**
- **Tkinter** — included with most Python installations. On some Linux systems install it with:

  ```bash
  sudo apt install python3-tk
  ```

The project uses only the Python standard library — there are no third-party packages to install.

---

## How to run

```bash
# Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Move into the project folder and launch
cd upi
python main.py
```

The app opens on the login screen. Click **Sign Up** to create an account, then sign in.

---

## Using the app

1. **Sign up** — create an account with a name, email/UPI ID, and password. You start with a balance of 1000.
2. **Sign in** — log in with your email/UPI ID and password.
3. **Send money** — enter a receiver's UPI ID and an amount on the Send screen.
4. **Split a bill** — enter a total and the participants' UPI IDs; the amount is divided evenly and sent.
5. **View history** — see all your past transactions on the Transactions screen.
6. **Export** — save your transaction history to a JSON file.

> To try transfers, create at least two accounts so you have someone to send money to.

---

## Notes

- All data lives in `upi_data.json` in the project folder. Deleting that file resets the app to a clean state.
- Because `upi_data.json` contains account data and password hashes, you may want to add it to `.gitignore` so personal test data isn't committed to GitHub.
- Run the app from inside the `upi/` folder (as shown above) — the modules import each other by plain name (`from system import UPISystem`), so the working directory needs to be `upi/`.
