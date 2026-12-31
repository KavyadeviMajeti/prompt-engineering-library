# Experiment 01 – Requirement Analysis

## 1. Objective

To analyse the requirements of a Java-based **Student Performance Analyzer** application using prompt engineering.

The objective is to identify the application's functional requirements, input requirements, processing requirements, output requirements, validation rules, business rules, possible edge cases, and missing requirements before implementation.

---

## 2. Prompt Given

```text
Act as an experienced Java software developer and business analyst.

I want to develop a Java-based Student Performance Analyzer.

The application should:

- Accept a student's name.
- Accept marks in five subjects.
- Calculate total marks and average marks.
- Assign a grade based on the average.
- Display a student performance report.
- Validate that each subject's marks are between 0 and 100.
- Handle invalid inputs appropriately.

Your task is to analyse these requirements.

Provide:

1. Functional requirements.
2. Input requirements.
3. Processing requirements.
4. Output requirements.
5. Validation rules.
6. Business rules for grade calculation.
7. Possible edge cases.
8. Any missing requirements that should be clarified before implementation.

Do not generate Java code.

Present the analysis in a clear, structured format.
```

---

## 3. Response Obtained

# Student Performance Analyzer – Requirement Analysis

### 1. Project Overview

**Project Name:** Student Performance Analyzer

**Application Type:** Java-based Console Application

**Objective:** Develop an application that accepts a student's name and marks in five subjects, calculates their academic performance, assigns a grade, and generates a performance report.

The application should ensure that invalid inputs are handled appropriately and that calculations follow clearly defined business rules.

### 2. Functional Requirements

Functional requirements describe what the application must do.

| ID | Functional Requirement | Description |
|---|---|---|
| FR-01 | Accept Student Name | Allow the user to enter a student's name. |
| FR-02 | Accept Subject Marks | Accept marks for five subjects. |
| FR-03 | Calculate Total | Calculate the sum of all five subject marks. |
| FR-04 | Calculate Average | Calculate the average marks across five subjects. |
| FR-05 | Assign Grade | Assign a grade based on the calculated average. |
| FR-06 | Generate Report | Display the student's complete performance report. |
| FR-07 | Validate Inputs | Check whether entered values satisfy validation rules. |
| FR-08 | Handle Invalid Inputs | Display appropriate error messages when invalid data is entered. |

### 3. Input Requirements

| Input | Data Type | Description | Example |
|---|---|---|---|
| Student Name | String | Student's full name | Rahul Sharma |
| Subject 1 Marks | Integer | Marks obtained in subject 1 | 85 |
| Subject 2 Marks | Integer | Marks obtained in subject 2 | 90 |
| Subject 3 Marks | Integer | Marks obtained in subject 3 | 78 |
| Subject 4 Marks | Integer | Marks obtained in subject 4 | 88 |
| Subject 5 Marks | Integer | Marks obtained in subject 5 | 95 |

**Input considerations:**

- Student name should not be empty.
- Marks should be numeric values.
- Marks should be within the permitted range.
- All five subjects must have marks entered.
- Decimal marks should be accepted only if the requirements permit them.

### 4. Processing Requirements

**Step 1: Calculate Total Marks**

Formula:

Total = M1 + M2 + M3 + M4 + M5

Example:

Total = 85 + 90 + 78 + 88 + 95 = 436

Maximum possible total = 500.

**Step 2: Calculate Average Marks**

Formula:

Average = Total / 5

Example:

Average = 436 / 5 = 87.2

**Step 3: Assign Grade**

Compare the calculated average with predefined grade ranges.

The exact grading criteria should be confirmed before implementation.

**Step 4: Generate Performance Report**

Combine the student's information, individual marks, calculated total, average, and assigned grade into a report.

### 5. Output Requirements

The application should display a structured performance report.

**Sample Output:**

```text
====================================
       STUDENT PERFORMANCE REPORT
====================================

Student Name : Rahul Sharma

Subject Marks:
------------------------------------
Subject 1    : 85
Subject 2    : 90
Subject 3    : 78
Subject 4    : 88
Subject 5    : 95

------------------------------------
Total Marks  : 436 / 500
Average      : 87.20
Grade        : A

====================================
       PERFORMANCE SUMMARY
====================================
Result       : Pass
Performance  : Excellent

====================================
```

### 6. Validation Rules

| ID | Validation Rule | Invalid Scenario | Expected Behavior |
|---|---|---|---|
| VR-01 | Name cannot be empty. | Empty name | Display an error. |
| VR-02 | Name cannot contain only spaces. | `"   "` | Display an error. |
| VR-03 | Marks must be numeric. | `"ABC"` | Ask for valid marks again. |
| VR-04 | Marks cannot be negative. | `-10` | Reject the value. |
| VR-05 | Marks cannot exceed 100. | `105` | Reject the value. |
| VR-06 | All five subject marks are mandatory. | Missing subject marks | Request the missing input. |
| VR-07 | Marks must be whole numbers. | `85.5` | Reject if integer marks are required. |

Validation should happen before performing calculations.

### 7. Business Rules for Grade Calculation

Since the original requirements do not specify grading criteria, the following grading system is proposed.

| Average Marks | Grade | Performance |
|---|---|---|
| 90–100 | A+ | Outstanding |
| 80–89.99 | A | Excellent |
| 70–79.99 | B | Very Good |
| 60–69.99 | C | Good |
| 50–59.99 | D | Average |
| Below 50 | F | Needs Improvement |

**Business rules:**

1. Grade must be assigned using the calculated average.
2. The average must be calculated using all five subjects.
3. A student scoring exactly 90 should receive A+.
4. A student scoring exactly 80 should receive A.
5. A student scoring exactly 50 should receive D.
6. The grade should be calculated only after successful validation of all marks.
7. The application should use consistent rounding rules when displaying averages.

The proposed system assumes that the overall average determines the grade. It does not yet include individual subject pass requirements.

### 8. Possible Edge Cases

| Scenario | Example | Expected Behavior |
|---|---|---|
| Empty student name | `""` | Reject input. |
| Whitespace-only name | `"   "` | Reject input. |
| Negative marks | `-5` | Reject input. |
| Marks above maximum | `120` | Reject input. |
| Zero marks | `0` | Accept as valid. |
| Full marks | `100` | Accept as valid. |
| All subjects have zero | `0,0,0,0,0` | Total 0, average 0, grade F. |
| All subjects have full marks | `100,100,100,100,100` | Total 500, average 100, grade A+. |
| Non-numeric marks | `"Hello"` | Display error and request input again. |
| Decimal marks | `85.5` | Accept or reject according to the selected marks format. |
| Very long student name | Extremely long input | Apply a defined name-length restriction if required. |
| Input interrupted | End-of-file or unavailable input | Exit gracefully with an appropriate message. |

### 9. Missing Requirements to Clarify Before Implementation

**A. Student Information**

- Should the application accept only the student's name?
- Should it also accept a student ID, roll number, or department?
- What is the maximum permitted name length?

**B. Subject Information**

- Should subjects have predefined names?
- Should the user enter subject names?
- Should marks be integers or decimals?

**C. Grading System**

- Should the proposed grading scale be used?
- Should grades be based on average marks or individual subject marks?
- Should a student fail if they score below 35 in any individual subject, even if their overall average is high?

**D. Input Handling**

- Should invalid input terminate the application or allow the user to retry?
- Should the user be allowed to restart the entire process?
- Should the application support multiple students in one execution?

**E. Output and Reporting**

- Should the report be displayed only in the console?
- Should the application save reports to a text file?
- Should it display pass/fail status separately from the grade?
- Should the average display two decimal places?

**F. Technical Requirements**

- Should the application use Java console input (`Scanner`)?
- Should the application follow an object-oriented design?
- Should student data be stored in an `ArrayList`?
- Should the application use separate classes for Student, GradeCalculator, and ReportGenerator?

### 10. Proposed Application Workflow

1. Start Application.
2. Accept Student Name.
3. Accept Marks in Five Subjects.
4. Validate All Inputs.
5. If inputs are invalid, display an error and request input again.
6. If inputs are valid, calculate total and average.
7. Assign Grade.
8. Generate Performance Report.
9. End Application.

### 11. Final Requirement Summary

| Category | Main Responsibility |
|---|---|
| Input | Collect student name and five marks |
| Processing | Calculate total and average |
| Business Logic | Determine grade and pass/fail status |
| Validation | Ensure inputs are valid |
| Error Handling | Handle incorrect input gracefully |
| Output | Generate a performance report |

### 12. Clarifications Before Development

The following five decisions were recommended for confirmation:

1. **Grading System:** Use the proposed A+ to F grading system or provide custom criteria.
2. **Subjects:** Use five predefined subjects or allow users to enter subject names.
3. **Marks Format:** Accept integers only or allow decimal marks.
4. **Invalid Input Handling:** Display an error and retry or terminate.
5. **Multiple Students:** Support one student or multiple students per execution.

**Recommendation:** Treat this as a small but complete OOP learning project. First finalize the requirements, then design the classes and their responsibilities, and only after that start implementing Java code.

---

## 4. Conclusion

Prompt 1 helped transform the initial project idea into a structured requirement specification. It identified the application's core functionalities, validation rules, business logic, edge cases, and missing requirements.

This analysis provides a clear foundation for the next stage of development: **Requirement Clarification and Object-Oriented Design.**
