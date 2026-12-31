# Experiment 02 – Prompt Chaining: Object-Oriented Program Design

## 1. Objective

To convert the finalized requirements of the **Student Performance Analyzer** into an object-oriented software design using Java concepts.

The objective is to identify the necessary classes, define their responsibilities, specify attributes and methods, establish class relationships, and represent the overall design using a UML class diagram.

This experiment focuses on designing the application without generating Java implementation code.

---

## 2. Prompt Given

```text
Act as an experienced Java software architect.

I have completed the requirement analysis for a Java-based Student Performance Analyzer.

Your task is to design an object-oriented solution based on the following finalized requirements.

## Finalized Requirements

1. The application handles one student per execution.
2. Accept the student's name.
3. Use five predefined subjects:
   - Mathematics
   - Physics
   - Chemistry
   - English
   - Computer Science
4. Accept integer marks between 0 and 100 for each subject.
5. Display an error and allow the user to enter invalid inputs again.
6. Calculate total marks and average marks.
7. Assign grades based on the overall average:
   - 90–100: A+ (Outstanding)
   - 80–89.99: A (Excellent)
   - 70–79.99: B (Very Good)
   - 60–69.99: C (Good)
   - 50–59.99: D (Average)
   - Below 50: F (Needs Improvement)
8. Do not apply individual subject pass requirements.
9. Display a formatted student performance report.
10. Implement the application as a Java console application.

## Your Tasks

### 1. Class Identification

Identify the classes required for this application and explain why each class is needed.

### 2. Class Responsibilities

Explain the responsibility of each class. Follow the Single Responsibility Principle where appropriate.

### 3. Attributes and Methods

For every class, specify:

- Attributes and their data types.
- Methods and their return types.
- Method parameters.

### 4. Class Relationships

Explain how the classes interact with one another.

### 5. Program Execution Flow

Describe the complete execution sequence from accepting student details to displaying the final report.

### 6. Design Diagram

Provide a simple UML class diagram using Mermaid syntax.

### 7. Design Decisions

Explain why you selected this design and mention any reasonable alternatives.

## Constraints

- Use core Java concepts.
- Follow object-oriented programming principles.
- Keep the design suitable for a beginner-to-intermediate Java developer.
- Avoid unnecessary classes and overengineering.
- Do not generate Java implementation code.
- Do not introduce database connectivity or GUI development.

Present the result in a clear, structured format.
```

---

## 3. Response Obtained

# Prompt 2 – Program Design

**Status:** Design completed.

**Implementation:** No Java implementation code generated.

The requirements from Prompt 1 were converted into an object-oriented design.

The proposed application contains **7 types: 5 classes and 2 enums**.

### 1. Proposed Class Structure

| Class / Enum | Responsibility |
|---|---|
| `Student` | Stores student name and subject marks; calculates total and average. |
| `Subject` (enum) | Defines the five predefined subjects. |
| `Grade` (enum) | Represents grade categories and descriptions. |
| `GradeCalculator` | Determines the grade based on average marks. |
| `StudentInput` | Collects and validates console input. |
| `ReportGenerator` | Generates and displays the performance report. |
| `Main` | Coordinates the application execution. |

### 2. Important Design Decisions

- Use `private` attributes in `Student` to support encapsulation.
- Use `EnumMap<Subject, Integer>` to associate each subject with its marks.
- Use `double` for average calculations.
- Keep grading logic separate from student information.
- Keep input validation separate from report generation.
- Avoid unnecessary inheritance because these classes do not have an appropriate parent-child relationship.

### 3. UML Class Diagram

A Mermaid UML class diagram was proposed to represent the classes, their attributes, methods, and relationships.

The diagram helps visualize how the different components interact within the application.

### 4. Design Document

The design was organized into a separate Markdown document:

**File:** `prompt-2-program-design.md`

The document covers:

- Class identification.
- Class responsibilities.
- Attributes and methods.
- Class relationships.
- Program execution flow.
- UML class diagram.
- Design decisions and alternatives.
- Design evaluation checklist.

### 5. Design Evaluation

| Evaluation Criterion | Status |
|---|---|
| Class identification | Covered |
| Single Responsibility Principle | Covered |
| Encapsulation | Covered |
| Attributes and methods | Covered |
| Class relationships | Covered |
| Program execution flow | Covered |
| UML diagram | Covered |
| Unnecessary complexity | Avoided |

### 6. Important Architectural Decision

The `Student` class owns the marks and basic mark calculations, while `GradeCalculator` owns the grading policy.

This separation keeps student information independent of the grading logic and makes the design easier to understand and maintain.

### 7. Concepts to Review Before Implementation

Before proceeding to code generation, the following concepts were recommended for review:

1. Why do we need a separate `StudentInput` class instead of putting `Scanner` inside `Main`?
2. Why are `Subject` and `Grade` enums instead of ordinary classes?
3. Why does `GradeCalculator` return a `Grade` instead of directly printing the grade?

Understanding these design decisions helps implement the application independently rather than simply copying generated code.

---

## 4. Project Structure

The project documentation is organized as follows:

```text
Student-Performance-Analyzer/
│
├── experiment-01/
│   └── prompt-1-requirement-analysis.md
│
└── experiment-02/
    └── prompt-2-program-design.md
```

---

## 5. Outcome

- Converted finalized requirements into an object-oriented design.
- Identified five classes and two enums.
- Defined the responsibilities of each component.
- Established class attributes and methods.
- Applied encapsulation and the Single Responsibility Principle.
- Identified relationships between the application components.
- Planned the complete program execution flow.
- Established a foundation for Java implementation.

---

## 6. Conclusion

Prompt 2 demonstrated how prompt chaining can be used to move from requirement analysis to object-oriented program design.

The output of Prompt 1 was used as the foundation for Prompt 2, ensuring that the design follows the finalized requirements.

The application architecture is now defined, and the next stage is **Code Generation**, where the proposed classes and their responsibilities will be translated into Java implementation code.
