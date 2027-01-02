# Prompt 5 – Improved Implementation Based on Feedback

## Java-Based Expense Tracker Application

## 1. Prompt Given

```text
# Prompt 5 – Improved Implementation Based on Feedback

## Role

Act as a senior Java developer with strong knowledge of Core Java, Object-Oriented Programming, clean code principles and software testing.

## Context

I am developing a Java-based Expense Tracker application using Core Java.

I have completed the following development stages:

1. Basic application implementation.
2. Detailed functional implementation.
3. Structured object-oriented implementation.
4. Feedback-based review of the previous implementation.

The previous application contains three classes:

- Expense
- ExpenseManager
- Main

The application supports adding expenses, displaying expenses, searching by category, calculating total spending, category-wise summaries and input validation.

However, the previous implementation has some limitations that must be addressed.

## Task

Review the previous design and generate an improved version of the Expense Tracker application.

Preserve the original application scope and improve its accuracy, maintainability, validation and functionality.

Do not unnecessarily complicate the implementation.

## 1. Functional Requirements

The application must support:

1. Adding a new expense.
2. Displaying all recorded expenses.
3. Searching expenses by category.
4. Calculating total expenses.
5. Displaying category-wise spending summaries.
6. Displaying the total number of expenses.
7. Updating an existing expense using its ID.
8. Deleting an existing expense using its ID.
9. Recording the date of each expense.
10. Generating a monthly spending summary.
11. Exiting the application.

Each expense must contain:

- Expense ID
- Expense name
- Category
- Amount
- Expense date

## 2. Input Validation

Implement proper validation for all user inputs.

### Expense Validation

1. Expense name must not be empty.
2. Category must not be empty.
3. Amount must be a valid BigDecimal value.
4. Amount must be greater than zero.
5. Reject invalid numeric values.
6. Reject null or blank values.
7. Expense date must be valid.
8. Invalid expense IDs must be handled gracefully.

### Menu Validation

1. Menu input must be a valid integer.
2. Invalid menu choices must not terminate the application.
3. Users should be allowed to retry entering invalid inputs.
4. Display meaningful error messages.

### Validation Design

1. Keep console input handling in the Main class.
2. Ensure ExpenseManager does not accept invalid expense data.
3. Avoid unnecessary duplication of validation logic.
4. Use meaningful exceptions where appropriate.

## 3. Monetary Calculations

1. Replace double with BigDecimal for monetary values.
2. Use BigDecimal for expense amounts and total calculations.
3. Use add(), subtract() and compareTo() appropriately.
4. Avoid converting monetary values to double during calculations.
5. Display monetary values with two decimal places.

## 4. Category Management

1. Normalize category names before comparison and aggregation.
2. Treat categories such as Food, food and FOOD as the same category.
3. Remove unnecessary leading and trailing spaces.
4. Use HashMap for category-wise spending calculations.
5. Preserve a readable category name for displaying summaries where practical.

## 5. Technical Requirements

1. Use Core Java.
2. Ensure compatibility with Java 17.
3. Follow Object-Oriented Programming principles.
4. Apply encapsulation.
5. Use ArrayList to store expense records.
6. Use HashMap for category-wise calculations.
7. Use BigDecimal for monetary values.
8. Use LocalDate for expense dates.
9. Use separate classes with clearly defined responsibilities.
10. Avoid unnecessary code duplication.
11. Use meaningful variable and method names.
12. Store application data in memory only.
13. Do not use databases, frameworks or file handling.

## 6. Suggested Class Structure

Use the following classes:

### Expense

Responsibilities:

- Store expense details.
- Maintain expense ID, name, category, amount and date.
- Provide appropriate getter methods.
- Support updating expense details through controlled methods if required.

### ExpenseManager

Responsibilities:

- Add expenses.
- Display expenses.
- Search expenses by category.
- Update expenses using expense ID.
- Delete expenses using expense ID.
- Calculate total spending.
- Calculate category-wise spending.
- Generate monthly spending summaries.
- Return total expense count.
- Validate business-level expense data.

### Main

Responsibilities:

- Display the menu.
- Accept user input.
- Validate console input.
- Call ExpenseManager methods.
- Display results and error messages.
- Control application execution.

You may introduce a small helper class if genuinely necessary, but explain the reason before implementation.

## 7. Code Quality Requirements

1. Follow single-responsibility principles.
2. Keep fields private.
3. Use constructors appropriately.
4. Avoid unnecessary static variables.
5. Use reusable methods.
6. Handle exceptions safely.
7. Avoid deprecated Java features.
8. Ensure all classes and methods are consistent.
9. Ensure all required methods are implemented.
10. Avoid unnecessary complexity.

## 8. Testing Requirements

Include a simple Java-based testing strategy without introducing external frameworks.

Create test cases using Java assertions or equivalent explicit checks.

Cover the following scenarios:

1. Adding a valid expense.
2. Calculating total expenses.
3. Searching expenses by category.
4. Normalizing category names.
5. Updating an existing expense.
6. Deleting an existing expense.
7. Handling an invalid expense ID.
8. Generating monthly summaries.
9. Rejecting zero and negative amounts.
10. Rejecting invalid monetary input.

Clearly distinguish between test cases that are implemented and those that have actually been executed.

Do not claim successful test execution unless it has been performed.

## 9. Expected Output

Provide:

1. Review of the previous implementation.
2. Explanation of the improvements.
3. Updated project folder structure.
4. Complete source code for every Java file.
5. Explanation of each class and its responsibilities.
6. Explanation of important methods.
7. Explanation of BigDecimal and LocalDate usage.
8. Explanation of category normalization.
9. Sample execution covering all functionalities.
10. Testing strategy and test cases.
11. Requirement-to-implementation mapping.
12. Potential limitations and future improvements.

## 10. Final Verification

Before presenting the implementation:

- Review the code for syntax and logical errors.
- Verify variable initialization.
- Verify method calls and return types.
- Verify imports and package declarations.
- Check BigDecimal calculations.
- Check category normalization.
- Check update and delete operations.
- Check date and monthly summary calculations.
- Check validation and exception handling.
- Ensure Java 17 compatibility.

Do not claim that the application has been compiled, executed or tested unless it has actually been performed.

If actual compilation or execution is unavailable, clearly state that the implementation has undergone source-level review only.

## 11. Important Restrictions

- Do not use databases.
- Do not use file handling.
- Do not introduce Spring or other frameworks.
- Do not introduce a graphical user interface.
- Keep the application console-based.
- Preserve the original application scope.
- Avoid unnecessary architectural complexity.
- Explain the implementation in beginner-friendly language.

Present the answer in a structured format with clear headings and practical examples.
```

## 2. Response Obtained

# **Prompt 5 – Improved Implementation Based on Feedback**

## **Java-Based Expense Tracker Application**

### **1. Review of the Previous Implementation**

The previous implementation used three classes: `Expense`, `ExpenseManager` and `Main`.

It provided the basic expense management functionality, but feedback identified several areas that needed improvement.

The improved implementation addresses these limitations while retaining the original Core Java, object-oriented and console-based approach.

### **2. Improvements Introduced**

| Previous implementation                      | Improvement                                  |
| -------------------------------------------- | -------------------------------------------- |
| `double` for monetary values                 | Replaced with `BigDecimal`.                  |
| Categories treated differently based on case | Added category normalization.                |
| Validation concentrated in Main              | Added business validation in ExpenseManager. |
| No update functionality                      | Added update by expense ID.                  |
| No delete functionality                      | Added delete by expense ID.                  |
| No expense date                              | Introduced `LocalDate`.                      |
| No monthly summary                           | Added monthly spending analysis.             |
| No automated test cases                      | Added standalone Java assertion-style tests. |

### **3. Project Folder Structure**

The application uses four Java files: the original three classes and one additional test class.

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
            ├── Main.java
            │
            └── ExpenseManagerTest.java
```

The additional `ExpenseManagerTest` class keeps testing logic separate from the actual application.

No external libraries, databases or frameworks are required.

### **4. Complete Java Source Code**

#### **4.1 Expense.java**

**Responsibility:** Represents an individual expense.

This class stores expense details and provides getter methods. It also provides a controlled method for updating expense information.

```java
package com.expensetracker;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Objects;

public class Expense {

    private final int expenseId;
    private String expenseName;
    private String category;
    private BigDecimal amount;
    private LocalDate expenseDate;

    public Expense(int expenseId, String expenseName,
                   String category, BigDecimal amount,
                   LocalDate expenseDate) {

        this.expenseId = expenseId;
        this.expenseName = expenseName;
        this.category = category;
        this.amount = amount;
        this.expenseDate = expenseDate;
    }

    public int getExpenseId() {
        return expenseId;
    }

    public String getExpenseName() {
        return expenseName;
    }

    public String getCategory() {
        return category;
    }

    public BigDecimal getAmount() {
        return amount;
    }

    public LocalDate getExpenseDate() {
        return expenseDate;
    }

    // Update existing expense details
    public void updateDetails(String expenseName,
                              String category,
                              BigDecimal amount,
                              LocalDate expenseDate) {

        this.expenseName = expenseName;
        this.category = category;
        this.amount = amount;
        this.expenseDate = expenseDate;
    }

    // Display expense details
    public void displayExpense() {

        System.out.println("Expense ID   : " + expenseId);
        System.out.println("Expense Name : " + expenseName);
        System.out.println("Category     : " + category);
        System.out.println("Amount       : ₹" + amount.setScale(
                2, java.math.RoundingMode.HALF_UP));
        System.out.println("Expense Date : " + expenseDate);
        System.out.println("-----------------------------------");
    }
}
```

**Important points:**

- `expenseId` is final because an expense's ID should not change.
- `BigDecimal` stores the monetary amount.
- `LocalDate` stores the expense date.
- `updateDetails()` updates the editable expense fields without changing the ID.

#### **4.2 ExpenseManager.java**

**Responsibility:** Manages expense records and performs all business operations.

This class uses:

- `ArrayList` to store expenses.
- `HashMap` to calculate category-wise spending.
- `BigDecimal` for monetary calculations.
- `YearMonth` to calculate monthly spending.

```java
package com.expensetracker;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;

public class ExpenseManager {

    private final ArrayList<Expense> expenses;

    private int nextExpenseId;

    public ExpenseManager() {

        expenses = new ArrayList<>();
        nextExpenseId = 1;
    }

    // Validate expense details
    private void validateExpense(String name,
                                 String category,
                                 BigDecimal amount,
                                 LocalDate date) {

        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException(
                    "Expense name cannot be empty."
            );
        }

        if (category == null || category.isBlank()) {
            throw new IllegalArgumentException(
                    "Category cannot be empty."
            );
        }

        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException(
                    "Amount must be greater than zero."
            );
        }

        if (date == null) {
            throw new IllegalArgumentException(
                    "Expense date cannot be null."
            );
        }
    }

    // Normalize category
    private String normalizeCategory(String category) {

        return category.trim().toLowerCase();
    }

    // Add expense
    public Expense addExpense(String name,
                              String category,
                              BigDecimal amount,
                              LocalDate date) {

        validateExpense(name, category, amount, date);

        Expense expense = new Expense(
                nextExpenseId,
                name.trim(),
                category.trim(),
                amount,
                date
        );

        expenses.add(expense);
        nextExpenseId++;

        return expense;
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
    public List<Expense> searchByCategory(String category) {

        if (category == null || category.isBlank()) {
            throw new IllegalArgumentException(
                    "Category cannot be empty."
            );
        }

        List<Expense> result = new ArrayList<>();

        String searchCategory = normalizeCategory(category);

        for (Expense expense : expenses) {

            if (normalizeCategory(expense.getCategory())
                    .equals(searchCategory)) {

                result.add(expense);
            }
        }

        return result;
    }

    // Calculate total expenses
    public BigDecimal calculateTotalExpenses() {

        BigDecimal total = BigDecimal.ZERO;

        for (Expense expense : expenses) {

            total = total.add(expense.getAmount());
        }

        return total;
    }

    // Calculate category-wise spending
    public Map<String, BigDecimal> getCategoryWiseSummary() {

        Map<String, BigDecimal> categoryTotals = new HashMap<>();

        Map<String, String> displayNames = new HashMap<>();

        for (Expense expense : expenses) {

            String normalizedCategory =
                    normalizeCategory(expense.getCategory());

            categoryTotals.merge(
                    normalizedCategory,
                    expense.getAmount(),
                    BigDecimal::add
            );

            displayNames.putIfAbsent(
                    normalizedCategory,
                    expense.getCategory()
            );
        }

        Map<String, BigDecimal> summary = new HashMap<>();

        for (Map.Entry<String, BigDecimal> entry
                : categoryTotals.entrySet()) {

            String displayName = displayNames.get(entry.getKey());

            summary.put(displayName, entry.getValue());
        }

        return summary;
    }

    // Display category-wise summary
    public void displayCategoryWiseSummary() {

        Map<String, BigDecimal> summary = getCategoryWiseSummary();

        if (summary.isEmpty()) {
            System.out.println("No expenses available.");
            return;
        }

        System.out.println("\n====== CATEGORY-WISE SUMMARY ======");

        for (Map.Entry<String, BigDecimal> entry
                : summary.entrySet()) {

            System.out.printf(
                    "%-15s : ₹%.2f%n",
                    entry.getKey(),
                    entry.getValue()
            );
        }
    }

    // Update expense
    public boolean updateExpense(int expenseId,
                                 String name,
                                 String category,
                                 BigDecimal amount,
                                 LocalDate date) {

        validateExpense(name, category, amount, date);

        Expense expense = findExpenseById(expenseId);

        if (expense == null) {
            return false;
        }

        expense.updateDetails(
                name.trim(),
                category.trim(),
                amount,
                date
        );

        return true;
    }

    // Delete expense
    public boolean deleteExpense(int expenseId) {

        Expense expense = findExpenseById(expenseId);

        if (expense == null) {
            return false;
        }

        expenses.remove(expense);

        return true;
    }

    // Find expense by ID
    private Expense findExpenseById(int expenseId) {

        for (Expense expense : expenses) {

            if (expense.getExpenseId() == expenseId) {
                return expense;
            }
        }

        return null;
    }

    // Generate monthly spending summary
    public BigDecimal getMonthlySpending(YearMonth month) {

        Objects.requireNonNull(month, "Month cannot be null.");

        BigDecimal total = BigDecimal.ZERO;

        for (Expense expense : expenses) {

            YearMonth expenseMonth =
                    YearMonth.from(expense.getExpenseDate());

            if (expenseMonth.equals(month)) {

                total = total.add(expense.getAmount());
            }
        }

        return total;
    }

    // Get total expense count
    public int getTotalExpenseCount() {

        return expenses.size();
    }
}
```

**Important design decisions:**

1. Validation is performed inside `ExpenseManager`, so invalid records cannot be added through its public methods.
2. Category normalization happens before searching and aggregation.
3. `getCategoryWiseSummary()` returns a new map rather than exposing the internal expense collection.
4. Update and delete operations return `false` if the requested ID does not exist.
5. Expense IDs are generated automatically and are not reused after deletion.

#### **4.3 Main.java**

**Responsibility:** Handles the console interface, input collection and application flow.

The Main class does not directly manage the ArrayList. It delegates expense operations to ExpenseManager.

```java
package com.expensetracker;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.LocalDate;
import java.time.YearMonth;
import java.time.format.DateTimeParseException;
import java.util.List;
import java.util.Map;
import java.util.Scanner;

public class Main {

    private static final Scanner scanner = new Scanner(System.in);

    private static final ExpenseManager manager = new ExpenseManager();

    public static void main(String[] args) {

        boolean running = true;

        while (running) {

            displayMenu();

            int choice = readInteger("Enter your choice: ");

            switch (choice) {

                case 1:
                    addExpense();
                    break;

                case 2:
                    manager.displayAllExpenses();
                    break;

                case 3:
                    searchExpense();
                    break;

                case 4:
                    displayTotalExpenses();
                    break;

                case 5:
                    manager.displayCategoryWiseSummary();
                    break;

                case 6:
                    displayExpenseCount();
                    break;

                case 7:
                    updateExpense();
                    break;

                case 8:
                    deleteExpense();
                    break;

                case 9:
                    displayMonthlySummary();
                    break;

                case 10:
                    System.out.println("Thank you for using Expense Tracker!");
                    running = false;
                    break;

                default:
                    System.out.println("Invalid choice. Enter 1 to 10.");
            }
        }

        scanner.close();
    }

    // Display menu
    private static void displayMenu() {

        System.out.println("\n========== EXPENSE TRACKER ==========");
        System.out.println("1. Add Expense");
        System.out.println("2. Display All Expenses");
        System.out.println("3. Search by Category");
        System.out.println("4. Calculate Total Expenses");
        System.out.println("5. Category-wise Summary");
        System.out.println("6. Total Expense Count");
        System.out.println("7. Update Expense");
        System.out.println("8. Delete Expense");
        System.out.println("9. Monthly Spending Summary");
        System.out.println("10. Exit");
        System.out.println("=====================================");
    }

    // Read integer
    private static int readInteger(String message) {

        while (true) {

            System.out.print(message);

            String input = scanner.nextLine().trim();

            try {
                return Integer.parseInt(input);

            } catch (NumberFormatException e) {

                System.out.println("Please enter a valid integer.");
            }
        }
    }

    // Read non-empty text
    private static String readText(String message) {

        while (true) {

            System.out.print(message);

            String input = scanner.nextLine().trim();

            if (!input.isEmpty()) {
                return input;
            }

            System.out.println("Input cannot be empty. Try again.");
        }
    }

    // Parse monetary amount
    static BigDecimal parseAmount(String input) {

        try {

            BigDecimal amount = new BigDecimal(input.trim());

            if (amount.compareTo(BigDecimal.ZERO) <= 0) {

                throw new IllegalArgumentException(
                        "Amount must be greater than zero."
                );
            }

            return amount;

        } catch (NumberFormatException e) {

            throw new IllegalArgumentException(
                    "Enter a valid numeric amount."
            );
        }
    }

    // Read valid amount
    private static BigDecimal readAmount() {

        while (true) {

            System.out.print("Enter amount: ");

            String input = scanner.nextLine();

            try {

                return parseAmount(input);

            } catch (IllegalArgumentException e) {

                System.out.println(e.getMessage());
            }
        }
    }

    // Read valid date
    private static LocalDate readDate() {

        while (true) {

            System.out.print("Enter date (YYYY-MM-DD): ");

            String input = scanner.nextLine().trim();

            try {

                return LocalDate.parse(input);

            } catch (DateTimeParseException e) {

                System.out.println(
                        "Invalid date. Use the format YYYY-MM-DD."
                );
            }
        }
    }

    // Add expense
    private static void addExpense() {

        System.out.println("\n========== ADD EXPENSE ==========");

        String name = readText("Enter expense name: ");

        String category = readText("Enter category: ");

        BigDecimal amount = readAmount();

        LocalDate date = readDate();

        try {

            Expense expense = manager.addExpense(
                    name, category, amount, date
            );

            System.out.println("Expense added successfully!");
            System.out.println("Generated ID: " + expense.getExpenseId());

        } catch (IllegalArgumentException e) {

            System.out.println(e.getMessage());
        }
    }

    // Search expenses
    private static void searchExpense() {

        String category = readText("Enter category to search: ");

        List<Expense> results = manager.searchByCategory(category);

        if (results.isEmpty()) {

            System.out.println("No expenses found.");

        } else {

            for (Expense expense : results) {
                expense.displayExpense();
            }
        }
    }

    // Display total
    private static void displayTotalExpenses() {

        BigDecimal total = manager.calculateTotalExpenses();

        System.out.printf(
                "Total Expenses: ₹%.2f%n",
                total.setScale(2, RoundingMode.HALF_UP)
        );
    }

    // Display count
    private static void displayExpenseCount() {

        System.out.println(
                "Total Number of Expenses: "
                        + manager.getTotalExpenseCount()
        );
    }

    // Update expense
    private static void updateExpense() {

        int id = readInteger("Enter expense ID to update: ");

        System.out.println("Enter updated expense details.");

        String name = readText("Enter new expense name: ");

        String category = readText("Enter new category: ");

        BigDecimal amount = readAmount();

        LocalDate date = readDate();

        try {

            boolean updated = manager.updateExpense(
                    id, name, category, amount, date
            );

            if (updated) {

                System.out.println("Expense updated successfully!");

            } else {

                System.out.println("Expense ID not found.");
            }

        } catch (IllegalArgumentException e) {

            System.out.println(e.getMessage());
        }
    }

    // Delete expense
    private static void deleteExpense() {

        int id = readInteger("Enter expense ID to delete: ");

        boolean deleted = manager.deleteExpense(id);

        if (deleted) {

            System.out.println("Expense deleted successfully!");

        } else {

            System.out.println("Expense ID not found.");
        }
    }

    // Monthly summary
    private static void displayMonthlySummary() {

        while (true) {

            System.out.print("Enter month (YYYY-MM): ");

            String input = scanner.nextLine().trim();

            try {

                YearMonth month = YearMonth.parse(input);

                BigDecimal total = manager.getMonthlySpending(month);

                System.out.printf(
                        "Total spending for %s: ₹%.2f%n",
                        month,
                        total.setScale(2, RoundingMode.HALF_UP)
                );

                return;

            } catch (DateTimeParseException e) {

                System.out.println(
                        "Invalid month. Enter a valid month in YYYY-MM format."
                );
            }
        }
    }
}
```

#### **4.4 ExpenseManagerTest.java**

**Responsibility:** Tests the expense management business logic independently of the console interface.

This class uses explicit checks instead of relying on Java's `assert` keyword, because Java assertions are disabled by default unless enabled with `-ea`.

```java
package com.expensetracker;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.List;
import java.util.Map;

public class ExpenseManagerTest {

    private static void check(boolean condition, String message) {

        if (!condition) {
            throw new AssertionError(message);
        }
    }

    private static void testAddExpense() {

        ExpenseManager manager = new ExpenseManager();

        Expense expense = manager.addExpense(
                "Groceries",
                "Food",
                new BigDecimal("1500.50"),
                LocalDate.of(2027, 1, 2)
        );

        check(expense.getExpenseId() == 1,
                "Expense ID should be 1.");

        check(manager.getTotalExpenseCount() == 1,
                "Expense count should be 1.");
    }

    private static void testTotalExpenses() {

        ExpenseManager manager = new ExpenseManager();

        manager.addExpense(
                "Groceries", "Food",
                new BigDecimal("1500.50"),
                LocalDate.of(2027, 1, 2)
        );

        manager.addExpense(
                "Bus", "Transport",
                new BigDecimal("500.00"),
                LocalDate.of(2027, 1, 2)
        );

        BigDecimal expected = new BigDecimal("2000.50");

        check(
                manager.calculateTotalExpenses().compareTo(expected) == 0,
                "Total calculation is incorrect."
        );
    }

    private static void testCategorySearchAndNormalization() {

        ExpenseManager manager = new ExpenseManager();

        manager.addExpense(
                "Groceries", "Food",
                new BigDecimal("1000"),
                LocalDate.of(2027, 1, 2)
        );

        manager.addExpense(
                "Restaurant", "food",
                new BigDecimal("500"),
                LocalDate.of(2027, 1, 3)
        );

        List<Expense> results = manager.searchByCategory("FOOD");

        check(results.size() == 2,
                "Category search should return two expenses.");

        Map<String, BigDecimal> summary =
                manager.getCategoryWiseSummary();

        check(summary.size() == 1,
                "Category summary should contain one category.");

        check(
                summary.get("Food").compareTo(
                        new BigDecimal("1500")
                ) == 0,
                "Category total is incorrect."
        );
    }

    private static void testUpdateExpense() {

        ExpenseManager manager = new ExpenseManager();

        manager.addExpense(
                "Groceries", "Food",
                new BigDecimal("1000"),
                LocalDate.of(2027, 1, 2)
        );

        boolean updated = manager.updateExpense(
                1,
                "Monthly Groceries",
                "Food",
                new BigDecimal("1200"),
                LocalDate.of(2027, 1, 5)
        );

        check(updated, "Expense should be updated.");

        check(
                manager.calculateTotalExpenses().compareTo(
                        new BigDecimal("1200")
                ) == 0,
                "Updated amount is incorrect."
        );
    }

    private static void testDeleteExpense() {

        ExpenseManager manager = new ExpenseManager();

        manager.addExpense(
                "Groceries", "Food",
                new BigDecimal("1000"),
                LocalDate.of(2027, 1, 2)
        );

        boolean deleted = manager.deleteExpense(1);

        check(deleted, "Expense should be deleted.");

        check(manager.getTotalExpenseCount() == 0,
                "Expense count should be zero.");
    }

    private static void testInvalidExpenseId() {

        ExpenseManager manager = new ExpenseManager();

        check(!manager.deleteExpense(99),
                "Invalid ID should return false.");

        check(!manager.updateExpense(
                        99,
                        "Groceries",
                        "Food",
                        new BigDecimal("100"),
                        LocalDate.of(2027, 1, 2)
                ),
                "Updating an invalid ID should return false."
        );
    }

    private static void testMonthlySummary() {

        ExpenseManager manager = new ExpenseManager();

        manager.addExpense(
                "Groceries", "Food",
                new BigDecimal("1000"),
                LocalDate.of(2027, 1, 2)
        );

        manager.addExpense(
                "Transport", "Travel",
                new BigDecimal("500"),
                LocalDate.of(2027, 2, 2)
        );

        BigDecimal januaryTotal = manager.getMonthlySpending(
                YearMonth.of(2027, 1)
        );

        check(
                januaryTotal.compareTo(new BigDecimal("1000")) == 0,
                "January spending calculation is incorrect."
        );
    }

    private static void testInvalidAmounts() {

        ExpenseManager manager = new ExpenseManager();

        checkThrows(
                () -> manager.addExpense(
                        "Groceries", "Food",
                        BigDecimal.ZERO,
                        LocalDate.now()
                ),
                "Zero amount should be rejected."
        );

        checkThrows(
                () -> manager.addExpense(
                        "Groceries", "Food",
                        new BigDecimal("-100"),
                        LocalDate.now()
                ),
                "Negative amount should be rejected."
        );

        checkThrows(
                () -> manager.addExpense(
                        "Groceries", "Food",
                        null,
                        LocalDate.now()
                ),
                "Null amount should be rejected."
        );
    }

    private static void testInvalidMonetaryInput() {

        checkThrows(
                () -> Main.parseAmount("abc"),
                "Non-numeric amount should be rejected."
        );

        checkThrows(
                () -> Main.parseAmount("0"),
                "Zero amount should be rejected."
        );

        checkThrows(
                () -> Main.parseAmount("-50"),
                "Negative amount should be rejected."
        );

        checkThrows(
                () -> Main.parseAmount("NaN"),
                "NaN should be rejected."
        );

        checkThrows(
                () -> Main.parseAmount("Infinity"),
                "Infinity should be rejected."
        );
    }

    private static void checkThrows(
            Runnable operation,
            String message) {

        try {

            operation.run();

        } catch (IllegalArgumentException e) {

            return;
        }

        throw new AssertionError(message);
    }

    public static void main(String[] args) {

        testAddExpense();
        testTotalExpenses();
        testCategorySearchAndNormalization();
        testUpdateExpense();
        testDeleteExpense();
        testInvalidExpenseId();
        testMonthlySummary();
        testInvalidAmounts();
        testInvalidMonetaryInput();

        System.out.println("All test cases passed.");
    }
}
```

### **5. Explanation of the Improved Implementation**

#### **5.1 Expense Class**

The Expense class represents one expense record.

For example:

```plaintext
Expense ID   : 1
Expense Name : Groceries
Category     : Food
Amount       : ₹1500.50
Expense Date : 2027-01-02
```

Its important methods are:

| Method             | Purpose                        |
| ------------------ | ------------------------------ |
| `Expense()`        | Initializes an expense object. |
| `getExpenseId()`   | Returns the expense ID.        |
| `getExpenseName()` | Returns the expense name.      |
| `getCategory()`    | Returns the category.          |
| `getAmount()`      | Returns the amount.            |
| `getExpenseDate()` | Returns the expense date.      |
| `updateDetails()`  | Updates expense information.   |
| `displayExpense()` | Displays expense details.      |

#### **5.2 ExpenseManager Class**

This class contains the business logic of the application.

It manages the ArrayList and performs calculations.

| Method                         | Purpose                                     |
| ------------------------------ | ------------------------------------------- |
| `addExpense()`                 | Adds a new expense.                         |
| `displayAllExpenses()`         | Displays all expenses.                      |
| `searchByCategory()`           | Searches expenses by category.              |
| `calculateTotalExpenses()`     | Calculates total spending.                  |
| `getCategoryWiseSummary()`     | Generates category-wise totals.             |
| `displayCategoryWiseSummary()` | Displays category-wise totals.              |
| `updateExpense()`              | Updates an expense using its ID.            |
| `deleteExpense()`              | Deletes an expense using its ID.            |
| `getMonthlySpending()`         | Calculates spending for a particular month. |
| `getTotalExpenseCount()`       | Returns the number of expenses.             |

#### **5.3 Main Class**

The Main class is responsible for interacting with the user.

Its responsibilities include:

1. Displaying the application menu.
2. Reading user input.
3. Validating input formats.
4. Calling ExpenseManager methods.
5. Displaying results.
6. Handling application termination.

The Main class does not directly manipulate the expense collection.

#### **5.4 ExpenseManagerTest Class**

This class verifies the business logic independently.

It contains test methods for adding, updating, deleting, searching, calculating and validating expenses.

It uses explicit checks that throw `AssertionError` when an expected condition is not satisfied.

### **6. Explanation of Important Java Concepts**

#### **6.1 BigDecimal**

`BigDecimal` is a Java class used for precise decimal calculations.

In financial applications, it is preferable to `double` because it avoids binary floating-point representation errors.

Example:

```java
BigDecimal amount1 = new BigDecimal("1500.50");
BigDecimal amount2 = new BigDecimal("500.25");

BigDecimal total = amount1.add(amount2);

System.out.println(total);
```

Output:

```plaintext
2000.75
```

Important methods:

| Method        | Purpose                       |
| ------------- | ----------------------------- |
| `add()`       | Adds two monetary values.     |
| `subtract()`  | Subtracts monetary values.    |
| `compareTo()` | Compares two monetary values. |
| `setScale()`  | Controls decimal places.      |

**Important:** Use string-based construction such as `new BigDecimal("1500.50")` instead of `new BigDecimal(1500.50)`.

#### **6.2 LocalDate**

`LocalDate` represents a date without time information.

Example:

```java
LocalDate expenseDate = LocalDate.of(2027, 1, 2);

System.out.println(expenseDate);
```

Output:

```plaintext
2027-01-02
```

The application uses LocalDate to record expense dates and generate monthly summaries.

#### **6.3 YearMonth**

`YearMonth` represents a particular month and year.

Example:

```java
YearMonth month = YearMonth.of(2027, 1);

System.out.println(month);
```

Output:

```plaintext
2027-01
```

It is used to compare an expense date with the selected month.

#### **6.4 Category Normalization**

Category normalization ensures that different capitalization styles are treated as the same category.

Example:

```java
String category = " FOOD ";

String normalized = category.trim().toLowerCase();

System.out.println(normalized);
```

Output:

```plaintext
food
```

Therefore:

| User input | Normalized value |
| ---------- | ---------------- |
| Food       | food             |
| food       | food             |
| FOOD       | food             |
| `Food`     | food             |

This ensures that all these entries contribute to the same category-wise spending total.

#### **6.5 HashMap and merge()**

The application uses HashMap to aggregate category-wise spending.

```java
categoryTotals.merge(
    normalizedCategory,
    expense.getAmount(),
    BigDecimal::add
);
```

The `merge()` method either inserts a new category amount or adds the amount to the existing category total.

For example:

EXPENSE RECORDS

| Category  | Amount |
| --------- | ------ |
| Food      | ₹1,000 |
| food      | ₹500   |
| FOOD      | ₹300   |
| Transport | ₹400   |

NORMALIZED SUMMARY

| Category  | Total  |
| --------- | ------ |
| Food      | ₹1,800 |
| Transport | ₹400   |

#### **6.6 Exception Handling**

The application uses `try-catch` and `IllegalArgumentException` to handle invalid inputs.

For example:

```java
try {
    BigDecimal amount = new BigDecimal(input);

} catch (NumberFormatException e) {
    System.out.println("Invalid amount.");
}
```

This prevents invalid numeric input from terminating the application.

### **7. Sample Execution**

The following example demonstrates the main application functionalities.

**Step 1: Main Menu**

```plaintext
========== EXPENSE TRACKER ==========
1. Add Expense
2. Display All Expenses
3. Search by Category
4. Calculate Total Expenses
5. Category-wise Summary
6. Total Expense Count
7. Update Expense
8. Delete Expense
9. Monthly Spending Summary
10. Exit
=====================================
Enter your choice:
```

**Step 2: Add Expenses**

```plaintext
Enter your choice: 1

========== ADD EXPENSE ==========
Enter expense name: Groceries
Enter category: Food
Enter amount: 1500.50
Enter date (YYYY-MM-DD): 2027-01-02

Expense added successfully!
Generated ID: 1
```

```plaintext
Enter your choice: 1

========== ADD EXPENSE ==========
Enter expense name: Bus Ticket
Enter category: Transport
Enter amount: 500
Enter date (YYYY-MM-DD): 2027-01-03

Expense added successfully!
Generated ID: 2
```

```plaintext
Enter your choice: 1

========== ADD EXPENSE ==========
Enter expense name: Restaurant
Enter category: food
Enter amount: 800
Enter date (YYYY-MM-DD): 2027-01-05

Expense added successfully!
Generated ID: 3
```

**Step 3: Display All Expenses**

```plaintext
Enter your choice: 2

========== ALL EXPENSES ==========

Expense ID   : 1
Expense Name : Groceries
Category     : Food
Amount       : ₹1500.50
Expense Date : 2027-01-02
-----------------------------------

Expense ID   : 2
Expense Name : Bus Ticket
Category     : Transport
Amount       : ₹500.00
Expense Date : 2027-01-03
-----------------------------------

Expense ID   : 3
Expense Name : Restaurant
Category     : food
Amount       : ₹800.00
Expense Date : 2027-01-05
-----------------------------------
```

**Step 4: Search by Category**

```plaintext
Enter your choice: 3

Enter category to search: FOOD

Expense ID   : 1
Expense Name : Groceries
Category     : Food
Amount       : ₹1500.50
Expense Date : 2027-01-02
-----------------------------------

Expense ID   : 3
Expense Name : Restaurant
Category     : food
Amount       : ₹800.00
Expense Date : 2027-01-05
-----------------------------------
```

**Step 5: Calculate Total Expenses**

```plaintext
Enter your choice: 4

Total Expenses: ₹2800.50
```

**Step 6: Category-wise Summary**

```plaintext
Enter your choice: 5

====== CATEGORY-WISE SUMMARY ======

Food            : ₹2300.50
Transport       : ₹500.00
```

**Step 7: Display Expense Count**

```plaintext
Enter your choice: 6

Total Number of Expenses: 3
```

**Step 8: Update an Expense**

```plaintext
Enter your choice: 7

Enter expense ID to update: 2

Enter updated expense details.

Enter new expense name: Monthly Bus Pass
Enter new category: Transport
Enter amount: 700
Enter date (YYYY-MM-DD): 2027-01-10

Expense updated successfully!
```

The amount for expense ID 2 changes from ₹500 to ₹700.

The updated total is ₹3,000.50.

**Step 9: Delete an Expense**

```plaintext
Enter your choice: 8

Enter expense ID to delete: 3

Expense deleted successfully!
```

The third expense is removed from the ArrayList.

The updated total becomes ₹2,200.50.

**Step 10: Monthly Spending Summary**

```plaintext
Enter your choice: 9

Enter month (YYYY-MM): 2027-01

Total spending for 2027-01: ₹2200.50
```

**Step 11: Exit**

```plaintext
Enter your choice: 10

Thank you for using Expense Tracker!
```

### **8. Testing Strategy**

The application includes a separate `ExpenseManagerTest.java` class.

Testing is performed using explicit assertions rather than introducing JUnit or another external testing dependency.

#### **8.1 Test Cases Implemented**

| Test case                | Expected result                                      |
| ------------------------ | ---------------------------------------------------- |
| Add valid expense        | Expense should be added successfully.                |
| Calculate total expenses | Correct total should be returned.                    |
| Search by category       | Matching expenses should be returned.                |
| Category normalization   | Food, food and FOOD should be grouped.               |
| Update expense           | Existing expense details should change.              |
| Delete expense           | Selected expense should be removed.                  |
| Invalid expense ID       | Operation should return false.                       |
| Monthly summary          | Only selected month's expenses should be calculated. |
| Zero amount              | Should be rejected.                                  |
| Negative amount          | Should be rejected.                                  |
| Non-numeric amount       | Should be rejected.                                  |
| NaN and Infinity         | Should be rejected.                                  |

#### **8.2 How to Compile and Execute Tests**

Open the terminal in the project root directory.

**Step 1: Compile all Java files**

```bash
javac -d out src/com/expensetracker/*.java
```

**Step 2: Run the application**

```bash
java -cp out com.expensetracker.Main
```

**Step 3: Run the test class**

```bash
java -cp out com.expensetracker.ExpenseManagerTest
```

If all tests execute successfully, the expected output is:

```plaintext
All test cases passed.
```

Tests implemented

Execution not verified

The test cases are present in the source code, but they have not been executed in this response. Therefore, the expected output is illustrative, not a confirmed test result.

### **9. Requirement-to-Implementation Mapping**

| Functional requirement | Implemented in             | Method                     |
| ---------------------- | -------------------------- | -------------------------- |
| Add expense            | ExpenseManager             | `addExpense()`             |
| Display expenses       | ExpenseManager             | `displayAllExpenses()`     |
| Search category        | ExpenseManager             | `searchByCategory()`       |
| Calculate total        | ExpenseManager             | `calculateTotalExpenses()` |
| Category-wise summary  | ExpenseManager             | `getCategoryWiseSummary()` |
| Expense count          | ExpenseManager             | `getTotalExpenseCount()`   |
| Update expense         | ExpenseManager             | `updateExpense()`          |
| Delete expense         | ExpenseManager             | `deleteExpense()`          |
| Record expense date    | Expense                    | `expenseDate`              |
| Monthly summary        | ExpenseManager             | `getMonthlySpending()`     |
| Input validation       | Main and ExpenseManager    | Validation methods         |
| Monetary precision     | Expense and ExpenseManager | `BigDecimal`               |
| Category normalization | ExpenseManager             | `normalizeCategory()`      |
| Testing                | ExpenseManagerTest         | Individual test methods    |
| Exit application       | Main                       | Menu option 10             |

### **10. Potential Limitations and Future Improvements**

Although the improved implementation addresses the major weaknesses of the previous version, some limitations remain.

| Limitation                            | Possible future improvement       |
| ------------------------------------- | --------------------------------- |
| Expense records disappear after exit. | Introduce file handling.          |
| No database integration.              | Introduce JDBC and MySQL.         |
| No budget limits.                     | Add monthly budget management.    |
| No graphical interface.               | Develop a GUI or web interface.   |
| No user authentication.               | Introduce user accounts.          |
| No expense export functionality.      | Generate CSV or PDF reports.      |
| No automated testing framework.       | Introduce JUnit in a later stage. |
| No expense filtering by date range.   | Add date-range searching.         |

These features are outside the scope of the current implementation.

### **11. Final Verification**

The source code has been reviewed against the requirements.

| Verification criteria                         | Status        |
| --------------------------------------------- | ------------- |
| All required classes are included.            | Reviewed      |
| Package declarations are consistent.          | Reviewed      |
| Required imports are included.                | Reviewed      |
| Variables are initialized.                    | Reviewed      |
| BigDecimal is used for monetary calculations. | Implemented   |
| Category normalization is implemented.        | Implemented   |
| Update and delete operations are included.    | Implemented   |
| Monthly summary is included.                  | Implemented   |
| Test cases are included.                      | Implemented   |
| Actual Java compilation                       | Not performed |
| Actual test execution                         | Not performed |

**Additional observations from source review:**

1. The category summary preserves the first-entered category spelling. For example, if `Food` is entered first, subsequent `food` and `FOOD` expenses appear under `Food`.
2. Monthly summaries use the expense date, not the date on which the summary is generated.
3. Deleting an expense does not reuse its ID.
4. The implementation does not persist information between application executions.
5. The current implementation accepts any valid `LocalDate`, including future dates. A restriction on future expense dates could be introduced if required.
6. The category summary uses HashMap, so its display order is not guaranteed.

The implementation has undergone a source-level review. Compilation and runtime correctness still need to be confirmed by executing the commands provided above.

### **12. Conclusion**

The fifth prompt produces an improved design for the Java-based Expense Tracker application by addressing the limitations identified during feedback-based refinement.

The improved implementation introduces:

- `BigDecimal` for accurate monetary calculations.
- Category normalization for consistent spending summaries.
- `LocalDate` and `YearMonth` for date-based expense management.
- Update and delete functionality.
- Business-level validation.
- Separate testing logic.
- Improved class responsibilities and maintainability.

The application continues to follow Core Java and Object-Oriented Programming principles without introducing databases, frameworks or file handling.

**Overall development progression:**

| Prompt   | Engineering stage         | Main outcome                                    |
| -------- | ------------------------- | ----------------------------------------------- |
| Prompt 1 | Basic Prompt              | Initial application                             |
| Prompt 2 | Specific Prompt           | Detailed requirements                           |
| Prompt 3 | Structured Prompt         | Organized OOP implementation                    |
| Prompt 4 | Feedback-Based Refinement | Identified weaknesses and improved instructions |
| Prompt 5 | Improved Implementation   | Enhanced application based on feedback          |

**Final outcome:** The Expense Tracker has evolved from a basic console application into a more structured expense management system with improved financial calculations, validation, expense modification and monthly spending analysis.
