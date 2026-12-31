# Experiment 03: Task Decomposition – Library Management System

## 1. Experiment Overview

**Technique:** Task Decomposition  
**Phase:** Intermediate Prompt Engineering  
**Domain:** AI-Assisted Programming  
**Programming Language:** Java  
**Application:** Library Management System  
**Number of Main Prompts:** 5

## 2. Objective

The objective of this experiment is to understand how a complex programming problem can be divided into smaller, manageable subtasks and solved systematically using AI.

Instead of asking an AI assistant to develop an entire Library Management System in one prompt, I will first analyse the problem, identify its components, define dependencies, and divide the development process into independent subtasks.

Each subtask will have a clearly defined objective, input, expected output, and implementation boundary.

Through this experiment, I aim to understand how task decomposition can improve the clarity, manageability, and reliability of AI-assisted software development.

## 3. Practical Problem

### Library Management System

The task is to develop a Java-based Library Management System that manages books, library members, and book borrowing and returning operations.

The application will initially be developed as a Java console application using core Java and object-oriented programming principles.

### Proposed Application Features

1. **Book Management**
   - Add new books.
   - View available books.
   - Search for books.
   - Update book details.
   - Remove books.

2. **Member Management**
   - Register library members.
   - View registered members.
   - Search for members.
   - Update member details.

3. **Book Issue Management**
   - Issue available books to registered members.
   - Record borrowing information.
   - Prevent issuing unavailable books.

4. **Book Return Management**
   - Return borrowed books.
   - Update book availability.
   - Maintain borrowing and returning records.

5. **Application Validation**
   - Validate user inputs.
   - Handle invalid operations.
   - Prevent duplicate or inconsistent records.

**Scope:** The initial version will use in-memory data storage. Database integration, GUI development, authentication, and advanced library features are outside the initial experiment scope.

## 4. Task Decomposition Strategy

The complete application is divided into seven smaller development tasks.

| Task | Subtask | Expected Result |
|---|---|---|
| 1 | Requirement Analysis | Clearly defined application requirements |
| 2 | Class Identification | Classes, attributes, methods, and responsibilities |
| 3 | Relationship Design | Class relationships and UML diagram |
| 4 | Book Management | Working book-management functionality |
| 5 | Member Management | Working member-management functionality |
| 6 | Issue and Return Management | Book borrowing and returning functionality |
| 7 | Integration and Review | Integrated application and final review |

The seven subtasks are organized into five main prompt stages for documentation and execution.

## 5. Experiment Workflow

The following workflow represents how the application will be decomposed and developed.

```mermaid
flowchart TD
    A["Library Management System"]
    B["Analyse the Complete Problem"]
    C["Identify Major Components"]
    D["Break Components into Subtasks"]
    E["Define Dependencies"]
    F["Execute Individual Subtasks"]
    G["Integrate Implemented Modules"]
    H["Test and Review Application"]
    I["Final Experiment Evaluation"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

### Five Main Prompt Stages

| Prompt | Stage | Main Responsibility |
|---|---|---|
| Prompt 1 | Task Analysis | Understand the complete application problem and identify its major requirements. |
| Prompt 2 | Task Decomposition | Break the application into smaller subtasks, define dependencies, and establish boundaries. |
| Prompt 3 | Subtask Execution | Develop individual components using separate, focused prompts. |
| Prompt 4 | Integration | Combine the developed components into a complete application and resolve integration issues. |
| Prompt 5 | Final Review | Evaluate the integrated application, identify remaining issues, and recommend improvements. |

## 6. Understanding Task Dependencies

Not every subtask can be implemented independently. Some tasks depend on outputs from earlier tasks.

For example:

- Book management requires an agreed definition of a Book.
- Member management requires an agreed definition of a Member.
- Issue management requires both Book and Member information.
- Return management requires borrowing information created during issue operations.
- Final integration requires the completed modules and their agreed interfaces.

The following dependency flow illustrates these relationships:

```mermaid
flowchart TD
    A["Requirements"]
    B["Book Model and Management"]
    C["Member Model and Management"]
    D["Issue Management"]
    E["Return Management"]
    F["Application Integration"]
    G["Final Review"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    B --> F
    C --> F
    D --> F
    E --> F
    F --> G
```

## 7. Evaluation Approach

Each of the five main prompt responses will be evaluated using the same five criteria.

| Criterion | Evaluation Focus |
|---|---|
| Clarity | Are the instructions and expected outputs clear? |
| Completeness | Does the response cover the required task? |
| Relevance | Does the response remain focused on the subtask? |
| Organization | Is the response logically structured? |
| Practical Usefulness | Can the output be used in the next development stage? |

Each criterion will receive a score from 1 to 5.

- Maximum score per prompt: 25.
- Number of prompts: 5.
- Maximum overall score: 125.

The final evaluation will compare the five prompt responses and assess how effectively the decomposition strategy supported the development process.

## 8. Documentation Structure

The experiment will be documented using seven Markdown files.

```text
03-task-decomposition/
│
├── README.md
│
├── prompt-1-task-analysis.md
│
├── prompt-2-task-decomposition.md
│
├── prompt-3-subtask-execution.md
│
├── prompt-4-integration.md
│
├── prompt-5-final-review.md
│
└── final-experiment-evaluation.md
```

### Purpose of Each File

| File | Documentation |
|---|---|
| `README.md` | Experiment overview, objective, workflow, and application description. |
| `prompt-1-task-analysis.md` | Prompt, generated response, observations, strengths, weaknesses, and evaluation of task analysis. |
| `prompt-2-task-decomposition.md` | Prompt, generated response, subtask breakdown, dependencies, and evaluation. |
| `prompt-3-subtask-execution.md` | Prompt, implementation of individual subtasks, generated outputs, and evaluation. |
| `prompt-4-integration.md` | Prompt, integration process, identified integration issues, and evaluation. |
| `prompt-5-final-review.md` | Prompt, final review response, findings, recommendations, and evaluation. |
| `final-experiment-evaluation.md` | Comparison of all prompts, overall scores, learning outcomes, limitations, and conclusion. |

## 9. What I Aim to Learn

By completing this experiment, I aim to understand:

1. How to break a complex programming problem into smaller tasks.
2. How to identify the major components of an application.
3. How to define clear boundaries for individual subtasks.
4. How to identify dependencies between subtasks.
5. How to design focused prompts for individual components.
6. How to integrate outputs generated through separate prompts.
7. How to identify problems caused by incomplete or inconsistent subtask outputs.
8. How to evaluate whether task decomposition improves AI-assisted development.

## 10. Task Decomposition vs. Prompt Chaining

Both techniques help solve complex problems using multiple prompts, but their main focus is different.

| Aspect | Prompt Chaining | Task Decomposition |
|---|---|---|
| Main focus | Connecting prompts through their outputs. | Breaking a complex problem into smaller tasks. |
| Starting point | A sequence of connected prompt stages. | A complex problem that needs to be divided. |
| Main concern | Context and output transfer between prompts. | Task boundaries and dependencies. |
| Organization | Sequential prompt workflow. | Subtasks that may have sequential or independent dependencies. |
| Example | Requirements → Design → Code → Testing. | Books, members, issue management, and return management. |

**Key distinction:** Prompt Chaining focuses on how outputs move between prompts, whereas Task Decomposition focuses on how a complex problem is divided into manageable subtasks.

Both techniques can be used together.


## 11. Conclusion

This experiment explores Task Decomposition as a practical prompt engineering technique for AI-assisted software development.

By dividing the Library Management System into smaller development tasks, I aim to make the problem easier to understand, implement, test, and integrate.

Rather than relying on one large instruction, I will define focused subtasks and design prompts that address each part of the application.

The experiment will help demonstrate how systematic task breakdown, clear dependencies, and focused AI instructions can support the development of a larger software application.
