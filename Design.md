## Domain Model
Overview:
This domain model maps the core entities of Grace's Music School. It illustrates the fundamental data structures and their relationships. The Lesson entity acts as the central junction, tying together an Enrollment, a Teacher, and a Room for a specific time and instrument.

```mermaid
classDiagram
    direction TB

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
        +ApprovePromotion() void
        +PromoteToNextLevel() void
    }

    class Teacher {
        -String Id
        -String Name
        -String Specialty
        -decimal HourlyRate
        +IsAvailable(DateTime date, String timeSlot) Boolean
    }

    class Room {
        -String Id
        -String Name
        -int Capacity
        -bool IsAvailable
        +IsDoubleBooked(DateTime date, String timeSlot) Boolean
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
        +ProcessTransaction() Boolean
    }

    %% Relationships
    Student "1" *-- "1..*" Enrollment : maintains_progression
    Student "1" *-- "0..*" Payment : makes
    Enrollment "1" <-- "*" Lesson : booked_against
    Teacher "1" <-- "*" Lesson : conducted_by
    Room "1" <-- "*" Lesson : hosted_in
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
    Start([Grace Initiates 'Book New Lesson Slot']) --> Input["Select Student, Select Target Enrollment (Instrument), Pick Teacher, Room, Date, & Time"]
    
    Input --> FetchSchedule

    FetchSchedule --> CheckTeacher{"Is Teacher already booked\nduring this timeframe?"}
    
    CheckTeacher -- Yes --> ErrTeacher["Render Terminal Alert:\n'Operational Blocked: Teacher is already booked!'"] --> EndError2([Halt Process])
    
    CheckTeacher -- No --> FetchRoom["Scan Master Registry for Overlapping Room Allocations"]
    
    FetchRoom --> CheckRoom{"Is selected Room already\noccupied during this timeframe?"}
    
    CheckRoom -- Yes --> ErrRoom["Render Terminal Alert:\n'Operational Blocked: Room is already allocated!'"] --> EndError3([Halt Process])
    
    CheckRoom -- No --> Instantiate["Instantiate New Lesson Object & Link to EnrollmentId, TeacherId, and RoomId"]
    Instantiate --> Commit["Commit Transaction Records to Persistent Data Layer (Lessons.csv)"]
    Commit --> Success["Display Message:\n'Lesson scheduled successfully!'"] --> EndSuccess([Terminated Successfully])
```

### Student Level Progression Validation Workflow (UC-4)

```mermaid
graph TD
    Start([Grace Selects 'Promote Student Skill Level']) --> Input["Select Student, Select Target Enrollment (Instrument)"]
    Input --> FetchProfile["Fetch Enrollment Record From Database"]
    
    FetchProfile --> CheckExist{"Does Enrollment record exist?"}
    CheckExist -- No --> ErrExist["Display Error:\n'Enrollment record not found'"] --> End1([Halt Process])
    
    CheckExist -- Yes --> ReadFlag["Read 'InstructorApproved' Boolean Flag on Enrollment"]
    
    ReadFlag --> CheckFlag{"Is flag value == TRUE?"}
    
    CheckFlag -- No --> Deny["Block Tier Level Alteration Request\nRender Warning: 'Promotion Denied: Missing Sign-off'"] --> End2([Halt Process])
    
    CheckFlag -- Yes --> CheckMax{"Is CurrentLevel at System Maximum (e.g., 10)?"}
    
    CheckMax -- Yes --> ErrMax["Display Message:\n'Student is already at maximum tier level for this instrument'"] --> End3([Halt Process])
    
    CheckMax -- No --> Advance["Advance 'CurrentLevel' to Next Tier\nReset 'InstructorApproved' to FALSE"]
    Advance --> Commit["Commit Updated Enrollment Modifications to Database (Enrollments.csv)"]
    Commit --> Success["Display Confirmation:\n'Student instrument level successfully promoted!'"] --> EndSuccess([Terminated Successfully])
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
 > Teacher Available/No Leave?  [ PASS ]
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
 > [ TCH-004 ] John Doe (Piano) - $45.00/hr
   [ TCH-005 ] Jane Smith (Violin) - $50.00/hr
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
 > Charlie Brown (STU-108) - Balance: $150.00 DUE
   Alice Johnson (STU-101) - Balance: $0.00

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

    subgraph UI_Layer ["GraceMusic.UI (Presentation & Composition Root)"]
        ConsoleUI["ConsoleUI\n(Bootstrapper / Main Menu)"]:::ui
        Screens["Screens\n(SchedulingScreen, ProgressionScreen, PaymentScreen, RegistryScreen)"]:::ui
    end

    subgraph Core_Layer ["GraceMusic.Core (Business Rules)"]
        Services["Domain Services\n(SchedulingService, ProgressionService, FinancialService)"]:::core
        Interfaces["Interfaces\n(IRepository<T>)"]:::core
        Models["Domain Models\n(Student, Enrollment, Lesson, Teacher, Room, Payment)"]:::core
    end

    subgraph Infra_Layer ["GraceMusic.Infrastructure (Data Access)"]
        FileRepo["Repositories\n(FileRepository<T>)"]:::infra
    end

    subgraph Storage ["File System"]
        CSV[("CSV Flat Files\n(students.csv, enrollments.csv, lessons.csv, payments.csv, etc.)")]:::files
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
    FileRepo <--> CSV
```

