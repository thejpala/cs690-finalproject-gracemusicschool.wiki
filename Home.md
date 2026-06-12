# Assigned Scenario

Scenario 33 of 48

A Day in the Life of Grace
Morning
Grace opens the small music school where students take piano, guitar, and voice lessons. A parent calls asking for a beginner piano slot after school, but Grace is not sure which teachers are available. “I can’t schedule a lesson unless I know the teacher is free,” she thinks.

Late Morning
A guitar teacher asks whether a student has paid for this month’s lessons. Grace checks a notebook but only finds last month’s payment note. “A student should not be marked current unless the payment is actually recorded,” she says.

Lunch
During lunch, Grace reviews lesson rooms. Two teachers appear to be using Room 2 at the same time. “Even if the teachers are available, the room also has to be available,” she realizes.

Afternoon
A student wants to switch from beginner guitar to intermediate guitar. Grace hesitates because the teacher had mentioned the student still struggles with basic chords. “Moving levels should depend on progress, not just time spent,” she thinks.

Evening
Before closing, Grace reviews the schedule for tomorrow. Some students need makeup lessons, one teacher has a conflict, and one room is double-booked. “We need one simple way to manage teachers, rooms, payments, levels, and lesson schedules,” she thinks.

# Requirements Specification Document: Grace's Music School Administration System

## 1. Business Requirement (BR)

* **BR-1:** Centralize and streamline music school administration into a unified system to help streamline school operations including completely eliminating room and teacher double-bookings, reducing operational scheduling conflicts to zero and improving overall administrative efficiency by 25% within four months of system deployment.

---

## 2. Use Cases (UC)


**UC-1: Schedule a Lesson** 

&emsp; *Description:* Allows the user to book a lesson for a student with a specific teacher at a given time slot.


**UC-2: Manage Student Payment Status** 

&emsp; *Description:* Allows tracking and recording monthly payments to ensure accounts remain active and current.


**UC-3: Allocate Lesson Rooms** 

&emsp; *Description:* Restricts lesson scheduling to valid, non-overlapping physical classroom allocations.


**UC-4: Evaluate Student Level Progression** 

&emsp; *Description:* Governs student tier promotions based on instructor milestones and evaluations rather than time elapsed.


**UC-5: Generate Daily Schedule Overview** 

&emsp; *Description:* Compiles a single comprehensive, consolidated overview screen showing all commitments for the next operational day.


**UC-6: Administer School Records (Rooms, Teachers, Students, and Availability)** 

&emsp; *Description:* Gives administrators the ability to manage base entity datasets (CRUD operations) and define unique baseline operational parameters.

---

## Functional Requirements
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/1
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/2
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/3
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/4
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/5
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/6
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/7
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/8
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/9
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/10
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/11
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/12
- https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/13

---
## 4. Non-Functional Requirements (NFR)

* **Reliability (NFR-1):** The application must validate data inputs with 100% accuracy, ensuring that conflicting database mutations (such as overlapping room or teacher assignments) are completely blocked under all conditions.
    * *Justification:* Grace’s primary stressor is the administrative instability caused by errors in her manual notebook system. If the system fails to perfectly protect scheduling records from conflicts, the core business objective (BR-1) cannot be met.

---

## 5. Project Constraints

1.  **UI Constraint:** The User Interface must be entirely text-based and console-driven (Command Line Interface).
2.  **Technical Constraint:** The application must be built using the latest version of the **.NET** framework.

---

## 6. System Prototype & Navigation Flow

### Navigation Architecture

```mermaid
graph TD
    %% Main Entry Route
    MAIN[Main Menu Screen] --> UC5[1. View Daily Summary]
    MAIN --> UC1[2. Lessons & Scheduling]
    MAIN --> UC2[3. Student Payments]
    MAIN --> UC4[4. Levels & Progression]
    MAIN --> UC6[5. School Records Admin]
    MAIN --> EXIT([6. Exit System])

    %% 1. Daily Summary Navigation
    UC5 --> UC5_1[View Schedule Timeline & Action Items]

    %% 2. Scheduling Navigation
    UC1 --> UC1_1[Check Teacher Availability]
    UC1 --> UC1_2[Book New Lesson Slot]

    %% 3. Payments Navigation
    UC2 --> UC2_1[Record Student Payment]
    UC2 --> UC2_2[View Overdue Accounts List]

    %% 4. Progression Navigation
    UC4 --> UC4_1[View Student Profiles & Flags]
    UC4 --> UC4_2[Update Instructor Approval Flag]
    UC4 --> UC4_3[Promote Student Level]

    %% 5. Admin Navigation
    UC6 --> UC6_1[Manage Teachers & Work Hours]
    UC6 --> UC6_2[Manage Student Rosters]
    UC6 --> UC6_3[Manage Physical Classrooms]
```
### Screen Prototypes

```
========================================================
             GRACE'S MUSIC SCHOOL ADMIN v1.0            
========================================================
[1] View Daily Master Schedule Summary
[2] Manage Lessons & Schedule a Slot
[3] Track & Record Student Payments
[4] Manage Student Levels & Progression
[5] School Records Administration (Teachers, Rooms, Students)
[6] Exit System
--------------------------------------------------------
Enter Option (1-6): -
```

```
================================================================================
                 [1] DAILY MASTER SCHEDULE SUMMARY
================================================================================
 Enter Date to View (YYYY-MM-DD): 2026-06-12

 Time Slot      Student Name       Teacher Name       Instrument    Room
 -----------------------------------------------------------------------
 03:00 - 04:00  Alice Smith         John Doe           Piano         Room 1
 04:00 - 05:00  Bob Jones           John Doe           Piano         Room 1
 04:00 - 05:00  Charlie Brown       Jane Vance         Guitar        Room 2
 05:15 - 06:15  [Unassigned Makeup] Jane Vance         Guitar        Room 2
 -----------------------------------------------------------------------
 [1] Look Up Another Date
 [2] Return to Main Menu
--------------------------------------------------------------------------------
 Enter Option (1-2): _
```
```
================================================================================
                       [2] MANAGE LESSONS & SCHEDULING
================================================================================
 [1] Check Teacher Availability Slots 
 [2] Book New Lesson Slot             
 [3] Cancel/Remove Scheduled Lesson
 [4] Return to Main Menu
--------------------------------------------------------------------------------
 Enter Option (1-4): 2

 --- BOOK NEW LESSON SLOT ---
 Pick Student: STU-102 (Alice Smith)
 Pick Teacher: TCH-004 (John Doe)
 Pick Room Number: 1
 Enter Date (YYYY-MM-DD): 2026-06-12
 Enter Start Time (HH:MM - 24hr): 16:00
 Enter End Time (HH:MM - 24hr): 17:00

 Press any key to retry scheduling...
```
```
================================================================================
                          [3] STUDENT PAYMENTS PORTAL
================================================================================
 [1] Record New Student Payment      
 [2] View Overdue Accounts Roster    
 [3] Return to Main Menu
--------------------------------------------------------------------------------
 Enter Option (1-3): 1

 --- RECORD NEW STUDENT PAYMENT ---
 Pick Student: STU-105
 Enter Payment Date (YYYY-MM-DD): 2026-06-11
 Enter Amount Paid ($): 150.00
 Pick Coverage Month: June

 Processing... Success! 
 Account status for Student is: CURRENT

 Press any key to return...
```

```
================================================================================
                       [4] STUDENT LEVELS & PROGRESSION
================================================================================
 [1] View Student Profile & Milestones  
 [2] Promote Student Skill Level        
 [3] Return to Main Menu
--------------------------------------------------------------------------------
 Enter Option (1-3): 2

 --- PROMOTE STUDENT SKILL LEVEL ---
 Pick Student: Charlie Brown
 Current Level: Beginner Guitar
 Instructor Progress Sign-off Flag: [NOT APPROVED] (Struggles with basic chords)

 Action: Attempting Promotion to 'Intermediate Guitar'...

 -> Promotion Denied. Level advancement depends explicitly on instructor progress 
    sign-off, not time elapsed. Flag must be toggled to 'Approved' by teacher.

 Press any key to return...
```

```
================================================================================
                       [5] SCHOOL RECORDS ADMINISTRATION
================================================================================
 [1] Manage Teacher Profiles & Hours       
 [2] Manage Student Rosters                
 [3] Manage Physical Classrooms / Rooms    
 [4] Return to Main Menu
--------------------------------------------------------------------------------
 Enter Option (1-4): 1

 ----- MANAGE TEACHER PROFILES & HOURS -----
  [1] Create New Teacher Profile
  [2] View / Update Existing Teacher Profile
  [3] Edit Weekly Operational Availability Hours 
  [4] Archive / Delete Teacher Record          
  [5] Back to Admin Menu
 -------------------------------------------------------------------------------
  Enter Option (1-5): 4

  Pick Teacher to Archive/Delete: John Doe

  ❌ ACTION BLOCKED:
  -> Cannot archive or delete 'John Doe'. This teacher is currently linked to 
     active, upcoming schedule dependencies in the master registry.
     
  Press any key to return...
```

## 7. Prioritization & Strategic Matrix

Using requirements engineering best practices, requirements are prioritized by logical technical dependencies and importance to Grace's workflow.

| Priority | Requirement Identifier | Description | Strategic Reasoning |
| :--- | :--- | :--- | :--- |
| **High** (Core MVP / Blocker) | <br>FR-6.1, FR-6.2| **Entity CRUD Engine & Teacher Availability Configurations** | **Data Foundation:** This acts as a hard prerequisite for all scheduling logic. The application cannot validate or book slots until teachers, operational hours, students, and physical rooms are programmatically declared in the registry. |
| **High** (Core MVP) | <br>FR-1.1, FR-1.2<br>FR-3.1, FR-3.2<br>NFR-1| **Scheduling & Room Allocation Logic Engines** | **Core Business Goal:** Directly addresses Grace's primary operational crisis (accidental double-bookings and lack of real-time visibility into teacher availability). These are implemented concurrently with the data layer. |
| **Medium** (Secondary) | <br>FR-2.1, FR-2.2<br>FR-5.1, FR-5.2 | **Payment Tracking & Proactive Action Items Audit Panel** | **High Administrative Value:** Replaces Grace's unreliable paper notebook tracking system and automatically parses scheduling exceptions for the upcoming workday. It heavily depends on the foundational data models built in the High Priority tier. |
| **Low** (Enhancement) | <br>FR-4.1, FR-4.2, FR-4.3 | **Student Progression, Level Tracking & Flag Overrides** | **Isolated Domain:** While valuable for determining lesson curriculum suitability, level tracking and teacher sign-off flags have no immediate mechanical impact on calendar conflicts. This module can safely be deferred to a subsequent feature release without disrupting the core MVP launch. |