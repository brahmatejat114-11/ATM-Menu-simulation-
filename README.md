ATM Simulation Program in C

This project is a simple ATM (Automated Teller Machine) Simulation written in C.
It allows a user to:

Create an account with an initial balance

Enter a password (used as PIN)

Choose ATM operations

Deposit money

Withdraw money

Transfer money

Check account balance


The program uses basic C concepts such as if-else, switch-case, user input, and arithmetic operations.


---

📌 Features

✔ Password (PIN) Verification

The user must enter the correct password before performing any operation.

✔ Basic ATM Menu

The program provides the following options:

1️⃣ Check Balance
2️⃣ Deposit Money
3️⃣ Withdraw Money
4️⃣ Transfer Money

✔ Simple Arithmetic Updates

Each operation shows the updated balance after deposit, withdrawal, or transfer.


---

📁 Project Structure

ATM-Simulation/
│
├── atm.c          # Main C program
└── README.md      # Documentation


---

🛠 Requirements

To compile and run the program, you will need:

A C compiler (GCC, Clang, MSVC, TinyCC, etc.)

Any operating system (Windows / Mac / Linux)

A terminal or IDE (CodeBlocks, VS Code, Dev C++, Turbo C, etc.)



---

▶ How to Compile

Using GCC:

gcc atm.c -o atm


---

▶ How to Run

./atm


---

💻 Program Flow

1️⃣ User sets a password
2️⃣ User enters starting account balance
3️⃣ ATM menu is displayed
4️⃣ User selects an option
5️⃣ User re-enters PIN for verification
6️⃣ Program processes the selected operation
7️⃣ Updated balance is shown


---

🧠 Example Operations

✔ Deposit

User enters deposit amount → new balance is displayed.

✔ Withdraw

Amount is subtracted → updated balance is shown.

✔ Transfer

Amount is "transferred" → displayed final balance.

✔ Check Balance

Shows current account balance.


---

⚠ Limitations

Balance is not updated after each operation (it only shows the result).

Program ends after one operation.

Password/PIN system is basic.

No multiple accounts.

No error checking for negative balances.



---

🚀 Future Improvements

Add looping menu (multiple operations)

Update account balance after every action

Add PIN retry limit

Add bank account numbers for transfer

Store account data in a file

Make UI cleaner and more user friendly



---

📜 License

This project is free to use for learning and educational purposes.


---

