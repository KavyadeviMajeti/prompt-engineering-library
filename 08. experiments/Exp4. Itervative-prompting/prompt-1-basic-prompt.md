# Prompt 1 – Basic Prompt

## Java-Based Expense Tracker Application

## 1. Prompt Given

```text
Develop a Java-based Expense Tracker application.

The application should allow users to add expenses, view expenses, calculate total expenses and display spending information.

Use Core Java and create a simple console-based application.

Provide the Java implementation with an explanation.
```

## 2. Response Obtained

### 1. Introduction

An Expense Tracker is a simple Java console-based application that helps users record and manage their daily expenses.

The application allows users to add expenses, view recorded expenses, calculate total spending, and display spending information.

The application is developed using **Core Java** concepts such as classes, objects, methods, collections, loops, conditional statements, and user input.

### 2. Requirements

The application should provide the following functionalities:

1. **Add Expense:** Allow users to enter expense details such as expense name, category, and amount.
2. **View Expenses:** Display all recorded expenses.
3. **Calculate Total Expenses:** Calculate and display the total amount spent.
4. **Display Spending Information:** Display expense details and spending summaries.
5. **Exit:** Allow users to exit the application.

### 3. Java Implementation

**Expense.java**

```java
public class Expense {

    private String name;
    private String category;
    private double amount;

    public Expense(String name, String category, double amount) {
        this.name = name;
        this.category = category;
        this.amount = amount;
    }

    public String getName() {
        return name;
    }

    public String getCategory() {
        return category;
    }

    public double getAmount() {
        return amount;
    }

    public void displayExpense() {
        System.out.println("Expense Name: " + name);
        System.out.println("Category: " + category);
        System.out.println("Amount: ₹" + amount);
        System.out.println("-------------------------");
    }
}
```

**ExpenseTracker.java**

```java
import java.util.ArrayList;
import java.util.Scanner;

public class ExpenseTracker {

    private static ArrayList<Expense> expenses = new ArrayList<>();

    private static Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {

        int choice;

        do {
            System.out.println("\n===== EXPENSE TRACKER =====");
            System.out.println("1. Add Expense");
            System.out.println("2. View Expenses");
            System.out.println("3. Calculate Total Expenses");
            System.out.println("4. Display Spending Information");
            System.out.println("5. Exit");

            System.out.print("Enter your choice: ");
            choice = scanner.nextInt();
            scanner.nextLine();

            switch (choice) {

                case 1:
                    addExpense();
                    break;

                case 2:
                    viewExpenses();
                    break;

                case 3:
                    calculateTotalExpenses();
                    break;

                case 4:
                    displaySpendingInformation();
                    break;

                case 5:
                    System.out.println("Thank you for using Expense Tracker!");
                    break;

                default:
                    System.out.println("Invalid choice! Try again.");
            }

        } while (choice != 5);

        scanner.close();
    }

    // Add a new expense
    public static void addExpense() {

        System.out.print("Enter expense name: ");
        String name = scanner.nextLine();

        System.out.print("Enter expense category: ");
        String category = scanner.nextLine();

        System.out.print("Enter expense amount: ");
        double amount = scanner.nextDouble();
        scanner.nextLine();

        if (amount <= 0) {
            System.out.println("Invalid amount!");
            return;
        }

        Expense expense = new Expense(name, category, amount);

        expenses.add(expense);

        System.out.println("Expense added successfully!");
    }

    // View all expenses
    public static void viewExpenses() {

        if (expenses.isEmpty()) {
            System.out.println("No expenses recorded.");
            return;
        }

        System.out.println("\n===== EXPENSE DETAILS =====");

        for (Expense expense : expenses) {
            expense.displayExpense();
        }
    }

    // Calculate total expenses
    public static void calculateTotalExpenses() {

        double total = 0;

        for (Expense expense : expenses) {
            total += expense.getAmount();
        }

        System.out.println("Total Expenses: ₹" + total);
    }

    // Display spending information
    public static void displaySpendingInformation() {

        if (expenses.isEmpty()) {
            System.out.println("No spending information available.");
            return;
        }

        System.out.println("\n===== SPENDING INFORMATION =====");

        double total = 0;

        for (Expense expense : expenses) {

            total += expense.getAmount();

            System.out.println(
                expense.getCategory() + " : ₹" + expense.getAmount()
            );
        }

        System.out.println("-------------------------");
        System.out.println("Number of Expenses: " + expenses.size());
        System.out.println("Total Spending: ₹" + total);
    }
}
```

### 4. Explanation

| Java concept | Purpose |
|---|---|
| Class | Defines the structure of an expense. |
| Object | Represents an individual expense. |
| Constructor | Initializes expense details. |
| Encapsulation | Keeps expense fields private and provides getters. |
| ArrayList | Stores multiple expense objects dynamically. |
| Scanner | Accepts input from the user. |
| Switch | Handles menu selections. |
| Loop | Repeatedly displays the menu. |
| Methods | Separates different application functionalities. |

### 5. Sample Output

```text
===== EXPENSE TRACKER =====
1. Add Expense
2. View Expenses
3. Calculate Total Expenses
4. Display Spending Information
5. Exit

Enter your choice: 1

Enter expense name: Groceries
Enter expense category: Food
Enter expense amount: 1500

Expense added successfully!

===== EXPENSE TRACKER =====
1. Add Expense
2. View Expenses
3. Calculate Total Expenses
4. Display Spending Information
5. Exit

Enter your choice: 1

Enter expense name: Bus
Enter expense category: Transport
Enter expense amount: 500

Expense added successfully!

===== EXPENSE TRACKER =====
Enter your choice: 3

Total Expenses: ₹2000.0

===== EXPENSE TRACKER =====
Enter your choice: 4

===== SPENDING INFORMATION =====
Food : ₹1500.0
Transport : ₹500.0
-------------------------
Number of Expenses: 2
Total Spending: ₹2000.0
```

### 6. Limitations of the Basic Implementation

The initial implementation provides basic expense management functionality. However, it has some limitations:

1. Expenses are stored only in memory using `ArrayList`.
2. All expense records are lost when the application terminates.
3. There is no option to update or delete an expense.
4. Input validation is limited.
5. Spending information is not grouped by category.
6. There is no monthly or yearly expense analysis.

### 7. Conclusion

The Basic Prompt successfully generates a simple Java-based Expense Tracker application using Core Java.

It introduces fundamental programming concepts such as object-oriented programming, collections, methods, loops, conditional statements, and user input.

This implementation serves as the foundation for further development. Additional prompts can progressively improve the application by introducing better validation, expense categorization, update and delete operations, file handling, and advanced spending analysis.
