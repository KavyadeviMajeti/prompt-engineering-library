# Experiment 01: Practical Prompt Writing, Execution and Evaluation

## 1. What Am I Going to Do?

In this experiment, I am going to learn how different prompt instructions influence AI-generated responses through practical testing.

I will select one common task, create three different prompt versions, execute them using ChatGPT, examine their generated responses and evaluate their quality.

Based on the evaluation results, I will identify the weaknesses of the first three prompts and design an improved fourth prompt.

## Practical workflow

<p align="center">
  <img src="images/experiment-01-workflow.png"
       alt="Prompt Engineering Experiment Workflow"
       width="850">
</p>


### Experiment Workflow

```text
Select One Common Task
        |
        v
Create Three Different Prompts
        |
        v
Execute All Three Prompts
        |
        v
Collect Generated Responses
        |
        v
Analyse Strengths and Weaknesses
        |
        v
Evaluate Using Common Criteria
        |
        v
Compare the Evaluation Results
        |
        v
Identify Areas for Improvement
        |
        v
Design Improved Prompt 4
        |
        v
Execute and Evaluate Prompt 4
        |
        v
Compare All Four Prompts
```

### 1.1 One Task, Three Prompts

**Common Task:** Generate an educational explanation of Object-Oriented Programming (OOP) in Java.

**AI Tool:** ChatGPT

**Initial Prompts:** 3

**Purpose:** Understand how different levels of prompt instructions affect the clarity, completeness, relevance, organization and practical usefulness of generated responses.

---

## 2. Prompts Used in the Experiment

The following are reconstructed versions of the first three prompts because their original text was not separately preserved.

### 2.1 Prompt 1 – Basic Prompting

```text
Explain OOP in Java.
```

**Characteristics:**

- Simple instruction.
- No specific role.
- No detailed explanation requirements.
- No specified output structure.
- No explicit exercise requirements.

### 2.2 Prompt 2 – More Detailed Prompting

```text
Explain Object-Oriented Programming in Java.

Cover classes, objects, inheritance, polymorphism,
abstraction and encapsulation.

Use simple language and Java examples.
```

**Characteristics:**

- Specifies the subject clearly.
- Lists important concepts.
- Requests simple language.
- Requires Java examples.
- Does not define a detailed teaching structure.

### 2.3 Prompt 3 – Structured and Contextual Prompting

```text
Act as an experienced Java tutor.

Task:
Teach Object-Oriented Programming in Java
to a beginner.

Requirements:
1. Explain each concept in simple language.
2. Give a real-world analogy.
3. Provide a Java code example.
4. Explain the code line by line.
5. Give two practice questions.

Output:
Organize the explanation using headings.
Avoid unnecessary complexity.
```

**Characteristics:**

- Assigns a role to the AI.
- Defines the teaching task.
- Identifies the target audience.
- Specifies explanation requirements.
- Requests practical examples and exercises.
- Defines output organization.

---

## 3. Generated Responses

### 3.1 Response 1 – Prompt 1

ChatGPT generated a comprehensive explanation of Java OOP.

**Content covered:**

1. Introduction to OOP.
2. Classes and objects.
3. Four pillars of OOP.
4. Encapsulation using BankAccount.
5. Inheritance using Animal and Dog.
6. Polymorphism, including overloading and overriding.
7. Abstraction using abstract classes and interfaces.
8. Java keywords.
9. Real-world banking example.
10. Knowledge assessment quiz.

**Observation:**

The response covered many concepts despite the short prompt. However, the teaching sequence was not sufficiently controlled and some explanations were repetitive.

### 3.2 Response 2 – Prompt 2

ChatGPT generated a beginner-friendly explanation with a more defined topic structure.

**Content covered:**

1. Introduction to OOP.
2. Classes.
3. Objects.
4. Inheritance.
5. Polymorphism.
6. Method overloading and overriding.
7. Abstraction.
8. Encapsulation.
9. Four-pillar comparison.
10. Quick revision and quiz.

**Observation:**

The response was more focused because the prompt explicitly specified the concepts, language and Java examples.

However, constructors and practical exercises were not covered sufficiently.

### 3.3 Response 3 – Prompt 3

ChatGPT generated a structured beginner-level Java OOP tutorial.

**Content covered:**

1. Introduction to OOP.
2. Real-world car analogy.
3. Classes and objects.
4. Object creation and reference variables.
5. Four pillars of OOP.
6. Encapsulation.
7. Abstraction.
8. Inheritance.
9. Polymorphism.
10. Quick revision.
11. Practical programming questions.
12. Recommended learning sequence.

**Observation:**

The response combined explanations, analogies, Java examples, code explanations and exercises.

However, constructors, `this`, static and instance members, interfaces and object relationships were not covered sufficiently.

### 3.4 Response 4 – Prompt 4

ChatGPT generated a structured Java OOP tutorial titled:

**Java OOP Tutorial: Beginner to Intermediate**

Unlike the earlier responses, this response followed an interactive, topic-by-topic teaching approach.

**Content covered in the first response:**

1. A learning roadmap divided into three phases.
2. All 17 requested OOP topics listed in the roadmap.
3. Introduction to Object-Oriented Programming.
4. Definition of OOP.
5. Real-world car analogy.
6. Explanation of state and behavior.
7. Technical explanation of state and behavior.
8. Java implementation using a `Car` class.
9. Step-by-step code explanation.
10. Expected program output.
11. Common mistakes and misconceptions.
12. Three programming exercises.
13. Quick revision table.
14. Three-question knowledge check.
15. Interactive continuation to Topic 2.

**Observation:**

The response followed the requested teaching structure closely.

It explained Topic 1 using a real-world example and Java implementation. It also included practical exercises and a knowledge check.

The response correctly stopped after Topic 1 because Prompt 4 explicitly instructed ChatGPT to teach one topic at a time.

**Minor weakness:**

An unrelated external image attribution/link appeared in the car analogy section. This could be removed to make the response cleaner.

**Response 4 file:** `response-4-prompt-D.md`

Store the complete generated tutorial in this separate file rather than replacing it with only the summary above.

---

## 4. Strengths and Weaknesses of Each Prompt

### 4.1 Prompt 1

**Strengths**

- Very simple and easy to write.
- Allows broad exploration of a subject.
- Generated response covered many OOP concepts.
- Included Java examples and a quiz.

**Weaknesses**

- Does not specify the target audience.
- Does not define the explanation level.
- Does not list required topics.
- Does not request a particular structure.
- Does not explicitly request exercises.

**Improvement:** Specify the concepts, audience, explanation style and output structure.

### 4.2 Prompt 2

**Strengths**

- Clearly specifies the subject.
- Lists major OOP concepts.
- Requests simple language.
- Explicitly requires Java examples.
- Produces a more focused explanation.

**Weaknesses**

- Does not assign a teaching role.
- Does not specify a complete teaching sequence.
- Does not request line-by-line explanations.
- Does not explicitly request real-world analogies.
- Provides limited exercise requirements.

**Improvement:** Add a teaching role, consistent explanation requirements and practical exercises.

### 4.3 Prompt 3

**Strengths**

- Assigns the AI a Java tutor role.
- Identifies beginners as the target audience.
- Requests simple explanations and analogies.
- Requires Java examples.
- Requests line-by-line code explanations.
- Includes practice questions.

**Weaknesses**

- Constructors were not implemented in the tutorial.
- The `this` keyword was not explained.
- Static and instance members were not covered.
- Interfaces were not separately implemented.
- Association, aggregation and composition were omitted.

**Improvement:** Expand topic requirements and introduce a more consistent teaching sequence.

### 4.4 Prompt 4

**Strengths**

- Defines both technical and teaching roles.
- Specifies beginner-to-intermediate learning level.
- Lists all 17 required topics.
- Defines a consistent explanation structure.
- Requests Java implementation and expected output.
- Includes common mistakes and misconceptions.
- Provides beginner and intermediate exercises.
- Uses an interactive one-topic-at-a-time approach.
- Includes hints without immediately revealing exercise solutions.
- Defines the expected final learning outcomes.

**Weaknesses**

- The detailed instructions make the prompt relatively long.
- The first response can only demonstrate the quality of Topic 1, not the complete tutorial.
- Some instructions may produce repetitive sections if not managed carefully.
- The generated response contained an unnecessary external image attribution/link.

**Improvement:** Continue evaluating subsequent topics to determine whether the prompt maintains the same quality throughout the tutorial. Remove unnecessary external visual elements when they do not add value.

---

## 5. Evaluation Criteria

Five common criteria are used to evaluate every response.

Each criterion receives a score between 1 and 5.

### 5.1 Clarity

Measures how easily the intended audience can understand the explanation.

| Score | Description |
|---|---|
| 5 | Excellent – consistently clear and easy to understand. |
| 4 | Good – mostly clear with minor confusing explanations. |
| 3 | Average – understandable, but several explanations need improvement. |
| 2 | Poor – many explanations are confusing. |
| 1 | Very Poor – extremely difficult to understand. |

**Metrics:**

- Simplicity of language.
- Explanation quality.
- Technical understandability.
- Example clarity.
- Absence of ambiguity.

### 5.2 Completeness

Measures whether the response covers the required topics and instructions.

| Score | Description |
|---|---|
| 5 | Excellent – all requirements are covered sufficiently. |
| 4 | Good – almost all requirements are covered. |
| 3 | Average – some important details are missing. |
| 2 | Poor – many required topics are missing. |
| 1 | Very Poor – most required content is missing. |

**Metrics:**

- Topic coverage.
- Instruction coverage.
- Explanation depth.
- Important details.
- Missing information.

### 5.3 Relevance

Measures how closely the response addresses the actual task.

| Score | Description |
|---|---|
| 5 | Excellent – completely focused on the task. |
| 4 | Good – mostly relevant with minor unnecessary information. |
| 3 | Average – some irrelevant content or deviations. |
| 2 | Poor – frequently moves away from the task. |
| 1 | Very Poor – largely unrelated to the task. |

**Metrics:**

- Task alignment.
- Topic focus.
- Instruction alignment.
- Unnecessary information.
- Audience alignment.

### 5.4 Organization

Measures how logically and systematically the information is arranged.

| Score | Description |
|---|---|
| 5 | Excellent – well-structured and logically arranged. |
| 4 | Good – organized with minor structural issues. |
| 3 | Average – basic structure exists, but the sequence could improve. |
| 2 | Poor – confusing structure and weak sequencing. |
| 1 | Very Poor – no meaningful organization. |

**Metrics:**

- Logical sequence.
- Heading structure.
- Content grouping.
- Information flow.
- Readability.

### 5.5 Practical Usefulness

Measures how effectively the response helps the learner apply the information.

| Score | Description |
|---|---|
| 5 | Excellent – highly useful examples and meaningful practical exercises. |
| 4 | Good – useful practical content with minor limitations. |
| 3 | Average – some practical value, but limited application guidance. |
| 2 | Poor – mostly theoretical with little practical guidance. |
| 1 | Very Poor – almost no practical value. |

**Metrics:**

- Practical examples.
- Implementation guidance.
- Code demonstrations.
- Exercises.
- Independent application.

### 5.6 Evaluation Weightage

| Criterion | Maximum Marks | Weightage |
|---|---:|---:|
| Clarity | 5 | 20% |
| Completeness | 5 | 20% |
| Relevance | 5 | 20% |
| Organization | 5 | 20% |
| Practical Usefulness | 5 | 20% |
| **Total** | **25** | **100%** |

### 5.7 Final Score Calculation

```text
Total Score =
Clarity +
Completeness +
Relevance +
Organization +
Practical Usefulness
```

Maximum score:

```text
5 + 5 + 5 + 5 + 5 = 25
```

Percentage:

```text
Percentage = (Total Score / 25) * 100
```

Example:

```text
Clarity              = 5
Completeness         = 4
Relevance            = 5
Organization         = 4
Practical Usefulness = 5

Total = 23/25

Percentage = (23/25) * 100
           = 92%
```

### 5.8 Overall Evaluation Interpretation

| Percentage | Interpretation |
|---|---|
| 90–100% | Excellent |
| 75–89% | Good |
| 60–74% | Satisfactory |
| 40–59% | Needs Improvement |
| Below 40% | Poor |

**Note:** This is a manual evaluation framework. Scores represent the evaluator's judgment based on the defined criteria, not an automated benchmark.

---

## 6. Comparative Evaluation of All Four Responses

The first three scores were preliminary manual evaluations. Prompt 4 was evaluated using its actual generated Topic 1 response.

| Evaluation Criteria | Prompt 1 | Prompt 2 | Prompt 3 | Prompt 4 |
|---|---:|---:|---:|---:|
| Clarity | 4 | 5 | 5 | 5 |
| Completeness | 5 | 4 | 4 | 5 |
| Relevance | 4 | 5 | 5 | 4 |
| Organization | 4 | 5 | 5 | 4 |
| Practical Usefulness | 4 | 4 | 5 | 5 |
| **Total Score** | **21/25** | **23/25** | **24/25** | **23/25** |
| **Percentage** | **84%** | **92%** | **96%** | **92%** |

### 6.1 Interpretation of Results

**Prompt 1 – 84%**

The generated response covered a broad range of concepts, but the prompt did not specify the desired teaching structure or practical requirements.

**Prompt 2 – 92%**

The response was more focused and beginner-friendly because the prompt specified the required concepts and requested simple explanations with Java examples.

**Prompt 3 – 96%**

The response achieved the highest preliminary score because it included a teaching role, clear task requirements, analogies, Java examples and exercises.

**Prompt 4 – 92%**

The response followed the detailed teaching instructions and provided a strong first lesson. It included a learning roadmap, a practical Java example, exercises and a knowledge check.

However, its actual output contained a minor presentation issue, and the evaluation covers only the first topic because the prompt requires sequential teaching.

### 6.2 Overall Findings

| Observation | Finding |
|---|---|
| Broad topic coverage | Response 1 |
| Beginner-friendly explanations | Responses 2, 3 and 4 |
| Logical learning progression | Responses 3 and 4 |
| Practical exercises | Responses 3 and 4 |
| Detailed teaching instructions | Prompt 4 |
| Highest preliminary score | Prompt 3 |
| Prompt 4 score | 92% |

**Important limitation:** These results are exploratory manual evaluations. The prompts differ in multiple ways, and Prompt 4 has only been tested on its first topic. Its score should not be interpreted as a measurement of the quality of all 17 topics.

---

## 7. Step-by-Step Guide to Creating Prompt 4

### Objective

Create an improved prompt that generates a structured, beginner-to-intermediate Java OOP tutorial.

Instead of asking the AI to explain all OOP concepts randomly, I want to control:

- What the AI should teach.
- Who the explanation is for.
- How each concept should be explained.
- What practical examples should be included.
- How exercises should be presented.
- How the AI should deliver the lessons.

### Step 1: Define the Main Objective

First, identify exactly what I want to achieve.

**Problem with the earlier prompts:**

The earlier prompts requested an explanation of Java OOP, but they did not fully define the expected learning outcome.

**Improvement:**

Specify that the AI should teach Java OOP from beginner to intermediate level and help me understand and implement the concepts independently.

**Prompt component:**

```text
TASK:

Teach me Object-Oriented Programming (OOP) in Java
from beginner to intermediate level.

Assume that I understand basic Java syntax but have
limited knowledge of object-oriented programming.

Help me develop a strong conceptual understanding
and the ability to implement OOP concepts independently.
```

**Why this improvement?**

It gives the AI a clear objective and identifies the learner's current knowledge level.

### Step 2: Assign a Specific Role to the AI

Next, define the role the AI should perform.

**Problem with the earlier prompts:**

The earlier prompts did not explicitly specify the teaching role or expertise expected from the AI.

**Improvement:**

Assign the AI the role of an experienced Java developer and professional programming instructor.

**Prompt component:**

```text
Act as an experienced Java developer and professional
programming instructor.
```

**Why this improvement?**

It establishes the perspective from which the AI should explain the concepts.

### Step 3: Define the Target Audience

The AI needs to understand my current knowledge level.

**Improvement:**

Specify that I understand basic Java syntax but have limited knowledge of OOP.

**Prompt component:**

```text
Assume that I understand basic Java syntax but have
limited knowledge of object-oriented programming.
```

**Why this improvement?**

It helps the AI avoid explanations that are either too basic or unnecessarily advanced.

### Step 4: Specify All Required Topics

A general request may cause the AI to skip important concepts.

To avoid this, prepare a complete list of topics in a logical learning order.

**Prompt component:**

```text
1. TOPICS TO COVER

Explain the following topics in a logical order:

1. Introduction to Object-Oriented Programming
2. Classes and Objects
3. Constructors
4. this Keyword
5. Static and Instance Members
6. Access Modifiers
7. Encapsulation
8. Inheritance
9. Method Overloading
10. Method Overriding
11. Polymorphism
12. Abstraction
13. Abstract Classes
14. Interfaces
15. Association
16. Aggregation
17. Composition

Do not skip any listed topic.
```

**Why this improvement?**

It defines the complete learning scope and gives the AI a clear sequence to follow.

### Step 5: Define How Each Topic Should Be Explained

Simply listing topics does not guarantee a useful explanation.

I need every topic to follow a consistent explanation pattern.

**Prompt component:**

```text
2. EXPLANATION REQUIREMENTS

For every topic:

1. Start with a clear and simple definition.
2. Explain the concept in beginner-friendly language.
3. Provide a relevant real-world analogy.
4. Explain how the concept works technically in Java.
5. Provide a practical Java code example.
6. Explain the important parts of the code step by step.
7. Show the expected program output.
8. Explain the important observations from the example.
9. Mention common mistakes and misconceptions.

Use simple examples before introducing more
complex implementations.
```

**Why this improvement?**

It ensures that the explanation includes both conceptual understanding and practical implementation.

### Step 6: Include Practical Programming Exercises

Understanding an explanation is not the same as being able to write code independently.

Therefore, include exercises after each major concept.

**Prompt component:**

```text
3. PRACTICAL PROGRAMMING EXERCISES

After explaining each major concept:

- Provide two beginner-level exercises.
- Provide one intermediate-level exercise.
- Include hints to help solve the exercises.
- Do not immediately reveal the complete solutions.
- Include practical scenarios wherever possible.
```

**Why this improvement?**

It encourages active learning and independent problem-solving instead of passive reading.

### Step 7: Define the Output Structure

Without a defined structure, the AI may present information inconsistently.

**Prompt component:**

```text
4. OUTPUT STRUCTURE

Organize each topic using the following structure:

1. Topic Introduction
2. Definition
3. Real-World Analogy
4. Technical Explanation
5. Java Code Implementation
6. Step-by-Step Code Explanation
7. Expected Output
8. Common Mistakes
9. Practice Exercises
10. Quick Revision
```

**Why this improvement?**

It makes every lesson predictable, organized and easier to revise.

### Step 8: Add Additional Instructions and Constraints

Now specify the quality requirements that the AI should follow.

**Prompt component:**

```text
5. ADDITIONAL INSTRUCTIONS

- Use simple and precise language.
- Use valid and readable Java syntax.
- Avoid unnecessary repetition.
- Maintain a logical learning progression from beginner
  to intermediate.
- Explain prerequisites before introducing dependent concepts.
- Clearly distinguish abstract classes from interfaces.
- Explain the differences between related concepts with examples.
- Do not introduce advanced concepts unnecessarily.
- Keep explanations focused on Java OOP.
- Do not provide exercise solutions unless I request them.
```

**Why this improvement?**

These instructions reduce unnecessary complexity and help maintain consistency throughout the tutorial.

### Step 9: Define the Teaching Approach

One major improvement is to control how the AI delivers the tutorial.

Instead of generating all 17 topics in one long response, I want to learn one topic at a time.

**Prompt component:**

```text
6. TEACHING APPROACH

Teach one topic at a time instead of presenting the
entire tutorial in a single response.

After completing each topic, ask whether I am ready
to continue to the next topic.

If I have doubts, clarify them using simple explanations
and examples before proceeding.
```

**Why this improvement?**

It creates an interactive learning process and prevents the AI from overwhelming the learner with too much information at once.

### Step 10: Define the Final Learning Outcome

Finally, specify what I should be able to accomplish after completing the tutorial.

**Prompt component:**

```text
FINAL GOAL

By the end of the tutorial, I should be able to:

- Understand the fundamental principles of OOP.
- Explain all four pillars of OOP.
- Write Java programs using classes and objects.
- Apply constructors, inheritance, polymorphism and abstraction.
- Understand interfaces and object relationships.
- Identify and avoid common OOP mistakes.
- Solve practical Java OOP programming problems independently.
```

**Why this improvement?**

It gives the AI a clear picture of the expected learning outcome and keeps the tutorial focused on practical skills.

### Step 11: Combine All Components into the Final Prompt

After designing each section independently, combine them into one complete prompt.

Review the final prompt for:

- Clear instructions.
- Missing requirements.
- Conflicting instructions.
- Repeated instructions.
- Logical topic order.
- Specific output expectations.

The resulting prompt is Prompt 4.

### Step 12: Execute and Evaluate Prompt 4

1. Open a new ChatGPT conversation to reduce the influence of previous prompt instructions.
2. Copy the complete Prompt 4.
3. Submit it to ChatGPT.
4. Save the generated response as `response-4-prompt-D.md`.
5. Check whether the response follows the requested structure.
6. Evaluate it using the same five criteria used for Prompts 1, 2 and 3.
7. Record the strengths, weaknesses and final score.

**Evaluation result:**

| Criterion | Score |
|---|---:|
| Clarity | 5/5 |
| Completeness | 5/5 |
| Relevance | 4/5 |
| Organization | 4/5 |
| Practical Usefulness | 5/5 |
| **Total** | **23/25** |
| **Percentage** | **92%** |

**Observation:** Prompt 4 produced a structured and practical first lesson. However, its score was lower than Prompt 3's score of 96%. This demonstrates that adding more instructions does not automatically guarantee a better response.

### 7.1 Final Learning from Prompt 4 Design

Through this experiment, I learned how to construct a detailed prompt by combining multiple components:

1. Objective definition.
2. Role assignment.
3. Audience identification.
4. Task decomposition.
5. Explicit requirements.
6. Output formatting.
7. Constraints and instructions.
8. Interactive teaching approach.
9. Expected learning outcomes.

Rather than writing a long prompt randomly, I designed each component to solve a specific limitation observed in the earlier prompts.

---

## 8. Final Prompt 4 – Improved Java OOP Teaching Prompt

```text
Act as an experienced Java developer and professional
programming instructor.

TASK:

Teach me Object-Oriented Programming (OOP) in Java
from beginner to intermediate level.

Assume that I understand basic Java syntax but have
limited knowledge of object-oriented programming.

Help me develop a strong conceptual understanding
and the ability to implement OOP concepts independently.

1. TOPICS TO COVER

Explain the following topics in a logical order:

1. Introduction to Object-Oriented Programming
2. Classes and Objects
3. Constructors
4. this Keyword
5. Static and Instance Members
6. Access Modifiers
7. Encapsulation
8. Inheritance
9. Method Overloading
10. Method Overriding
11. Polymorphism
12. Abstraction
13. Abstract Classes
14. Interfaces
15. Association
16. Aggregation
17. Composition

Do not skip any listed topic.

2. EXPLANATION REQUIREMENTS

For every topic:

1. Start with a clear and simple definition.
2. Explain the concept in beginner-friendly language.
3. Provide a relevant real-world analogy.
4. Explain how the concept works technically in Java.
5. Provide a practical Java code example.
6. Explain the important parts of the code step by step.
7. Show the expected program output.
8. Explain the important observations from the example.
9. Mention common mistakes and misconceptions.

Use simple examples before introducing more
complex implementations.

3. PRACTICAL PROGRAMMING EXERCISES

After explaining each major concept:

- Provide two beginner-level exercises.
- Provide one intermediate-level exercise.
- Include hints to help solve the exercises.
- Do not immediately reveal the complete solutions.
- Include practical scenarios wherever possible.

4. OUTPUT STRUCTURE

Organize each topic using the following structure:

1. Topic Introduction
2. Definition
3. Real-World Analogy
4. Technical Explanation
5. Java Code Implementation
6. Step-by-Step Code Explanation
7. Expected Output
8. Common Mistakes
9. Practice Exercises
10. Quick Revision

5. ADDITIONAL INSTRUCTIONS

- Use simple and precise language.
- Use valid and readable Java syntax.
- Avoid unnecessary repetition.
- Maintain a logical learning progression from beginner
  to intermediate.
- Explain prerequisites before introducing dependent concepts.
- Clearly distinguish abstract classes from interfaces.
- Explain the differences between related concepts with examples.
- Do not introduce advanced concepts unnecessarily.
- Keep explanations focused on Java OOP.
- Do not provide exercise solutions unless I request them.

6. TEACHING APPROACH

Teach one topic at a time instead of presenting the
entire tutorial in a single response.

After completing each topic, ask whether I am ready
to continue to the next topic.

If I have doubts, clarify them using simple explanations
and examples before proceeding.

FINAL GOAL

By the end of the tutorial, I should be able to:

- Understand the fundamental principles of OOP.
- Explain all four pillars of OOP.
- Write Java programs using classes and objects.
- Apply constructors, inheritance, polymorphism and abstraction.
- Understand interfaces and object relationships.
- Identify and avoid common OOP mistakes.
- Solve practical Java OOP programming problems independently.
```

---

## 9. Actual Evaluation of Prompt 4

The following evaluation is based on the actual generated response for Topic 1, not on an assumption that all 17 topics have already been completed.

### 9.1 Clarity – 5/5

**Evidence:**

- Uses simple language.
- Defines OOP using an understandable explanation.
- Explains state and behavior.
- Uses a car analogy.
- Explains the Java code step by step.

**Reason:** The generated Topic 1 tutorial is understandable and suitable for a beginner.

### 9.2 Completeness – 5/5

**Evidence:**

- Lists all 17 topics in the learning roadmap.
- Covers all requested Topic 1 sections.
- Includes Java implementation and expected output.
- Includes common mistakes, exercises and a knowledge check.

**Reason:** Topic 1 is covered according to the requested format, and the remaining topics are included in the roadmap.

**Scope note:** The remaining 16 topics are scheduled for subsequent responses, as instructed. They are not considered missing from the first lesson.

### 9.3 Relevance – 4/5

**Evidence:**

- Focuses on Java OOP.
- Uses examples relevant to the subject.
- Follows the beginner learning level.
- Includes an unnecessary external image attribution/link.

**Reason:** The response is highly relevant overall, with a minor irrelevant presentation element.

### 9.4 Organization – 4/5

**Evidence:**

- Provides a three-phase roadmap.
- Follows the requested ten-section teaching structure.
- Presents code and explanations in sequence.
- Ends with revision and a knowledge check.
- Includes an external image element that interrupts the otherwise clean flow.

**Reason:** The structure is strong, but minor presentation improvements are possible.

### 9.5 Practical Usefulness – 5/5

**Evidence:**

- Provides a Java `Car` implementation.
- Explains the code step by step.
- Shows expected output.
- Includes three programming exercises.
- Includes a three-question knowledge check.

**Reason:** The response provides several ways to understand and practise the concept independently.

### 9.6 Final Prompt 4 Score

| Evaluation Criterion | Maximum Marks | Obtained Marks |
|---|---:|---:|
| Clarity | 5 | 5 |
| Completeness | 5 | 5 |
| Relevance | 5 | 4 |
| Organization | 5 | 4 |
| Practical Usefulness | 5 | 5 |
| **Total** | **25** | **23** |

```text
Percentage = (23 / 25) * 100
           = 92%
```

**Final Result: 23/25 – 92% (Excellent)**

---

## 10. Final Comparative Analysis

After evaluating all four responses, consider the following findings:

1. Prompt 1 demonstrates that a short instruction can produce a broad response, but offers less control over the output.
2. Prompt 2 demonstrates how specifying the required concepts improves focus.
3. Prompt 3 demonstrates the value of assigning a role and defining the explanation requirements.
4. Prompt 4 combines these improvements with a detailed topic list, consistent teaching structure and interactive learning approach.
5. Prompt 4 still needs further testing across the remaining topics to establish whether its quality is consistent.

### 10.1 Remaining Questions for Further Testing

- Does Prompt 4 maintain the same explanation quality in Topic 2?
- Does it correctly implement constructors and object references?
- Does it provide meaningful exercises for each topic?
- Does it avoid unnecessary repetition throughout the tutorial?
- Can the prompt be shortened without reducing response quality?

These questions can be investigated through subsequent topic-level evaluations.

---

## 12. Key Learning Outcomes

Through this experiment, I learned how to:

- Design prompts with different levels of detail.
- Specify an AI role and task requirements.
- Define the target audience.
- Control the expected output structure.
- Execute prompts using an AI tool.
- Analyse generated responses.
- Identify prompt and response weaknesses.
- Establish evaluation criteria.
- Perform manual response evaluation.
- Calculate and compare evaluation scores.
- Improve prompts through iterative refinement.

**Final takeaway:**

Prompt engineering is not just about writing instructions. It involves designing prompts, testing their outputs, evaluating response quality, identifying weaknesses and refining instructions to achieve better results.
