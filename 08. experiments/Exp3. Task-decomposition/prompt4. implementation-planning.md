# Experiment 04 – Implementation Planning

## Java-Based Library Management System

## 1. Introduction

Implementation Planning is the process of converting an approved software design into an organized, step-by-step development roadmap.

In the previous experiments, we completed:

1. **Requirement Analysis:** Identified the functional and non-functional requirements.
2. **Task Decomposition:** Divided the application into smaller development tasks.
3. **Object-Oriented Program Design:** Identified classes, attributes, methods, and relationships.

In this experiment, we use prompt chaining to convert the approved object-oriented design into a practical implementation plan.

## 2. Prompt Given

```text
# Prompt 4: Implementation Planning

Act as an experienced Java developer and software implementation planner.

I am developing a Java-based Library Management System using Core Java.

I have completed:

1. Requirement Analysis.
2. Task Decomposition.
3. Object-Oriented Program Design.

Now I want to convert the approved object-oriented design into a practical, step-by-step implementation plan.

## Application Features

- Book management: add, view, search, update and remove eligible books.
- Member management: register, view, search and update members.
- Book issuing: validate requests, check borrowing limits, create borrowing records and calculate due dates.
- Book returning: identify active borrowing records, validate returns and update book availability.
- Borrowing history: preserve and display issue and return records.
- Input validation and error handling.
- Menu-driven console interface.
- In-memory storage using Java collections.

## Your Tasks

### 1. Review the Previous Design

Use the class diagram, class responsibilities, attributes, methods and relationships from Prompt 3.

Identify any design problems that must be corrected before implementation.

Do not silently invent missing design decisions. Clearly identify assumptions.

### 2. Create an Implementation Task Plan

Divide implementation into small, ordered tasks.

For each task specify:

- Task ID.
- Classes involved.
- Methods or responsibilities to implement.
- Required inputs.
- Expected outcome.
- Dependencies.
- Acceptance criteria.

### 3. Determine Implementation Order

Identify:

- Which classes should be implemented first.
- Which classes depend on other classes.
- Which tasks can be implemented independently.
- Which tasks must wait for shared functionality.

Explain the recommended order.

### 4. Define Implementation Milestones

Organize the work into milestones:

- Milestone 1: Project setup and entity classes.
- Milestone 2: Book and member management.
- Milestone 3: Borrowing record management.
- Milestone 4: Issue and return operations.
- Milestone 5: Console menu and integration.
- Milestone 6: Testing and refinement.

Modify these milestones if the previous design suggests a better sequence.

### 5. Define Verification Criteria

For every major implementation task, specify how its correctness can be verified.

Include:

- Normal scenarios.
- Boundary conditions.
- Invalid inputs.
- Expected results.

Do not claim that tests have been executed.

### 6. Identify Integration Requirements

Explain how the implemented classes should collaborate.

Identify shared data, method contracts and responsibilities that must remain consistent.

### 7. Identify Implementation Risks

Highlight:

- Circular dependencies.
- Duplicate responsibilities.
- Incorrect book availability updates.
- Inconsistent borrowing records.
- Validation gaps.
- Data loss due to in-memory storage.

Suggest practical ways to prevent these problems.

## Output Format

1. Previous design review.
2. Ordered implementation tasks.
3. Task dependency table.
4. Recommended implementation order.
5. Implementation milestones.
6. Verification criteria.
7. Integration requirements.
8. Implementation risks.
9. Final implementation checklist.

## Constraints

- Do not generate Java source code.
- Do not implement any functionality.
- Do not claim tests have passed.
- Do not introduce databases, frameworks or graphical interfaces.
- Use Core Java and the previously approved class design.
- Keep the plan practical for a beginner-to-intermediate Java developer.

The objective is to create an implementation roadmap that can be followed systematically without skipping dependencies or introducing unnecessary complexity.
```

## 3. Response Obtained

# Prompt 4 – Implementation Planning

## Java Library Management System

The implementation plan was created using the previously discussed object-oriented design.

The application will continue to use:

- Core Java 17.
- Object-oriented programming principles.
- Java Collections for in-memory storage.
- A menu-driven console interface.
- Separate classes for entities, services, data management, and user interaction.

### 3.1 Previous Design Review

#### A. Approved Class Structure

The following classes and enum are used in the implementation plan.

| Category | Classes |
|---|---|
| Entity Classes | `Book`, `Member`, `BorrowingRecord` |
| Service Classes | `BookService`, `MemberService`, `BorrowingService` |
| Data Management | `LibraryData` |
| Application | `Main` |
| User Interface | `ConsoleMenu` |
| Input Handling | `InputHandler` |
| Enum | `BorrowingStatus` |

#### B. Design Observations

Before implementation, the following design points need attention.

| ID | Observation | Recommended Decision |
|---|---|---|
| D-01 | Book availability may become inconsistent. | Derive availability from active borrowing records. |
| D-02 | Different services may maintain separate data. | All services must use the same `LibraryData` object. |
| D-03 | Borrowing records require valid books and members. | Validate both before issuing a book. |
| D-04 | Borrowing limits may be checked in multiple places. | Keep the borrowing-limit logic in `BorrowingService`. |
| D-05 | Due-date calculations may be duplicated. | Centralize due-date calculation in `BorrowingService`. |
| D-06 | Removal eligibility is not completely defined. | Prevent removal of books and members with active borrowing records. |
| D-07 | ID generation needs a consistent approach. | Use a unique ID-generation strategy and check for duplicates. |

#### C. Working Assumptions

The following assumptions are used for planning. They should be confirmed before implementation.

1. A book with an active borrowing record cannot be removed.
2. A member with an active borrowing record cannot be removed.
3. A book is unavailable when an active borrowing record exists for it.
4. A member can borrow a maximum of three books at a time.
5. The borrowing period is 14 days.
6. `LocalDate` and the system date will be used for date handling.
7. Returned borrowing records must be preserved.
8. Data will be lost when the application terminates because storage is in memory.

#### D. Class Responsibilities

| Class | Responsibility |
|---|---|
| `Book` | Stores and manages book information. |
| `Member` | Stores and manages member information. |
| `BorrowingRecord` | Stores issue, due-date, and return information. |
| `LibraryData` | Maintains books, members, and borrowing records. |
| `BookService` | Handles book-related operations. |
| `MemberService` | Handles member-related operations. |
| `BorrowingService` | Handles issuing, returning, and borrowing history. |
| `InputHandler` | Reads and validates user input. |
| `ConsoleMenu` | Displays menus and accepts user choices. |
| `Main` | Initializes and launches the application. |

### 3.2 Ordered Implementation Tasks

The development work is divided into six milestones.

#### Milestone 1 – Project Setup and Entity Classes

| Task ID | Task | Classes Involved | Expected Outcome |
|---|---|---|---|
| IMP-01 | Create Java 17 project and packages. | Project structure | Project is ready for development. |
| IMP-02 | Implement book entity. | `Book` | Book information can be stored and accessed. |
| IMP-03 | Implement member entity. | `Member` | Member information can be stored and accessed. |
| IMP-04 | Create borrowing status enum. | `BorrowingStatus` | Active and returned states are defined. |
| IMP-05 | Implement borrowing record entity. | `BorrowingRecord` | Borrowing details and return status can be maintained. |

**Acceptance criteria:**

- All entity attributes should be private.
- Constructors should initialize valid objects.
- Getters and setters should be provided where appropriate.
- IDs should remain stable and unique.
- Invalid values should not be silently accepted.
- Borrowing records should initially have an active status.
- A returned record should not be returned again.

#### Milestone 2 – In-Memory Data and Management Services

| Task ID | Task | Classes Involved | Expected Outcome |
|---|---|---|---|
| IMP-06 | Create in-memory storage. | `LibraryData` | Books, members, and borrowing records can be stored. |
| IMP-07 | Implement book management. | `BookService` | Books can be added, viewed, searched, updated, and removed when eligible. |
| IMP-08 | Implement member management. | `MemberService` | Members can be registered, viewed, searched, and updated. |

**Acceptance criteria:**

- Duplicate IDs must be rejected.
- Existing records should be searchable.
- Missing records should be handled properly.
- Updates should modify the correct object.
- Books with active borrowing records must not be removed.
- Members with active borrowing records must not be removed.
- Borrowing history must remain preserved.

#### Milestone 3 – Borrowing Record Management

| Task ID | Task | Classes Involved | Expected Outcome |
|---|---|---|---|
| IMP-09 | Implement borrowing service foundation. | `BorrowingService` | Borrowing-related common operations are available. |
| IMP-10 | Implement borrowing history. | `BorrowingService`, `BorrowingRecord` | Active and completed borrowing records can be retrieved. |

**Responsibilities of IMP-09:**

- Retrieve books and members.
- Count active borrowing records.
- Generate unique borrowing record IDs.
- Calculate due dates.
- Validate borrowing-related information.

**Acceptance criteria:**

- Borrowing records must refer to valid books and members.
- Active and returned records must be distinguishable.
- Historical records must not be deleted.

#### Milestone 4 – Book Issue and Return Operations

| Task ID | Task | Classes Involved | Expected Outcome |
|---|---|---|---|
| IMP-11 | Implement book issuing. | `BorrowingService` | Eligible books can be issued to members. |
| IMP-12 | Implement book returning. | `BorrowingService`, `BorrowingRecord` | Active borrowing records can be returned. |

**Book issuing should verify:**

1. The book exists.
2. The member exists.
3. The book is available.
4. The member has not reached the borrowing limit.
5. A unique borrowing record ID can be generated.
6. Issue and due dates are assigned correctly.

**Book returning should verify:**

1. The borrowing record exists.
2. The record is currently active.
3. The return date is recorded.
4. The borrowing status changes to returned.
5. The record remains in borrowing history.

#### Milestone 5 – Console Menu and Integration

| Task ID | Task | Classes Involved | Expected Outcome |
|---|---|---|---|
| IMP-13 | Implement input handling. | `InputHandler` | User input can be read and validated. |
| IMP-14 | Implement console menu. | `ConsoleMenu` | Users can access application operations. |
| IMP-15 | Integrate the application. | `Main` | All components work together. |

**Proposed console menu:**

```text
========== LIBRARY MANAGEMENT SYSTEM ==========

1. Book Management
2. Member Management
3. Issue Book
4. Return Book
5. Borrowing History
6. Exit

Enter your choice:
```

**Acceptance criteria:**

- Invalid menu choices should be handled.
- Empty and invalid inputs should be handled.
- Menu options should invoke the correct services.
- Business logic should not be placed inside `ConsoleMenu`.
- `Main` should initialize the shared objects and start the application.

#### Milestone 6 – Testing and Refinement

| Task ID | Task | Expected Outcome |
|---|---|---|
| IMP-16 | Test entity classes. | Entity behavior can be verified. |
| IMP-17 | Test service classes. | Business operations can be verified. |
| IMP-18 | Perform integration testing. | Components work together correctly. |
| IMP-19 | Refine the application. | Code quality and organization are improved. |

Refinement should include:

- Meaningful class and method names.
- Appropriate access modifiers.
- Proper exception handling.
- Removal of duplicate code.
- Smaller, focused methods.
- Correct package organization.
- Java 17 compatibility.

### 3.3 Task Dependency Table

Tasks must be completed in the correct order to avoid implementation problems.

| Task ID | Task | Dependencies |
|---|---|---|
| IMP-01 | Project setup | None |
| IMP-02 | Book class | IMP-01 |
| IMP-03 | Member class | IMP-01 |
| IMP-04 | BorrowingStatus enum | IMP-01 |
| IMP-05 | BorrowingRecord class | IMP-02, IMP-03, IMP-04 |
| IMP-06 | LibraryData | IMP-02, IMP-03, IMP-05 |
| IMP-07 | BookService | IMP-06 |
| IMP-08 | MemberService | IMP-06 |
| IMP-09 | BorrowingService foundation | IMP-05, IMP-06, IMP-07, IMP-08 |
| IMP-10 | Borrowing history | IMP-09 |
| IMP-11 | Book issuing | IMP-09 |
| IMP-12 | Book returning | IMP-09, IMP-10, IMP-11 |
| IMP-13 | InputHandler | IMP-01 |
| IMP-14 | ConsoleMenu | IMP-07 to IMP-13 |
| IMP-15 | Main | IMP-14 |
| IMP-16 | Entity testing | IMP-02 to IMP-05 |
| IMP-17 | Service testing | IMP-07 to IMP-12 |
| IMP-18 | Integration testing | IMP-13 to IMP-15 |
| IMP-19 | Refinement | IMP-16 to IMP-18 |

#### Understanding Task Dependencies

Some tasks can be implemented independently:

- `Book` and `Member` can be developed separately.
- `BorrowingStatus` does not depend on other entity classes.
- `InputHandler` can be developed alongside entity classes.
- `BookService` and `MemberService` can be developed independently after `LibraryData`.

Other tasks must wait:

- `BorrowingRecord` requires `Book`, `Member`, and `BorrowingStatus`.
- `LibraryData` requires the entity classes.
- Borrowing operations require shared storage.
- `ConsoleMenu` requires the services and input handling.
- Integration testing requires the application components to be connected.

#### Task Dependency Diagram

```mermaid
flowchart TD
    A[Project Setup] --> B[Book]
    A --> C[Member]
    A --> D[BorrowingStatus]
    A --> E[InputHandler]

    B --> F[BorrowingRecord]
    C --> F
    D --> F

    B --> G[LibraryData]
    C --> G
    F --> G

    G --> H[BookService]
    G --> I[MemberService]
    G --> J[BorrowingService]

    H --> J
    I --> J

    J --> K[Borrowing History]
    J --> L[Book Issue]
    J --> M[Book Return]

    H --> N[ConsoleMenu]
    I --> N
    J --> N
    E --> N

    N --> O[Main]
    O --> P[Integration Testing]
```

### 3.4 Recommended Implementation Order

The recommended development sequence is:

1. Create the Java project and package structure.
2. Implement `Book` and `Member`.
3. Implement `BorrowingStatus`.
4. Implement `BorrowingRecord`.
5. Implement `LibraryData`.
6. Implement `BookService` and `MemberService`.
7. Implement `BorrowingService`.
8. Implement `InputHandler`.
9. Implement `ConsoleMenu`.
10. Implement `Main`.
11. Perform testing and refinement.

**Important:** Do not start with the console menu. First complete the entity classes and service layer. This makes integration easier and avoids rewriting menu logic when business operations change.

### 3.5 Implementation Milestones

| Milestone | Tasks | Main Goal |
|---|---|---|
| Milestone 1 | IMP-01 to IMP-05 | Project setup and entity classes |
| Milestone 2 | IMP-06 to IMP-08 | Data storage and management services |
| Milestone 3 | IMP-09 to IMP-10 | Borrowing record management |
| Milestone 4 | IMP-11 to IMP-12 | Book issuing and returning |
| Milestone 5 | IMP-13 to IMP-15 | Console interface and integration |
| Milestone 6 | IMP-16 to IMP-19 | Testing and refinement |

### 3.6 Verification Criteria

The following test scenarios should be prepared to verify the implementation. These are proposed tests, not tests that have already been executed.

#### A. Book Management Tests

| Test ID | Scenario | Expected Result |
|---|---|---|
| BK-01 | Add a valid book. | Book should be added. |
| BK-02 | Add a book with an existing ID. | Duplicate should be rejected. |
| BK-03 | Search for an existing book. | Correct book should be returned. |
| BK-04 | Search for a missing book. | Not-found condition should be handled. |
| BK-05 | Update an existing book. | Book details should be updated. |
| BK-06 | Remove an eligible book. | Book should be removed. |
| BK-07 | Remove an actively borrowed book. | Removal should be rejected. |
| BK-08 | View an empty book collection. | Empty collection should be handled. |

#### B. Member Management Tests

| Test ID | Scenario | Expected Result |
|---|---|---|
| MB-01 | Register a valid member. | Member should be registered. |
| MB-02 | Register a duplicate member ID. | Duplicate should be rejected. |
| MB-03 | Search for an existing member. | Correct member should be returned. |
| MB-04 | Search for a missing member. | Not-found condition should be handled. |
| MB-05 | Update member information. | Member details should be updated. |
| MB-06 | Remove a member with active borrowing records. | Removal should be rejected if removal is supported. |

#### C. Borrowing Tests

| Test ID | Scenario | Expected Result |
|---|---|---|
| BR-01 | Issue an available book to a valid member. | Borrowing record should be created. |
| BR-02 | Issue a book that does not exist. | Request should be rejected. |
| BR-03 | Issue a book to a non-existing member. | Request should be rejected. |
| BR-04 | Issue an already borrowed book. | Request should be rejected. |
| BR-05 | Member attempts to borrow a fourth active book. | Request should be rejected. |
| BR-06 | Member borrows a book within the limit. | Request should be accepted. |
| BR-07 | Return an active borrowing record. | Record should be marked returned. |
| BR-08 | Return the same record again. | Repeated return should be rejected. |
| BR-09 | View borrowing history. | Active and returned records should appear. |
| BR-10 | Reissue a returned book. | Book should be eligible for issuing again. |

#### D. Input Validation Tests

| Test ID | Scenario | Expected Result |
|---|---|---|
| IV-01 | Enter an empty book title. | Invalid input should be rejected. |
| IV-02 | Enter a whitespace-only member name. | Invalid input should be rejected. |
| IV-03 | Enter alphabetic text for a numeric menu choice. | Input error should be handled. |
| IV-04 | Enter a negative ID when IDs must be positive. | Input should be rejected. |
| IV-05 | Enter a missing ID. | Not-found condition should be handled. |
| IV-06 | View an empty collection. | Appropriate message should be displayed. |
| IV-07 | Enter an invalid date if the user is allowed to enter dates. | Invalid date should be rejected. |
| IV-08 | Reach the end of input. | Application should terminate gracefully. |

### 3.7 Integration Requirements

All classes must collaborate consistently.

#### A. Shared Data Management

A single `LibraryData` object should be shared by all service classes.

It maintains:

- Books.
- Members.
- Borrowing records.

This prevents different services from maintaining separate copies of application data.

#### B. Borrowing Record Relationships

Each borrowing record should connect:

- One book.
- One member.
- Issue date.
- Due date.
- Return date, when applicable.
- Borrowing status.

#### C. Book Availability

Book availability should be determined consistently using active borrowing records.

When a book is issued, an active borrowing record is created.

When a book is returned, the existing record is updated to the returned state.

The record should not be deleted.

#### D. Service Method Contracts

| Operation | Required Input | Expected Output |
|---|---|---|
| Add book | Book object | Success or duplicate failure |
| Search book | Book ID | Book object or not-found result |
| Register member | Member object | Success or duplicate failure |
| Issue book | Book ID, Member ID | Borrowing record or validation failure |
| Return book | Borrowing record ID | Updated record or failure |
| View history | Optional Member ID | Matching borrowing records |

These method contracts should remain consistent across service and console classes.

### 3.8 Implementation Risks

| Risk ID | Risk | Prevention |
|---|---|---|
| R-01 | Circular dependencies | Services should depend on entities and shared data, not on each other unnecessarily. |
| R-02 | Duplicate responsibilities | Keep business logic inside service classes. |
| R-03 | Incorrect availability updates | Use active borrowing records as the source of truth. |
| R-04 | Loss of borrowing history | Update returned records instead of deleting them. |
| R-05 | Validation gaps | Validate input at the appropriate entity and service boundaries. |
| R-06 | Duplicate IDs | Check IDs before inserting records. |
| R-07 | Incorrect borrowing limits | Count active borrowing records before issuing a book. |
| R-08 | Inconsistent due dates | Centralize due-date calculation. |
| R-09 | Data loss | Clearly document the limitations of in-memory storage. |
| R-10 | Scanner input problems | Centralize console input handling in `InputHandler`. |

#### Additional Design Guidelines

- Entity classes should not depend on service classes.
- Service classes should coordinate business operations.
- `LibraryData` should manage shared storage.
- `ConsoleMenu` should handle user interaction, not business rules.
- `Main` should initialize the application.
- Borrowing records and book availability must follow one consistent rule.

### 3.9 Final Implementation Checklist

The following checklist can be used to track development progress.

#### Project Setup and Entity Classes

- [ ] Create Java 17 project.
- [ ] Create required packages.
- [ ] Implement `Book`.
- [ ] Implement `Member`.
- [ ] Implement `BorrowingStatus`.
- [ ] Implement `BorrowingRecord`.
- [ ] Add entity-level validation.

#### Data Management and Services

- [ ] Implement `LibraryData`.
- [ ] Implement `BookService`.
- [ ] Implement `MemberService`.
- [ ] Implement `BorrowingService`.
- [ ] Implement unique ID handling.
- [ ] Preserve borrowing history.

#### Business Operations

- [ ] Implement book issuing.
- [ ] Validate borrowing limits.
- [ ] Calculate due dates.
- [ ] Implement book returning.
- [ ] Reject repeated returns.
- [ ] Maintain consistent book availability.

#### Console Application

- [ ] Implement `InputHandler`.
- [ ] Implement `ConsoleMenu`.
- [ ] Implement `Main`.
- [ ] Connect all menu options.
- [ ] Handle invalid user input.
- [ ] Implement graceful application exit.

#### Testing and Documentation

- [ ] Prepare entity tests.
- [ ] Prepare service tests.
- [ ] Prepare boundary-condition tests.
- [ ] Prepare integration tests.
- [ ] Verify compilation.
- [ ] Execute runtime tests.
- [ ] Create project README.
- [ ] Add `.gitignore`.

## 4. Implementation Planning Workflow

The following diagram represents the overall development workflow.

```mermaid
flowchart TD
    A[Project Setup] --> B[Entity Classes]
    B --> C[Data Management]
    C --> D[Service Layer]
    D --> E[Borrowing Operations]
    E --> F[Console Interface]
    F --> G[Application Integration]
    G --> H[Testing]
    H --> I[Refinement]
    I --> J[Final Application]
```

## 5. Conclusion

In this experiment, the approved object-oriented design was converted into a structured implementation roadmap.

The plan identifies:

- Classes and their implementation responsibilities.
- Ordered development tasks.
- Task dependencies.
- Development milestones.
- Verification scenarios.
- Integration requirements.
- Potential implementation risks.

The recommended approach is to develop the application incrementally, beginning with `Book.java` and `Member.java`, followed by `BorrowingStatus` and `BorrowingRecord`.

Each layer should be completed and verified before moving to the next. The console interface should be developed only after the service layer is ready.

This approach reduces unnecessary complexity and helps ensure that the Library Management System is implemented systematically using Core Java.
