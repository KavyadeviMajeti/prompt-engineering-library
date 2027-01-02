# Prompt 2 – Specific Prompt

## Java-Based Expense Tracker Application

## 1. Prompt Given

```text
Act as an experienced Java developer.

Develop a Java-based Expense Tracker application using Core Java.

## Functional Requirements

The application should provide the following functionalities:

1. Add a new expense with expense name, category and amount.
2. Display all recorded expenses.
3. Search expenses by category.
4. Calculate the total amount spent.
5. Display category-wise spending summaries.
6. Display the total number of recorded expenses.
7. Exit the application.

## Input Validation

1. Expense name must not be empty.
2. Expense category must not be empty.
3. Expense amount must be greater than zero.
4. Reject non-numeric expense amounts.
5. Handle invalid menu choices without terminating the application.

## Technical Requirements

1. Use Core Java.
2. Use object-oriented programming principles.
3. Create separate classes for expense details and expense management.
4. Use ArrayList to store expense records.
5. Use methods to separate application functionalities.
6. Use a menu-driven console interface.
7. Store data in memory only. Do not use a database or file handling.

## Expected Output

Provide:

1. Project structure.
2. Complete Java source code.
3. Explanation of each class and its responsibilities.
4. Explanation of important Java concepts used.
5. Sample execution demonstrating the main functionalities.

Ensure that the implementation follows all the specified requirements.
```

## 2. Response Obtained

### 1. Introduction

The Specific Prompt provides detailed instructions for developing an Expense Tracker application using Core Java.

Unlike the Basic Prompt, which describes the application at a high level, this prompt specifies the functional requirements, input validation rules, technical requirements, and expected output.

The application follows Object-Oriented Programming principles and uses `ArrayList` to store expense records in memory.

### 2. Project Structure

The project is organized into separate classes based on their responsibilities.

```plaintext
ExpenseTracker/
│
└── src/
    └── com/
        └── expensetracker/
            │
            ├── Expense.java
            │
            ├── ExpenseManager.java
            │
            └── Main.java
```

**Class responsibilities:**

| Class | Responsibility |
|---|---|
| `Expense` | Stores individual expense details. |
| `ExpenseManager` | Manages expense records and performs operations. |
| `Main` | Provides the menu-driven interface and accepts user input. |

### 3. Complete Java Source Code

**1. Expense.java**

This class represents an individual expense and stores its name, category, and amount.

```java
package com.expensetracker;

public class Expense {

    private String expenseName;
    private String category;
    private double amount;

    public Expense(String expenseName, String category, double amount) {
        this.expenseName = expenseName;
        this.category = category;
        this.amount = amount;
    }

    public String getExpenseName() {
        return expenseName;
    }

    public String getCategory() {
        return category;
    }

    public double getAmount() {
        return amount;
    }

    public void displayExpense() {
        System.out.println("Expense Name: " + expenseName);
        System.out.println("Category: " + category);
        System.out.println("Amount: ₹" + amount);
        System.out.println("--------------------------------");
    }
}
```

**2. ExpenseManager.java**

This class handles all expense-related operations, including adding, displaying, searching, and calculating expenses.

```java
package com.expensetracker;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;

public class ExpenseManager {

    private ArrayList<Expense> expenses;

    public ExpenseManager() {
        expenses = new ArrayList<>();
    }

    // Add a new expense
    public void addExpense(Expense expense) {
        expenses.add(expense);
        System.out.println("Expense added successfully!");
    }

    // Display all expenses
    public void displayAllExpenses() {

        if (expenses.isEmpty()) {
            System.out.println("No expenses recorded.");
            return;
        }

        System.out.println("\n===== ALL EXPENSES =====");

        for (Expense expense : expenses) {
            expense.displayExpense();
        }
    }

    // Search expenses by category
    public void searchByCategory(String category) {

        boolean found = false;

        System.out.println("\n===== SEARCH RESULTS =====");

        for (Expense expense : expenses) {

            if (expense.getCategory().equalsIgnoreCase(category)) {

                expense.displayExpense();
                found = true;
            }
        }

        if (!found) {
            System.out.println("No expenses found in this category.");
        }
    }

    // Calculate total expenses
    public double calculateTotalExpenses() {

        double total = 0;

        for (Expense expense : expenses) {
            total += expense.getAmount();
        }

        return total;
    }

    // Display category-wise spending
    public void displayCategoryWiseSummary() {

        if (expenses.isEmpty()) {
            System.out.println("No expenses available.");
            return;
        }

        HashMap<String, Double> categoryTotals = new HashMap<>();

        for (Expense expense : expenses) {

            String category = expense.getCategory();

            categoryTotals.put(
                category,
                categoryTotals.getOrDefault(category, 0.0)
                    + expense.getAmount()
            );
        }

        System.out.println("\n===== CATEGORY-WISE SUMMARY =====");

        for (Map.Entry<String, Double> entry : categoryTotals.entrySet()) {

            System.out.println(
                entry.getKey() + " : ₹" + entry.getValue()
            );
        }
    }

    // Display total number of expenses
    public int getTotalExpenseCount() {
        return expenses.size();
    }
}
```

**3. Main.java**

This class acts as the entry point of the application. It displays the menu, accepts user input, validates the inputs, and calls the appropriate methods from `ExpenseManager`.

```java
package com.expensetracker;

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        ExpenseManager manager = new ExpenseManager();

        int choice;

        do {

            System.out.println("\n===== EXPENSE TRACKER =====");
            System.out.println("1. Add Expense");
            System.out.println("2. Display All Expenses");
            System.out.println("3. Search Expenses by Category");
            System.out.println("4. Calculate Total Expenses");
            System.out.println("5. Category-wise Spending Summary");
            System.out.println("6. Display Total Expense Count");
            System.out.println("7. Exit");

            System.out.print("Enter your choice: ");

            if (!scanner.hasNextInt()) {

                System.out.println("Invalid input! Enter a number.");
                scanner.nextLine();
                continue;
            }

            choice = scanner.nextInt();
            scanner.nextLine();

            switch (choice) {

                case 1:
                    addExpense(scanner, manager);
                    break;

                case 2:
                    manager.displayAllExpenses();
                    break;

                case 3:
                    System.out.print("Enter category to search: ");
                    String category = scanner.nextLine().trim();

                    if (category.isEmpty()) {
                        System.out.println("Category cannot be empty.");
                    } else {
                        manager.searchByCategory(category);
                    }
                    break;

                case 4:
                    System.out.println(
                        "Total Expenses: ₹" +
                        manager.calculateTotalExpenses()
                    );
                    break;

                case 5:
                    manager.displayCategoryWiseSummary();
                    break;

                case 6:
                    System.out.println(
                        "Total Number of Expenses: " +
                        manager.getTotalExpenseCount()
                    );
                    break;

                case 7:
                    System.out.println("Exiting Expense Tracker...");
                    break;

                default:
                    System.out.println("Invalid choice! Please try again.");
            }

        } while (choice != 7);

        scanner.close();
    }

    // Accept and validate expense details
    public static void addExpense(
            Scanner scanner,
            ExpenseManager manager) {

        System.out.print("Enter expense name: ");
        String name = scanner.nextLine().trim();

        if (name.isEmpty()) {
            System.out.println("Expense name cannot be empty.");
            return;
        }

        System.out.print("Enter expense category: ");
        String category = scanner.nextLine().trim();

        if (category.isEmpty()) {
            System.out.println("Expense category cannot be empty.");
            return;
        }

        System.out.print("Enter expense amount: ");

        if (!scanner.hasNextDouble()) {

            System.out.println("Invalid amount! Enter a numeric value.");
            scanner.nextLine();
            return;
        }

        double amount = scanner.nextDouble();
        scanner.nextLine();

        if (amount <= 0 ||
                Double.isInfinite(amount) ||
                Double.isNaN(amount)) {

            System.out.println("Amount must be greater than zero.");
            return;
        }

        Expense expense = new Expense(name, category, amount);

        manager.addExpense(expense);
    }
}
```

### 4. Explanation of Each Class

**A. Expense Class**

The `Expense` class represents a single expense record.

It contains:

- `expenseName`: Stores the name of the expense.
- `category`: Stores the expense category.
- `amount`: Stores the amount spent.

The constructor initializes these values when an expense object is created.

Getter methods provide access to the private attributes, following encapsulation.

**B. ExpenseManager Class**

The `ExpenseManager` class is responsible for managing all expense records.

Its important methods are:

| Method | Purpose |
|---|---|
| `addExpense()` | Adds a new expense to the ArrayList. |
| `displayAllExpenses()` | Displays all recorded expenses. |
| `searchByCategory()` | Finds expenses belonging to a particular category. |
| `calculateTotalExpenses()` | Calculates the total spending. |
| `displayCategoryWiseSummary()` | Calculates spending for each category. |
| `getTotalExpenseCount()` | Returns the number of recorded expenses. |

**C. Main Class**

The `Main` class controls the application's execution.

It:

1. Creates a Scanner object for user input.
2. Creates an ExpenseManager object.
3. Displays the application menu.
4. Accepts the user's choice.
5. Validates input.
6. Calls the appropriate ExpenseManager method.
7. Repeats the menu until the user selects Exit.

### 5. Important Java Concepts Used

| Concept | Application |
|---|---|
| Classes and Objects | Expense, ExpenseManager and Main. |
| Encapsulation | Private expense attributes with getter methods. |
| Constructors | Initialize expense objects. |
| ArrayList | Dynamically stores expense records. |
| HashMap | Stores category-wise spending totals. |
| Methods | Separates application functionalities. |
| Enhanced for loop | Iterates through expense records. |
| Switch statement | Handles menu selections. |
| Do-while loop | Repeatedly displays the menu. |
| Scanner | Accepts user input. |
| Input validation | Prevents invalid expense information. |

### 6. Sample Execution

**Adding Expenses**

```plaintext
===== EXPENSE TRACKER =====
1. Add Expense
2. Display All Expenses
3. Search Expenses by Category
4. Calculate Total Expenses
5. Category-wise Spending Summary
6. Display Total Expense Count
7. Exit

Enter your choice: 1

Enter expense name: Groceries
Enter expense category: Food
Enter expense amount: 1500

Expense added successfully!
```

```plaintext
Enter your choice: 1

Enter expense name: Bus Ticket
Enter expense category: Transport
Enter expense amount: 500

Expense added successfully!
```

```plaintext
Enter your choice: 1

Enter expense name: Restaurant
Enter expense category: Food
Enter expense amount: 800

Expense added successfully!
```

**Displaying All Expenses**

```plaintext
Enter your choice: 2

===== ALL EXPENSES =====

Expense Name: Groceries
Category: Food
Amount: ₹1500.0
--------------------------------

Expense Name: Bus Ticket
Category: Transport
Amount: ₹500.0
--------------------------------

Expense Name: Restaurant
Category: Food
Amount: ₹800.0
--------------------------------
```

**Searching Expenses by Category**

```plaintext
Enter your choice: 3

Enter category to search: Food

===== SEARCH RESULTS =====

Expense Name: Groceries
Category: Food
Amount: ₹1500.0
--------------------------------

Expense Name: Restaurant
Category: Food
Amount: ₹800.0
--------------------------------
```

**Calculating Total Expenses**

```plaintext
Enter your choice: 4

Total Expenses: ₹2800.0
```

**Category-wise Spending Summary**

```plaintext
Enter your choice: 5

===== CATEGORY-WISE SUMMARY =====

Food : ₹2300.0
Transport : ₹500.0
```

**Displaying Total Expense Count**

```plaintext
Enter your choice: 6

Total Number of Expenses: 3
```

**Input Validation**

```plaintext
Enter your choice: 1

Enter expense name:

Expense name cannot be empty.
```

```plaintext
Enter expense amount: abc

Invalid amount! Enter a numeric value.
```

```plaintext
Enter expense amount: -500

Amount must be greater than zero.
```

**Exiting the Application**

```plaintext
Enter your choice: 7

Exiting Expense Tracker...
```

### 7. Requirement Verification

| Requirement | Implementation |
|---|---|
| Add expenses | `addExpense()` |
| Display all expenses | `displayAllExpenses()` |
| Search by category | `searchByCategory()` |
| Calculate total spending | `calculateTotalExpenses()` |
| Category-wise summary | `displayCategoryWiseSummary()` |
| Total expense count | `getTotalExpenseCount()` |
| Exit application | Menu option 7 |
| Validate empty name | `name.isEmpty()` |
| Validate empty category | `category.isEmpty()` |
| Validate positive amount | `amount <= 0` |
| Reject non-numeric amount | `hasNextDouble()` |
| Handle invalid menu input | `hasNextInt()` and default case |
| Store data in memory | `ArrayList` |

### 8. Conclusion

The Specific Prompt produces a more structured and functional Expense Tracker application compared to the Basic Prompt.

It introduces separate classes for expense representation and expense management, implements all specified functional requirements, and includes input validation.

The application also demonstrates the practical use of `ArrayList` and `HashMap` for managing and analyzing expense records.

**Improvement over Prompt 1:** The application now supports category-based searching, category-wise spending summaries, expense counting, better input validation, and separation of responsibilities across three classes.
