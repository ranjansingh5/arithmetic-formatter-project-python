# ➗ Arithmetic Formatter (Python Mini Project)
## 📌 Project Overview

The Arithmetic Formatter is a Python function that takes a list of arithmetic problems (addition and subtraction) and formats them vertically and side-by-side, just like students do on paper.
It optionally displays the answers when requested.

This project is part of the FreeCodeCamp Scientific Computing with Python curriculum and focuses on string manipulation, formatting, and validation logic.

---

## Table of Contents
- [Features](features)
- [Technologies Used](technologies-used)
- [Function Signature](function-signature)
- [Return Value](return-value)
- [Formatting Rules](formatting-rules)
- [Error Conditions](error-conditions)
- [Concepts Practiced](concepts-practiced)
- [Future Enhancements](future-enhancements)
- [Author](author)

---

## ✨ Features

- Formats arithmetic problems vertically
- Supports addition (+) and subtraction (-) only
- Displays problems side-by-side with proper spacing
- Optional answer display
- Strict input validation with clear error messages

---

## 🛠️ Technologies Used

- Python 
- Core Python only (no external libraries)

---

## 📥 Function Signature
arithmetic_arranger(problems, show_answers=False)

---

## 📤 Return Value

- Returns a formatted string if input is valid
- Returns an error message string if input is invalid

---

## 📐 Formatting Rules

- Numbers are right-aligned
- One space between operator and longest operand
- Four spaces between problems
- Dash line matches problem width
- Order of problems is preserved

---

## 🚫 Error Conditions

The function returns an error message if:

Condition	Error Message
More than 5 problems	`Error: Too many problems.`

Invalid operator	    `Error: Operator must be '+' or '-'.`

Non-digit characters	`Error: Numbers must only contain digits.`

More than 4 digits	  `Error: Numbers cannot be more than four digits.`

---

## 🧠 Concepts Practiced

- String manipulation
- List operations
- Conditional logic
- Input validation
- Formatting with rjust()
- Loops and control flow

---

## 📂 Project Structure

arithmetic-formatter/
│

├── arithmetic_formatter_project.py

└── README.md

---

## 🚀 Future Enhancements

- Support multiplication and division
- Add unit tests
- Convert to Object-Oriented Programming (OOP)
- Build a GUI or web interface

---

👨‍💻 Author

**Ranjan Singh**

📧Email: singhranjano602@gmail.com

🔗[linkedIn](https://www.linkedin.com/in/ranjan-singh-699735354/)