# Student Expense Tracker

A simple beginner-friendly Student Expense Tracker made using **HTML, CSS, and JavaScript**. It helps students record their income and expenses and see how much money they have left.

## Features

- Add an income or expense.
- Enter a description, amount, and category.
- View total income, total expenses, and balance.
- Filter the transaction list by all, income, or expense.
- Delete a transaction.
- Save transactions in the browser using `localStorage`.
- Responsive layout for smaller screens.

## Project files

```text
student-expense-tracker/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Technologies used

- **HTML:** Creates the page structure, form, summary cards, and transaction table.
- **CSS:** Adds colours, spacing, layout, and responsive design.
- **JavaScript:** Adds transactions, deletes them, filters the list, calculates totals, and saves data.
- **localStorage:** Keeps the transactions saved in the same browser on the same device.

## How to run the project

1. Download and extract the ZIP file.
2. Open the `student-expense-tracker` folder.
3. Double-click `index.html`, or open it in a web browser.
4. Add a description and amount, choose the transaction type and category, and click **Add Transaction**.

No installation or internet connection is required.

## How it works

1. When the form is submitted, JavaScript reads the entered details.
2. A transaction object is created and added to the `transactions` array.
3. The `displayTransactions()` function shows the records in the table.
4. The `updateSummary()` function calculates income, expenses, and balance.
5. The `saveTransactions()` function stores the array in browser local storage.
6. The filter and delete functions update the displayed transactions and saved data.

## Note

The data is stored only in the browser's local storage. It is not uploaded to an online server. If browser data is cleared, saved transactions may be lost.
