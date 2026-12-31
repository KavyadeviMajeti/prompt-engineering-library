# Experiment 03 – Object-Oriented Program Design

## Java-Based Library Management System

This experiment demonstrates the use of prompt chaining to convert application requirements and development tasks into a structured Object-Oriented Java design.

---

# 1. Prompt Given

```text
# Prompt 3: Object-Oriented Program Design

Act as an experienced Java software architect and object-oriented design expert.

I am developing a Java-based Library Management System using Core Java.

I have already completed:

1. Requirement Analysis.
2. Task Decomposition.

Now I want to translate the identified application requirements and development tasks into a proper object-oriented Java design.

## Application Requirements

The application should support:

### 1. Book Management

- Add books.
- View all books.
- Search books by ID or title.
- Update book details.
- Remove eligible books.
- Track book availability.

### 2. Member Management

- Register members.
- View all members.
- Search members by ID or name.
- Update member details.
- Display member information.

### 3. Book Issue Management

- Issue available books to registered members.
- Verify book and member information.
- Check borrowing limits.
- Create borrowing records.
- Calculate due dates.
- Update book availability.

### 4. Book Return Management

- Identify active borrowing records.
- Validate return requests.
- Prevent duplicate returns.
- Record actual return dates.
- Update borrowing status.
- Update book availability.

### 5. Borrowing History

- Maintain active borrowing records.
- Preserve completed borrowing records.
- Display borrowing history.
- Track issue dates, due dates, and return dates.

### 6. General Requirements

- Unique book IDs and member IDs.
- Input validation and error handling.
- Menu-driven console application.
- Use in-memory Java collections.
- No database or graphical user interface.

## Provisional Business Rules

Use these as provisional assumptions and clearly identify anything that requires confirmation:

- Each physical book copy has a unique book ID.
- A member can borrow a maximum of three books.
- The borrowing period is 14 days.
- No fine calculation is required.
- Dates are obtained from the system.
- Borrowing history must be preserved.
- Only one librarian operates the application.

## Your Tasks

### 1. Identify Java Classes

Identify all necessary classes required to implement the application.

For every class, explain:

- Class name.
- Purpose.
- Main responsibility.
- Why the class is necessary.

Separate entity classes, service/manager classes, and application/interface classes where appropriate.

### 2. Define Class Attributes

For every class, identify:

- Attribute name.
- Java data type.
- Access modifier.
- Purpose of the attribute.

Apply encapsulation and avoid unnecessary public fields.

### 3. Define Class Methods

For every class, identify:

- Method name.
- Return type.
- Parameters.
- Responsibility of the method.

Do not generate Java implementations.

### 4. Identify Relationships Between Classes

Explain relevant relationships:

- Association.
- Aggregation.
- Composition.
- Dependency.
- Inheritance, if genuinely needed.

Do not introduce inheritance unnecessarily.

Explain the relationships with suitable examples from this application.

### 5. Identify Enums

Determine whether enums are useful for:

- Book availability.
- Borrowing status.
- Other fixed application states.

Explain why enums may be preferable to using arbitrary strings.

### 6. Design Class Interactions

Explain how the classes collaborate during these operations:

1. Adding a book.
2. Registering a member.
3. Issuing a book.
4. Returning a book.
5. Viewing borrowing history.

### 7. Create a UML Class Diagram

Provide a Mermaid class diagram representing:

- Important classes.
- Attributes.
- Methods.
- Relationships.
- Multiplicities where appropriate.

Ensure the diagram is consistent with the proposed design.

### 8. Identify Design Problems

Review the proposed design and identify:

- Duplicate responsibilities.
- Classes with too many responsibilities.
- Unnecessary classes.
- Missing classes.
- Circular dependencies.
- Potential data consistency problems.

Pay particular attention to the ownership of book availability and borrowing records.

### 9. Recommend a Project Structure

Suggest a beginner-friendly Java project folder and package structure.

Explain what each package should contain.

## Output Format

1. Class identification.
2. Class responsibilities.
3. Class attributes.
4. Class methods.
5. Relationships between classes.
6. Enums.
7. Class interaction workflows.
8. UML class diagram.
9. Design issues and improvements.
10. Recommended Java project structure.

## Constraints

- Do not generate Java code.
- Do not implement application functionality.
- Do not introduce databases or frameworks.
- Use Core Java and object-oriented programming principles.
- Avoid unnecessary design patterns.
- Keep the design suitable for a beginner-to-intermediate Java developer.
- Ensure every major application requirement is represented in the design.

The objective is to create a clear, maintainable, and practical object-oriented design that can be used during the implementation stage.
```

---

# 2. Response Obtained

# Experiment – Object-Oriented Program Design

## Java-Based Library Management System

## 1. Introduction

Object-Oriented Program Design (OOP Design) is the process of translating application requirements into classes, objects, attributes, methods, and relationships.

In the previous stages, we completed:

1. **Requirement Analysis:** Identified what the Library Management System should do.
2. **Task Decomposition:** Divided the application into smaller development tasks.

Now, the objective is to identify how these requirements can be represented using Java's Object-Oriented Programming principles.

The proposed design uses:

- Classes and objects.
- Encapsulation.
- Abstraction through clearly defined responsibilities.
- Association and composition where appropriate.
- Java collections for in-memory storage.
- Enums for fixed application states.

The design will use Core Java without databases, frameworks, or GUI development.

### 1.1 Proposed Design Layers

The application can be organized into three logical layers.

**Presentation Layer**

`Main` • `ConsoleMenu` • `InputHandler`

Accepts user input and displays results.

**Service Layer**

`BookService` • `MemberService` • `BorrowingService`

Contains application operations and business rules.

**Model and Storage Layer**

`Book` • `Member` • `BorrowingRecord` • `LibraryData`

Represents application information and stores it in memory.

**Why use this separation?**

Each layer has a different responsibility:

- Presentation handles interaction with the librarian.
- Service handles business operations.
- Model represents real-world entities.
- Storage maintains application data using Java collections.

This separation makes the application easier to understand, test, and maintain.

# 2. Class Identification

The application requires the following classes.

## 2.1 Entity Classes

Entity classes represent real-world objects and the information maintained by the library.

| Class | Purpose | Why It Is Necessary |
|---|---|---|
| `Book` | Represents an individual physical book copy. | Stores book information and availability. |
| `Member` | Represents a registered library member. | Stores member information. |
| `BorrowingRecord` | Represents a book borrowing transaction. | Maintains issue and return information. |

### 2.1.1 Book Class

**Purpose:** Represents an individual book registered in the library.

**Responsibilities:**

- Maintain book identification.
- Store book title and author information.
- Store ISBN and publication year.
- Maintain availability status.
- Provide controlled access to book information.

Each physical copy is treated as a separate book with its own unique ID.

### 2.1.2 Member Class

**Purpose:** Represents a registered library member.

**Responsibilities:**

- Maintain member identification.
- Store personal contact information.
- Maintain registration information.
- Provide controlled access to member details.

### 2.1.3 BorrowingRecord Class

**Purpose:** Represents a borrowing transaction between a member and a book.

**Responsibilities:**

- Maintain a unique issue ID.
- Identify the borrowed book.
- Identify the borrowing member.
- Store issue date.
- Store due date.
- Store actual return date.
- Maintain borrowing status.

**Important:** A borrowing record should not be deleted when a book is returned. It should be updated so that historical information remains available.

## 2.2 Service / Manager Classes

Service classes contain application operations and business rules.

| Class | Purpose | Why It Is Necessary |
|---|---|---|
| `BookService` | Handles book-related operations. | Separates book business logic from user interaction. |
| `MemberService` | Handles member-related operations. | Centralizes member management operations. |
| `BorrowingService` | Handles book issuing and returning. | Coordinates borrowing transactions and business rules. |

### 2.2.1 BookService Class

**Responsibilities:**

- Add books.
- View all books.
- Search books by ID or title.
- Update book details.
- Remove eligible books.
- Check book availability.

It also ensures that book management follows the defined business rules.

### 2.2.2 MemberService Class

**Responsibilities:**

- Register members.
- View all members.
- Search members by ID or name.
- Update member information.
- Retrieve member details.

### 2.2.3 BorrowingService Class

**Responsibilities:**

- Issue books.
- Validate issue requests.
- Check borrowing limits.
- Calculate due dates.
- Create borrowing records.
- Process book returns.
- Prevent duplicate returns.
- Maintain borrowing history.
- Update book availability.

This class coordinates the Book, Member, and BorrowingRecord entities.

## 2.3 Storage Class

### LibraryData Class

**Purpose:** Maintains application information using in-memory Java collections.

**Responsibilities:**

- Store registered books.
- Store registered members.
- Store borrowing records.
- Provide access to stored information.

Suggested collections:

| Information | Java Collection |
|---|---|
| Books | `Map<String, Book>` |
| Members | `Map<String, Member>` |
| Borrowing records | `Map<String, BorrowingRecord>` |

A `Map` is useful because each record can be retrieved using its unique ID.

For example:

- Book ID → Book object.
- Member ID → Member object.
- Issue ID → BorrowingRecord object.

The collection declarations and storage details will be finalized during implementation.

## 2.4 Application and Interface Classes

These classes are responsible for interacting with the librarian.

| Class | Purpose | Responsibility |
|---|---|---|
| `Main` | Application entry point. | Starts the application and initializes required objects. |
| `ConsoleMenu` | Displays application menus. | Shows available operations and handles navigation. |
| `InputHandler` | Handles console input. | Reads and validates user-provided input. |

### Main Class

- Starts the application.
- Creates the required storage and service objects.
- Initializes the console menu.
- Starts the application execution.

### ConsoleMenu Class

- Displays the main menu.
- Displays book management options.
- Displays member management options.
- Displays borrowing and returning options.
- Navigates between operations.
- Handles the exit option.

### InputHandler Class

- Reads user input.
- Handles numeric input.
- Handles invalid input.
- Validates empty input.
- Provides reusable input-reading operations.

## 2.5 Complete Class Inventory

**Proposed Design – 10 Classes**

| Category | Classes |
|---|---|
| Entity | `Book`, `Member`, `BorrowingRecord` |
| Service | `BookService`, `MemberService`, `BorrowingService` |
| Storage | `LibraryData` |
| Application | `Main`, `ConsoleMenu`, `InputHandler` |

This is a deliberately small design. Separate repository interfaces, factories, controllers, and other advanced patterns are unnecessary for this initial console application.

# 3. Class Attributes

Class attributes represent the information maintained by each object.

The design follows **encapsulation**, meaning attributes should generally be declared `private` and accessed or modified through appropriate methods.

## 3.1 Book Class Attributes

| Attribute | Java Data Type | Access Modifier | Purpose |
|---|---|---|---|
| `bookId` | `String` | private | Unique identification of the book. |
| `title` | `String` | private | Title of the book. |
| `author` | `String` | private | Author's name. |
| `isbn` | `String` | private | ISBN identification. |
| `publicationYear` | `int` | private | Year of publication. |
| `status` | `BookStatus` | private | Current availability status. |

**Why use String for bookId?**

Book IDs may contain both letters and numbers, such as `B101`. Therefore, `String` is more appropriate than `int`.

## 3.2 Member Class Attributes

| Attribute | Java Data Type | Access Modifier | Purpose |
|---|---|---|---|
| `memberId` | `String` | private | Unique member identification. |
| `name` | `String` | private | Member's name. |
| `email` | `String` | private | Member's email address. |
| `phoneNumber` | `String` | private | Member's contact number. |
| `registrationDate` | `LocalDate` | private | Date of member registration. |

**Why use String for phoneNumber?**

Phone numbers are identification/contact information, not values used for mathematical calculations. Using `String` also preserves leading zeros and supports country codes.

## 3.3 BorrowingRecord Class Attributes

| Attribute | Java Data Type | Access Modifier | Purpose |
|---|---|---|---|
| `issueId` | `String` | private | Unique borrowing transaction ID. |
| `book` | `Book` | private | Reference to the borrowed book. |
| `member` | `Member` | private | Reference to the borrowing member. |
| `issueDate` | `LocalDate` | private | Date on which the book was issued. |
| `dueDate` | `LocalDate` | private | Expected return date. |
| `returnDate` | `LocalDate` | private | Actual return date. |
| `status` | `BorrowingStatus` | private | Current borrowing status. |

The `returnDate` should initially be `null` because the book has not yet been returned.

After a successful return, it should contain the actual return date.

**Why use LocalDate?**

`LocalDate` is part of the Java Date and Time API and is suitable for representing dates without requiring time-of-day information.

## 3.4 BookService Class Attributes

| Attribute | Java Data Type | Access Modifier | Purpose |
|---|---|---|---|
| `libraryData` | `LibraryData` | private | Provides access to stored book information. |

## 3.5 MemberService Class Attributes

| Attribute | Java Data Type | Access Modifier | Purpose |
|---|---|---|---|
| `libraryData` | `LibraryData` | private | Provides access to stored member information. |

## 3.6 BorrowingService Class Attributes

| Attribute | Java Data Type | Access Modifier | Purpose |
|---|---|---|---|
| `libraryData` | `LibraryData` | private | Provides access to books, members, and borrowing records. |
| `borrowingLimit` | `int` | private | Maximum number of active books a member can borrow. |
| `borrowingPeriodDays` | `int` | private | Number of days allowed for borrowing. |

Suggested provisional values:

- `borrowingLimit = 3`
- `borrowingPeriodDays = 14`

These should be configurable constants or constructor-supplied settings rather than duplicated throughout the application.

## 3.7 LibraryData Class Attributes

| Attribute | Java Data Type | Access Modifier | Purpose |
|---|---|---|---|
| `books` | `Map<String, Book>` | private | Stores registered books. |
| `members` | `Map<String, Member>` | private | Stores registered members. |
| `borrowingRecords` | `Map<String, BorrowingRecord>` | private | Stores all borrowing records. |

The maps should not be exposed directly to other classes. The storage class should provide controlled methods to add, retrieve, list, and remove records.

## 3.8 ConsoleMenu Class Attributes

| Attribute | Java Data Type | Access Modifier | Purpose |
|---|---|---|---|
| `bookService` | `BookService` | private | Accesses book operations. |
| `memberService` | `MemberService` | private | Accesses member operations. |
| `borrowingService` | `BorrowingService` | private | Accesses borrowing and returning operations. |
| `inputHandler` | `InputHandler` | private | Handles console input. |
| `running` | `boolean` | private | Controls the application menu loop. |

## 3.9 InputHandler Class Attributes

| Attribute | Java Data Type | Access Modifier | Purpose |
|---|---|---|---|
| `scanner` | `Scanner` | private | Reads input from the console. |

A single `Scanner` instance can be shared by the input handler rather than creating multiple scanners for `System.in`.

## 3.10 Main Class Attributes

No instance attributes are necessary for the `Main` class in this design.

It can initialize the required objects inside its application startup method.

# 4. Class Methods

Methods define the operations that each class can perform.

The following table describes the proposed method signatures and their responsibilities. These are design specifications, not Java implementations.

## 4.1 Book Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `getBookId()` | `String` | None | Returns book ID. |
| `getTitle()` | `String` | None | Returns book title. |
| `getAuthor()` | `String` | None | Returns author name. |
| `getIsbn()` | `String` | None | Returns ISBN. |
| `getPublicationYear()` | `int` | None | Returns publication year. |
| `getStatus()` | `BookStatus` | None | Returns availability status. |
| `updateDetails()` | `void` | `String title, String author, String isbn, int publicationYear` | Updates editable book information. |
| `markIssued()` | `void` | None | Changes status to issued. |
| `markAvailable()` | `void` | None | Changes status to available. |

The methods that modify book status should only be called as part of validated borrowing operations.

## 4.2 Member Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `getMemberId()` | `String` | None | Returns member ID. |
| `getName()` | `String` | None | Returns member name. |
| `getEmail()` | `String` | None | Returns email. |
| `getPhoneNumber()` | `String` | None | Returns phone number. |
| `getRegistrationDate()` | `LocalDate` | None | Returns registration date. |
| `updateDetails()` | `void` | `String name, String email, String phoneNumber` | Updates member information. |

## 4.3 BorrowingRecord Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `getIssueId()` | `String` | None | Returns borrowing ID. |
| `getBook()` | `Book` | None | Returns associated book. |
| `getMember()` | `Member` | None | Returns associated member. |
| `getIssueDate()` | `LocalDate` | None | Returns issue date. |
| `getDueDate()` | `LocalDate` | None | Returns due date. |
| `getReturnDate()` | `LocalDate` | None | Returns actual return date. |
| `getStatus()` | `BorrowingStatus` | None | Returns borrowing status. |
| `markReturned()` | `void` | `LocalDate returnDate` | Records return date and updates status. |
| `isActive()` | `boolean` | None | Checks whether borrowing is active. |

## 4.4 BookService Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `addBook()` | `void` | `Book book` | Registers a new book. |
| `getAllBooks()` | `List<Book>` | None | Retrieves all books. |
| `searchBookById()` | `Optional<Book>` | `String bookId` | Finds a book using its ID. |
| `searchBooksByTitle()` | `List<Book>` | `String title` | Searches books by title. |
| `updateBook()` | `void` | `String bookId, String title, String author, String isbn, int publicationYear` | Updates book information. |
| `removeBook()` | `void` | `String bookId` | Removes an eligible book. |
| `isBookAvailable()` | `boolean` | `String bookId` | Checks book availability. |

**Note:** Operations that fail validation should report meaningful errors. A beginner-friendly implementation could use custom exceptions or standard Java exceptions, with the presentation layer displaying appropriate messages.

## 4.5 MemberService Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `registerMember()` | `void` | `Member member` | Registers a new member. |
| `getAllMembers()` | `List<Member>` | None | Retrieves all members. |
| `searchMemberById()` | `Optional<Member>` | `String memberId` | Finds a member using ID. |
| `searchMembersByName()` | `List<Member>` | `String name` | Searches members using name. |
| `updateMember()` | `void` | `String memberId, String name, String email, String phoneNumber` | Updates member information. |

## 4.6 BorrowingService Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `issueBook()` | `BorrowingRecord` | `String bookId, String memberId` | Processes a book issue request. |
| `validateIssueRequest()` | `void` | `String bookId, String memberId` | Validates book, member, availability, and borrowing limit. |
| `calculateDueDate()` | `LocalDate` | `LocalDate issueDate` | Calculates the due date. |
| `returnBook()` | `BorrowingRecord` | `String bookId, String memberId` | Processes a book return. |
| `findActiveBorrowingRecord()` | `Optional<BorrowingRecord>` | `String bookId, String memberId` | Finds the active borrowing record. |
| `getBorrowingHistory()` | `List<BorrowingRecord>` | None | Retrieves all borrowing records. |
| `getMemberBorrowingHistory()` | `List<BorrowingRecord>` | `String memberId` | Retrieves borrowing records for a member. |
| `getActiveBorrowingCount()` | `int` | `String memberId` | Counts active borrowed books for a member. |

**Important design decision:** The active borrowing count should be calculated from borrowing records. Do not maintain another independent count inside `Member`, because that could become inconsistent when a book is returned.

## 4.7 LibraryData Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `addBook()` | `void` | `Book book` | Stores a book. |
| `findBookById()` | `Optional<Book>` | `String bookId` | Retrieves a book by ID. |
| `getAllBooks()` | `List<Book>` | None | Retrieves all books. |
| `removeBook()` | `void` | `String bookId` | Removes a book from storage. |
| `addMember()` | `void` | `Member member` | Stores a member. |
| `findMemberById()` | `Optional<Member>` | `String memberId` | Retrieves a member by ID. |
| `getAllMembers()` | `List<Member>` | None | Retrieves all members. |
| `addBorrowingRecord()` | `void` | `BorrowingRecord record` | Stores a borrowing record. |
| `findBorrowingRecordById()` | `Optional<BorrowingRecord>` | `String issueId` | Finds a borrowing record. |
| `getAllBorrowingRecords()` | `List<BorrowingRecord>` | None | Retrieves all borrowing records. |

The service classes use these methods to access the shared in-memory data.

## 4.8 ConsoleMenu Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `displayMainMenu()` | `void` | None | Displays main menu. |
| `displayBookMenu()` | `void` | None | Displays book operations. |
| `displayMemberMenu()` | `void` | None | Displays member operations. |
| `displayBorrowingMenu()` | `void` | None | Displays borrowing operations. |
| `start()` | `void` | None | Starts the menu loop. |
| `handleMenuChoice()` | `void` | `int choice` | Processes menu selection. |

## 4.9 InputHandler Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `readString()` | `String` | `String prompt` | Reads text input. |
| `readInt()` | `int` | `String prompt` | Reads valid integer input. |
| `readNonEmptyString()` | `String` | `String prompt` | Reads mandatory text input. |
| `readMenuChoice()` | `int` | None | Reads a valid menu choice. |

## 4.10 Main Class Methods

| Method | Return Type | Parameters | Responsibility |
|---|---|---|---|
| `main()` | `void` | `String[] args` | Entry point of the application. |

# 5. Relationships Between Classes

Object-oriented programming allows classes to collaborate through different relationships.

The Library Management System mainly uses association, composition, and dependency.

## 5.1 Association

Association represents a relationship between two independent classes.

**Example: Member and BorrowingRecord**

A member can have multiple borrowing records.

- A member can borrow multiple books over time.
- Each borrowing record belongs to one member.

Similarly, a book can participate in multiple borrowing records over time, although only one can be active at a time.

**Member — BorrowingRecord**

One member can be associated with many borrowing records.

## 5.2 Composition

Composition represents a strong ownership relationship in which the lifecycle of one object is controlled by another.

For this application, **composition is not necessary between Book and BorrowingRecord or Member and BorrowingRecord**.

Why?

Borrowing records must remain available even if a book is removed from the active book collection or a member is no longer active.

Therefore, the better design is to use associations between these entities.

## 5.3 Aggregation

Aggregation represents a whole-part relationship where the contained objects can exist independently.

**Example: LibraryData and Book**

LibraryData maintains a collection of Book objects.

- LibraryData stores books.
- Book objects can exist independently.
- Removing a book from the collection does not mean the object itself cannot exist elsewhere.

The same relationship applies to Member and BorrowingRecord collections.

## 5.4 Dependency

Dependency occurs when one class uses another class to perform an operation.

Examples:

- `BookService` depends on `LibraryData`.
- `MemberService` depends on `LibraryData`.
- `BorrowingService` depends on `LibraryData`.
- `ConsoleMenu` depends on the service classes.
- `ConsoleMenu` depends on `InputHandler`.

For example, when a librarian requests a book search, ConsoleMenu uses BookService to perform the operation.

## 5.5 Inheritance

Inheritance does not provide a meaningful advantage in the current requirements.

For example, creating a common parent class for Book and Member would not be appropriate because they represent different entities with different responsibilities.

Similarly, creating an abstract `LibraryItem` class is unnecessary unless additional types of library resources are introduced later.

**Recommendation:** Do not introduce inheritance in the initial version. Use composition, association, and encapsulation where appropriate.

# 6. Identify Enums

Enums are useful when an attribute can have only a fixed set of predefined values.

In this application, two enums are recommended.

## 6.1 BookStatus Enum

**Purpose:** Represents the availability status of a book.

| Enum Constant | Meaning |
|---|---|
| `AVAILABLE` | Book is available for issuing. |
| `ISSUED` | Book is currently borrowed. |

Why use an enum instead of String?

Using String:

- `"Available"`
- `"available"`
- `"AVAILBLE"` (typing mistake)

These different values could accidentally represent the same status.

Using an enum ensures that only predefined values are accepted.

## 6.2 BorrowingStatus Enum

**Purpose:** Represents the current state of a borrowing transaction.

| Enum Constant | Meaning |
|---|---|
| `ACTIVE` | Book is currently borrowed. |
| `RETURNED` | Book has been successfully returned. |

The borrowing status and book availability status represent two different concepts:

- `BookStatus` describes whether a physical book can be borrowed.
- `BorrowingStatus` describes whether a particular borrowing transaction is active or completed.

They should not be combined into one enum.

## 6.3 Proposed Enum Design

**BookStatus**

- `AVAILABLE`
- `ISSUED`

**BorrowingStatus**

- `ACTIVE`
- `RETURNED`

No separate enum is currently needed for member status because the initial requirements do not specify member activation, suspension, or deactivation.

# 7. Class Interaction Workflows

This section explains how different objects collaborate to complete application operations.

## 7.1 Adding a Book

**Scenario:** The librarian wants to register a new book.

<img src="images/add-book-workflow.png" alt="Add Book Workflow" width="700">


```mermaid
flowchart TD
    A[Librarian selects Add Book] --> B[ConsoleMenu requests book details]
    B --> C[InputHandler reads book details]
    C --> D[Create Book object]
    D --> E[BookService.addBook]
    E --> F[Check existing book ID]
    F --> G{Book ID already exists?}
    G -->|Yes| H[Display duplicate ID error]
    G -->|No| I[Validate book information]
    I --> J[LibraryData stores book]
    J --> K[Display confirmation]
```

**Workflow explanation:**

1. The librarian selects the Add Book option.
2. ConsoleMenu requests book information through InputHandler.
3. A Book object is created with the supplied details.
4. BookService checks whether the book ID already exists.
5. Book information is validated.
6. LibraryData stores the new book.
7. A confirmation message is displayed.

## 7.2 Registering a Member

**Scenario:** The librarian wants to register a new member.

<img src="images/register-member-workflow.png" alt="Register Member Workflow" width="700">


```mermaid
flowchart TD
    A[Librarian selects Register Member] --> B[ConsoleMenu requests member details]
    B --> C[InputHandler reads member details]
    C --> D[Create Member object]
    D --> E[MemberService.registerMember]
    E --> F[Check existing member ID]
    F --> G{Member ID already exists?}
    G -->|Yes| H[Display duplicate ID error]
    G -->|No| I[Validate member information]
    I --> J[LibraryData stores member]
    J --> K[Display registration confirmation]
```

**Workflow explanation:**

1. The librarian selects Register Member.
2. Member details are collected.
3. A Member object is created.
4. MemberService checks for duplicate IDs and validates the information.
5. LibraryData stores the new member.
6. Registration confirmation is displayed.

## 7.3 Issuing a Book

**Scenario:** A registered member wants to borrow an available book.

<img src="images/issue-book-workflow.png" alt="Issue Book Workflow" width="700">


```mermaid
flowchart TD
    A[Librarian selects Issue Book] --> B[Enter book ID and member ID]
    B --> C[BorrowingService.issueBook]
    C --> D[Retrieve Book and Member]
    D --> E{Book and member exist?}
    E -->|No| F[Reject request]
    E -->|Yes| G{Book available?}
    G -->|No| H[Reject request]
    G -->|Yes| I[Count active borrowings]
    I --> J{Below borrowing limit?}
    J -->|No| K[Reject request]
    J -->|Yes| L[Calculate issue and due dates]
    L --> M[Create ACTIVE BorrowingRecord]
    M --> N[Store borrowing record]
    N --> O[Mark book as ISSUED]
    O --> P[Display issue confirmation]
```

**Workflow explanation:**

1. The librarian enters the book ID and member ID.
2. BorrowingService retrieves the corresponding Book and Member objects.
3. It verifies that the book exists.
4. It verifies that the member is registered.
5. It checks whether the book is available.
6. It checks whether the member has reached the borrowing limit.
7. It obtains the current date using `LocalDate.now()`.
8. It calculates the due date by adding 14 days.
9. It creates a BorrowingRecord with ACTIVE status.
10. It stores the borrowing record.
11. It changes the book status to ISSUED.
12. It displays the borrowing confirmation.

**Important:** The borrowing record and book availability must be updated as one logical operation. If the operation fails, the system must not leave the book marked as issued without a corresponding borrowing record.

## 7.4 Returning a Book

**Scenario:** A member returns a previously borrowed book.

<img src="images/return-book-workflow.png" alt="Return Book Workflow" width="700">


```mermaid
flowchart TD
    A[Librarian selects Return Book] --> B[Enter book ID and member ID]
    B --> C[BorrowingService.returnBook]
    C --> D[Find active borrowing record]
    D --> E{Active record exists?}
    E -->|No| F[Reject return request]
    E -->|Yes| G[Validate member and book]
    G --> H[Record actual return date]
    H --> I[Update status to RETURNED]
    I --> J[Mark book as AVAILABLE]
    J --> K[Display return confirmation]
```

**Workflow explanation:**

1. The librarian enters the book ID and member ID.
2. BorrowingService searches for the corresponding active borrowing record.
3. It verifies that the record belongs to the specified member.
4. It checks that the record has not already been returned.
5. It obtains the actual return date.
6. It updates the borrowing record to RETURNED.
7. It records the actual return date.
8. It changes the book status to AVAILABLE.
9. It displays the return confirmation.

The existing borrowing record is updated rather than deleted.

## 7.5 Viewing Borrowing History

**Scenario:** The librarian wants to view all previous borrowing transactions.

<img src="images/borrowing-history-workflow.png" alt="Borrowing History Workflow" width="700">

```mermaid
flowchart TD
    A[Librarian selects View History] --> B[ConsoleMenu calls BorrowingService]
    B --> C[BorrowingService requests all records]
    C --> D[LibraryData retrieves borrowing records]
    D --> E[Return active and completed records]
    E --> F[Display issue, due, and return dates]
    F --> G[Display borrowing status]
```

**Workflow explanation:**

1. The librarian selects View Borrowing History.
2. ConsoleMenu calls BorrowingService.
3. BorrowingService requests all borrowing records from LibraryData.
4. LibraryData returns active and completed records.
5. The information is displayed in the console.

# 8. UML Class Diagram

A UML (Unified Modeling Language) class diagram represents the static structure of an application.

It shows:

- Classes.
- Attributes.
- Methods.
- Relationships.
- Multiplicities.

The following diagram represents the proposed Library Management System design.

## 8.1 Complete Class Diagram

<img src="images/borrowing-history-workflow.png" alt="Borrowing History Workflow" width="700">


```mermaid
classDiagram
    class Book {
        -String bookId
        -String title
        -String author
        -String isbn
        -int publicationYear
        -BookStatus status
        +getBookId() String
        +getTitle() String
        +getAuthor() String
        +getIsbn() String
        +getPublicationYear() int
        +getStatus() BookStatus
        +updateDetails(String, String, String, int) void
        +markIssued() void
        +markAvailable() void
    }

    class Member {
        -String memberId
        -String name
        -String email
        -String phoneNumber
        -LocalDate registrationDate
        +getMemberId() String
        +getName() String
        +getEmail() String
        +getPhoneNumber() String
        +getRegistrationDate() LocalDate
        +updateDetails(String, String, String) void
    }

    class BorrowingRecord {
        -String issueId
        -Book book
        -Member member
        -LocalDate issueDate
        -LocalDate dueDate
        -LocalDate returnDate
        -BorrowingStatus status
        +getIssueId() String
        +getBook() Book
        +getMember() Member
        +getIssueDate() LocalDate
        +getDueDate() LocalDate
        +getReturnDate() LocalDate
        +getStatus() BorrowingStatus
        +markReturned(LocalDate) void
        +isActive() boolean
    }

    class BookService {
        -LibraryData libraryData
        +addBook(Book) void
        +getAllBooks() List
        +searchBookById(String) Optional
        +searchBooksByTitle(String) List
        +updateBook(String, String, String, String, int) void
        +removeBook(String) void
        +isBookAvailable(String) boolean
    }

    class MemberService {
        -LibraryData libraryData
        +registerMember(Member) void
        +getAllMembers() List
        +searchMemberById(String) Optional
        +searchMembersByName(String) List
        +updateMember(String, String, String, String) void
    }

    class BorrowingService {
        -LibraryData libraryData
        -int borrowingLimit
        -int borrowingPeriodDays
        +issueBook(String, String) BorrowingRecord
        +validateIssueRequest(String, String) void
        +calculateDueDate(LocalDate) LocalDate
        +returnBook(String, String) BorrowingRecord
        +findActiveBorrowingRecord(String, String) Optional
        +getBorrowingHistory() List
        +getMemberBorrowingHistory(String) List
        +getActiveBorrowingCount(String) int
    }

    class LibraryData {
        -Map~String, Book~ books
        -Map~String, Member~ members
        -Map~String, BorrowingRecord~ borrowingRecords
        +addBook(Book) void
        +findBookById(String) Optional
        +getAllBooks() List
        +removeBook(String) void
        +addMember(Member) void
        +findMemberById(String) Optional
        +getAllMembers() List
        +addBorrowingRecord(BorrowingRecord) void
        +findBorrowingRecordById(String) Optional
        +getAllBorrowingRecords() List
    }

    class ConsoleMenu {
        -BookService bookService
        -MemberService memberService
        -BorrowingService borrowingService
        -InputHandler inputHandler
        -boolean running
        +displayMainMenu() void
        +displayBookMenu() void
        +displayMemberMenu() void
        +displayBorrowingMenu() void
        +start() void
        +handleMenuChoice(int) void
    }

    class InputHandler {
        -Scanner scanner
        +readString(String) String
        +readInt(String) int
        +readNonEmptyString(String) String
        +readMenuChoice() int
    }

    class Main {
        +main(String[]) void
    }

    class BookStatus {
        <<enumeration>>
        AVAILABLE
        ISSUED
    }

    class BorrowingStatus {
        <<enumeration>>
        ACTIVE
        RETURNED
    }

    LibraryData "1" o-- "0..*" Book : stores
    LibraryData "1" o-- "0..*" Member : stores
    LibraryData "1" o-- "0..*" BorrowingRecord : stores

    BorrowingRecord "0..*" --> "1" Book : references
    BorrowingRecord "0..*" --> "1" Member : references

    Book --> BookStatus
    BorrowingRecord --> BorrowingStatus

    BookService --> LibraryData : uses
    MemberService --> LibraryData : uses
    BorrowingService --> LibraryData : uses

    ConsoleMenu --> BookService : uses
    ConsoleMenu --> MemberService : uses
    ConsoleMenu --> BorrowingService : uses
    ConsoleMenu --> InputHandler : uses

    Main --> LibraryData : initializes
    Main --> BookService : initializes
    Main --> MemberService : initializes
    Main --> BorrowingService : initializes
    Main --> ConsoleMenu : initializes
```

## 8.2 Understanding the Multiplicities

| Relationship | Multiplicity | Explanation |
|---|---|---|
| LibraryData to Book | `1` to `0..*` | One storage object maintains zero or more books. |
| LibraryData to Member | `1` to `0..*` | One storage object maintains zero or more members. |
| LibraryData to BorrowingRecord | `1` to `0..*` | One storage object maintains zero or more borrowing records. |
| BorrowingRecord to Book | `*` to `1` | Each borrowing record refers to one book. A book can have multiple historical records. |
| BorrowingRecord to Member | `*` to `1` | Each borrowing record refers to one member. A member can have multiple borrowing records. |

**Important:** The diagram shows logical references. Since borrowing history must be preserved, historical records should not depend on the continued presence of an active book or member entry. If deletion is permitted, retain the identifying information needed by historical records, or use a carefully defined archival policy.

# 9. Design Problems and Improvements

A good object-oriented design should not only identify classes but also ensure that each class has a clear responsibility.

The following potential problems should be considered before implementation.

## 9.1 Duplicate Responsibilities

**Problem:** Book availability may be updated independently by BookService and BorrowingService.

This can cause inconsistent information.

**Example:**

- BorrowingService creates a borrowing record.
- BookService independently changes the book status.
- If one operation succeeds and the other fails, the application becomes inconsistent.

**Recommended improvement:**

Let BorrowingService coordinate the complete issue and return operation. BookService should provide normal book-management operations, while borrowing-related status changes should occur through the borrowing workflow.

## 9.2 Borrowing History Should Not Be Deleted

**Problem:** Deleting a BorrowingRecord after returning a book would destroy historical information.

**Recommended improvement:**

Maintain every borrowing record and update its status when a return occurs.

## 9.3 Avoid Storing Duplicate Borrowing Information

**Problem:** Maintaining both an active borrowing count inside Member and the actual borrowing records can produce inconsistent information.

**Recommended improvement:**

Calculate the number of active borrowings using BorrowingService.

## 9.4 Avoid Overloading BorrowingService

BorrowingService already coordinates several operations:

- Issue validation.
- Due-date calculation.
- Record creation.
- Return processing.
- Borrowing history.

For the initial application, these responsibilities are related and can remain in one service.

However, avoid adding unrelated responsibilities such as console input, printing menus, or formatting every screen inside this class.

## 9.5 Avoid Circular Dependencies

A possible problematic design would be:

- BookService depends on BorrowingService.
- BorrowingService depends on BookService.

This creates unnecessary circular dependencies.

**Recommended improvement:**

Both services should use LibraryData. BorrowingService should coordinate borrowing-related changes directly through the relevant entities and shared storage.

## 9.6 Prevent Invalid Object State

**Problem:** Public fields or unrestricted setters could allow invalid changes.

For example, a user could change a borrowed book's status to AVAILABLE without completing the return operation.

**Recommended improvement:**

- Keep attributes private.
- Provide only necessary methods.
- Validate changes before updating information.
- Restrict borrowing-status changes to the appropriate workflow.

## 9.7 Handle Issue and Return Updates Consistently

**Problem:** Updating the book and borrowing record separately can create inconsistent states.

**Recommended improvement:**

Treat the following as one logical operation:

**Book issue:**

1. Validate request.
2. Create borrowing record.
3. Mark book as issued.

**Book return:**

1. Validate active record.
2. Mark record as returned.
3. Mark book as available.

In-memory operations do not provide automatic database transactions, so the implementation should validate everything before changing state and avoid partially completed operations.

## 9.8 Avoid Unnecessary Classes

The initial design does not require:

- Separate classes for each menu.
- Separate classes for every validation rule.
- Repository interfaces and implementations.
- Factory classes.
- Database connection classes.
- Authentication classes.

These could be introduced later if the application becomes more complex.

# 10. Recommended Java Project Structure

The following folder and package structure is recommended for implementing the application.

It keeps related classes together and separates business logic from console interaction.

## 10.1 Proposed Folder Structure

```text
LibraryManagementSystem/
│
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── library/
│                   │
│                   ├── Main.java
│                   │
│                   ├── model/
│                   │   ├── Book.java
│                   │   ├── Member.java
│                   │   └── BorrowingRecord.java
│                   │
│                   ├── service/
│                   │   ├── BookService.java
│                   │   ├── MemberService.java
│                   │   └── BorrowingService.java
│                   │
│                   ├── storage/
│                   │   └── LibraryData.java
│                   │
│                   ├── enums/
│                   │   ├── BookStatus.java
│                   │   └── BorrowingStatus.java
│                   │
│                   └── ui/
│                       ├── ConsoleMenu.java
│                       └── InputHandler.java
│
├── README.md
└── pom.xml (optional)
```

## 10.2 Package Responsibilities

| Package | Classes | Responsibility |
|---|---|---|
| `com.library` | Main | Application entry point. |
| `com.library.model` | Book, Member, BorrowingRecord | Represents application entities. |
| `com.library.service` | BookService, MemberService, BorrowingService | Contains business operations. |
| `com.library.storage` | LibraryData | Maintains in-memory collections. |
| `com.library.enums` | BookStatus, BorrowingStatus | Defines fixed application states. |
| `com.library.ui` | ConsoleMenu, InputHandler | Handles console interaction. |

### Why This Structure?

**1. Better organization**

Related classes are maintained in the same package.

**2. Separation of responsibilities**

Console interaction, business operations, and application data are separated.

**3. Easier maintenance**

If borrowing functionality needs modifications, the developer can primarily work within the service package.

**4. Easier testing**

Individual service operations can be tested without depending on console input.

**5. Beginner-friendly**

The structure avoids unnecessary architectural layers and design patterns.

# 11. Final Object-Oriented Design Summary

**Library Management System – Design Overview**

| Design Metric | Count |
|---|---:|
| Proposed Java classes | 10 |
| Enums | 2 |
| Entity classes | 3 |
| Service classes | 3 |

## Main Design Principles

- Encapsulation through private attributes.
- Clear separation of responsibilities.
- Reusable service operations.
- In-memory storage using Java collections.
- Associations between borrowing records, books, and members.
- Enums for fixed application states.
- No unnecessary inheritance or advanced design patterns.

## Conclusion

The Object-Oriented Program Design translates the previously identified requirements and development tasks into a structured Java design.

The proposed design identifies the necessary classes, their attributes, methods, responsibilities, and relationships.

It also establishes how these classes collaborate during book registration, member registration, book issuing, book returning, and borrowing history management.

The separation into model, service, storage, enum, and UI packages provides a maintainable foundation for implementation.

**Important design decision:** Book availability should be coordinated through BorrowingService during issue and return operations, while borrowing records should be preserved independently of the active book and member collections.

The design is now ready to serve as the blueprint for the next stage: **Java Code Generation and Implementation**.

Before implementation, confirm the provisional borrowing limit, borrowing duration, ID-generation approach, and historical-record retention policy.

