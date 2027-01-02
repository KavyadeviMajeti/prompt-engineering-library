# Prompt 3 – Structured Prompt

## Java-Based Expense Tracker Application

## 1. Prompt Given

```text
# Prompt 3 – Structured Prompt

## Role

Act as a senior Java developer with strong knowledge of Core Java, Object-Oriented Programming and software design.

## Context

I want to develop a Java-based Expense Tracker application for managing personal expenses.

The application should be beginner-friendly, menu-driven and console-based.

## Task

Design and implement a complete Expense Tracker application using Core Java.

## 1. Functional Requirements

The application must support:

1. Adding a new expense.
2. Displaying all recorded expenses.
3. Searching expenses by category.
4. Calculating total expenses.
5. Displaying category-wise spending summaries.
6. Displaying the total number of expenses.
7. Exiting the application.

Each expense should contain:

- Expense ID
- Expense name
- Category
- Amount

## 2. Input Validation

Implement the following validations:

1. Expense name must not be empty.
2. Category must not be empty.
3. Amount must be a valid numeric value greater than zero.
4. Reject NaN and infinite amounts.
5. Menu input must be a valid integer.
6. Invalid input must not terminate the application.
7. Users should be able to retry entering invalid fields where appropriate.

## 3. Technical Requirements

1. Use Core Java.
2. Follow Object-Oriented Programming principles.
3. Apply encapsulation.
4. Use ArrayList to store expense objects.
5. Use HashMap for category-wise spending calculations.
6. Use separate classes with clearly defined responsibilities.
7. Avoid unnecessary code duplication.
8. Use meaningful variable and method names.
9. Store data in memory only.
10. Do not use databases, frameworks or file handling.

## 4. Suggested Class Structure

Create the following classes:

- Expense – represents an individual expense.
- ExpenseManager – manages expense records and calculations.
- Main – handles the menu and user interaction.

You may suggest a justified improvement to this structure, but explain it before implementation.

## 5. Code Quality Requirements

1. Ensure all classes and methods are consistent.
2. Handle invalid user input safely.
3. Avoid uninitialized variables and compilation errors.
4. Ensure the menu continues working after invalid input.
5. Ensure all required methods are implemented.
6. Avoid using deprecated or unnecessary Java features.
7. Make the code compatible with Java 17.

## 6. Expected Output

Provide:

1. Project folder structure.
2. Complete source code for every Java file.
3. Explanation of class responsibilities.
4. Explanation of important methods.
5. Sample execution covering all functionalities.
6. Requirement-to-implementation mapping.
7. Potential limitations and future improvements.

## 7. Final Verification

Before presenting the implementation:

- Review the source code for syntax and logical errors.
- Check Java variable initialization.
- Check method calls and return types.
- Check imports and package declarations.
- Verify that all functional requirements are addressed.
- Identify any issues that cannot be confirmed without actual compilation or execution.

Do not claim that the application has been compiled or tested unless it has actually been executed.

Present the answer in a structured, beginner-friendly format.
```

## 2. Response Obtained

### 1. Introduction

The Structured Prompt provides a detailed specification for developing a Java-based Expense Tracker application using Core Java and Object-Oriented Programming principles.

Compared with the Basic and Specific Prompts, this prompt introduces additional requirements for:

- Unique expense identification.
- Stronger input validation.
- Retry mechanisms for invalid inputs.
- Clear separation of class responsibilities.
- Code quality and consistency.
- Java 17 compatibility.
- Final implementation verification.

The application uses ArrayList to store expense objects and HashMap to calculate category-wise spending summaries.

### 2. Project Folder Structure

The application follows a simple three-class structure.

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

**Responsibilities:**

| Class | Responsibility |
|---|---|
| Expense | Represents an individual expense with ID, name, category and amount. |
| ExpenseManager | Manages expense records and performs expense calculations. |
| Main | Handles user interaction, menu operations and input validation. |

**Design decision:** The suggested three-class structure is sufficient for this beginner-friendly application. A separate input-validation utility class could be introduced in a larger application, but it is unnecessary here.

### 3. Complete Java Source Code

#### 3.1 Expense.java

**Purpose:** Represents an individual expense and stores its details.

Each expense contains:

- Expense ID
- Expense name
- Expense category
- Expense amount

The class uses encapsulation by declaring attributes as private and providing getter methods.

```java
package com.expensetracker;

public class Expense {

    private int expenseId;
    private String expenseName;
    private String category;
    private double amount;

    // Constructor
    public Expense(int expenseId, String expenseName,
                   String category, double amount) {

        this.expenseId = expenseId;
        this.expenseName = expenseName;
        this.category = category;
        this.amount = amount;
    }

    // Getter methods
    public int getExpenseId() {
        return expenseId;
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

    // Display expense details
    public void displayExpense() {

        System.out.println("Expense ID   : " + expenseId);
        System.out.println("Expense Name : " + expenseName);
        System.out.println("Category     : " + category);
        System.out.printf("Amount       : ₹%.2f%n", amount);
        System.out.println("--------------------------------");
    }
}
```

#### 3.2 ExpenseManager.java

**Purpose:** Manages all expense-related operations.

This class is responsible for:

1. Adding expenses.
2. Displaying all expenses.
3. Searching expenses by category.
4. Calculating total expenses.
5. Generating category-wise summaries.
6. Returning the total number of expenses.

It uses:

- `ArrayList<Expense>` to maintain expense records.
- `HashMap<String, Double>` to calculate category-wise spending.
- An integer variable to generate unique expense IDs.

```java
package com.expensetracker;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;

public class ExpenseManager {

    private final ArrayList<Expense> expenses;

    private int nextExpenseId;

    // Constructor
    public ExpenseManager() {

        expenses = new ArrayList<>();
        nextExpenseId = 1;
    }

    // Add a new expense
    public void addExpense(String name, String category, double amount) {

        Expense expense = new Expense(
                nextExpenseId,
                name,
                category,
                amount
        );

        expenses.add(expense);

        System.out.println("Expense added successfully!");
        System.out.println("Generated Expense ID: " + nextExpenseId);

        nextExpenseId++;
    }

    // Display all expenses
    public void displayAllExpenses() {

        if (expenses.isEmpty()) {

            System.out.println("No expenses recorded.");
            return;
        }

        System.out.println("\n========== ALL EXPENSES ==========");

        for (Expense expense : expenses) {

            expense.displayExpense();
        }
    }

    // Search expenses by category
    public void searchByCategory(String searchCategory) {

        boolean found = false;

        System.out.println("\n========== SEARCH RESULTS ==========");

        for (Expense expense : expenses) {

            if (expense.getCategory().equalsIgnoreCase(searchCategory)) {

                expense.displayExpense();
                found = true;
            }
        }

        if (!found) {

            System.out.println(
                    "No expenses found in category: " + searchCategory
            );
        }
    }

    // Calculate total expenses
    public double calculateTotalExpenses() {

        double total = 0.0;

        for (Expense expense : expenses) {

            total += expense.getAmount();
        }

        return total;
    }

    // Display category-wise spending summary
    public void displayCategoryWiseSummary() {

        if (expenses.isEmpty()) {

            System.out.println("No expenses available.");
            return;
        }

        HashMap<String, Double> categoryTotals = new HashMap<>();

        for (Expense expense : expenses) {

            String category = expense.getCategory();

            double amount = expense.getAmount();

            categoryTotals.put(
                    category,
                    categoryTotals.getOrDefault(category, 0.0) + amount
            );
        }

        System.out.println("\n====== CATEGORY-WISE SUMMARY ======");

        for (Map.Entry<String, Double> entry : categoryTotals.entrySet()) {

            System.out.printf(
                    "%-15s : ₹%.2f%n",
                    entry.getKey(),
                    entry.getValue()
            );
        }
    }

    // Return total number of expenses
    public int getTotalExpenseCount() {

        return expenses.size();
    }
}
```

#### 3.3 Main.java

**Purpose:** Acts as the entry point of the application.

This class handles:

- Displaying the menu.
- Accepting user input.
- Validating user input.
- Calling appropriate methods from ExpenseManager.
- Repeating the menu until the user exits.

To avoid code duplication, separate methods are created for reading menu choices, expense names, categories and amounts.

```java
package com.expensetracker;

import java.util.Scanner;

public class Main {

    private static final Scanner scanner = new Scanner(System.in);

    private static final ExpenseManager expenseManager =
            new ExpenseManager();

    public static void main(String[] args) {

        boolean running = true;

        while (running) {

            displayMenu();

            int choice = readMenuChoice();

            switch (choice) {

                case 1:
                    addExpense();
                    break;

                case 2:
                    expenseManager.displayAllExpenses();
                    break;

                case 3:
                    searchExpenseByCategory();
                    break;

                case 4:
                    displayTotalExpenses();
                    break;

                case 5:
                    expenseManager.displayCategoryWiseSummary();
                    break;

                case 6:
                    displayExpenseCount();
                    break;

                case 7:
                    System.out.println(
                            "Thank you for using Expense Tracker!"
                    );

                    running = false;
                    break;

                default:
                    System.out.println(
                            "Invalid choice! Please enter a number between 1 and 7."
                    );
            }
        }

        scanner.close();
    }

    // Display application menu
    private static void displayMenu() {

        System.out.println("\n========== EXPENSE TRACKER ==========");
        System.out.println("1. Add Expense");
        System.out.println("2. Display All Expenses");
        System.out.println("3. Search Expenses by Category");
        System.out.println("4. Calculate Total Expenses");
        System.out.println("5. Category-wise Spending Summary");
        System.out.println("6. Display Total Number of Expenses");
        System.out.println("7. Exit");

        System.out.println("=====================================");
    }

    // Read and validate menu choice
    private static int readMenuChoice() {

        while (true) {

            System.out.print("Enter your choice: ");

            String input = scanner.nextLine().trim();

            try {

                return Integer.parseInt(input);

            } catch (NumberFormatException e) {

                System.out.println(
                        "Invalid input! Please enter a valid integer."
                );
            }
        }
    }

    // Add expense
    private static void addExpense() {

        System.out.println("\n========== ADD EXPENSE ==========");

        String name = readNonEmptyInput("Enter expense name: ");

        String category = readNonEmptyInput("Enter expense category: ");

        double amount = readValidAmount();

        expenseManager.addExpense(name, category, amount);
    }

    // Read non-empty input
    private static String readNonEmptyInput(String message) {

        while (true) {

            System.out.print(message);

            String input = scanner.nextLine().trim();

            if (!input.isEmpty()) {

                return input;
            }

            System.out.println(
                    "Input cannot be empty. Please try again."
            );
        }
    }

    // Read and validate expense amount
    private static double readValidAmount() {

        while (true) {

            System.out.print("Enter expense amount: ");

            String input = scanner.nextLine().trim();

            try {

                double amount = Double.parseDouble(input);

                if (Double.isNaN(amount)
                        || Double.isInfinite(amount)
                        || amount <= 0) {

                    System.out.println(
                            "Amount must be a finite number greater than zero."
                    );

                    continue;
                }

                return amount;

            } catch (NumberFormatException e) {

                System.out.println(
                        "Invalid amount! Please enter a numeric value."
                );
            }
        }
    }

    // Search expense by category
    private static void searchExpenseByCategory() {

        System.out.println("\n========== SEARCH EXPENSE ==========");

        String category = readNonEmptyInput(
                "Enter category to search: "
        );

        expenseManager.searchByCategory(category);
    }

    // Display total expenses
    private static void displayTotalExpenses() {

        double total = expenseManager.calculateTotalExpenses();

        System.out.printf(
                "Total Expenses: ₹%.2f%n",
                total
        );
    }

    // Display total expense count
    private static void displayExpenseCount() {

        int count = expenseManager.getTotalExpenseCount();

        System.out.println(
                "Total Number of Expenses: " + count
        );
    }
}
```

### 4. Explanation of Class Responsibilities

| Class | Explanation |
|---|---|
| Expense | Stores individual expense information and provides getter methods. |
| ExpenseManager | Contains the business logic for managing and calculating expenses. |
| Main | Controls application execution and handles all user interactions. |

The application follows a simple separation of responsibilities:

```text
Main.java

User interaction and input validation

Calls management methods

ExpenseManager.java

Expense management and calculations

Creates and stores objects

Expense.java

Individual expense data
```

### 5. Explanation of Important Methods

**A. addExpense()**

Creates an Expense object and adds it to the ArrayList.

```java
Expense expense = new Expense(
    nextExpenseId,
    name,
    category,
    amount
);

expenses.add(expense);
```

Each new expense receives an automatically generated ID.

**B. displayAllExpenses()**

Uses an enhanced for loop to iterate through the ArrayList and display every expense.

```java
for (Expense expense : expenses) {
    expense.displayExpense();
}
```

**C. searchByCategory()**

Uses `equalsIgnoreCase()` to compare categories without considering uppercase or lowercase differences.

For example, Food, food and FOOD are treated as matching categories.

**D. calculateTotalExpenses()**

Uses a loop to add the amount of every expense.

```java
double total = 0.0;

for (Expense expense : expenses) {
    total += expense.getAmount();
}
```

**E. displayCategoryWiseSummary()**

Uses HashMap to maintain the total amount spent in each category.

```java
categoryTotals.put(
    category,
    categoryTotals.getOrDefault(category, 0.0) + amount
);
```

`getOrDefault()` returns the existing category total or 0.0 if the category does not exist.

**F. readValidAmount()**

Uses `Double.parseDouble()` inside a try-catch block to handle invalid numeric input.

It also rejects:

- Zero and negative amounts.
- NaN.
- Positive and negative infinity.
- Non-numeric input.

The method repeats until the user enters a valid amount.

### 6. Important Java Concepts Used

| Java concept | Where it is used | Why it is used |
|---|---|---|
| Encapsulation | Expense | Protects expense attributes using private fields. |
| Constructors | Expense, ExpenseManager | Initializes objects. |
| Objects | ExpenseManager | Creates individual expense records. |
| ArrayList | ExpenseManager | Stores multiple expense objects dynamically. |
| HashMap | ExpenseManager | Calculates category-wise spending. |
| Enhanced for loop | ExpenseManager | Iterates through expense records. |
| Switch | Main | Handles menu operations. |
| While loop | Main | Keeps the application running. |
| Try-catch | Main | Handles invalid numeric input. |
| Static methods | Main | Allows menu-related methods to be called from the static main method. |
| equalsIgnoreCase() | ExpenseManager | Searches categories without case sensitivity. |
| getOrDefault() | ExpenseManager | Retrieves existing category totals or a default value. |

### 7. Sample Execution

The following example demonstrates the application's main functionalities.

**Step 1: Application Menu**

```plaintext
========== EXPENSE TRACKER ==========
1. Add Expense
2. Display All Expenses
3. Search Expenses by Category
4. Calculate Total Expenses
5. Category-wise Spending Summary
6. Display Total Number of Expenses
7. Exit
=====================================
Enter your choice:
```

**Step 2: Adding Expenses**

```plaintext
Enter your choice: 1

========== ADD EXPENSE ==========
Enter expense name: Groceries
Enter expense category: Food
Enter expense amount: 1500

Expense added successfully!
Generated Expense ID: 1
```

```plaintext
Enter your choice: 1

========== ADD EXPENSE ==========
Enter expense name: Bus Ticket
Enter expense category: Transport
Enter expense amount: 500

Expense added successfully!
Generated Expense ID: 2
```

```plaintext
Enter your choice: 1

========== ADD EXPENSE ==========
Enter expense name: Restaurant
Enter expense category: Food
Enter expense amount: 800

Expense added successfully!
Generated Expense ID: 3
```

**Step 3: Displaying All Expenses**

```plaintext
Enter your choice: 2

========== ALL EXPENSES ==========

Expense ID   : 1
Expense Name : Groceries
Category     : Food
Amount       : ₹1500.00
--------------------------------

Expense ID   : 2
Expense Name : Bus Ticket
Category     : Transport
Amount       : ₹500.00
--------------------------------

Expense ID   : 3
Expense Name : Restaurant
Category     : Food
Amount       : ₹800.00
--------------------------------
```

**Step 4: Searching Expenses by Category**

```plaintext
Enter your choice: 3

========== SEARCH EXPENSE ==========
Enter category to search: Food

========== SEARCH RESULTS ==========

Expense ID   : 1
Expense Name : Groceries
Category     : Food
Amount       : ₹1500.00
--------------------------------

Expense ID   : 3
Expense Name : Restaurant
Category     : Food
Amount       : ₹800.00
--------------------------------
```

**Step 5: Calculating Total Expenses**

```plaintext
Enter your choice: 4

Total Expenses: ₹2800.00
```

**Step 6: Category-wise Spending Summary**

```plaintext
Enter your choice: 5

====== CATEGORY-WISE SUMMARY ======

Food            : ₹2300.00
Transport       : ₹500.00
```

**Note:** HashMap does not guarantee the display order of categories.

**Step 7: Displaying Total Number of Expenses**

```plaintext
Enter your choice: 6

Total Number of Expenses: 3
```

**Step 8: Input Validation**

Empty expense name:

```plaintext
Enter expense name:
Input cannot be empty. Please try again.

Enter expense name: Groceries
```

Non-numeric amount:

```plaintext
Enter expense amount: abc

Invalid amount! Please enter a numeric value.

Enter expense amount: 1500
```

Invalid amount:

```plaintext
Enter expense amount: -500

Amount must be a finite number greater than zero.

Enter expense amount: 500
```

Invalid menu choice:

```plaintext
Enter your choice: hello

Invalid input! Please enter a valid integer.

Enter your choice: 10

Invalid choice! Please enter a number between 1 and 7.
```

In all these cases, the application continues running.

**Step 9: Exiting the Application**

```plaintext
Enter your choice: 7

Thank you for using Expense Tracker!
```

### 8. Requirement-to-Implementation Mapping

| Requirement | Implemented in | Implementation |
|---|---|---|
| Add expense | ExpenseManager | `addExpense()` |
| Display all expenses | ExpenseManager | `displayAllExpenses()` |
| Search by category | ExpenseManager | `searchByCategory()` |
| Calculate total | ExpenseManager | `calculateTotalExpenses()` |
| Category-wise summary | ExpenseManager | `displayCategoryWiseSummary()` |
| Expense count | ExpenseManager | `getTotalExpenseCount()` |
| Exit application | Main | `running = false` |
| Unique expense ID | ExpenseManager | `nextExpenseId` |
| Empty name validation | Main | `readNonEmptyInput()` |
| Empty category validation | Main | `readNonEmptyInput()` |
| Numeric validation | Main | `Double.parseDouble()` |
| NaN and infinity validation | Main | `Double.isNaN()` and `Double.isInfinite()` |
| Menu validation | Main | `Integer.parseInt()` |
| Retry invalid input | Main | `while` loops |
| In-memory storage | ExpenseManager | `ArrayList` |

### 9. Potential Limitations and Future Improvements

Although the application satisfies the specified requirements, some improvements can be introduced in future development stages.

| Current limitation | Possible improvement |
|---|---|
| Data is lost after application termination. | Introduce file handling. |
| No expense update functionality. | Add update expense functionality. |
| No expense deletion functionality. | Add delete expense functionality. |
| No date information. | Include expense dates. |
| No monthly spending analysis. | Introduce monthly and yearly reports. |
| Category summaries are case-sensitive. | Normalize category names before grouping. |
| Uses double for monetary calculations. | Use BigDecimal for more precise financial calculations. |
| No spending limit. | Introduce budget management. |

### 10. Final Verification

The implementation has been reviewed against the specified requirements.

| Verification point | Review result |
|---|---|
| All three classes are defined. | Addressed |
| Package declarations are consistent. | Addressed |
| Required imports are included. | Addressed |
| Variables are initialized. | Addressed |
| Method calls and return types are consistent. | Addressed |
| Input validation is implemented. | Addressed |
| Invalid inputs allow retries. | Addressed |
| Java 17 compatibility. | Designed for Java 17 |
| Actual compilation and execution. | Not performed |

**Important implementation notes:**

1. The source code is designed to compile with Java 17, but actual compilation has not been performed here.
2. Category-wise summaries currently treat Food and food as separate categories, although category searching is case-insensitive.
3. `double` is used to keep the implementation beginner-friendly. For a production financial application, `BigDecimal` would be preferable.
4. Expense IDs remain unique during one application execution, but they restart when the application is launched again.

To compile and run the application, open the terminal inside the project directory and execute:

```bash
javac -d out src/com/expensetracker/*.java
```

Then:

```bash
java -cp out com.expensetracker.Main
```

### 11. Conclusion

The Structured Prompt produces a more organized and maintainable Expense Tracker application compared with the Basic and Specific Prompts.

It introduces a clear three-class architecture, unique expense IDs, reusable validation methods, improved exception handling, and category-wise spending calculations.

The application follows Object-Oriented Programming principles and meets the specified technical and functional requirements at the source-code design level.

**Key improvement from Prompt 2 to Prompt 3:** The application moves from a basic implementation with separate classes to a more structured implementation with better input handling, unique identifiers, reusable methods, and explicit code-quality verification.

This implementation can serve as the foundation for the next stage of prompt chaining, where the existing application can be reviewed and further improved without unnecessarily rewriting its entire structure.
