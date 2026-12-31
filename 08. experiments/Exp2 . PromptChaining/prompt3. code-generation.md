# Experiment 03 – Prompt Chaining: Java Implementation

## 1. Objective

To implement the Java-based **Student Performance Analyzer** application using the finalized requirements from Experiment 01 and the approved object-oriented design from Experiment 02.

The objective is to convert the designed classes and enums into a working Java console application while following object-oriented programming principles, encapsulation, input validation, exception handling, and code quality standards.

---

## 2. Prompt Given

```text
Act as an experienced Java developer.

I have completed two stages of a Java Student Performance Analyzer project:

1. Requirement Analysis
2. Object-Oriented Program Design

Now I want you to implement the application based on those previous stages.

## INPUT 1: REQUIREMENT ANALYSIS

[Paste the complete output of Prompt 1 here.]

## INPUT 2: APPROVED PROGRAM DESIGN

[Paste the complete output of Prompt 2 here, including the UML diagram, class attributes, methods and relationships.]

## TASK: GENERATE JAVA IMPLEMENTATION

Generate a complete, working Java console application that follows the approved requirements and program design.

The application must contain these types:

1. Student
2. Subject (enum)
3. Grade (enum)
4. GradeCalculator
5. StudentInput
6. ReportGenerator
7. Main

## IMPLEMENTATION REQUIREMENTS

1. Implement every class and enum according to the approved design.
2. Use private attributes and appropriate encapsulation.
3. Use constructors and getters where required.
4. Use EnumMap to associate subjects with marks if specified in the design.
5. Calculate total and average accurately.
6. Assign grades using the finalized grading criteria.
7. Validate student names and marks.
8. Allow users to retry invalid inputs.
9. Display a properly formatted performance report.
10. Use meaningful method names and appropriate return types.

## CODE QUALITY REQUIREMENTS

- Use readable Java code.
- Follow object-oriented programming principles.
- Avoid unnecessary duplication.
- Handle invalid input without crashing.
- Use appropriate exception handling.
- Do not introduce database connectivity or GUI components.
- Do not add features outside the finalized requirements.

## OUTPUT FORMAT

Provide:

1. Recommended project folder structure.
2. Complete Java source code for each class and enum in separate code blocks.
3. Explanation of each class and its responsibility.
4. Instructions to compile and execute the program.
5. A sample execution with expected output.

## IMPORTANT

- Follow the approved design rather than silently changing the architecture.
- If you identify a problem or inconsistency in the design, explain it before making changes.
- Do not omit any class or method required by the design.
- Ensure that the generated code is compatible with the specified Java version.

The final application should compile and run successfully.
```

---

## 3. Response Obtained

# Prompt 3 – Java Implementation: Student Performance Analyzer

**Implementation Stage:** Completed

**Java Compatibility:** Java 17

The approved object-oriented design was converted into a working Java console application without introducing a completely different architecture.

### 1. Design Verification Before Implementation

The following implementation decisions were identified:

| Design Consideration | Implementation Decision |
|---|---|
| Student marks are initially empty | Populate all five marks before calculating performance. |
| Marks must be between 0 and 100 | Validate inside `Student.setMark()` and `StudentInput`. |
| Student attributes are private | Access them through appropriate methods. |
| Marks use EnumMap | Use `EnumMap<Subject, Integer>`. |
| Average can contain decimals | Use `double`. |
| Invalid console input | Display an error and retry without crashing. |
| Grade boundaries | Use finalized criteria without rounding before comparison. |
| Input interruption | Handle unavailable console input gracefully. |

Input validation and domain validation are handled separately:

- `StudentInput` checks whether the user entered valid values.
- `Student` protects its own data from invalid marks.

### 2. Recommended Project Structure

```text
StudentPerformanceAnalyzer/
│
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── studentanalyzer/
│                   ├── Student.java
│                   ├── Subject.java
│                   ├── Grade.java
│                   ├── GradeCalculator.java
│                   ├── StudentInput.java
│                   ├── ReportGenerator.java
│                   └── Main.java
│
└── out/
```

**Package name:** `com.studentanalyzer`

Each public class and enum is maintained in its own `.java` file.

### 3. Complete Java Implementation

The application contains seven Java types.

| File | Responsibility |
|---|---|
| `Subject.java` | Defines the five predefined subjects using an enum. |
| `Grade.java` | Defines grade categories and their descriptions. |
| `Student.java` | Stores student details and subject marks; calculates total and average. |
| `GradeCalculator.java` | Determines the grade based on average marks. |
| `StudentInput.java` | Collects and validates console input. |
| `ReportGenerator.java` | Generates and displays the performance report. |
| `Main.java` | Coordinates the application execution. |

### 4. Implementation Details

**A. Subject.java**

- Defines Mathematics, Physics, Chemistry, English, and Computer Science.
- Uses an enum to represent the fixed set of subjects.
- Stores readable subject names using `displayName`.
- Provides a getter to retrieve subject names.

**B. Grade.java**

- Defines six grade categories: A+, A, B, C, D, and F.
- Associates each grade with a performance description.
- Keeps grade descriptions separate from grade calculation logic.

**C. Student.java**

- Stores student name and subject marks.
- Uses private attributes for encapsulation.
- Uses `EnumMap<Subject, Integer>` to associate subjects with marks.
- Validates marks before storing them.
- Calculates total marks and average marks.
- Ensures all five subject marks are available before calculation.

**D. GradeCalculator.java**

- Determines the grade using the finalized grading criteria.
- Returns a `Grade` enum value.
- Validates the average before calculating the grade.
- Does not directly display or print the result.

**E. StudentInput.java**

- Accepts student name and subject marks.
- Validates empty student names.
- Checks that marks are integers between 0 and 100.
- Uses loops to allow users to retry invalid inputs.
- Handles interrupted console input using an appropriate exception.

**F. ReportGenerator.java**

- Displays student details and individual subject marks.
- Displays total marks and average marks.
- Displays the assigned grade and performance description.
- Uses formatted output for readability.

**G. Main.java**

- Acts as the application entry point.
- Creates the required objects.
- Coordinates input collection, calculations, grade assignment, and report generation.
- Handles application-level input interruption.

### 5. Compile and Execute

**Prerequisite:** Java 17 or later.

The application does not require external dependencies.

**Using IntelliJ IDEA:**

1. Create a Java project named `StudentPerformanceAnalyzer`.
2. Select JDK 17 or later.
3. Create the package `com.studentanalyzer`.
4. Create all seven Java files.
5. Add the corresponding implementation to each file.
6. Run `Main.java`.

**Using terminal:**

Compile:

```powershell
New-Item -ItemType Directory -Force out

javac -d out `
src/main/java/com/studentanalyzer/Subject.java `
src/main/java/com/studentanalyzer/Grade.java `
src/main/java/com/studentanalyzer/Student.java `
src/main/java/com/studentanalyzer/GradeCalculator.java `
src/main/java/com/studentanalyzer/StudentInput.java `
src/main/java/com/studentanalyzer/ReportGenerator.java `
src/main/java/com/studentanalyzer/Main.java
```

Execute:

```powershell
java -cp out com.studentanalyzer.Main
```

### 6. Sample Execution

**Input:**

```text
Enter student name: Rahul Sharma

Enter marks for Mathematics (0-100): 85
Enter marks for Physics (0-100): 90
Enter marks for Chemistry (0-100): 78
Enter marks for English (0-100): 88
Enter marks for Computer Science (0-100): 95
```

**Expected Output:**

```text
========================================
       STUDENT PERFORMANCE REPORT
========================================

Student Name : Rahul Sharma

Subject Marks:
----------------------------------------
Mathematics          : 85
Physics              : 90
Chemistry            : 78
English              : 88
Computer Science     : 95
----------------------------------------
Total Marks          : 436 / 500
Average              : 87.20
Grade                : A
Performance          : Excellent
========================================
```

### 7. Invalid Input Testing

The implementation was designed to handle the following scenarios:

| Test Scenario | Input | Expected Behavior |
|---|---|---|
| Empty student name | Empty string | Display error and retry. |
| Negative marks | -10 | Reject and retry. |
| Marks above 100 | 120 | Reject and retry. |
| Non-numeric marks | Hello | Display error and retry. |
| Decimal marks | 85.5 | Reject and retry. |
| Zero marks | 0 | Accept. |
| Full marks | 100 | Accept. |

### 8. Grade Boundary Verification

| Average | Expected Grade | Description |
|---:|---|---|
| 95 | A+ | Outstanding |
| 90 | A+ | Outstanding |
| 89 | A | Excellent |
| 80 | A | Excellent |
| 79 | B | Very Good |
| 70 | B | Very Good |
| 69 | C | Good |
| 60 | C | Good |
| 59 | D | Average |
| 50 | D | Average |
| 49 | F | Needs Improvement |
| 0 | F | Needs Improvement |

### 9. Object-Oriented Concepts Practiced

| OOP Concept | Implementation |
|---|---|
| Classes and Objects | All five classes |
| Constructors | Student and StudentInput |
| `this` keyword | Constructor initialization |
| Encapsulation | Private attributes in Student |
| Abstraction | Separation of input, grading, and reporting responsibilities |
| Enums | Subject and Grade |
| Composition / Has-a Relationship | Student maintains a subject-mark collection |

Inheritance and method overriding were not introduced because they were unnecessary for this application's requirements.

---

## 4. Outcome

- Implemented the seven approved Java types.
- Converted the object-oriented design into Java source files.
- Applied encapsulation using private attributes.
- Used enums for predefined subjects and grades.
- Used `EnumMap` for subject-wise mark storage.
- Implemented total and average calculations.
- Implemented grade assignment using the finalized grading rules.
- Added input validation and retry mechanisms.
- Implemented formatted performance report generation.
- Provided compilation and execution instructions.
- Established test scenarios for invalid inputs and grade boundaries.

---

## 5. Conclusion

Prompt 3 demonstrated how prompt chaining can be used to convert requirement analysis and object-oriented design into a Java implementation.

The output of Prompt 1 established the application requirements, Prompt 2 defined the architecture, and Prompt 3 translated the approved design into Java source code.

The Student Performance Analyzer now has an implementation structure based on core Java and object-oriented programming principles.

**Next Stage: Prompt 4 – Testing and Debugging**, where the implementation will be reviewed using test cases, potential bug identification, boundary testing, and code-quality improvements.
