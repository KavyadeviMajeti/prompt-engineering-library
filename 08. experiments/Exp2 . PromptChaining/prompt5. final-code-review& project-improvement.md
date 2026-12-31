# Experiment 05 – Prompt Chaining: Final Code Review and Project Improvement

## 1. Objective

The objective of this experiment is to perform a comprehensive final code review of the Student Performance Analyzer developed through the previous four stages.

The review evaluates requirement compliance, object-oriented programming principles, Java code quality, class responsibilities, defect corrections, maintainability, and project readiness for GitHub publication.

## 2. Prompt Given

```text
# Prompt 5 – Final Code Review and Project Improvement

Act as a senior Java developer, software architect, and code reviewer with strong experience in Java 17, object-oriented programming, and software engineering best practices.

I have developed a Java console application called Student Performance Analyzer through the following stages:

1. Requirement Analysis
2. Object-Oriented Program Design
3. Java Code Generation
4. Testing and Debugging

The application is designed to accept student details and five subject marks, calculate total and average marks, assign a grade, and generate a performance report.

Now I want you to perform a comprehensive final code review.

## INPUT 1: ORIGINAL REQUIREMENTS

[Paste the finalized requirement analysis from Prompt 1.]

## INPUT 2: APPROVED PROGRAM DESIGN

[Paste the complete approved design from Prompt 2, including the class responsibilities, attributes, methods, relationships, and UML diagram.]

## INPUT 3: TESTING AND DEBUGGING REPORT

[Paste the testing and debugging report from Prompt 4, including identified defects, corrections, and test results.]

## INPUT 4: FINAL JAVA IMPLEMENTATION

[Paste the current versions of all seven Java files after applying the required corrections.]

The files are:

1. Subject.java
2. Grade.java
3. Student.java
4. GradeCalculator.java
5. StudentInput.java
6. ReportGenerator.java
7. Main.java

Include actual test execution results if available. Clearly identify any tests that remain unexecuted.

## TASK 1: REQUIREMENT AND DESIGN CONSISTENCY REVIEW

Compare the final implementation against:

- Original functional requirements.
- Finalized business rules.
- Approved class design.
- Approved class relationships.

Identify:

1. Requirements that are fully satisfied.
2. Requirements that are partially satisfied.
3. Missing functionality.
4. Unnecessary functionality.
5. Differences between the approved design and implementation.

Present the findings in a table.

Do not assume that the application works simply because the required methods exist.

## TASK 2: OBJECT-ORIENTED PROGRAMMING REVIEW

Evaluate how effectively the application applies OOP principles.

Review:

### A. Encapsulation

- Are attributes appropriately private?
- Are getters and setters used appropriately?
- Is the internal student data protected?

### B. Abstraction

- Are implementation details separated from public behaviour?
- Does each class expose only necessary operations?

### C. Inheritance

- Is inheritance necessary in this application?
- If it is not used, explain why that is an appropriate design decision.

### D. Polymorphism

- Is polymorphism used?
- Would introducing it provide any meaningful benefit?
- Avoid recommending unnecessary inheritance or polymorphism.

Also evaluate:

- Single Responsibility Principle.
- Separation of concerns.
- Loose coupling.
- High cohesion.

Explain each finding with references to the relevant classes and methods.

## TASK 3: JAVA CODE QUALITY REVIEW

Review the implementation for:

1. Naming conventions.
2. Access modifiers.
3. Constructor design.
4. Method design.
5. Data type selection.
6. Collection usage.
7. Exception handling.
8. Input validation.
9. Code duplication.
10. Readability and formatting.
11. Java 17 compatibility.
12. Appropriate use of enums and EnumMap.

Identify any code-quality problems and explain their impact.

## TASK 4: CLASS-BY-CLASS REVIEW

Review all seven Java files separately.

For each file, provide:

1. Main responsibility.
2. What is implemented correctly.
3. Code-quality observations.
4. Design or implementation problems.
5. Recommended improvements.
6. Whether changes are necessary.

Do not recommend modifications merely to make the code more complicated.

## TASK 5: BUG AND RISK VERIFICATION

Revisit the defects and potential risks identified in Prompt 4.

Verify whether:

- The A+ display defect has been corrected.
- Grade descriptions are displayed correctly.
- Input validation is maintained.
- Calculation logic remains correct.
- Exception handling is appropriate.
- The report displays the correct information.

Classify each finding as:

- Fixed and verified.
- Fixed in source but not runtime-verified.
- Still present.
- Not applicable.
- Requires further investigation.

Do not claim that a defect is fixed at runtime unless execution evidence is available.

## TASK 6: CODE IMPROVEMENT RECOMMENDATIONS

Identify improvements that would make the application cleaner and more maintainable.

For every recommended improvement, provide:

1. Problem or limitation.
2. Reason for improvement.
3. Affected file.
4. Recommended solution.
5. Corrected code, if necessary.
6. Expected benefit.

Prioritize improvements into:

- Must fix: correctness or requirement issues.
- Should fix: meaningful maintainability or quality improvements.
- Optional: improvements that are not necessary for the current project.

Preserve the approved architecture unless a significant problem justifies changing it.

Do not introduce databases, GUI components, frameworks, or unnecessary design patterns.

## TASK 7: FINAL PROJECT STRUCTURE

Review the project folder structure and recommend a clean structure suitable for GitHub.

Include:

- Source code organization.
- README.md.
- Testing documentation.
- Project screenshots or sample output, if useful.
- .gitignore.

Explain the purpose of each important file and directory.

## TASK 8: FINAL CODE REVIEW SCORECARD

Evaluate the application using the following criteria:

1. Requirement compliance.
2. OOP implementation.
3. Code readability.
4. Code maintainability.
5. Input validation.
6. Exception handling.
7. Calculation correctness.
8. Design consistency.
9. Testing readiness.
10. Documentation readiness.

Give each criterion a score from 1 to 5.

Explain the reason for every score.

Calculate the total score out of 50 and the percentage.

Important:
Do not award full marks for runtime correctness or testing merely because the source code looks correct. Account for unexecuted tests.

## TASK 9: FINAL REVIEW REPORT

Prepare a final report containing:

1. Project overview.
2. Review scope.
3. Requirement compliance summary.
4. OOP evaluation.
5. Code-quality evaluation.
6. Class-by-class findings.
7. Confirmed defects and remaining risks.
8. Recommended improvements.
9. Final scorecard.
10. Overall project readiness verdict.

Choose one verdict:

- Ready for GitHub publication.
- Ready after minor improvements.
- Requires significant improvements.
- Not ready for publication.

Clearly explain the reason for your verdict.

## CONSTRAINTS

- Use Java 17.
- Base all findings on the supplied source code and documents.
- Do not invent compilation or execution results.
- Distinguish static review from runtime verification.
- Preserve the original functional requirements.
- Avoid unnecessary redesign.
- Explain technical findings in beginner-friendly language.
- Provide code corrections only where they are justified.
- Do not introduce unnecessary features.

## FINAL GOAL

Determine whether the Student Performance Analyzer is well-designed, correctly implemented, maintainable, and suitable for publication as a beginner-to-intermediate Java OOP project on GitHub.
```

## 3. Response Obtained

The expected output of this prompt is a comprehensive final code review report covering the following areas:

### 3.1 Requirement and Design Consistency Review

Compare the final Java implementation against the original requirements and approved object-oriented design.

Identify fully satisfied requirements, partially satisfied requirements, missing functionality, unnecessary functionality, and differences between the design and implementation.

### 3.2 Object-Oriented Programming Review

Evaluate the use of:

- Encapsulation
- Abstraction
- Inheritance
- Polymorphism
- Single Responsibility Principle
- Separation of concerns
- Loose coupling
- High cohesion

The review should explain how the seven classes contribute to the application's object-oriented structure.

### 3.3 Java Code Quality Review

Evaluate naming conventions, access modifiers, constructors, methods, data types, collections, exception handling, validation, readability, and Java 17 compatibility.

### 3.4 Class-by-Class Review

Review each of the seven Java files independently:

1. Subject.java
2. Grade.java
3. Student.java
4. GradeCalculator.java
5. StudentInput.java
6. ReportGenerator.java
7. Main.java

Identify each class's responsibilities, strengths, limitations, and justified improvements.

### 3.5 Bug and Risk Verification

Revisit the findings from Prompt 4, particularly the A+ display defect.

Determine whether previous defects have been corrected in the source code and whether those corrections have been verified through actual execution.

### 3.6 Code Improvement Recommendations

Categorize recommendations into:

- Must fix
- Should fix
- Optional

Provide corrected code only where necessary, while preserving the approved architecture.

### 3.7 Final Project Structure

Recommend a GitHub-ready project structure containing:

- Java source files.
- README.md.
- Testing documentation.
- Sample output or screenshots.
- .gitignore.

### 3.8 Final Code Review Scorecard

Evaluate ten quality criteria using a five-point scale, calculate the total score out of 50, and provide the percentage.

The score should account for the distinction between static code inspection and verified runtime behaviour.

### 3.9 Final Review Report

Produce an overall assessment of project quality, maintainability, remaining risks, and readiness for GitHub publication.

The final verdict should be selected from the four options specified in the prompt.

## 4. Outcome

This experiment extends prompt chaining from implementation and testing into comprehensive software quality evaluation.

It brings together the outputs of the previous stages to assess whether the application is consistent with its requirements, follows good object-oriented design principles, and is maintainable.

## 5. Conclusion

The five-stage prompt-chaining process demonstrates how AI can support the development lifecycle of a Java application:

1. Requirement Analysis – Understand what needs to be developed.
2. Object-Oriented Program Design – Decide how the application should be structured.
3. Java Code Generation – Implement the approved design.
4. Testing and Debugging – Identify defects and verify expected behaviour.
5. Final Code Review and Project Improvement – Evaluate code quality and prepare the project for publication.

The final review is important because generating code is not the same as producing a reliable and maintainable application. Each stage builds on the previous stage to improve the quality of the final project.
