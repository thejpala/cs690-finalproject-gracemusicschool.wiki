## Domain Model
Overview:
This domain model maps the core entities of Grace's Music School. It illustrates the fundamental data structures and their relationships. The Lesson entity acts as the central junction, tying together an Enrollment, a Teacher, and a Room for a specific time and instrument.

```mermaid
classDiagram
    direction TB

    %% Data Entities (Anemic Domain Model)
    class Student {
        -String Id
        -String Name
        -String Phone
    }

    class Enrollment {
        <<Progression Tracker>>
        -String Id
        -String StudentId
        -String Instrument
        -int CurrentLevel
        -bool InstructorApproved
    }

    class Teacher {
        -String Id
        -String Name
        -String Specialty
    }

    class Room {
        -String Id
        -String Name
        -int Capacity
        -bool IsAvailable
    }

    class Lesson {
        -String Id
        -String EnrollmentId
        -String TeacherId
        -String RoomId
        -DateTime Date
        -String TimeSlot
    }

    class Payment {
        -String Id
        -String StudentId
        -decimal Amount
        -DateTime DatePaid
        -String CoverageMonth
    }

    %% Domain Services / Managers
    class ScheduleManager {
        <<Service>>
        +IsRoomDoubleBooked(Room room, DateTime date, String time) Boolean
        +IsTeacherAvailable(Teacher teacher, DateTime date, String time) Boolean
        +CreateLessonBooking(...) Lesson
    }

    class EnrollmentManager {
        <<Service>>
        +ApprovePromotion(Enrollment enrollment) void
        +PromoteToNextLevel(Enrollment enrollment) void
    }

    class PaymentManager {
        <<Service>>
        +ProcessTransaction(Payment payment) Boolean
    }

    %% Relationships
    Student "1" *-- "1..*" Enrollment : maintains_progression
    Student "1" *-- "0..*" Payment : makes
    Enrollment "1" <-- "*" Lesson : booked_against
    Teacher "1" <-- "*" Lesson : conducted_by
    Room "1" <-- "*" Lesson : hosted_in
    
    %% Service Dependencies
    ScheduleManager ..> Lesson : manages
    ScheduleManager ..> Room : queries
    EnrollmentManager ..> Enrollment : manages
    PaymentManager ..> Payment : processes
```
---

## Activity Diagram
Overview:
These activity diagrams define the strict business rules and defensive guardrails that protect the school's data integrity.

Lesson Scheduling: Demonstrates the fail-fast validation sequence. Before a lesson is committed to the persistence layer, the system sequentially verifies teacher availability, prevents double-booking of staff, and ensures room availability.

Student Progression: Outlines the strict promotion logic, ensuring that no student is advanced to a higher skill tier without explicit, verifiable instructor sign-off.

### Lesson Scheduling Validation Workflow (UC-1 / UC-3)

```mermaid
graph TD
    Start([Administrator selects 'Book a Lesson']) --> SelectStudent[Select Student from Dropdown]
    
    SelectStudent --> CheckCancel1{Cancelled?}
    CheckCancel1 -- Yes --> Abort([Return to Main Menu])
    CheckCancel1 -- No --> FetchEnrollments[System fetches Student's Active Enrollments]
    
    FetchEnrollments --> SelectInstrument[Select Instrument Dropdown]
    SelectInstrument --> CheckCancel2{Cancelled?}
    CheckCancel2 -- Yes --> Abort
    CheckCancel2 -- No --> FilterTeachers[System filters Teachers by Selected Instrument]
    
    FilterTeachers --> CheckTeachers{Teachers Found?}
    CheckTeachers -- No --> Alert[Alert: No matching teachers] --> Abort
    CheckTeachers -- Yes --> SelectTeacher[Select Teacher Dropdown]
    
    SelectTeacher --> CheckCancel3{Cancelled?}
    CheckCancel3 -- Yes --> Abort
    CheckCancel3 -- No --> SelectRoom[Select Room Dropdown]
    
    SelectRoom --> CheckCancel4{Cancelled?}
    CheckCancel4 -- Yes --> Abort
    CheckCancel4 -- No --> EnterDate[Input Lesson Date]
    
    EnterDate --> Engine[Constraint-Solving Engine]
    Engine -.-> |Filters out| Block1[Outside Base Hours]
    Engine -.-> |Filters out| Block2[Teacher Double-Booked]
    Engine -.-> |Filters out| Block3[Room Double-Booked]
    Engine -.-> |Filters out| Block4[Student Double-Booked]
    
    Engine --> OutputSlots{Available Slots Exist?}
    OutputSlots -- No --> Error[Alert: Critical Conflict] --> Abort
    OutputSlots -- Yes --> SelectSlot[Select Time Slot Dropdown]
    
    SelectSlot --> CheckCancel5{Cancelled?}
    CheckCancel5 -- Yes --> Abort
    CheckCancel5 -- No --> SaveData[(Write to lessons.csv)] --> Success([Print Success & Return])
```
### Student Registration & Enrollment
```mermaid
graph TD
    Start([Select 'Manage Students & Enrollments']) --> Menu[Student Menu]
    
    Menu --> ActionAdd[Action: Add New Student]
    Menu --> ActionEnroll[Action: Enroll Existing]
    
    %% Add New Student Flow
    ActionAdd --> InputData[Input Name & Phone]
    InputData --> GenID1[System Generates STU-XXX]
    GenID1 --> SaveStu[(Write to students.csv)]
    SaveStu --> PromptEnroll{Enroll in Instrument now?}
    PromptEnroll -- No --> Finish([Return to Menu])
    PromptEnroll -- Yes --> SelectInst[Prompt: Select/Add Instrument]
    
    %% Existing Student Flow
    ActionEnroll --> PickStu[Select Student Dropdown]
    PickStu --> CheckCancel1{Cancelled?}
    CheckCancel1 -- Yes --> Finish
    CheckCancel1 -- No --> SelectInst
    
    %% Shared Instrument Flow
    SelectInst --> CheckInst{New or Existing?}
    CheckInst -- Existing --> ValidateDup[Check for Duplicate Enrollment]
    CheckInst -- New --> InputInst[Type New Instrument Name]
    InputInst --> SaveInst[(Write to instruments.csv)] --> ValidateDup
    
    ValidateDup --> CheckDup{Already Enrolled?}
    CheckDup -- Yes --> Alert[Alert: Duplicate detected] --> Finish
    CheckDup -- No --> InputLevel[Input Starting Level]
    
    InputLevel --> GenID2[System Generates ENR-XXX]
    GenID2 --> SaveEnr[(Write to enrollments.csv)]
    SaveEnr --> Success([Print Success & Return])
```
### Student Level Progression Validation Workflow (UC-4)

```mermaid
graph TD
    Start([Initiate 'Promote Student Skill Level']) --> Input["Select Student, Select Target Enrollment"]
    Input --> FetchProfile["Fetch Enrollment Record from Repository"]
    
    FetchProfile --> CheckExist{"Does Enrollment exist?"}
    CheckExist -- No --> ErrExist["Generate error notification:\n'Enrollment not found'"] --> End1([Halt Process])
    
    CheckExist -- Yes --> ReadFlag["Check 'InstructorApproved' via EnrollmentManager"]
    
    ReadFlag --> CheckFlag{"Is approved == TRUE?"}
    
    CheckFlag -- No --> Deny["Generate denial notification:\n'Missing Instructor Sign-off'"] --> End2([Halt Process])
    
    CheckFlag -- Yes --> CheckMax{"Is CurrentLevel at System Maximum?"}
    
    CheckMax -- Yes --> ErrMax["Generate info notification:\n'Student at maximum tier'"] --> End3([Halt Process])
    
    CheckMax -- No --> Advance["EnrollmentManager advances Level\nResets approval flag"]
    Advance --> Commit["Commit Updated Enrollment to Repository"]
    Commit --> Success["Display confirmation:\n'Student promoted successfully'"] --> EndSuccess([Terminated Successfully])
```

### Financial Payment Processing Workflow (UC-2)

```mermaid
graph TD
    Start([Initiate 'Process Payment']) --> Input["Select Student, Enter Amount, Enter Coverage Month"]
    Input --> ValidateAmt{"Is Amount > 0 and valid?"}
    
    ValidateAmt -- No --> ErrAmt["Generate error notification:\n'Invalid payment amount'"] --> End1([Halt Process])
    
    ValidateAmt -- Yes --> FetchStudent["Fetch Student Record from Repository"]
    FetchStudent --> CheckExist{"Does Student exist?"}
    
    CheckExist -- No --> ErrStu["Generate error notification:\n'Student not found'"] --> End2([Halt Process])
    
    CheckExist -- Yes --> Process["PaymentManager Instantiates Payment Record"]
    Process --> Commit["Commit Payment Transaction to Repository"]
    Commit --> Success["Display confirmation:\n'Payment recorded to ledger'"] --> EndSuccess([Terminated Successfully])
```

### Add New Teacher Workflow (UC-6)
```mermaid
graph TD
    Start([Initiate 'Add New Teacher']) --> Input["Enter Teacher Name, Specialty, and Hourly Rate"]
    Input --> ValidateData{"Is all required data provided?"}
    
    ValidateData -- No --> ErrData["Generate error notification:\n'Missing required fields'"] --> End1([Halt Process])
    
    ValidateData -- Yes --> GenerateID["System Generates Unique Teacher ID"]
    GenerateID --> CheckDuplicate{"Does ID already exist in Repository?"}
    
    CheckDuplicate -- Yes --> ErrDup["Generate system error:\n'ID collision detected'"] --> End2([Halt Process])
    
    CheckDuplicate -- No --> Instantiate["Instantiate New Teacher Object"]
    Instantiate --> Commit["Save Teacher to Persistent Data Layer"]
    Commit --> Success["Display confirmation:\n'Teacher added to registry'"] --> EndSuccess([Terminated Successfully])
```

### Generate Daily Master Schedule (UC-5)

```mermaid
graph TD
    Start([Initiate 'Generate Daily Schedule']) --> Input["Select Target Date"]
    Input --> FetchData["ReportService Queries Repository for all Lessons on Target Date"]
    
    FetchData --> CheckData{"Are there any Lessons booked?"}
    
    CheckData -- No --> EmptyReport["Generate empty schedule notification:\n'No lessons scheduled for this date'"] --> End1([Halt Process])
    
    CheckData -- Yes --> SortData["Sort Lessons chronologically by TimeSlot"]
    SortData --> ResolveNames["Join Lesson data with Student, Teacher, and Room names"]
    ResolveNames --> FormatReport["Format data into readable Schedule Matrix"]
    FormatReport --> Output["Render Schedule to User Interface"] --> EndSuccess([Terminated Successfully])
```

## UI Designs (Console Terminal Layout Mockups)

Overview:
The user interface is designed as a high-efficiency, terminal-based portal. Utilizing a centralized routing menu, the administrator (Grace) can quickly navigate to specialized screens. The interface prioritizes scannability, utilizing interactive selection prompts to minimize keystroke errors and ensure valid data entry against the school's registry.

### Main System Menu
```
============================================================
             GRACE'S MUSIC SCHOOL ADMIN v1.0              
============================================================
  Use UP/DOWN arrows to navigate and ENTER to select:

> 1. Manage Schedule (Bookings)
  2. Manage Student Progression & Enrollment
  3. Manage School Records (Teachers/Rooms/Instruments/Students)
  4. Process Payments & Financials
  5. Daily Master Schedule Summary
  ----------------------------------------------------------
  9. Exit Application
============================================================
```

### Lesson Scheduling (UC-1 / UC-3)

```
------------------------------------------------------------
 PORTAL: LESSON SCHEDULING
------------------------------------------------------------
 [ BOOKING CONFIGURATION ]
 > Student    : Charlie Brown (STU-108)
 > Enrollment : Piano - Level 1 (ENR-502)
 > Teacher    : John Doe (TCH-001)
 > Room       : Studio A (RM-A2)
 > Date       : 06/20/2026
 > Time       : 16:00

 [ VALIDATION GUARDRAILS ]
 > Active Enrollment Verified?  [ PASS ]
 > Teacher Available?           [ PASS ]
 > Room Conflict?               [ PASS ]

 Use UP/DOWN arrows to select:
 > [ Attempt Booking ]
   [ Cancel & Return to Menu ]
------------------------------------------------------------
```

### Student Progression (UC-4)

```
------------------------------------------------------------
 PORTAL: STUDENT PROGRESSION & MILESTONES
------------------------------------------------------------
 Target Student : Charlie Brown (STU-108)

 Select an Enrollment to manage (UP/DOWN to navigate):

 > [ Piano ]  - Level 1 (BEGINNER)     | Approved: YES
   [ Guitar ] - Level 4 (INTERMEDIATE) | Approved: NO
   --------------------------------------------------
   [ + Initialize New Instrument Enrollment ]
   [ < Back to Main Menu ]
------------------------------------------------------------
```

### School Records Admin (UC-6)
```
------------------------------------------------------------
 PORTAL: SCHOOL RECORDS ADMINISTRATION
------------------------------------------------------------
 Select Registry:
 > [ Manage Teachers ]
   [ Manage Rooms ]
   [ Manage Instruments ]
   [ Manage Students ]

 Active Teachers:
 > [ TCH-004 ] John Doe - Piano
   [ TCH-005 ] Jane Smith - Violin
   [ + Add New Teacher ]

 Action for John Doe:
 > [ Edit Record ]
   [ Delete Record ]
   [ < Back ]
------------------------------------------------------------
```

### Financial Ledger (UC-2)

```
------------------------------------------------------------
 PORTAL: FINANCIAL LEDGER
------------------------------------------------------------
 Select Student:
 > Charlie Brown (STU-108) - Balance : DUE
   Alice Johnson (STU-101) - Balance : No Due

 Target Student : Charlie Brown (STU-108)
 Coverage Month : 2026-06
 Amount Due     : $150.00
 
 Select Action:
 > [ Record Payment ]
   [ View Payment History ]
   [ < Back to Main Menu ]
------------------------------------------------------------
```
---
## Architecture Diagram
Overview:
The system utilizes a Clean Architecture (Dependency Inversion) approach, separating concerns into three distinct modules: UI, Core (Business Logic), and Infrastructure (Data Persistence).

The Core layer remains completely agnostic of the file system, relying on abstract IRepository<T> contracts. The Infrastructure layer implements these contracts via flat-file (CSV) parsing. The UI acts as the composition root, injecting the physical file dependencies into the core services at runtime, ensuring maximum testability and future scalability.

```mermaid
graph LR
    %% Styles
    classDef layer fill:#fff,stroke:#b00,stroke-width:2px;

    subgraph UserInteraction [Interaction Layer]
        Users((Users))
        UI[User Interface]
    end

    subgraph LogicLayer [Business Logic Layer]
        Controller[Controller / Services]
        Business[Business Logic Engine]
    end

    subgraph DataLayer [Data Persistence Layer]
        Storage[Repository / DAL]
        Files[Flat Files]
    end

    %% Flow
    Users <--> UI
    UI <--> Controller
    Controller <--> Business
    Business <--> Storage
    Storage <--> Files
    
    %% MVC/Reporting integration
    Controller -.-> UI
    Reporting((Reporting)) <--> UI
    Reporting <--> Business

    class UI,Controller,Business,Storage,Files layer;
```

```mermaid
graph TD
    classDef ui fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef core fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef infra fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;
    classDef files fill:#eceff1,stroke:#263238,stroke-width:2px;

    subgraph UI_Layer ["GraceMusic.UI (Presentation Layer)"]
        ConsoleUI["ConsoleUI\n(Bootstrapper / Main Menu)"]:::ui
        Screens["Screens & Report Views"]:::ui
    end

    subgraph Core_Layer ["GraceMusic.Core (Business Rules)"]
        Services["Domain Services\n(ScheduleManager, EnrollmentManager, PaymentManager, ReportService)"]:::core
        Interfaces["Interfaces\n(IRepository<T>)"]:::core
        Models["Domain Entities\n(Student, Enrollment, Lesson, Teacher, Room, Payment)"]:::core
    end

    subgraph Infra_Layer ["GraceMusic.Infrastructure (Data Access)"]
        FileRepo["Repositories\n(FileRepository<T>)"]:::infra
    end

    subgraph Storage ["Persistent Data Layer"]
        DB[("Database / Flat Files\n(Abstract Data Store)")]:::files
    end

    %% UI Dependencies
    ConsoleUI --> Screens
    Screens -->|Executes use cases| Services
    ConsoleUI -.->|Injects dependencies into| Screens

    %% Core Dependencies (Internal)
    Services -->|Relies on contract| Interfaces
    Services -->|Mutates / Validates| Models
    Interfaces -->|Uses| Models

    %% Infrastructure Dependencies
    FileRepo -.->|Implements| Interfaces
    FileRepo -->|Serializes / Deserializes| Models
    ConsoleUI -->|Instantiates at startup| FileRepo

    %% Physical Data Flow
    FileRepo <--> DB
```

