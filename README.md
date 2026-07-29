# 🏦 Bank Management System (C++)

A lightweight, modular console-based **Bank Management System** written in C++. This application handles client data persistence using text files (`fstream`) and features a complete transaction engine for managing client deposits, withdrawals, and account balances with input validation.

---

## 🌟 Key Features

* **Client Management:** Complete CRUD operations (Add, View, Update, Soft-Delete) with duplicate Account Number protection.
* **Transaction Engine:**
  * **Deposit:** Add funds to any account in real-time.
  * **Withdraw:** Safely withdraw funds with automatic check against maximum available balance.
  * **Total Balances:** Tabulated report showcasing all client balances alongside total system assets.
* **Data Persistence:** Reads and writes structured data to `Clients.txt` using a custom delimiter (`#//#`).

---

## 🛠️ Concepts & Technologies Used

* **C++ Fundamentals:** Structures (`struct`), Enumerations (`enum`), References (`&`), and File Streams (`fstream`).
* **Data Structures:** Vectors (`std::vector`) for dynamic memory management.
* **String Manipulation:** Dynamic record parsing and delimiter splitting algorithms.
* **Input Validation:** Stream cleaning with `std::ws` to handle spaces and prevent invalid inputs.

---

