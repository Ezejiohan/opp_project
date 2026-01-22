Coffee Machine (OOP Version – Python)
📌 Overview

This project is a Python console-based Coffee Machine simulation built using Object-Oriented Programming (OOP) principles.
It models real-world coffee machine components such as the menu, coffee maker, and money processor using separate classes for clean structure and scalability.

🧱 Project Architecture

The application is divided into the following core classes:

🧾 MenuItem

Represents a single drink on the menu.

Stores drink name

Stores ingredient requirements

Stores cost

📋 Menu

Manages all available drinks.

Displays menu options

Finds and returns selected drinks

☕ CoffeeMaker

Handles coffee preparation.

Tracks available resources (water, milk, coffee)

Checks ingredient sufficiency

Deducts resources when making coffee

Prints resource reports

💰 MoneyMachine

Manages payments and profit.

Processes coin input

Validates transactions

Calculates change

Tracks total profit

⚙️ How the Program Works

The user selects a drink from the menu.

The machine checks if enough ingredients are available.

The user inserts coins.

If payment is sufficient:

Change is returned.

Ingredients are deducted.

Coffee is served.

The program runs continuously until turned off.

🧾 Commands
Command	Description
latte	Buy a latte
espresso	Buy an espresso
cappuccino	Buy a cappuccino
report	Display resources and profit
off	Turn off the machine
📂 Project Structure
.
├── main.py              # Main program loop
├── menu.py              # Menu and MenuItem classes
├── coffee_maker.py      # CoffeeMaker class
├── money_machine.py     # MoneyMachine class
└── README.md
