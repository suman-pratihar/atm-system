# 🏧 ATM Simulator

A beginner-friendly, menu-driven ATM simulation built with pure Python. It models the core operations of an ATM (setting a PIN, depositing, withdrawing and checking a balance) in a clean, function-based structure that runs in the terminal.

![Python](https://img.shields.io/badge/Python-3.6%2B-blue?logo=python&logoColor=white)
![Type](https://img.shields.io/badge/Type-CLI%20Application-lightgrey)
![Status](https://img.shields.io/badge/Status-Mini%20Project-green)

---

## 📑 Table of Contents

- [Features](#-features)
- [Demo](#-demo)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [How It Works](#-how-it-works)
- [Known Limitations](#-known-limitations)
- [Future Improvements](#-future-improvements)
- [Concepts Practiced](#-concepts-practiced)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

| Feature | Description |
|---|---|
| **Set PIN** | Create a 4-digit PIN with a confirmation step to prevent typos |
| **Deposit** | Add funds to the account after PIN verification |
| **Withdraw** | Withdraw funds after PIN verification, with an insufficient-funds check |
| **Check Balance** | View the available balance after PIN verification |
| **Continuous Session** | After each transaction, choose whether to continue or exit |

---

## 🎬 Demo

```text
------------------------------------------------------------
-----WELCOME TO THIS ATM------
Enter 1: Deposit
Enter 2: Withdraw
Enter 3: Check Balance
Enter 4: Set Pin
Enter 5: Exit
Enter your choice: 4
------------------------------------------------------------
Enter a 4 Digit Pin: 1234
Confirm your Pin: 1234
Pin set successful
Do you want to continue (y/n)? :  y
------------------------------------------------------------
-----WELCOME TO THIS ATM------
Enter your choice: 1
Enter a 4 Digit Pin: 1234
Enter your amount to Deposit: 5000
Amount of 5000 Rs. Deposited Successfully
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.6 or higher** (f-strings are used)

Check your version:

```bash
python --version
```

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/atm-simulator.git
   cd atm-simulator
   ```

2. **Run the program**

   ```bash
   python atm.py
   ```

> No external libraries are required. The project uses only the Python standard library.

---

## 📖 Usage

When the program starts, the main menu is displayed:

| Option | Action |
|:---:|---|
| `1` | Deposit money |
| `2` | Withdraw money |
| `3` | Check balance |
| `4` | Set PIN |
| `5` | Exit |

**Recommended first-time flow:**

1. Choose **4** to set your PIN. A PIN must be set before any other operation works.
2. Choose **1** to deposit funds.
3. Choose **3** to confirm your balance.
4. Choose **2** to withdraw funds.
5. Choose **5** to exit.

---

## 🗂 Project Structure

```text
atm-simulator/
├── atm.py        # Main source file (all ATM logic)
└── README.md     # Project documentation
```

---

## ⚙️ How It Works

### Global State

| Variable | Initial Value | Purpose |
|---|---|---|
| `bal` | `0` | Current account balance (in Rs.) |
| `og_pin` | `None` | The user's PIN. `None` means no PIN has been set yet |

### Functions

| Function | Responsibility |
|---|---|
| `set_pin()` | Prompts for a PIN twice and saves it if both entries match |
| `check_bal()` | Verifies the PIN, then displays the balance |
| `deposit()` | Verifies the PIN, then adds the entered amount to `bal` |
| `withdraw()` | Verifies the PIN, then deducts the amount if `amt <= bal` |
| `services()` | Main loop: displays the menu and routes to the chosen function |

### Program Flow

```text
        ┌─────────────┐
        │  services() │◄───────────────┐
        └──────┬──────┘                │
               ▼                       │
      Display menu & read choice       │
               ▼                       │
   ┌───────────┴───────────┐           │
   │ 1 Deposit  2 Withdraw │           │
   │ 3 Balance  4 Set PIN  │           │
   └───────────┬───────────┘           │
               ▼                       │
     Continue? (y/n) ── y ─────────────┘
               │
               n
               ▼
             Exit
```

---

## ⚠️ Known Limitations

This is a learning project, so some behaviors are intentionally simple:

- **Re-setting the PIN gets stuck.** Selecting *Set Pin* after a PIN already exists prints `Pin is already set` repeatedly, because the loop has no exit for that case.
- **No input validation.** Entering letters instead of numbers raises a `ValueError` and crashes the program.
- **PIN length isn't enforced.** The prompt asks for 4 digits, but any integer is accepted (and a PIN starting with `0`, like `0123`, loses its leading zero).
- **Negative amounts are accepted** for deposits and withdrawals.
- **Invalid menu choices** (e.g. `7`) are not reported before the "continue?" prompt.
- **No persistence.** The balance and PIN live in memory and reset every time the program closes.
- **No attempt limit.** A wrong PIN can be retried indefinitely.
- **The PIN is stored in plain text.**

---

## 🔮 Future Improvements

- [ ] Fix the *Set Pin* loop and add a **Change PIN** option (verify old PIN first)
- [ ] Add `try/except` blocks for robust input handling
- [ ] Validate PIN length (exactly 4 digits) by reading the PIN as a string
- [ ] Reject zero and negative amounts
- [ ] Lock the account after 3 incorrect PIN attempts
- [ ] Add a **mini statement** that tracks transaction history
- [ ] Persist data to a file or database (JSON, SQLite)
- [ ] Hash the PIN instead of storing it in plain text
- [ ] Refactor into a class-based design (`class ATM`) to remove global variables
- [ ] Add unit tests with `unittest` or `pytest`

---

## 🧠 Concepts Practiced

- Functions and modular code design
- Global variables and the `global` keyword
- `while` loops and `break` / `continue` control flow
- Conditional logic (`if` / `elif` / `else`)
- User input and formatted output (f-strings)

---

## 🤝 Contributing

Contributions, suggestions and bug reports are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE). Feel free to use and modify it for learning purposes.

---

## 👤 Author

**Your Name**
GitHub: [suman-pratihar](https://github.com/suman-pratihar)

---

*Built as a Python mini project to practice core programming fundamentals.*
