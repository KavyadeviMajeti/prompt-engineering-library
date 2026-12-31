
# Experiment 03 – Prompt Chaining

# Prompt 1 – Task Analysis

## Project: Java-Based Library Management System

---

## 1. Objective

The objective of this prompt is to analyse the complete requirements of the Library Management System before dividing the application into smaller tasks or proceeding with object-oriented design and Java implementation.

The AI is expected to identify application objectives, functional requirements, inputs, outputs, business rules, validation requirements, edge cases, and missing requirements.

## 2. Prompt Given

Act as an experienced Java software developer and business analyst.

I want to develop a Java-based Library Management System as a console application.

The application should manage books, library members, and book borrowing and returning operations.

### Initial Application Requirements

### 1. Book Management

- Add new books.
- View all registered books.
- Search for books using their ID or title.
- Update book details.
- Remove books.

### 2. Member Management

- Register new library members.
- View all registered members.
- Search for members using their ID or name.
- Update member details.

### 3. Book Issue Management

- Issue available books to registered members.
- Maintain borrowing information.
- Prevent issuing books that are unavailable.
- Prevent issuing books to unregistered members.

### 4. Book Return Management

- Allow members to return borrowed books.
- Update the availability of returned books.
- Maintain borrowing and returning records.
- Prevent invalid return operations.

### 5. General Requirements

- Develop the application using core Java.
- Use object-oriented programming principles.
- Implement it as a console-based application.
- Use in-memory collections for storing information.
- Validate user inputs.
- Handle invalid operations appropriately.

### Your Tasks

Analyse the complete application requirements and provide the following:

1. Application Overview
2. Functional Requirements
3. Input Requirements
4. Output Requirements
5. Business Rules
6. Validation Requirements
7. Edge Cases
8. Missing Requirements and Clarifications

For each unclear requirement, explain why it matters and suggest a reasonable default.

### Constraints

- Do not generate Java code.
- Do not identify or design Java classes yet.
- Do not divide the application into development subtasks.
- Do not introduce database connectivity or GUI development.
- Keep the analysis suitable for a beginner-to-intermediate Java developer.

Present the result in a clear, structured format.

---

## 3. Response Obtained

# Experiment – Requirement Analysis

## Java-Based Library Management System

## 1. Application Overview

The **Library Management System** is a Java-based console application designed to manage the daily activities of a library.

The application helps librarians manage books, register library members, issue books to members, and process book returns.

Instead of maintaining these records manually, the system provides a centralized console-based solution using Java and in-memory collections.

### Main Objectives

- Maintain information about books available in the library.
- Register and manage library members.
- Allow registered members to borrow available books.
- Track issued and returned books.
- Prevent invalid borrowing and returning operations.
- Maintain accurate book availability information.

### Expected Functionality

The application should provide a menu-driven interface through which users can select different operations.

For example:

```
========== LIBRARY MANAGEMENT SYSTEM ==========

1. Book Management
2. Member Management
3. Issue Book
4. Return Book
5. View Borrowing Records
6. Exit

Enter your choice:
```

The system should process the selected operation, validate the provided information, perform the required action, and display an appropriate result.

## 2. Functional Requirements

Functional requirements describe the operations and services that the application must provide.

Each requirement is assigned a unique ID for easy identification.

### 2.1 Book Management Requirements

| Requirement ID | Functional Requirement                                         |
| -------------- | -------------------------------------------------------------- |
| FR-B01         | The system shall allow users to add new books.                 |
| FR-B02         | The system shall display all registered books.                 |
| FR-B03         | The system shall search for books using their unique book ID.  |
| FR-B04         | The system shall search for books using their title.           |
| FR-B05         | The system shall allow users to update existing book details.  |
| FR-B06         | The system shall allow users to remove registered books.       |
| FR-B07         | The system shall display the availability status of each book. |

**Expected book information:**

- Book ID
- Book title
- Author name
- ISBN
- Publication year
- Availability status

### 2.2 Member Management Requirements

| Requirement ID | Functional Requirement                                            |
| -------------- | ----------------------------------------------------------------- |
| FR-M01         | The system shall allow users to register new library members.     |
| FR-M02         | The system shall display all registered members.                  |
| FR-M03         | The system shall search for members using their unique member ID. |
| FR-M04         | The system shall search for members using their name.             |
| FR-M05         | The system shall allow users to update existing member details.   |
| FR-M06         | The system shall display the details of a selected member.        |

**Expected member information:**

- Member ID
- Member name
- Email address
- Phone number
- Registration date

### 2.3 Book Issue Management Requirements

| Requirement ID | Functional Requirement                                                         |
| -------------- | ------------------------------------------------------------------------------ |
| FR-I01         | The system shall allow registered members to borrow available books.           |
| FR-I02         | The system shall verify whether the requested book exists.                     |
| FR-I03         | The system shall verify whether the member is registered.                      |
| FR-I04         | The system shall prevent issuing books that are already borrowed.              |
| FR-I05         | The system shall maintain borrowing information.                               |
| FR-I06         | The system shall update the book availability status after successful issuing. |
| FR-I07         | The system shall display an appropriate confirmation after issuing a book.     |

**Expected borrowing information:**

- Issue ID
- Book ID
- Member ID
- Issue date
- Due date
- Return status

### 2.4 Book Return Management Requirements

| Requirement ID | Functional Requirement                                                   |
| -------------- | ------------------------------------------------------------------------ |
| FR-R01         | The system shall allow members to return previously issued books.        |
| FR-R02         | The system shall verify whether the book has an active borrowing record. |
| FR-R03         | The system shall prevent returning books that have not been issued.      |
| FR-R04         | The system shall update the borrowing record after a successful return.  |
| FR-R05         | The system shall update the book availability status after returning.    |
| FR-R06         | The system shall record the actual return date.                          |
| FR-R07         | The system shall display a return confirmation.                          |

## 3. Input Requirements

Input requirements identify the information users must provide to perform different operations.

### 3.1 Book Management Inputs

| Operation       | Required Inputs                                |
| --------------- | ---------------------------------------------- |
| Add Book        | Book ID, title, author, ISBN, publication year |
| View Books      | No input required                              |
| Search by ID    | Book ID                                        |
| Search by Title | Book title or search keyword                   |
| Update Book     | Book ID and updated information                |
| Remove Book     | Book ID                                        |

### 3.2 Member Management Inputs

| Operation       | Required Inputs                      |
| --------------- | ------------------------------------ |
| Register Member | Member ID, name, email, phone number |
| View Members    | No input required                    |
| Search by ID    | Member ID                            |
| Search by Name  | Member name or search keyword        |
| Update Member   | Member ID and updated information    |

### 3.3 Book Issue Inputs

| Input      | Description                                          |
| ---------- | ---------------------------------------------------- |
| Book ID    | Identifies the book that needs to be borrowed.       |
| Member ID  | Identifies the registered member borrowing the book. |
| Issue Date | Date on which the book is issued.                    |

### 3.4 Book Return Inputs

| Input       | Description                               |
| ----------- | ----------------------------------------- |
| Book ID     | Identifies the book being returned.       |
| Member ID   | Identifies the member returning the book. |
| Return Date | Date on which the book is returned.       |

## 4. Output Requirements

Output requirements describe the information displayed to users after performing an operation.

### 4.1 Book Management Outputs

| Operation   | Expected Output                                        |
| ----------- | ------------------------------------------------------ |
| Add Book    | Confirmation message and registered book details.      |
| View Books  | List of all registered books with availability status. |
| Search Book | Matching book details or book-not-found message.       |
| Update Book | Updated book information and confirmation.             |
| Remove Book | Confirmation message or appropriate failure message.   |

Example:

```
Book Added Successfully!

Book ID: B101
Title: Effective Java
Author: Joshua Bloch
ISBN: 9780134685991
Status: Available
```

### 4.2 Member Management Outputs

| Operation       | Expected Output                                   |
| --------------- | ------------------------------------------------- |
| Register Member | Registration confirmation and member details.     |
| View Members    | List of all registered members.                   |
| Search Member   | Matching member information or not-found message. |
| Update Member   | Updated member information and confirmation.      |

### 4.3 Book Issue Outputs

On successful book issuing:

```
Book Issued Successfully!

Issue ID: I101
Book ID: B101
Member ID: M101
Issue Date: 31-12-2026
Due Date: 14-01-2027
Status: Issued
```

On unsuccessful issuing:

```
Book Issue Failed!

Reason: The requested book is currently unavailable.
```

### 4.4 Book Return Outputs

On successful return:

```
Book Returned Successfully!

Book ID: B101
Member ID: M101
Return Date: 10-01-2027
Status: Returned
Book Availability: Available
```

On unsuccessful return:

```
Book Return Failed!

Reason: No active borrowing record found.
```

## 5. Business Rules

Business rules define the conditions and restrictions that govern how the application operates.

### 5.1 Book Management Rules

| Rule ID | Business Rule                                                     |
| ------- | ----------------------------------------------------------------- |
| BR-B01  | Every book must have a unique book ID.                            |
| BR-B02  | A book must have a valid title and author name.                   |
| BR-B03  | Duplicate book IDs are not allowed.                               |
| BR-B04  | A book cannot be removed while it has an active borrowing record. |
| BR-B05  | Only registered books can be updated or removed.                  |
| BR-B06  | A newly registered book should initially be marked as available.  |

### 5.2 Member Management Rules

| Rule ID | Business Rule                                                     |
| ------- | ----------------------------------------------------------------- |
| BR-M01  | Every member must have a unique member ID.                        |
| BR-M02  | A member must provide valid registration information.             |
| BR-M03  | Duplicate member IDs are not allowed.                             |
| BR-M04  | Only registered members can borrow books.                         |
| BR-M05  | A member cannot be removed while having active borrowing records. |

### 5.3 Book Issue Rules

| Rule ID | Business Rule                                                                     |
| ------- | --------------------------------------------------------------------------------- |
| BR-I01  | Only registered members can borrow books.                                         |
| BR-I02  | Only registered books can be issued.                                              |
| BR-I03  | A book can be issued only if it is available.                                     |
| BR-I04  | A book cannot be issued to multiple members simultaneously.                       |
| BR-I05  | Every successful issue operation must generate a unique issue ID.                 |
| BR-I06  | The system must record the issue date and due date.                               |
| BR-I07  | The book availability status must change to unavailable after successful issuing. |

### 5.4 Book Return Rules

| Rule ID | Business Rule                                                           |
| ------- | ----------------------------------------------------------------------- |
| BR-R01  | Only previously issued books can be returned.                           |
| BR-R02  | A return operation must correspond to an active borrowing record.       |
| BR-R03  | A book cannot be returned more than once for the same borrowing record. |
| BR-R04  | The actual return date must be recorded.                                |
| BR-R05  | The book must become available after a successful return.               |
| BR-R06  | The borrowing record must be preserved even after the book is returned. |

## 6. Validation Requirements

Input validation ensures that the application receives correct and meaningful information.

### 6.1 Book Input Validation

| Validation ID | Validation Condition                                   |
| ------------- | ------------------------------------------------------ |
| VR-B01        | Book ID must not be empty.                             |
| VR-B02        | Book ID must be unique.                                |
| VR-B03        | Book title must not be empty.                          |
| VR-B04        | Author name must not be empty.                         |
| VR-B05        | ISBN must follow the accepted ISBN format.             |
| VR-B06        | Publication year must be a valid year.                 |
| VR-B07        | Book ID must exist before updating or removing a book. |

### 6.2 Member Input Validation

| Validation ID | Validation Condition                                 |
| ------------- | ---------------------------------------------------- |
| VR-M01        | Member ID must not be empty.                         |
| VR-M02        | Member ID must be unique.                            |
| VR-M03        | Member name must not be empty.                       |
| VR-M04        | Email address must follow a valid format.            |
| VR-M05        | Phone number must contain a valid number of digits.  |
| VR-M06        | Member ID must exist before updating member details. |

### 6.3 Book Issue Validation

| Validation ID | Validation Condition                                      |
| ------------- | --------------------------------------------------------- |
| VR-I01        | Book ID must not be empty.                                |
| VR-I02        | Member ID must not be empty.                              |
| VR-I03        | Book ID must exist in the system.                         |
| VR-I04        | Member ID must exist in the system.                       |
| VR-I05        | The requested book must be available.                     |
| VR-I06        | The member must not exceed the permitted borrowing limit. |

### 6.4 Book Return Validation

| Validation ID | Validation Condition                                      |
| ------------- | --------------------------------------------------------- |
| VR-R01        | Book ID must not be empty.                                |
| VR-R02        | Member ID must not be empty.                              |
| VR-R03        | The book must have an active borrowing record.            |
| VR-R04        | The borrowing record must belong to the specified member. |
| VR-R05        | The book must not have already been returned.             |
| VR-R06        | Return date must not be earlier than the issue date.      |

### 6.5 General Input Validation

- The application should handle non-numeric input when a numeric menu option is expected.
- The application should reject invalid menu choices.
- Empty inputs should not be accepted for mandatory fields.
- Leading and trailing spaces should be removed from user inputs.
- The application should handle unexpected input without terminating.
- The application should display meaningful error messages instead of exposing technical exceptions.

## 7. Edge Cases

Edge cases are unusual situations that may occur during application execution and should be handled appropriately.

| Edge Case ID | Scenario                                                                    | Expected Behaviour                                        |
| ------------ | --------------------------------------------------------------------------- | --------------------------------------------------------- |
| EC-01        | User tries to register a book with an existing book ID.                     | Reject registration and display a duplicate ID message.   |
| EC-02        | User tries to register a member with an existing member ID.                 | Reject registration.                                      |
| EC-03        | User searches for a book that does not exist.                               | Display a book-not-found message.                         |
| EC-04        | User searches for a member that does not exist.                             | Display a member-not-found message.                       |
| EC-05        | User tries to issue an unavailable book.                                    | Reject the issue operation.                               |
| EC-06        | User tries to issue a book to an unregistered member.                       | Reject the issue operation.                               |
| EC-07        | User tries to return a book that was never issued.                          | Reject the return operation.                              |
| EC-08        | User tries to return the same book twice.                                   | Reject the second return operation.                       |
| EC-09        | User tries to remove a book that is currently borrowed.                     | Prevent removal.                                          |
| EC-10        | User tries to remove a member with an active borrowing record.              | Prevent removal.                                          |
| EC-11        | User enters letters instead of numbers for a menu choice.                   | Display an invalid-input message and request input again. |
| EC-12        | User attempts to view books when no books are registered.                   | Display an appropriate empty-list message.                |
| EC-13        | User attempts to view members when no members are registered.               | Display an appropriate empty-list message.                |
| EC-14        | Two books have the same title but different IDs.                            | Allow both books to exist.                                |
| EC-15        | User enters a book title with different letter casing.                      | Search should work without case sensitivity.              |
| EC-16        | User attempts to update a book using an invalid ID.                         | Display a book-not-found message.                         |
| EC-17        | User enters a negative publication year.                                    | Reject the input.                                         |
| EC-18        | User tries to issue a book when the member has reached the borrowing limit. | Reject the issue operation.                               |
| EC-19        | User attempts to return a book using another member's ID.                   | Reject the operation.                                     |
| EC-20        | User exits the application.                                                 | Terminate the application gracefully.                     |

## 8. Missing Requirements and Clarifications

Some requirements need further clarification before implementation. The following table identifies these areas and suggests reasonable default decisions.

| ID    | Unclear Requirement                                                 | Why It Matters                                                            | Suggested Default                                                                                            |
| ----- | ------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| MR-01 | Should book IDs be entered manually or generated automatically?     | Determines how unique identifiers are assigned.                           | Generate IDs automatically or accept manually entered unique IDs. Choose one approach before implementation. |
| MR-02 | Should member IDs be manually entered or generated?                 | Ensures unique member identification.                                     | Generate unique member IDs automatically.                                                                    |
| MR-03 | Can the library contain multiple copies of the same book?           | Affects book availability and issuing operations.                         | Treat each physical copy as a separate book record with its own ID.                                          |
| MR-04 | How many books can one member borrow at a time?                     | Prevents members from borrowing unlimited books.                          | Allow a maximum of three active borrowed books.                                                              |
| MR-05 | What is the borrowing duration?                                     | Determines when a borrowed book becomes overdue.                          | Set the borrowing period to 14 days.                                                                         |
| MR-06 | Should overdue books incur fines?                                   | Determines whether late returns need additional calculations and records. | Do not implement fines in the initial version.                                                               |
| MR-07 | Can users delete books that have already been returned?             | Deletion may affect historical borrowing information.                     | Allow deletion only when no active borrowing exists, while preserving historical records.                    |
| MR-08 | Can members be deleted?                                             | Deletion may affect previous borrowing records.                           | Prevent deletion when active borrowing exists. Preserve historical records.                                  |
| MR-09 | Should the system support searching by partial title or name?       | Determines search flexibility.                                            | Support case-insensitive partial matching.                                                                   |
| MR-10 | Should book ISBN values be unique?                                  | Different books may have different editions or copies.                    | Treat ISBN as a book-identification attribute, not necessarily a unique record ID.                           |
| MR-11 | How should issue and return dates be obtained?                      | Determines date handling and consistency.                                 | Automatically use the system date.                                                                           |
| MR-12 | Should borrowing history be available?                              | Helps users track previous issues and returns.                            | Maintain complete borrowing history.                                                                         |
| MR-13 | Should the system support multiple users or librarians?             | Determines whether authentication and access control are necessary.       | Assume a single librarian operates the application.                                                          |
| MR-14 | Should records persist after application termination?               | In-memory collections lose their contents when the application closes.    | Accept data loss after termination in the initial version.                                                   |
| MR-15 | Should a member be allowed to borrow the same title more than once? | Determines borrowing restrictions when multiple copies exist.             | Allow borrowing different physical copies, subject to the borrowing limit.                                   |
| MR-16 | Should users be able to cancel an issued book before returning it?  | Introduces another operation and affects borrowing records.               | Do not support issue cancellation in the initial version.                                                    |

### Important Design Decisions to Finalize

Before development, the following decisions should be confirmed:

1. **Book identification:** Each physical copy will have a unique book ID.
2. **Member identification:** Each member will have a unique member ID.
3. **Borrowing limit:** A member can borrow a maximum of three books.
4. **Borrowing duration:** Each book can be borrowed for 14 days.
5. **Date management:** Issue and return dates will be obtained automatically from the system.
6. **Borrowing history:** Both active and completed borrowing records will be maintained.
7. **Data storage:** Information will be stored using in-memory Java collections.
8. **Application access:** A single librarian will operate the console application.

## 9. Summary of Requirement Analysis

The requirement analysis identifies the complete expected behaviour of the Library Management System before moving into object-oriented design and Java implementation.

**Requirement Analysis Summary**

- **4** – Main functional modules
- **26** – Functional requirements
- **25** – Validation requirements
- **20** – Identified edge cases

### Main Modules

- Book Management
- Member Management
- Book Issue Management
- Book Return Management

### Conclusion

The requirement analysis establishes what the Library Management System should do, what information it should accept, what outputs it should produce, and what rules it should follow.

It also identifies missing requirements, validation conditions, and unusual situations that need to be considered before implementation.

This document will serve as the foundation for the next stage: **Object-Oriented Program Design**, where the identified requirements can be translated into suitable Java classes, objects, attributes, methods, and relationships.

No Java code or class design has been introduced at this stage, as required.

---

## 4. Evaluation

The generated response will be evaluated using the following criteria:

| Criterion            | Maximum Score |
| -------------------- | ------------- |
| Clarity              | 5             |
| Completeness         | 5             |
| Relevance            | 5             |
| Organization         | 5             |
| Practical usefulness | 5             |
| **Total**            | **25**        |

**Evaluation Status:** Pending review.

## 5. Conclusion of Prompt 1

Prompt 1 successfully analyses the Library Management System requirements and documents the expected application behaviour.

It establishes a clear understanding of the system before proceeding to the next stage of prompt chaining.

The output will be used as the foundation for **Prompt 2 – Task Decomposition**, where the application requirements will be divided into manageable development tasks.

**File location:** `03-task-decomposition/prompt-1-task-analysis.md`
