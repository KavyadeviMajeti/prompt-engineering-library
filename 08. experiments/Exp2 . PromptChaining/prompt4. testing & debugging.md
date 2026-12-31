# Experiment 04 – Prompt Chaining: Testing and Debugging

## 1. Objective

The objective of this experiment is to perform a systematic testing and debugging review of the Java Student Performance Analyzer developed in the previous stages.

The implementation is evaluated against the original requirements and approved object-oriented design to identify defects, verify expected behaviour, and establish a correction and regression testing plan.

## 2. Prompt Given

```text
Act as a senior Java Software Tester and Quality Assurance Engineer with experience in Java 17 and object-oriented application testing.

I have developed a Java console application called Student Performance Analyzer.

The project has gone through these stages:

1. Requirement Analysis
2. Object-Oriented Program Design
3. Java Code Generation

Now I want you to perform a systematic testing and debugging review of the generated implementation.

## INPUT 1: ORIGINAL REQUIREMENTS

[Paste the complete requirement analysis from Prompt 1, including the finalized requirements.]

## INPUT 2: APPROVED PROGRAM DESIGN

[Paste the approved program design from Prompt 2, including classes, attributes, methods and relationships.]

## INPUT 3: JAVA IMPLEMENTATION

[Paste the complete current source code of all seven Java files.]

## TASK 1: REQUIREMENT VERIFICATION

Compare the implementation against the original requirements.

Create a table containing:

- Requirement ID
- Expected behaviour
- Implementation status
- Evidence from the source code
- Missing functionality, if any

Do not assume that a feature works merely because a corresponding method exists.

## TASK 2: TEST CASE DESIGN

Design a systematic set of test cases covering:

### A. Normal Test Cases
- Valid student name.
- Valid marks for all five subjects.
- Different valid combinations of marks.
- Correct total and average calculations.
- Correct performance report.

### B. Boundary Value Test Cases

Test marks at:
0, 1, 49, 50, 59, 60, 69, 70, 79, 80, 89, 90, 99 and 100.

Verify the grade boundaries carefully.

### C. Invalid Input Test Cases
- Empty student name.
- Whitespace-only student name.
- Negative marks.
- Marks greater than 100.
- Alphabetic input.
- Decimal input.
- Empty input.
- Interrupted console input.

### D. Domain and Calculation Test Cases
- All marks are zero.
- All marks are 100.
- Total calculation accuracy.
- Average calculation accuracy.
- Incomplete subject marks.
- Attempts to calculate a grade using invalid averages.

## TASK 3: TEST CASE DOCUMENTATION

For every test case, provide:

1. Test Case ID.
2. Test objective.
3. Input or test data.
4. Expected result.
5. Actual result, if verified.
6. Status: Pass, Fail or Not Executed.

IMPORTANT:

Do not invent actual execution results.

If you cannot execute the program, mark the actual result and status as Not Executed or Not Verified.

## TASK 4: BUG IDENTIFICATION

Examine the Java implementation and identify:

- Logical errors.
- Calculation errors.
- Incorrect grade boundaries.
- Input validation problems.
- Exception-handling issues.
- Incorrect report formatting.
- Design inconsistencies.
- Potential runtime failures.

For every identified defect, explain:

1. Bug ID.
2. Affected class and method.
3. Description of the problem.
4. Conditions under which it occurs.
5. Expected behaviour.
6. Actual behaviour inferred from the source code.
7. Severity: Critical, High, Medium or Low.
8. Recommended correction.

Clearly distinguish confirmed defects from potential risks.

## TASK 5: CORRECTION RECOMMENDATIONS

For every confirmed defect:

- Provide the corrected code.
- Explain why the correction is needed.
- Identify the affected file.
- Avoid changing unrelated functionality.
- Preserve the approved object-oriented architecture.

Do not rewrite the entire application unless absolutely necessary.

## TASK 6: REGRESSION TESTING

After proposing corrections, identify which previously working features must be tested again.

Ensure that changes do not break:

- Student information collection.
- Mark validation.
- Total and average calculations.
- Grade assignment.
- Performance report generation.

## TASK 7: FINAL TEST REPORT

Prepare a structured testing report containing:

1. Testing objective.
2. Testing scope.
3. Testing approach.
4. Test cases.
5. Identified defects.
6. Recommended corrections.
7. Regression testing plan.
8. Remaining risks.
9. Overall testing conclusion.

## CONSTRAINTS

- Use Java 17 compatibility.
- Base the analysis on the supplied source code.
- Do not invent execution results.
- Do not introduce features outside the original requirements.
- Do not unnecessarily redesign the application.
- Explain technical issues in beginner-friendly language.
- Prioritize correctness over simply approving the implementation.

FINAL GOAL:

Determine whether the Student Performance Analyzer satisfies its original requirements, identify defects, and establish a clear testing and correction plan before the final code review.
```

## 3. Response Obtained

### 3.1 Testing Objective

The generated implementation was reviewed to determine whether it:

- Satisfies the finalized functional requirements.
- Calculates total and average marks correctly.
- Assigns grades at the correct boundaries.
- Validates user inputs.
- Handles invalid inputs.
- Follows the approved object-oriented design.
- Generates the expected performance report.

The review covered all seven Java files:

1. Student.java
2. Subject.java
3. Grade.java
4. GradeCalculator.java
5. StudentInput.java
6. ReportGenerator.java
7. Main.java

The review was based on static source-code inspection. Runtime execution was not verified, so test results were not falsely reported as successful.

### 3.2 Requirement Verification

The implementation was mapped against the original requirements.

| Requirement ID | Expected behaviour | Implementation |
|---|---|---|
| FR-01 | Accept student name | Implemented in source |
| FR-02 | Accept five subject marks | Implemented in source |
| FR-03 | Calculate total marks | Implemented in source |
| FR-04 | Calculate average marks | Implemented in source |
| FR-05 | Assign grade | Implemented in source |
| FR-06 | Display performance report | Implemented in source |
| FR-07 | Validate inputs | Implemented in source |
| FR-08 | Handle invalid inputs | Implemented in source |

Additional checks confirmed that the design includes five predefined subjects, integer marks between 0 and 100, input retries, and no individual subject pass requirement.

### 3.3 Test Case Design

Four categories of test cases were designed:

**A. Normal testing**

- Valid student information.
- Five valid marks.
- Total and average calculations.
- Grade assignment.
- Report generation.

**B. Boundary value testing**

Marks were checked against the specified values: 0, 1, 49, 50, 59, 60, 69, 70, 79, 80, 89, 90, 99 and 100.

**C. Invalid input testing**

- Empty and whitespace-only names.
- Negative and out-of-range marks.
- Alphabetic and decimal input.
- Empty input.
- Interrupted console input.

**D. Domain and calculation testing**

- All marks zero.
- All marks 100.
- Incomplete subject marks.
- Invalid averages.
- Duplicate subject updates.
- Null subject input.

All tests were documented with expected results. Actual results were marked Not Executed because runtime execution had not been verified.

### 3.4 Bug Identification

The static review identified one confirmed defect and two potential risks.

| Bug ID | Finding | Classification | Severity |
|---|---|---|---|
| BUG-01 | Missing null checks in report generator | Potential risk | Low |
| BUG-02 | Closed Scanner could cause an exception | Potential risk | Low |
| BUG-04 | A+ displayed as A_PLUS | Confirmed defect | Medium |

The A+ display issue occurs because Java displays an enum's constant name by default when the enum is printed directly.

**Recommended correction:**

- Add a `displayName` field to the Grade enum.
- Store `A+` as the display name for `A_PLUS`.
- Add a `getDisplayName()` method.
- Use `grade.getDisplayName()` in ReportGenerator.

This preserves the existing architecture while separating internal enum identifiers from user-facing text.

### 3.5 Correction Recommendations

The confirmed defect requires changes in:

- `Grade.java`
- `ReportGenerator.java`

The correction should not change the grade-calculation logic or other application functionality.

The null-argument validation in ReportGenerator was also recommended as a defensive improvement. The Scanner lifecycle should be maintained correctly by Main.

### 3.6 Regression Testing

A regression test plan containing 12 test cases was prepared.

It covers:

- All six grade categories.
- Student information collection.
- Mark validation.
- Total and average calculations.
- Report generation.
- Subject name display.

The purpose is to ensure that fixing the A+ display does not introduce new problems.

### 3.7 Final Testing Conclusion

**Testing verdict: Conditional approval**

The implementation follows the approved object-oriented design and appears to satisfy the principal functional requirements based on static inspection.

However, the A+ display defect must be corrected, and the complete application must undergo compilation and runtime testing before it can be considered verified.

The recommended next step is to fix the confirmed defect, compile all seven Java files, and execute the planned test cases.

## 4. Outcome

Through this experiment, the generated Java application was reviewed using requirement verification, test-case design, boundary value analysis, invalid-input testing, static code inspection, and regression testing.

The review identified a presentation defect and established a practical correction and verification plan without unnecessarily redesigning the application.

## 5. Conclusion

This experiment demonstrates how prompt chaining can be used beyond code generation to systematically test and debug a Java application.

It also highlights the importance of distinguishing between source-code inspection and actual execution results. A method appearing in the source code does not automatically prove that the feature works correctly.

The testing stage prepares the Student Performance Analyzer for the final code review and project improvement stage.
