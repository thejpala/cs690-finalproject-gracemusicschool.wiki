## Domain Model

```mermaid
classDiagram
    direction TB

    class SkillLevel {
        <<enumeration>>
        BEGINNER
        INTERMEDIATE
        ADVANCED
    }

    class Student {
        -String studentId
        -String name
        -String contactInfo
        -SkillLevel currentLevel
        -Boolean instructorProgressApproval
        +isApprovedForPromotion() Boolean
    }

    class Teacher {
        -String teacherId
        -String name
        -String instrumentSpecialty
        +isAvailable(DateTime date, TimeSpan time) Boolean
    }

    class AvailabilitySlot {
        -DayOfWeek dayOfWeek
        -TimeSpan startTime
        -TimeSpan endTime
    }

    class Room {
        -String roomNumber
        +isDoubleBooked(DateTime date, TimeSpan time) Boolean
    }

    class Lesson {
        -String lessonId
        -DateTime scheduledTimestamp
        -int durationMinutes
    }

    class Payment {
        -String paymentId
        -DateTime datePaid
        -double amount
        -String coverageMonth
    }

    %% Relationships
    Teacher "1" *-- "1..*" AvailabilitySlot : maintains
    Student "1" *-- "0..*" Payment : makes
    Lesson "*" --> "1" Student : enrolls
    Lesson "*" --> "1" Teacher : conducted_by
    Lesson "*" --> "1" Room : hosted_in
```
---

## Activity Diagram

### Lesson Scheduling Validation Workflow (UC-1 / UC-3)

```mermaid
graph TD
    Start([Grace Initiates 'Book New Lesson Slot']) --> Input["Pick Student, Pick Teacher, Pick Room, Date, & Time"]
    Input --> FetchHours["Fetch Selected Teacher's Profile & Base Operating Hours"]
    
    FetchHours --> CheckHours{"Is target time within\nTeacher's operating hours?"}
    
    CheckHours -- No --> ErrHours["Display Error:\n'Target time falls outside Teacher availability hours'"] --> EndError1([Halt Process])
    
    CheckHours -- Yes --> FetchSchedule["Scan Master Registry for Overlapping Teacher Bookings"]
    
    FetchSchedule --> CheckTeacher{"Is Teacher already booked\nduring this timeframe?"}
    
    CheckTeacher -- Yes --> ErrTeacher["Render Terminal Alert:\n'Operational Blocked: Teacher is already booked!'"] --> EndError2([Halt Process])
    
    CheckTeacher -- No --> FetchRoom["Scan Master Registry for Overlapping Room Allocations"]
    
    FetchRoom --> CheckRoom{"Is selected Room already\noccupied during this timeframe?"}
    
    CheckRoom -- Yes --> ErrRoom["Render Terminal Alert:\n'Operational Blocked: Room is already allocated!'"] --> EndError3([Halt Process])
    
    CheckRoom -- No --> Instantiate["Instantiate New Lesson Object & Link Entity References"]
    Instantiate --> Commit["Commit Transaction Records to Persistent Data Layer"]
    Commit --> Success["Display Message:\n'Lesson scheduled successfully!'"] --> EndSuccess([Terminated Successfully])
```

### Student Level Progression Validation Workflow (UC-4)

```mermaid
graph TD
    Start([Grace Selects 'Promote Student Skill Level']) --> Input["Pick Student"]
    Input --> FetchProfile["Fetch Student Profile Record From Database"]
    
    FetchProfile --> CheckExist{"Does Student profile exist?"}
    CheckExist -- No --> ErrExist["Display Error:\n'Student record not found'"] --> End1([Halt Process])
    
    CheckExist -- Yes --> ReadFlag["Read 'instructorProgressApproval' Boolean Flag State"]
    
    ReadFlag --> CheckFlag{"Is flag value == TRUE?"}
    
    CheckFlag -- No --> Deny["Block Tier Level Alteration Request\nRender Warning: 'Promotion Denied: Missing Sign-off'"] --> End2([Halt Process])
    
    CheckFlag -- Yes --> CheckMax{"Is currentLevel == ADVANCED?"}
    
    CheckMax -- Yes --> ErrMax["Display Message:\n'Student is already at maximum tier level'"] --> End3([Halt Process])
    
    CheckMax -- No --> Advance["Advance 'currentLevel' to Next Tier\nReset 'instructorProgressApproval' to FALSE"]
    Advance --> Commit["Commit Updated Profile Modifications to Database"]
    Commit --> Success["Display Confirmation:\n'Student successfully promoted!'"] --> EndSuccess([Terminated Successfully])
```

## UI Designs (Console Terminal Layout Mockups)

### Main System Menu
```
============================================================
              GRACE'S MUSIC SCHOOL ADMIN v1.0              
============================================================
  1. Manage Schedule (Bookings)
  2. Manage Student Progression & Enrollment
  3. Manage School Records (Teachers/Rooms/Instruments)
  4. Process Payments & Financials
  5. Daily Master Schedule Summary
  ----------------------------------------------------------
  9. Exit Application
============================================================
Enter Selection [1-9]: _
```

### Lesson Scheduling (UC-1 / UC-3)

```
------------------------------------------------------------
 PORTAL: LESSON SCHEDULING
------------------------------------------------------------
 Student ID   : [ STU-108    ]  Instrument : [ Piano    ]
 Teacher ID   : [ TCH-001    ]  Room ID    : [ RM-A2    ]
 Date (YYYY-MM-DD) : [ 2026-06-20 ]
 Time (HH:MM)      : [ 16:00 ]

 [ VALIDATION GUARDRAILS ]
 > Student Enrolled in Piano?   [ PASS ]
 > Teacher Available/No Leave?  [ PASS ]
 > Room Conflict?               [ PASS ]

 [ A ] Attempt Booking   [ B ] Back to Main Menu
------------------------------------------------------------
```
### Student Progression (UC-4)

```
------------------------------------------------------------
 PORTAL: STUDENT PROGRESSION & MILESTONES
------------------------------------------------------------
 Target Student : [ STU-108 ] | Name: Charlie Brown
------------------------------------------------------------
 | Instrument | Current Level | Instructor Approved |
 |------------|---------------|---------------------|
 | Piano      | BEGINNER      | [X] YES             |
 | Guitar     | INTERMEDIATE  | [ ] NO              |
------------------------------------------------------------

 [ P ] Promote Piano Level
 [ I ] Initialize New Instrument Enrollment
 [ B ] Back to Main Menu
------------------------------------------------------------
```

### School Records Admin (UC-6)
```
------------------------------------------------------------
 PORTAL: SCHOOL RECORDS ADMINISTRATION
------------------------------------------------------------
 [1] Manage Teachers  [2] Manage Rooms  [3] Manage Instruments
 
 Registry ID   : [ TCH-004       ]
 Entity Name   : [ John Doe      ]
 Instrument    : [ Piano         ]
 Available Hrs : [ 15:00 ] - [ 19:00 ]

 [ S ] Save Changes  [ D ] Delete Record  [ G ] Generate New ID
 [ B ] Back to Main Menu
------------------------------------------------------------
```

### Financial Ledger (UC-2)

```
------------------------------------------------------------
 PORTAL: FINANCIAL LEDGER
------------------------------------------------------------
 Student ID    : [ STU-108       ]
 Amount Paid   : [ 150.00        ]
 Coverage Month: [ 2026-06       ]
 
 Status: [ OK - BALANCE ZERO ]
 
 [ R ] Record Payment
 [ B ] Back to Main Menu
------------------------------------------------------------
```
---
## Architecture Diagram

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
    %% Component Styles
    classDef ui fill:#e1f5fe,stroke:#01579b;
    classDef service fill:#fff3e0,stroke:#e65100;
    classDef dal fill:#e8f5e9,stroke:#1b5e20;
    classDef storage fill:#eceff1,stroke:#263238;

    subgraph UI_Layer [Presentation Layer: Console Terminal]
        UI["Main Menu & Screen Renderers"]:::ui
        Router["Input Router & Nav Controller"]:::ui
    end

    subgraph Business_Layer [Business Logic Layer: Services]
        SchedSvc["Scheduling Engine\n(Conflict Validation)"]:::service
        ProgSvc["Progression Service\n(Skill Tracking)"]:::service
        FinSvc["Payment Ledger Service"]:::service
    end

    subgraph DAL_Layer [Data Access Layer: File I/O Repository]
        Repo["Generic File Repository\n(CSV/JSON Parser)"]:::dal
        IDGen["ID Generation Service\n(Max-ID Scan Logic)"]:::dal
    end

    subgraph Storage_Layer [Persistent Storage: Flat Files]
        CSV_Files[("CSV Files:\n- Students.csv\n- Lessons.csv\n- Teachers.csv\n- Payments.csv\n- Progression.csv\n- Availability.csv")]:::storage
    end

    %% Wiring
    UI --> Router
    Router --> SchedSvc
    Router --> ProgSvc
    Router --> FinSvc
    
    SchedSvc & ProgSvc & FinSvc --> Repo
    Repo --> IDGen
    Repo <--> CSV_Files
```

