# Experiment 03 – Final Prompt Evaluation

## Task Decomposition: Java Library Management System

## 1. Experiment Overview

The objective of this experiment was to understand how **Task Decomposition** can be used to solve a complex software development problem by dividing it into smaller, manageable tasks.

The practical task was to develop a Java-based Library Management System using AI assistance.

Five prompts were designed and executed in sequence.

| Prompt | Task | Main Objective |
|---|---|---|
| Prompt 1 | Task Analysis | Understand and identify requirements |
| Prompt 2 | Task Decomposition | Divide requirements into smaller tasks |
| Prompt 3 | Object-Oriented Program Design | Design classes and their relationships |
| Prompt 4 | Implementation Planning | Plan the implementation in stages |
| Prompt 5 | Complete Implementation | Generate and review the implementation |

## 2. Evaluation Criteria

Each prompt response was evaluated using five criteria.

| Criterion | Description | Maximum Score |
|---|---|---:|
| Clarity | How clearly the response addresses the task | 5 |
| Completeness | Whether important requirements are covered | 5 |
| Relevance | Whether the response stays focused on the objective | 5 |
| Organization | Whether information is logically structured | 5 |
| Practical Usefulness | Whether the output can be used in the next development stage | 5 |
| **Total** | | **25** |

## 3. Prompt 1 – Task Analysis

### Objective

Analyse the Library Management System requirements before starting the design or implementation.

### Strengths

- Identified the major functional requirements for books, members, issuing and returning.
- Explained input, processing and output requirements.
- Identified business rules and validation conditions.
- Considered important edge cases, including duplicate IDs and invalid borrowing operations.
- Identified missing requirements and suggested possible default assumptions.

### Weaknesses

- The generated response contained an inconsistency in the functional requirement count: the detailed requirements totalled 27, while the summary stated 26.
- Some suggested business rules were assumptions rather than confirmed requirements.
- The response could have prioritised mandatory requirements and optional features more clearly.

### Evaluation

| Criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 5/5 |
| Relevance | 5/5 |
| Organization | 5/5 |
| Practical Usefulness | 4/5 |
| **Total** | **24/25** |

**Percentage: 96%**

### Improvement

Future requirement-analysis prompts should explicitly request consistent requirement IDs, accurate totals and a separate list of assumptions requiring confirmation.

---

## 4. Prompt 2 – Task Decomposition

### Objective

Break the identified requirements into smaller development tasks with dependencies, inputs, outputs and acceptance criteria.

### Strengths

- Divided the application into eight major modules.
- Identified 35 individual development tasks.
- Explained the objective and expected output of each task.
- Identified dependencies between tasks.
- Distinguished parallelizable tasks from dependent tasks.
- Provided a recommended implementation sequence.

### Weaknesses

- Some task dependencies were incorrect or unnecessary.
- Circular dependencies appeared in parts of the detailed task descriptions.
- Certain task references were inconsistent between the detailed breakdown and dependency table.
- The dependency diagram was presented as flattened text instead of a clear visual diagram.

### Evaluation

| Criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 5/5 |
| Relevance | 5/5 |
| Organization | 4/5 |
| Practical Usefulness | 4/5 |
| **Total** | **23/25** |

**Percentage: 92%**

### Improvement

The prompt should explicitly instruct the AI to:

- Verify every task ID.
- Avoid circular dependencies.
- Ensure that all dependencies refer to existing tasks.
- Validate the implementation order.
- Generate a proper Mermaid dependency diagram.

---

## 5. Prompt 3 – Object-Oriented Program Design

### Objective

Convert the decomposed tasks into a structured object-oriented design for the Java application.

### Strengths

- Identified the main application layers: presentation, service and model/storage.
- Proposed ten classes and two enums.
- Explained class responsibilities, attributes and methods.
- Identified relationships between classes.
- Described how services interact with shared application data.
- Explained the workflows for adding books, registering members, issuing books and returning books.

### Weaknesses

- Some responsibilities could be separated more clearly.
- The design contained potential inconsistencies around how book availability should be represented.
- Some design decisions needed further clarification before implementation.
- The design could have provided a more detailed UML diagram.

### Evaluation

| Criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 5/5 |
| Relevance | 5/5 |
| Organization | 4/5 |
| Practical Usefulness | 4/5 |
| **Total** | **23/25** |

**Percentage: 92%**

### Improvement

The prompt should require the AI to verify class responsibilities, avoid duplicate responsibilities and maintain consistency between class attributes, methods and relationships.

---

## 6. Prompt 4 – Implementation Planning

### Objective

Create a structured implementation plan based on the approved object-oriented design.

### Strengths

- Divided implementation into meaningful milestones.
- Identified 19 implementation tasks.
- Provided method contracts and dependencies.
- Defined acceptance criteria for implementation tasks.
- Included verification criteria and proposed test cases.
- Established an implementation sequence from entity classes to services and user interface.

### Weaknesses

- Some design decisions were not completely consistent with the earlier design.
- The implementation plan contained assumptions such as a maximum of three active borrowings and a 14-day borrowing period that still required confirmation.
- The checklist count and task descriptions needed closer verification.
- The plan could have included more explicit integration checkpoints.

### Evaluation

| Criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 5/5 |
| Relevance | 5/5 |
| Organization | 4/5 |
| Practical Usefulness | 4/5 |
| **Total** | **23/25** |

**Percentage: 92%**

### Improvement

The prompt should require a consistency check against the approved class design, accurate task counts, clear integration checkpoints and explicit separation of confirmed requirements from assumptions.

---

## 7. Prompt 5 – Complete Implementation and Review

### Objective

Generate the Java implementation based on the previous analysis, decomposition, design and implementation plan.

### Strengths

- Generated a structured Maven project.
- Provided implementation for the main application classes.
- Used separate model, service, data and UI packages.
- Used shared application data across services.
- Implemented core book and member management operations.
- Included issue, return and borrowing history functionality.
- Applied business rules such as borrowing limits and book availability checks.
- Suggested test cases and provided compilation instructions.

### Weaknesses

- The generated source code was not independently compiled or executed.
- Automated tests were proposed but not executed.
- Some differences existed between the approved design and implementation.
- The implementation used integer IDs where the earlier design had specified string IDs.
- The return operation used an issue ID, which differed from the earlier proposed operation.
- Runtime integration and error handling still require verification.

### Evaluation

| Criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 4/5 |
| Relevance | 5/5 |
| Organization | 4/5 |
| Practical Usefulness | 4/5 |
| **Total** | **22/25** |

**Percentage: 88%**

### Improvement

The prompt should require the AI to:

- Follow the approved design consistently.
- Generate all source files with matching method signatures.
- Verify imports and package declarations.
- Check cross-class dependencies.
- Provide actual compilation and test results only when execution has occurred.
- Clearly distinguish proposed tests from executed tests.

---

## 8. Overall Prompt Evaluation

### 8.1 Score Comparison

| Prompt | Score | Percentage |
|---|---:|---:|
| Prompt 1 – Task Analysis | 24/25 | 96% |
| Prompt 2 – Task Decomposition | 23/25 | 92% |
| Prompt 3 – OOP Design | 23/25 | 92% |
| Prompt 4 – Implementation Planning | 23/25 | 92% |
| Prompt 5 – Complete Implementation | 22/25 | 88% |
| **Total** | **115/125** | **92%** |

<details>
<summary>Overall score calculation</summary>

\[
\text{Overall Percentage} =
\frac{115}{125}\times100 = 92\%
\]

</details>

### 8.2 Score Visualization

| Prompt | Score |
|---|---|
| Prompt 1 | 24/25 — 96% |
| Prompt 2 | 23/25 — 92% |
| Prompt 3 | 23/25 — 92% |
| Prompt 4 | 23/25 — 92% |
| Prompt 5 | 22/25 — 88% |

### 8.3 Observations

1. **Prompt 1** performed well because it clearly identified the requirements and missing information.
2. **Prompt 2** successfully divided the application into smaller development tasks, but dependency validation needed improvement.
3. **Prompt 3** created a useful object-oriented design, although some design decisions needed refinement.
4. **Prompt 4** converted the design into an actionable implementation plan.
5. **Prompt 5** generated a complete initial implementation, but actual compilation and testing remain necessary.

The scores decreased slightly in the final implementation stage because implementation requires consistency across multiple files and cannot be fully verified through a response review alone.

## 9. Key Lessons Learned

Through this experiment, I learned:

- A complex software development task becomes easier to manage when divided into smaller subtasks.
- Requirement analysis should happen before program design.
- Task dependencies must be checked to avoid circular or incorrect implementation sequences.
- Object-oriented design provides a structure for organising application responsibilities.
- Implementation planning helps establish a clear development sequence.
- AI-generated code should be reviewed, compiled and tested rather than accepted without verification.
- Outputs from earlier prompts should be provided as context to later prompts to maintain consistency.

## 10. Final Experiment Status

| Activity | Status |
|---|---|
| Requirement analysis | Completed |
| Task decomposition | Completed |
| Object-oriented design | Completed |
| Implementation planning | Completed |
| Initial Java implementation generation | Completed |
| Independent compilation | Not verified |
| Automated testing | Not executed |
| Runtime integration | Not verified |

**Important:** The overall score of 92% represents the qualitative evaluation of the five AI-generated prompt responses. It does not represent the correctness, reliability or test coverage of the Java application.

## 11. Conclusion

This experiment demonstrated how Task Decomposition can be applied to a practical software development problem.

Instead of asking AI to build the entire Library Management System in one prompt, I divided the development process into five stages: requirement analysis, task decomposition, object-oriented design, implementation planning and complete implementation.

Each stage produced an output that could be used as input for the next stage.

The experiment also showed that AI-generated outputs may contain inconsistencies, incorrect dependencies and unverified implementation details. Therefore, human review and actual software testing remain essential.

**Final Evaluation: 115/125 (92%)**

**Learning Outcome:** Successfully explored a structured, multi-stage approach to solving a complex Java software development task using Task Decomposition and AI-assisted development.
