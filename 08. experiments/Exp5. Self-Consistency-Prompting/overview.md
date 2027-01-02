# Experiment 05 – Self-Consistency Prompting

## 1. Experiment Overview

### Objective

Understand and apply Self-Consistency Prompting to improve the reliability of AI-generated solutions by generating multiple independent responses, comparing their reasoning and identifying the most consistent approach.

### Practical Task

Develop a **Java-Based Student Result Management System** using Core Java and Object-Oriented Programming.

The application should:

- Accept student details.
- Accept marks in multiple subjects.
- Calculate total and average marks.
- Assign grades based on average marks.
- Display a student result report.
- Validate user inputs.
- Handle invalid inputs appropriately.

**Technical constraints:**

- Language: Java 17
- Application type: Console-based
- Programming approach: Object-Oriented Programming
- Data storage: In-memory
- No database or external frameworks.

---

## 2. Prompting Workflow

The experiment contains five prompt stages.

### Prompt 1 – Direct Prompting

Generate an initial solution using a straightforward prompt.

**Purpose:** Establish a baseline response.

### Prompt 2 – Multiple Independent Solutions

Ask the AI to generate multiple independent approaches to the same problem.

**Purpose:** Explore different possible class designs and implementation strategies.

### Prompt 3 – Independent Evaluation

Evaluate each proposed approach against the same requirements and evaluation criteria.

**Purpose:** Identify strengths, weaknesses and technical issues in each solution.

### Prompt 4 – Self-Consistency Analysis

Compare the independent solutions and their evaluations.

**Purpose:** Identify decisions that are consistently supported, investigate disagreements and select a suitable approach.

### Prompt 5 – Final Solution Generation

Generate the final implementation using the selected approach and documented improvements.

**Purpose:** Produce a solution informed by the comparison and evaluation process.

---

## 3. Experiment Workflow

```mermaid
flowchart TD
    A["Prompt 1: Direct Prompting"] --> B["Initial Solution"]
    B --> C["Prompt 2: Multiple Independent Solutions"]
    C --> D["Alternative Solutions"]
    D --> E["Prompt 3: Independent Evaluation"]
    E --> F["Strengths and Weaknesses"]
    F --> G["Prompt 4: Self-Consistency Analysis"]
    G --> H["Compare Agreements and Differences"]
    H --> I["Select Suitable Approach"]
    I --> J["Prompt 5: Final Solution"]
    J --> K["Final Implementation"]
    K --> L["Final Experiment Evaluation"]
```

---

## 4. Evaluation Criteria

Each prompt response will be evaluated using five criteria.

| Evaluation criterion | What it measures |
|---|---|
| Clarity | Whether the response is understandable and unambiguous. |
| Completeness | Whether the requested requirements are covered. |
| Relevance | Whether the response stays focused on the task. |
| Organization | Whether the response is logically structured. |
| Practical usefulness | Whether the response can be applied effectively. |

Each criterion receives a score out of 5.

**Maximum score per prompt: 25**

The final evaluation will compare all five prompt responses.

---

## 5. Important Concepts to Observe

During this experiment, pay attention to:

1. Whether independently generated solutions recommend similar designs.
2. Which design decisions appear consistently across responses.
3. Where the solutions disagree.
4. Whether agreement actually indicates correctness.
5. Whether the selected approach satisfies the original requirements.
6. Whether the final implementation improves upon the initial response.

**Important:** Agreement between AI responses does not guarantee correctness. Every important design decision and implementation must still be evaluated against requirements and verified.

---

## 6. Project Structure

```text
05-self-consistency-prompting/
│
├── README.md
├── prompt-1-direct-prompting.md
├── prompt-2-multiple-solutions.md
├── prompt-3-independent-evaluation.md
├── prompt-4-self-consistency-analysis.md
├── prompt-5-final-solution.md
└── final-experiment-evaluation.md
```

---
| **Iterative Prompting**                                           | **Self-Consistency Prompting**                                                               |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Refines instructions over multiple iterations.                    | Compares multiple independently generated responses.                                         |
| Focuses on improving the prompt.                                  | Focuses on improving confidence in the answer.                                               |
| Uses feedback from previous outputs to refine subsequent prompts. | Uses agreement and differences across multiple outputs to identify the most reliable answer. |


## 7. Completion Checklist

- [ ] Execute Prompt 1 and document the initial solution.
- [ ] Execute Prompt 2 and collect independent solutions.
- [ ] Execute Prompt 3 and evaluate the alternatives.
- [ ] Execute Prompt 4 and analyse consistency.
- [ ] Execute Prompt 5 and generate the final solution.
- [ ] Compare all five prompt responses.
- [ ] Document strengths, weaknesses and evaluation scores.
- [ ] Record actual compilation and testing results, if performed.
