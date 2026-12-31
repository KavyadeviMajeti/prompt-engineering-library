# Final Experiment Evaluation: Prompt Chaining – Student Performance Analyzer

## 1. Experiment Overview

This experiment explored how Prompt Chaining can be used to develop a Java application through multiple connected AI prompts.

The Student Performance Analyzer was developed through five stages:

1. Requirement Analysis
2. Object-Oriented Program Design
3. Code Generation
4. Testing and Debugging
5. Final Code Review

Each prompt had a specific responsibility, and its output was used as input for the subsequent stage.

The purpose of this evaluation is to analyse the quality of each prompt, identify the strengths and weaknesses of its generated response, and understand how effectively the five prompts worked together.

---

# 2. Individual Prompt Evaluation

## Prompt 1 – Requirement Analysis

### Objective

To convert the initial application idea into a structured and understandable set of software requirements before beginning the design and implementation.

### What the Prompt Accomplished

The prompt asked the AI to analyse the Student Performance Analyzer requirements and identify:

- Functional requirements
- Input requirements
- Processing requirements
- Output requirements
- Validation rules
- Grade calculation rules
- Possible edge cases
- Missing requirements requiring clarification

It also explicitly instructed the AI not to generate Java code.

### Generated Response – Summary

The AI generated a structured requirement analysis covering:

- Eight functional requirements.
- Student name and five subject marks as inputs.
- Total and average calculation.
- Grade assignment based on the overall average.
- Input validation and error handling.
- Edge cases such as empty names, invalid marks, zero marks, full marks, and non-numeric inputs.
- Missing requirements such as subject names, decimal handling, multiple-student support, and individual subject pass criteria.

It also proposed a grading scale from A+ to F.

### Strengths

1. **Clear task definition:** The prompt clearly specified that the task was requirement analysis rather than implementation.
2. **Comprehensive coverage:** It requested different categories of requirements, reducing the chance of overlooking important details.
3. **Edge-case identification:** It encouraged the AI to consider invalid inputs and unusual situations.
4. **Missing requirement identification:** The AI was asked to identify decisions that needed clarification before implementation.
5. **Structured output:** The requested sections made the response easier to review and use in the next stage.

### Weaknesses

1. Some requirements were not finalized initially, such as whether marks could contain decimal values.
2. The prompt did not specify the subject names or exact grading scale.
3. It did not initially define whether invalid input should be retried or terminate the application.
4. Some decisions were left for clarification, requiring additional review before proceeding.

### Evaluation

| Criterion | Score | Reason |
|---|---:|---|
| Clarity | 5/5 | The task and expected output were clearly specified. |
| Completeness | 5/5 | It covered requirements, validation, business rules, and edge cases. |
| Relevance | 5/5 | The response remained focused on requirement analysis. |
| Organization | 5/5 | The output was divided into meaningful sections. |
| Practical Usefulness | 4/5 | It provided a good foundation but required clarification of some requirements. |
| **Total** | **24/25** | |

<badge color="success">96% – Excellent</badge>

### Improvement Opportunities

The prompt could be improved by including more finalized application decisions, such as subject names, input types, grading boundaries, and invalid-input behaviour.

However, asking the AI to identify missing requirements was also useful because it exposed decisions that needed to be made before design.

---

## Prompt 2 – Object-Oriented Program Design

### Objective

To convert the finalized requirements from Prompt 1 into an object-oriented design without generating implementation code.

### Input Used

The finalized requirement analysis from Prompt 1, including:

- One student per execution.
- Five predefined subjects.
- Integer marks between 0 and 100.
- Retry behaviour for invalid inputs.
- Total and average calculation.
- Finalized grade boundaries.
- Console-based application.

### What the Prompt Accomplished

The prompt requested:

- Class identification.
- Responsibilities of each class.
- Attributes and methods.
- Class relationships.
- Program execution flow.
- UML class diagram.
- Design decisions and alternatives.

It also instructed the AI to avoid unnecessary classes and overengineering.

### Generated Response – Summary

The AI proposed seven types: five classes and two enums.

| Type | Responsibility |
|---|---|
| `Student` | Stores student details and subject marks; calculates total and average. |
| `Subject` | Defines the five predefined subjects. |
| `Grade` | Represents the available grade categories. |
| `GradeCalculator` | Calculates the grade from the average. |
| `StudentInput` | Accepts and validates console input. |
| `ReportGenerator` | Generates the student performance report. |
| `Main` | Coordinates application execution. |

The proposed design used encapsulation, an `EnumMap` for subject marks, and separate classes for input, grading, and report generation.

### Strengths

1. **Clear class identification:** The AI identified the main types needed for the application.
2. **Separation of responsibilities:** Input handling, grade calculation, and report generation were separated.
3. **OOP principles:** The design incorporated encapsulation and suitable class responsibilities.
4. **Appropriate use of enums:** Enums were proposed for predefined subjects and grades.
5. **Reduced complexity:** The design avoided unnecessary inheritance and additional architectural layers.
6. **Implementation guidance:** The design provided a foundation for the next code-generation stage.

### Weaknesses

1. The design response needed to be checked carefully for complete attribute and method specifications.
2. Some design details required further verification before implementation.
3. The design could have explained certain class interactions and method responsibilities in greater detail.
4. A design diagram and descriptions still needed to be checked against the actual generated implementation.

### Evaluation

| Criterion | Score | Reason |
|---|---:|---|
| Clarity | 5/5 | The design instructions were specific and understandable. |
| Completeness | 5/5 | It requested classes, methods, relationships, flow, and UML. |
| Relevance | 5/5 | It focused on the application's object-oriented design. |
| Organization | 5/5 | The requested output had a logical structure. |
| Practical Usefulness | 4/5 | The design was useful, but its detailed specifications needed verification. |
| **Total** | **24/25** | |

<badge color="success">96% – Excellent</badge>

### Improvement Opportunities

The prompt could require a more explicit class specification table containing every attribute, method, parameter, and return type.

It could also ask the AI to verify that the UML diagram, class responsibilities, and method descriptions are consistent with one another.

---

## Prompt 3 – Code Generation

### Objective

To generate a complete Java console application using the finalized requirements and approved object-oriented design from the previous two stages.

### Input Used

The outputs of:

- Prompt 1 – Requirement Analysis.
- Prompt 2 – Object-Oriented Program Design.

The complete requirement analysis and approved design were intended to be supplied to the AI.

### What the Prompt Accomplished

The prompt instructed the AI to:

- Generate all seven Java types.
- Follow the approved design.
- Implement input validation and retry behaviour.
- Calculate total and average marks.
- Assign grades correctly.
- Generate a formatted performance report.
- Provide a project structure, source code, compile instructions, and sample execution.

It also prohibited unrelated features such as database connectivity and GUI development.

### Generated Response – Summary

The AI generated a Java 17-compatible console application with seven source files:

1. `Subject.java`
2. `Grade.java`
3. `Student.java`
4. `GradeCalculator.java`
5. `StudentInput.java`
6. `ReportGenerator.java`
7. `Main.java`

The implementation included:

- An enum for predefined subjects.
- An enum for grade categories.
- An `EnumMap` for storing subject marks.
- Input validation and retry handling.
- Total and average calculations.
- Grade calculation.
- A formatted student report.
- Exception handling for invalid or interrupted input.

During code inspection, an issue was identified in the grade display.

The `A_PLUS` enum constant was displayed as `A_PLUS` instead of the expected `A+` because the default enum string representation was being used.

A correction was proposed by adding a separate display name to the `Grade` enum and using `getDisplayName()` in the report generator.

### Strengths

1. **Complete implementation:** The AI generated all seven required source files.
2. **Design consistency:** The implementation broadly followed the proposed class structure.
3. **Encapsulation:** Private attributes and appropriate access methods were used.
4. **Suitable collections:** `EnumMap` was used to associate subjects with marks.
5. **Input validation:** Invalid names and marks were handled through validation and retry logic.
6. **Code organization:** Different responsibilities were distributed across separate classes.
7. **Java compatibility:** The generated code was intended for Java 17 without external dependencies.

### Weaknesses

1. The generated code contained an A+ display defect.
2. The code was not independently confirmed through compilation and execution at this stage.
3. Some design and implementation details still required verification.
4. Generating multiple source files in one response made it important to check consistency across files.
5. The prompt could have requested more explicit compile-time and runtime verification instructions.

### Evaluation

| Criterion | Score | Reason |
|---|---:|---|
| Clarity | 5/5 | The implementation requirements and output format were clearly defined. |
| Completeness | 5/5 | It requested the full application and all required source files. |
| Relevance | 4/5 | The response largely followed the requirements but contained a display defect. |
| Organization | 4/5 | The code was separated into files, but cross-file verification was still necessary. |
| Practical Usefulness | 5/5 | It provided a useful implementation that could proceed to testing. |
| **Total** | **23/25** | |

<badge color="success">92% – Excellent</badge>

### Improvement Opportunities

The prompt could be improved by explicitly asking the AI to:

- Check consistency between all generated source files.
- Review enum display values and report formatting.
- Verify method calls and return types across classes.
- Provide a clear list of assumptions.
- Include a compilation checklist.

Most importantly, generated code should be compiled and executed rather than assumed to be correct based only on the AI's explanation.

---

## Prompt 4 – Testing and Debugging

### Objective

To evaluate the generated Java implementation against the requirements and identify defects through systematic test planning and code inspection.

### Input Used

The prompt used three important inputs:

1. Original requirement analysis.
2. Approved object-oriented design.
3. Generated Java source code from Prompt 3.

### What the Prompt Accomplished

The prompt requested:

- Requirement verification.
- Normal test cases.
- Boundary test cases.
- Invalid-input test cases.
- Calculation and domain test cases.
- Bug identification and severity classification.
- Corrected code for confirmed defects.
- Regression test planning.
- A final testing report.

It also explicitly instructed the AI not to invent test execution results.

### Generated Response – Summary

The AI generated a structured testing report containing:

- Requirement verification.
- 8 normal test cases.
- 14 boundary test cases.
- 10 invalid-input test cases.
- 12 domain and calculation test cases.
- 12 regression test cases.

**Total planned test cases: 56**

All 56 test cases were marked as `Not Executed`, correctly distinguishing planned tests from executed tests.

The report also identified the following issues:

| Bug ID | Finding | Classification |
|---|---|---|
| BUG-01 | Potential risk when null arguments are passed to the report generator. | Low – potential risk |
| BUG-02 | Potential resource-management issue involving the Scanner lifecycle. | Low – potential risk |
| BUG-03 | Updating marks after calculations. | Informational – not a confirmed defect |
| BUG-04 | A+ displayed as `A_PLUS` instead of `A+`. | Medium – confirmed defect |

The AI proposed a correction for BUG-04 by adding a separate display name to the `Grade` enum.

### Strengths

1. **Systematic testing:** The prompt covered normal, boundary, invalid, and calculation-related scenarios.
2. **Requirement traceability:** It connected testing activities to the original requirements.
3. **Honest reporting:** The AI marked all test cases as not executed instead of inventing results.
4. **Bug classification:** Findings were separated by severity and confirmation status.
5. **Practical correction:** It provided a proposed correction for the confirmed A+ display issue.
6. **Regression planning:** It included tests to check whether corrections could affect existing functionality.
7. **Broad coverage:** The 56 planned test cases provided a useful starting point for manual or automated testing.

### Weaknesses

1. The testing report contained an inconsistency: one section indicated that no defects were confirmed, while BUG-04 was classified as a confirmed defect.
2. Some method names and behaviours still needed verification against the actual source files.
3. Test cases were designed but not executed.
4. The prompt could have requested more detailed expected outputs for every test case.
5. The testing report did not provide actual runtime evidence.

### Evaluation

| Criterion | Score | Reason |
|---|---:|---|
| Clarity | 5/5 | The testing and debugging tasks were clearly defined. |
| Completeness | 5/5 | It covered test design, defects, corrections, and regression planning. |
| Relevance | 5/5 | The response focused on the generated application. |
| Organization | 4/5 | The report was structured, but it contained an inconsistency. |
| Practical Usefulness | 4/5 | It provided a useful testing plan, but execution was still pending. |
| **Total** | **23/25** | |

<badge color="success">92% – Excellent</badge>

### Improvement Opportunities

The prompt could be improved by requiring:

- Consistent defect counts across all report sections.
- A test ID, input, expected output, actual output, and execution status for each test.
- Explicit separation of confirmed defects from potential risks.
- Compilation and execution evidence where available.
- A clear distinction between proposed fixes and fixes verified through execution.

---

## Prompt 5 – Final Code Review

### Objective

To conduct a final review of the generated application by examining its requirement compliance, design consistency, object-oriented principles, Java code quality, and testing readiness.

### Input Used

The prompt requested:

1. Original requirements.
2. Approved program design.
3. Prompt 4 testing report.
4. Current source code of all seven Java files.

However, the complete current source code was not supplied in the reviewed response. Therefore, the resulting review was provisional and relied partly on the previously described implementation.

### What the Prompt Accomplished

The prompt requested:

- Requirement and design consistency checks.
- Object-oriented design review.
- Java code-quality review.
- Class-by-class inspection.
- Verification of previously identified defects.
- Categorization of improvements.
- Recommended GitHub project structure.
- A final evaluation scorecard.
- An application-readiness verdict.

### Generated Response – Summary

The AI reviewed the application at a high level.

It examined:

- Encapsulation.
- Abstraction.
- Class responsibilities.
- Inheritance and polymorphism.
- Separation of concerns.
- Naming conventions.
- Exception handling.
- Input validation.
- Collections and enums.
- Maintainability.
- Testing and documentation readiness.

It also recommended:

- Fixing the A+ display issue.
- Verifying the complete source code.
- Adding automated tests.
- Preparing a proper README.
- Avoiding unnecessary architectural complexity.

### Evaluation Scorecard Generated by the AI

| Criterion | Score |
|---|---:|
| Requirement compliance | 4/5 |
| OOP principles | 5/5 |
| Readability | 4/5 |
| Maintainability | 4/5 |
| Input validation | 5/5 |
| Exception handling | 4/5 |
| Calculation correctness | 5/5 |
| Design consistency | 5/5 |
| Testing readiness | 3/5 |
| Documentation readiness | 2/5 |
| **Total** | **41/50** |

**Percentage: 82%**

This scorecard was provisional because the complete source code and runtime test results were not available for independent verification.

### Strengths

1. **Broad review coverage:** The prompt covered design, implementation, testing, and maintainability.
2. **OOP evaluation:** It explicitly asked the AI to examine object-oriented principles.
3. **Class-by-class analysis:** It encouraged reviewing individual responsibilities rather than evaluating only the application as a whole.
4. **Defect follow-up:** It asked the AI to revisit issues identified during testing.
5. **Prioritized recommendations:** Improvements were categorized into must-fix, should-fix, and optional.
6. **Portfolio awareness:** It requested a suitable GitHub project structure and documentation recommendations.
7. **Scope control:** It prevented unnecessary redesign and unrelated technologies.

### Weaknesses

1. The complete current source code was not supplied, so the review could not be treated as a full source-code audit.
2. The scorecard gave relatively high scores to some implementation aspects without runtime verification.
3. The review relied on earlier descriptions of the code rather than independently inspecting every source file.
4. The readiness verdict was more confident than the available evidence justified.
5. The prompt could have required explicit evidence from each reviewed source file for every major finding.

### Evaluation

| Criterion | Score | Reason |
|---|---:|---|
| Clarity | 5/5 | The code-review responsibilities were clearly described. |
| Completeness | 4/5 | It covered many review areas, but the available evidence was incomplete. |
| Relevance | 5/5 | The review was relevant to the application and its development stages. |
| Organization | 4/5 | The response was structured, but some conclusions were more confident than justified. |
| Practical Usefulness | 4/5 | It provided useful recommendations, although a complete review remained pending. |
| **Total** | **22/25** | |

<badge color="success">88% – Very Good</badge>

### Improvement Opportunities

The prompt could be improved by making the complete source code a mandatory input and instructing the AI not to award implementation-quality scores without supporting evidence.

It should also distinguish between:

- Static source-code inspection.
- Compilation verification.
- Runtime testing.
- Automated test execution.

A final code review should not claim that an application is fully verified unless the required evidence is available.

---

# 3. Comparison of All Five Prompts

The following table compares the evaluation scores of all five prompts.

| Evaluation Criterion | P1 | P2 | P3 | P4 | P5 |
|---|---:|---:|---:|---:|---:|
| Clarity | 5 | 5 | 5 | 5 | 5 |
| Completeness | 5 | 5 | 5 | 5 | 4 |
| Relevance | 5 | 5 | 4 | 5 | 5 |
| Organization | 5 | 5 | 4 | 4 | 4 |
| Practical Usefulness | 4 | 4 | 5 | 4 | 4 |
| **Total** | **24** | **24** | **23** | **23** | **22** |
| **Percentage** | **96%** | **96%** | **92%** | **92%** | **88%** |

## 3.1 Overall Prompt Evaluation

<box border radius="lg" padding={3} gap={3}>
  <title size="2xl" color="success" tabularNums>92.8%</title>
  **Overall prompt evaluation score**

  <text color="secondary" size="sm">116 out of 125 marks across five prompts</text>
  <box background="surface-tertiary" height="10px" radius="full" clip>
    <box background="#16A34A" height="10px" width="92.8%" radius="full"/>
  </box>
  <text color="secondary" size="xs">This measures the quality of the evaluated prompt responses, not the runtime correctness of the Java application.</text>
</box>

Calculation:

\[
\text{Total Score}=24+24+23+23+22=116
\]

\[
\text{Percentage}=\frac{116}{125}\times100=92.8\%
\]

## 3.2 Comparison and Observations

### Prompt 1 – Requirement Analysis

Established a clear foundation by converting the initial idea into structured requirements and identifying missing decisions.

### Prompt 2 – Program Design

Converted the requirements into an object-oriented architecture and provided a structure for implementation.

### Prompt 3 – Code Generation

Produced the Java implementation based on the previous stages. It also demonstrated why generated code needs inspection, as the A+ display defect was identified.

### Prompt 4 – Testing and Debugging

Created a broad testing plan and identified a confirmed display defect. It also demonstrated the importance of distinguishing planned tests from executed tests.

### Prompt 5 – Final Code Review

Provided a high-level review of design and code quality, but its conclusions were limited by the absence of the complete current source code.

---

# 4. How the Five Prompts Worked Together

The main strength of this experiment was the connection between the five stages.

| Prompt | Input | Output Passed to Next Stage |
|---|---|---|
| Prompt 1 | Initial application idea | Finalized requirements |
| Prompt 2 | Finalized requirements | Object-oriented design |
| Prompt 3 | Requirements and design | Java source code |
| Prompt 4 | Requirements, design, and source code | Testing report and bug findings |
| Prompt 5 | Requirements, design, testing report, and source code | Final code-review report |

The workflow shows how a complex programming task can be divided into smaller tasks with clearly defined responsibilities.

It also shows that the quality of a later stage depends on the quality and completeness of the information passed from earlier stages.

---

# 5. Key Problems Identified During the Experiment

The experiment revealed several important issues.

| Problem | Stage Identified | Learning |
|---|---|---|
| Some application requirements were initially unclear. | Prompt 1 | Clarify requirements before designing. |
| Detailed class and method specifications needed verification. | Prompt 2 | A design should be reviewed before implementation. |
| A+ was displayed as `A_PLUS`. | Prompt 3 | Generated code must be inspected. |
| Testing report contained an inconsistency about confirmed defects. | Prompt 4 | AI-generated reports need consistency checks. |
| Final review lacked the complete current source code. | Prompt 5 | Reviews must be based on sufficient evidence. |
| Test cases were not executed. | Prompt 4 and Prompt 5 | Test planning is not the same as test execution. |

---

# 6. Overall Learning Outcomes

Through this experiment, I learned:

1. **Breaking down complex tasks:** A large programming task can be divided into smaller, manageable stages.
2. **Designing structured prompts:** Each prompt should have a clear role, context, constraints, and expected output.
3. **Passing context between prompts:** Previous outputs can provide structured context for subsequent prompts.
4. **Maintaining consistency:** Requirements, design, implementation, and testing should remain aligned.
5. **Evaluating AI-generated code:** Generated code should be reviewed for defects instead of being accepted automatically.
6. **Testing systematically:** Normal, boundary, invalid-input, and regression test cases help examine different aspects of an application.
7. **Recognizing AI limitations:** AI can produce incomplete, inconsistent, or incorrect outputs even when the prompt is detailed.
8. **Separating evidence from assumptions:** A proposed correction or test plan does not prove that the application works.
9. **Improving prompt quality:** Evaluation helps identify weaknesses and make future prompts more precise.

---

# 7. Experiment Limitations and Pending Verification

Although the five-stage prompt-chaining workflow was completed, some application-level verification remains pending.

| Activity | Current Status |
|---|---|
| Requirement analysis | Completed |
| Object-oriented design | Completed |
| Java source-code generation | Completed |
| Static inspection of identified display issue | Completed |
| Proposed A+ display correction | Provided |
| Independent compilation | Pending |
| Actual execution of all test cases | Pending |
| Regression testing | Pending |
| Complete source-based final code review | Pending |

**Important distinction:**

- The five prompt responses were evaluated and received an overall score of 92.8%.
- The Java application's runtime correctness has not been established.
- The 56 test cases are planned test cases, not successful execution results.
- The final code-review score of 82% is provisional.

These limitations should be addressed before describing the application as fully tested or production-ready.

---

# 8. Final Conclusion

This experiment demonstrated the practical use of Prompt Chaining in AI-assisted Java application development.

Instead of relying on a single large prompt to generate an entire application, I divided the development process into five connected stages: requirement analysis, program design, code generation, testing and debugging, and final code review.

Each stage produced an output that contributed to the next stage.

The experiment also demonstrated that structured prompts alone do not guarantee correct results. Generated code and reports must be reviewed, errors must be identified, and proposed corrections must be verified through actual execution.

The five prompt responses achieved an overall evaluation score of **92.8%**. This indicates that the prompts provided a strong and structured workflow, while the remaining application-level verification is still necessary.

**Final Learning:** Effective Prompt Chaining is not simply about connecting multiple prompts. It is about designing meaningful stages, passing relevant context, reviewing intermediate outputs, and validating the final results.
