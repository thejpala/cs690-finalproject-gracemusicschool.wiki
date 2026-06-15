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

### Student Progression Workspace

```mermaid
graph TB
    subgraph UI_4 [================= PORTAL WORKSPACE: STUDENT LEVELS & PROGRESSION =================]
        direction TB
        Title["GRACE'S MUSIC SCHOOL ADMIN v1.0\n--------------------------------------------------------------"]
        InputBox["Search Target Student ID Lookup: [ STU-108          ]"]
        
        subgraph DataPanel ["System Record Metadata Response Data Frame"]
            direction TB
            D1["Student Identity Verified: Charlie Brown (Guitar)"]
            D2["Current Performance Baseline: Beginner Tier"]
            D3["Instructor Progress Sign-off: [X] APPROVED   |   [ ] NOT APPROVED"]
        end
        
        subgraph Actions ["Form Button Actions Grid"]
            direction LR
            B1["[ Execute Tier Level Promotion ]"]
            B2["[ Cancel and Return ]"]
        end
        
        Prompt["Enter Choice or Sub-Command Option Input: [ _ ]"]
    end

    Title --> InputBox --> DataPanel --> Actions --> Prompt
```

### Daily Master Schedule Summary UI Layout (UC-5)
```mermaid
graph TB
    subgraph UI_5 [================= SCREEN 1: DAILY MASTER SCHEDULE SUMMARY =================]
        direction TB
        Nav["[1] Look Up Another Date    |    [2] Resolve Action Items    |    [3] Main Menu"]
        Query["Target Date Query Filters: [ 2026-06-12 ]\n--------------------------------------------------------------"]
        
        subgraph Grid ["Chronological Text Timeline Data Matrix (FR-5.1)"]
            direction TB
            H["Time Slot     | Student Name   | Teacher Name   | Room Allocated"]
            R1["03:00 - 04:00 | Alice Smith    | John Doe       | Room 1"]
            R2["04:00 - 05:00 | Bob Jones      | John Doe       | Room 1"]
            R3["04:00 - 05:00 | Charlie Brown  | Jane Vance     | Room 2"]
        end
        
        subgraph AlertPanel ["⚠️ PENDING ACTION ITEMS TRACKING LOG (FR-5.2)"]
            direction TB
            A1["[!] 1 UNASSIGNED ITEM: Student 'Charlie Brown' needs a room/slot."]
            A2["[!] 1 ATTENDANCE CLASH: Teacher 'Jane Vance' has an active leave marker overlapping schedules."]
        end
    end

    Nav --> Query --> Grid --> AlertPanel
```

---
## Architecture Diagram

```mermaid
graph TD
    %% Component Style Classes
    classDef presentation fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef domain fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef dal fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;
    classDef db fill:#eceff1,stroke:#263238,stroke-width:2px;

    %% Presentation Layer
    subgraph Presentation ["Presentation UI Layer (Console Command Boundary)"]
        UI["TerminalUserInterface (Console System View)"]:::presentation
        AppRouter["MenuInputRouter (CLI Command Dispatcher)"]:::presentation
    end

    %% Domain Logic Layer
    subgraph Domain ["Domain Logic Layer (Core Music School Business Services)"]
        ScheduleManager["SchedulingValidationEngine\n(UC-1 / UC-3 Conflict Engine)"]:::domain
        PaymentManager["BillingStatusResolver\n(UC-2 Accounting Ledger)"]:::domain
        StudentManager["ProgressionAuditService\n(UC-4 Milestone Validator)"]:::domain
    end

    %% Data Access Layer
    subgraph DAL ["Data Access Layer (Repository System Abstractions)"]
        DataRepo["SchoolRecordRepository\n(Data Mutation Core)"]:::dal
        DbContext["DataStoreContext\n(Unit of Work Coordinator)"]:::dal
    end

    %% Persistent Storage Layer
    subgraph Storage ["Persistent Storage Layer"]
        FileStore[("JSON / SQL Persistent State File\n(Disk Data Streams)")]:::db
    end

    %% Wiring / System Communication Paths
    UI -->|Delivers String Keystrokes| AppRouter
    AppRouter -->|Invokes Booking Logic| ScheduleManager
    AppRouter -->|Queries Billing States| PaymentManager
    AppRouter -->|Triggers Override Flags| StudentManager

    ScheduleManager -->|Queries/Saves Calendar States| DataRepo
    PaymentManager -->|Reads Ledger Streams| DataRepo
    StudentManager -->|Mutates Class Profiles| DataRepo

    DataRepo -->|Stages Atomic Entities| DbContext
    DbContext -->|Asynchronously Serializes State Streams| FileStore
```