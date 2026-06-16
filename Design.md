## Domain Model

```mermaid
classDiagram
    %% Entities
    class Student {
        String studentId
        String name
        String contactInfo
    }

    class Teacher {
        String teacherId
        String name
        String instrumentSpecialty
    }

    class LessonType {
        String lessonTypeId
        String instrumentName
        double hourlyRate
    }

    class AvailabilitySlot {
        String teacherId
        DayOfWeek day
        TimeSpan startTime
        TimeSpan endTime
        Boolean isLeaveMarker
    }

    class StudentProgression {
        String studentId
        String lessonTypeId
        SkillLevel currentLevel
        Boolean instructorProgressApproval
    }

    class Room {
        String roomNumber
    }

    class Lesson {
        String lessonId
        String studentId
        String teacherId
        String roomNumber
        String lessonTypeId
        DateTime scheduledTimestamp
        int durationMinutes
    }

    class Payment {
        String paymentId
        String studentId
        String coverageMonth
        DateTime datePaid
        double amount
    }

    %% Relationships
    Lesson --> Student : "books"
    Lesson --> Teacher : "taught by"
    Lesson --> Room : "held in"
    Lesson --> LessonType : "type"
    Student "1" *-- "*" StudentProgression : "tracks"
    Teacher "1" *-- "*" AvailabilitySlot : "defines"
    Student "1" -- "0..*" Payment : makes
```
---

## Activity Diagram

### Lesson Scheduling Validation Workflow (UC-1 / UC-3)

```mermaid
graph TD
    Start([Grace Initiates 'Book New Lesson Slot']) --> Input["Select Student, Teacher, Room, Date, Time, & Instrument"]
    
    %% Step 1: Progression Check
    Input --> CheckProg["Fetch Progression.csv for Student + Instrument"]
    CheckProg --> ValidProg{"Does record exist?"}
    ValidProg -- No --> ErrProg["Display Error:\n'Student not enrolled in this instrument'"] --> EndError0([Halt Process])
    
    %% Step 2: Teacher Availability
    ValidProg -- Yes --> FetchAvailability["Scan Availability.csv for Teacher's Hours & Leave Markers"]
    FetchAvailability --> CheckConflict{"Outside hours OR\nHas Leave Marker?"}
    CheckConflict -- Yes --> ErrHours["Display Error:\n'Teacher is unavailable or on leave'"] --> EndError1([Halt Process])
    
    %% Step 3: Teacher Overlap
    CheckConflict -- No --> ScanLessonsTeacher["Scan Lessons.csv for Teacher Overlaps"]
    ScanLessonsTeacher --> CheckTeacherConflict{"Teacher already booked\nat this time?"}
    CheckTeacherConflict -- Yes --> ErrTeacher["Display Error:\n'Teacher is already booked'"] --> EndError2([Halt Process])
    
    %% Step 4: Room Overlap
    CheckTeacherConflict -- No --> ScanLessonsRoom["Scan Lessons.csv for Room Overlaps"]
    ScanLessonsRoom --> CheckRoomConflict{"Room already booked\nat this time?"}
    CheckRoomConflict -- Yes --> ErrRoom["Display Error:\n'Room is already occupied'"] --> EndError3([Halt Process])
    
    %% Step 5: Finalize
    CheckRoomConflict -- No --> Instantiate["Create Lesson Object (Includes StudentID, TeacherID, RoomID, TypeID)"]
    Instantiate --> Commit["Append to Lessons.csv"]
    Commit --> Success(["Lesson Created Successfully"])
```

### Student Level Progression Validation Workflow (UC-4)

```mermaid
graph TD
    Start([Grace Selects 'Promote Student']) --> Input["Pick Student & Instrument/LessonType"]
    Input --> FetchProg["Fetch record from Progression.csv (StudentID + LessonTypeID)"]
    
    FetchProg --> CheckExist{"Record found?"}
    CheckExist -- No --> ErrExist["Display Error:\n'No progression record for this instrument'"] --> End1([Halt Process])
    
    CheckExist -- Yes --> CheckFlag{"Is 'instructorProgressApproval' TRUE?"}
    
    CheckFlag -- No --> Deny["Display Error:\n'Promotion Denied: Instructor sign-off missing'"] --> End2([Halt Process])
    
    CheckFlag -- Yes --> CheckMax{"Is Level == ADVANCED?"}
    
    CheckMax -- Yes --> ErrMax["Display Error:\n'Already at max level'"] --> End3([Halt Process])
    
    CheckMax -- No --> Update["Update Level & Reset Approval to FALSE"]
    Update --> Commit["Save changes to Progression.csv"]
    Commit --> Success(["Student Promoted!"])
```

### Admin Registry Update (Add/Update Teacher, Room, LessonType)

```mermaid
graph TD
    Start([Admin Requests 'Create New Entity']) --> Input["Enter Details (ID, Name, etc.)"]
    Input --> LoadFile["Open Registry File (Teachers.csv, Rooms.csv, or LessonTypes.csv)"]
    
    LoadFile --> CheckID{"Does ID already exist?"}
    
    CheckID -- Yes --> ErrID["Display Error:\n'ID already in use'"] --> EndError([Halt Process])
    
    CheckID -- No --> Validate["Verify data format"]
    Validate --> Commit["Append record to Registry File"]
    Commit --> Success(["Entity Created Successfully"])
```

### Student Payment Processing (UC-2)

```mermaid
graph TD
    Start([Grace Initiates 'Record Payment']) --> Input["Pick Student, Enter Month, Enter Amount"]
    Input --> CheckStudent["Check Students.csv for existence"]
    
    CheckStudent -- Not Found --> Err["Display Error:\n'Student not found'"] --> EndError([Halt Process])
    
    CheckStudent -- Exists --> CheckDup{"Already paid for this month?"}
    
    CheckDup -- Yes --> ErrDup["Display Warning:\n'Payment already recorded for this month'"] --> EndDup([Halt Process])
    
    CheckDup -- No --> Commit["Create Payment Object\nAppend to Payments.csv"]
    Commit --> Success(["Payment Recorded Successfully"])
```

### Student Progression Initial Setup (Initialization)
```mermaid
graph TD
    Start([Grace Initiates 'Register Instrument for Student']) --> Input["Select Student & Instrument Type"]
    Input --> CheckRegistry{"Is Instrument Valid?"}
    
    CheckRegistry -- No --> Err["Error: 'Unknown Instrument'"] --> End([Halt])
    
    CheckRegistry -- Yes --> CheckExist{"Already enrolled in\nthis instrument?"}
    
    CheckExist -- Yes --> ErrExist["Error: 'Already enrolled'"] --> End
    
    CheckExist -- No --> Create["Set Initial Level: BEGINNER\nSet Approval: FALSE"]
    Create --> Commit["Append to Progression.csv"]
    Commit --> Success(["Progression Initialized"])
```
---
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