# Prompt Evaluation

## 1. Prompt 1 – Basic Prompt

### Strengths

1. **Clear basic functionality:** Implements adding, viewing and calculating expenses.
2. **Object-oriented structure:** Separates expense data (`Expense`) from application operations (`ExpenseTracker`).
3. **Use of collections:** Uses `ArrayList` to store multiple expense objects.
4. **Readable code:** Methods are separated according to their responsibilities.
5. **Basic validation:** Checks whether the expense amount is positive.
6. **Practical demonstration:** Includes sample output and explanations of Java concepts.

### Weaknesses

| Area | Identified weakness |
|---|---|
| Input validation | Non-numeric input can terminate the application with an exception. |
| Expense details | Empty expense names and categories are accepted. |
| Amount validation | `NaN` and infinite values are not rejected. |
| Category analysis | Expenses are not grouped by category. |
| Code organization | Application logic and user-interface logic are combined in one class. |
| Money calculations | Uses `double` instead of a more suitable monetary representation such as `BigDecimal`. |
| Functionality | No update, delete or search operations. |
| Data storage | Records disappear when the application terminates. |

**Important observation:** Update, delete and persistent storage were not explicitly requested in Prompt 1. These are future improvements rather than failures to follow the original prompt.

### Evaluation

| Evaluation criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 4/5 |
| Relevance | 5/5 |
| Organization | 5/5 |
| Practical usefulness | 4/5 |
| **Total** | **23/25** |

**Prompt 1 score: 92%**

---

## 2. Prompt 2 – Specific Prompt

### Strengths

1. **Better class structure:** Separates `Expense`, `ExpenseManager` and `Main`.
2. **More functionality:** Adds category searching and category-wise spending summaries.
3. **Improved validation:** Checks empty names, empty categories, non-numeric amounts and invalid menu input.
4. **Better collection usage:** Uses `ArrayList` for expenses and `HashMap` for category totals.
5. **Requirement verification:** Maps requested features to their implementation methods.
6. **Clear documentation:** Includes project structure, source code, explanations and sample execution.

### Weaknesses and Technical Observations

| Area | Observation |
|---|---|
| Menu input | Potential compilation error involving the `choice` variable. |
| Monetary values | Still uses `double` instead of `BigDecimal`. |
| Validation | Invalid expense details are rejected, but users must restart the entry instead of retrying the individual field. |
| Class design | `Expense` does not validate its own constructor arguments. |
| Search | Supports exact category matching, not partial matching. |
| Testing | Sample executions are provided, but actual compilation and testing are not demonstrated. |

**Important technical finding:**

In `Main.java`, the variable `choice` is declared without an initial value:

```java
int choice;
```

When the menu input is not an integer, the code executes:

```java
continue;
```

Because this is a `do-while` loop, execution proceeds to the loop condition:

```java
} while (choice != 7);
```

The variable may not have been initialized before it is used. Java's definite-assignment rules can therefore cause a compilation error.

This should be corrected before treating the generated code as compile-ready.

### Evaluation

| Evaluation criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 5/5 |
| Relevance | 5/5 |
| Organization | 5/5 |
| Practical usefulness | 3/5 |
| **Total** | **23/25** |

**Prompt 2 score: 92%**

### Comparison: Prompt 1 vs Prompt 2

| Feature | Prompt 1 | Prompt 2 |
|---|---|---|
| Add expenses | Yes | Yes |
| View expenses | Yes | Yes |
| Total spending | Yes | Yes |
| Category search | No | Yes |
| Category-wise summary | No | Yes |
| Expense count | No | Yes |
| Input validation | Basic | Improved |
| Class separation | 2 classes | 3 classes |

**Observation:** Adding specific requirements improved the completeness and organization of the generated application, although it did not guarantee compilation correctness.

---

## 3. Prompt 3 – Structured Prompt

### Strengths

1. **Unique expense IDs:** Every expense receives an automatically generated ID.
2. **Better class responsibilities:** Separates expense data, business operations and user interaction.
3. **Reusable validation:** Uses methods such as `readNonEmptyInput()`, `readValidAmount()` and `readMenuChoice()`.
4. **Improved exception handling:** Uses `try-catch` to handle invalid numeric inputs.
5. **Retry mechanisms:** Users can retry invalid fields without restarting the application.
6. **Code quality:** Uses meaningful methods, `final` references and consistent package declarations.
7. **Requirement mapping:** Connects each requirement to its implementation.
8. **Honest verification:** Clearly states that compilation and execution have not been performed.

### Weaknesses

| Area | Observation |
|---|---|
| Monetary calculations | Still uses `double` instead of `BigDecimal`. |
| Category grouping | `Food` and `food` are treated as separate categories. |
| Data persistence | All records disappear when the application closes. |
| Validation responsibility | Validation is mainly performed in `Main`, so other callers could create invalid expense objects through the public manager API. |
| Testing | Actual compilation or automated test execution has not been demonstrated. |
| Additional features | Update, delete and date-based analysis are not included. |

The additional features listed above were outside the required scope of this iteration. Their absence is therefore not necessarily a failure to follow Prompt 3.

### Evaluation

| Evaluation criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 5/5 |
| Relevance | 5/5 |
| Organization | 5/5 |
| Practical usefulness | 4/5 |
| **Total** | **24/25** |

**Prompt 3 score: 96%**

### Comparison: First Three Iterations

| Feature | Prompt 1 | Prompt 2 | Prompt 3 |
|---|---|---|---|
| Class separation | Basic | Improved | Structured |
| Unique expense IDs | No | No | Yes |
| Input retry mechanisms | No | Limited | Yes |
| Category searching | No | Yes | Yes |
| Category-wise summary | No | Yes | Yes |
| Invalid menu handling | Basic | Improved | Improved |
| Requirement mapping | No | Yes | Yes |
| Verification review | No | Limited | Yes |

**Observation:** Prompt 3 achieved the highest score because it explicitly defined code quality, validation, class responsibilities and verification requirements.

---

## 4. Prompt 4 – Feedback-Based Refinement

### Strengths

1. **Identifies actual weaknesses:** Recognizes limitations of `double`, inconsistent category grouping and validation concentrated in `Main`.
2. **Provides specific improvements:** Recommends `BigDecimal`, `LocalDate`, category normalization and business-level validation.
3. **Separates issue categories:** Distinguishes important corrections, code-quality improvements, additional features and future enhancements.
4. **Preserves technical constraints:** Retains Core Java, Java 17, `ArrayList`, `HashMap` and in-memory storage.
5. **Includes testing requirements:** Requests assertion-based tests and distinguishes implemented tests from executed tests.
6. **Provides a complete next prompt:** Generates Prompt 5 for the improved implementation.

### Weaknesses and Observations

**1. Some additional features are treated as essential.**

Update, delete, expense dates and monthly summaries were not necessarily defects in Prompt 3 because they were not part of its original requirements.

They are useful enhancements, but the response should distinguish between fixing an existing requirement and expanding application functionality.

**2. Testing instructions need more precision.**

Java assertions are disabled by default unless the program is run with the `-ea` option.

The next prompt should explicitly require either running tests with assertions enabled or using explicit test checks that do not depend on JVM assertion settings.

**3. BigDecimal requirements could be more specific.**

The prompt should specify that monetary input should be constructed from a string:

```java
new BigDecimal("1500.50");
```

It should also define how amounts are rounded and displayed.

**4. The refined prompt is lengthy.**

Some requirements are repeated across multiple sections. Removing repetition could make the prompt more concise without losing important instructions.

### Evaluation

| Evaluation criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 5/5 |
| Relevance | 4/5 |
| Organization | 5/5 |
| Practical usefulness | 4/5 |
| **Total** | **23/25** |

**Prompt 4 score: 92%**

### Comparison: Prompt 3 vs Prompt 4

| Aspect | Prompt 3 – Structured | Prompt 4 – Feedback-Based |
|---|---|---|
| Starting point | Initial requirements | Previous generated implementation |
| Main objective | Generate structured code | Identify weaknesses and refine instructions |
| Validation | Input validation | Input and business-level validation |
| Monetary handling | `double` | Recommends `BigDecimal` |
| Categories | Basic category grouping | Recommends normalized category grouping |
| Testing | Verification requirements | More explicit test strategy |
| Scope | Basic expense management | Proposes update, delete and date-based features |

**Observation:** Prompt 3 tells the AI what to build. Prompt 4 examines the previous output and uses its weaknesses to improve the next instruction.

---

## 5. Prompt 5 – Improved Implementation

### Strengths

**1. Improved monetary calculations**

The implementation replaces `double` with `BigDecimal`.

```java
BigDecimal amount1 = new BigDecimal("1500.50");
BigDecimal amount2 = new BigDecimal("500.25");

BigDecimal total = amount1.add(amount2);
```

This is more suitable for financial calculations because it avoids binary floating-point representation errors.

**2. Better class responsibilities**

The implementation separates responsibilities across four classes.

| Class | Responsibility |
|---|---|
| `Expense` | Represents an individual expense |
| `ExpenseManager` | Handles expense management and business logic |
| `Main` | Handles user interaction and application flow |
| `ExpenseManagerTest` | Tests business logic |

**3. Improved validation**

Validation is no longer limited to the `Main` class.

`ExpenseManager` validates:

- Empty expense names.
- Empty categories.
- Zero and negative amounts.
- Null amounts.
- Null dates.

This helps prevent invalid records from entering the application through its public management methods.

**4. Improved functionality**

The implementation introduces:

- Update expense.
- Delete expense.
- Automatic expense IDs.
- Expense dates.
- Monthly spending summaries.
- Case-insensitive category search.
- Category-wise aggregation.

**5. Testing strategy**

The separate test class checks important operations using explicit checks that throw `AssertionError`.

It also distinguishes between tests that have been implemented and tests that have actually been executed.

### Technical Weaknesses

**1. Monetary precision policy is incomplete.**

The application accepts amounts with more than two decimal places.

For example:

```java
new BigDecimal("100.567");
```

The application accepts this value but displays it rounded to two decimal places.

A better implementation should explicitly decide whether to reject amounts with more than two decimal places or normalize them using a defined rounding policy.

**2. Validation is not enforced by the Expense class itself.**

The constructor and `updateDetails()` method are public and do not independently validate their arguments.

The application is protected because `ExpenseManager` validates before calling them. However, another caller could create or modify an invalid `Expense` directly.

**3. Category normalization depends on the default locale.**

Current approach:

```java
return category.trim().toLowerCase();
```

A more predictable implementation would use:

```java
return category.trim().toLowerCase(Locale.ROOT);
```

**4. Test coverage is incomplete.**

Additional test cases would improve confidence:

- Empty expense name.
- Empty category.
- Null date.
- Invalid category search.
- Null monthly summary.
- Updating an expense with invalid details.
- Amounts with more than two decimal places.

**5. Testing is not verified.**

The test class and compilation commands are provided, but actual execution evidence is unavailable.

Therefore, the implementation must not be described as successfully compiled or tested yet.

### Evaluation

| Evaluation criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 5/5 |
| Relevance | 5/5 |
| Organization | 4/5 |
| Practical usefulness | 4/5 |
| **Total** | **23/25** |

**Prompt 5 score: 92%**

---

## 6. Overall Evaluation of All Five Prompts

### 6.1 Prompt score comparison

| Prompt | Technique | Score | Percentage |
|---|---|---:|---:|
| Prompt 1 | Basic Prompt | 23/25 | 92% |
| Prompt 2 | Specific Prompt | 23/25 | 92% |
| Prompt 3 | Structured Prompt | 24/25 | 96% |
| Prompt 4 | Feedback-Based Refinement | 23/25 | 92% |
| Prompt 5 | Improved Implementation | 23/25 | 92% |
| **Total** | | **116/125** | **92.8%** |

### 6.2 Evaluation criteria used

Each prompt response was evaluated using the same five criteria.

| Criterion | What it measures |
|---|---|
| Clarity | Whether the instructions and generated response are understandable. |
| Completeness | Whether the response addresses the requested requirements. |
| Relevance | Whether the response stays focused on the task. |
| Organization | Whether the response is structured logically and consistently. |
| Practical usefulness | Whether the response can be applied effectively in practice. |

Each criterion is scored out of 5, giving a maximum of 25 marks per prompt.

**Overall score: 116/125 (92.8%)**

This percentage measures the evaluated quality of the five prompt responses. It is not a software correctness percentage or a test pass rate.

### 6.3 Main observations

1. **Prompt 1 established the starting point:** It generated a basic Expense Tracker with limited requirements.
2. **Prompt 2 improved requirement detail:** More specific instructions introduced category searching, summaries and better validation.
3. **Prompt 3 improved response control:** Explicit structure and code-quality requirements produced a more organized implementation.
4. **Prompt 4 introduced feedback-based refinement:** It examined weaknesses in the previous implementation and converted them into improvements for the next prompt.
5. **Prompt 5 incorporated the feedback:** It introduced `BigDecimal`, date management, additional expense operations and a separate test class.

### 6.4 Overall strengths

- Progressive improvement of prompt instructions.
- Clear identification of weaknesses in previous responses.
- Better control over output structure and technical requirements.
- Improved separation of application responsibilities.
- More appropriate monetary and date representations.
- Greater attention to input validation and testing.
- Explicit distinction between generated code and verified execution.

### 6.5 Overall limitations

- Generated code was not confirmed through actual compilation and execution.
- Some iterations introduced technical issues despite detailed instructions.
- Additional features sometimes expanded the scope beyond the original requirements.
- The final implementation still has validation, precision-policy and test-coverage improvements to address.
- A detailed prompt does not guarantee a correct implementation.

### 6.6 Final conclusion

The five iterations demonstrate how iterative prompting can improve an AI-generated software solution.

The process began with a basic instruction and progressively introduced specific requirements, structured output expectations, feedback-based refinement and an improved implementation.

Prompt 3 received the highest individual score of **24/25 (96%)**, while Prompt 5 produced the most feature-complete implementation.

The experiment also demonstrates an important limitation of AI-assisted development: even a detailed prompt and a well-structured generated response do not guarantee correct or executable software.

**The final implementation remains source-reviewed but unverified until it is compiled and its tests are executed successfully.**
