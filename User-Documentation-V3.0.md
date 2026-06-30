# Grace's Music School - Comprehensive User Guide (v1.0.0)

## 1. Introduction & Core Philosophy
Welcome to the administrative control portal for Grace's Music School. This application has been designed around a **Zero-Error Architecture**. Instead of allowing data entry mistakes and displaying error messages afterward, the application uses a proactive constraint-solving engine that completely eliminates data conflicts, invalid time allocations, and double-bookings by dynamically filtering options before they can be selected.

---

## 2. System Navigation Controls
The application utilizes an interactive, menu-driven interface. You do not need to type option numbers or raw IDs.
* **Up / Down Arrow Keys**: Navigate through lists of menus, students, teachers, instruments, and time slots.
* **Enter Key**: Confirm your active selection.
* **Universal Abort (Type 'cancel')**: At any text entry screen, typing `cancel` will immediately terminate the operation without writing data to disk, safely returning you to the preceding menu.
* **Dropdown Abort (< Cancel / Go Back >)**: Every selection list includes a dedicated exit option at the bottom to abort the process safely.

---
#Iteration 1
---
Adding module 2 first so that the crucial data entry happens before using the application.

## 4. Module 2: School Registry & Enrollments

### 4.1 Manage Teachers
* **Add New Teacher**: Prompts for name, instrument specialty (utilizing the dynamic instrument catalog), baseline hourly pay rate, and weekly operational hours (defaults to `09:00-17:00` if skipped).
* **Edit Weekly Hours**: Select an instructor to re-configure their weekly operational bounds (e.g., modifying a shift to `13:00-21:00`).

### 4.2 Manage Rooms
* **Add New Room**: Generates a new facility entry by prompting for a user-friendly room name and its student capacity limit.

### 4.3 Manage Instruments
* Adding a new entry here expands options across teacher specialties and student enrollments instantly.

### 4.4 Manage Students & Enrollments
The system treats student identity and individual instrument training independently. A single student can be enrolled in multiple separate instruments at entirely different skill levels.
* **Add New Student**: Input the student's name and primary contact number. The system will auto-generate a sequential tracking key (`STU-001`, `STU-002`, etc.).
* **Initial Enrollment**: Upon saving a new student, the system prompts you to immediately bind them to an initial instrument enrollment using our interactive selector, establishing their starting tier level.
* **Enroll Existing Student**: Select an established student from the dropdown list, choose an instrument from the catalog, and define their starting training level. The system blocks duplicate enrollments for the exact same instrument.
 ---
## 3. Module 1: Lesson Scheduling & Management

### 3.1 Book a Lesson (Smart Schedule)
This workflow automates all school rules behind the scenes to guarantee a 100% valid lesson assignment.

1. **Select Student**: Choose from the list of registered students.
2. **Select Instrument/Enrollment**: The system dynamically scans the database and presents *only* the instruments that specific student is actively enrolled in, alongside their current tier level.
3. **Select Teacher**: The list of teachers is immediately filtered to include *only* instructors whose registered specialty matches the chosen instrument. 
4. **Select Room**: Choose from the available facility list.
5. **Input Date**: Enter the target date in `MM/DD/YYYY` format.
6. **Select Time Slot**: The system executes a real-time conflict sweep across your data. It generates 30-minute intervals bounded by the selected teacher's custom operational hours and automatically purges any times where:
   * The Teacher is already teaching another lesson.
   * The Room is occupied by another instructor.
   * The Student is attending another class.
7. **Confirmation**: Once selected, the system saves the record and assigns a unique tracking token (e.g., `LSN-b1c4a2ef`).

### 3.2 Check Teacher Availability Slots
Use this utility to check a specific instructor's open calendar windows without initiating a booking sequence.
* Select a teacher from the interactive list.
* Input the target date.
* The console will output a clean list of all remaining open 30-minute blocks matching that teacher's specific profile availability boundaries.

### 3.3 Cancel/Remove Scheduled Lesson
* Select this option to view an ordered master ledger of all upcoming lessons across the school.
* Select the targeted lesson block and press `Enter`.
* Confirm the removal prompt. The lesson is expunged, instantly freeing up the student, teacher, and room for future bookings.

---

---
#Iteration 2
---
Functional Requirements

FR-2.1 Recording payment details https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/3

FR-2.2 Dynamic payment status resolution https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/4

FR-5.1 Displaying master schedules https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/10

FR-5.2 Displaying actionable exceptions on schedule load https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/11


Understanding Data:
### Teachers:

```
  ID      │ Name             │ Specialty │ Rate   │ Base Hours  │
├─────────┼──────────────────┼───────────┼────────┼─────────────┤
│ TCH-001 │ Alice Keys       │ Piano     │ $50.00 │ 09:00-17:00 │
│ TCH-002 │ Jimi Hendrix     │ Guitar    │ $55.00 │ 10:00-18:00 │
│ TCH-003 │ Niccolo Paganini │ Violin    │ $60.00 │ 12:00-20:00 │
│ TCH-004 │ Will Smith       │ Piano     │ $50.00 │ 09:00-17:00 │
│ TCH-005 │ Chris Peter      │ Guiter    │ $55.00 │ 09:00-17:00 │
│ TCH-006 │ Peter Pan        │ Violin    │ $60.00 │ 09:00-17:00 │
╰─────────┴──────────────────┴───────────┴────────┴─────---------
```

#### Students, Enrollment and Payment Status:

```
╭─────────┬───────────────────┬───────────────────────────────┬────────────────╮
│ ID      │ Name              │ Active Enrollments            │ Billing Status │
├─────────┼───────────────────┼───────────────────────────────┼────────────────┤
│ STU-001 │ Kevin McCallister │ Piano (Lvl 1), Guitar (Lvl 2) │ OVERDUE        │
│ STU-002 │ Hermione Granger  │ Violin (Lvl 3)                │ CURRENT        │
│ STU-003 │ Miles Morales     │ Guitar (Lvl 1)                │ OVERDUE        │
╰─────────┴───────────────────┴───────────────────────────────┴────────────────╯
```

#### A make Up class request is already in place for 
Date: 07/15/2026
Student: Miles Morales
Instrument: Guiter

### There is a leave request is also already in place for
Date: 07/15/2026
Teacher: Alice Keys

#### Classes schedule

```
                  Schedule for July 15, 2026                  
╭───────┬────────────────────────┬──────────────┬────────────╮
│ Time  │ Room                   │ Teacher      │ Enrollment │
├───────┼────────────────────────┼──────────────┼────────────┤
│ 10:00 │ Studio A (Grand Piano) │ Alice Keys   │ ENR-001    │
│ 11:30 │ Studio B (Acoustic)    │ Jimi Hendrix │ ENR-002    │
╰───────┴────────────────────────┴──────────────┴────────────╯
```

If you want to test with existing data please use 07/15/2026 as the date during your use

---
### 4.1 Student Payments & Billing Portal
The Grace Music School system now features an automated, hybrid billing engine. The system automatically calculates a student's expected monthly tuition based on their active enrollments (defaulting to $100 per active instrument) and compares it against their recorded payments to dynamically flag their account as CURRENT or OVERDUE.

Viewing Billing Statuses:

From the Main Menu, select Option 2: Manage School Registry & Enrollments.

Select View Students & Status.

The system will display a clean table of all registered students, listing their active enrollments and their dynamic billing status for the current month.

Note: Statuses are color-coded (Green for CURRENT, Red for OVERDUE) for quick scanning.

### 4.2 Logging a Monthly Payment:

From the Main Menu, select Option 3: Student Payments Portal.

Select the student making the payment from the interactive dropdown.

The system will display the student's Expected Monthly Tuition based on their active enrollments.

Select the Coverage Month (e.g., "July") the payment applies to.

Enter the exact payment amount received.

The system will instantly log the transaction and update the student's status flag across the application.

### 5.1 Daily Master Schedule & Conflict Resolution
Administrators now have access to a proactive, chronological daily dashboard that not only displays the day's schedule but actively scans for scheduling conflicts (such as a teacher calling in sick or an unassigned makeup lesson) and provides a one-click resolution workflow.

Viewing the Master Schedule:

From the Main Menu, select Option 4: View Daily Master Schedule Summary.

Enter the target date (e.g., 07/15/2026).

The system will generate a chronological timeline of all confirmed lessons, displaying the Time, Room, Teacher, and corresponding Enrollment.

### 5.2 Resolving Pending Action Items:
If the system detects anomalies for the requested date, it will render an isolated [PENDING ACTION ITEMS] panel at the bottom of the screen. You will be prompted to resolve these conflicts immediately.

Handling a [TEACHER CONFLICT]:

Triggered when: A teacher logs an emergency leave that overlaps with an already scheduled lesson.

Resolution: The system will isolate the exact lesson affected and ask how you want to handle it. You can choose to find a Substitute Teacher (which keeps the lesson at the same time/room), completely remove the lesson so it can be manually rescheduled, or cancel it outright.

Handling an [UNASSIGNED MAKEUP]:

Triggered when: A student has requested a makeup lesson for the target date, but it has not yet been placed on the official schedule.

Resolution: The system will guide you through a smart-scheduling flow. It will automatically filter the Teacher list to only show staff who teach the requested instrument. Once you pick a Teacher and a Room, the constraint engine will generate a list of only available time slots, guaranteeing no double-bookings. Once scheduled, the alert is automatically cleared.

Logging Exceptions (Makeups & Sick Days):
To put exceptions on the radar so they appear on the Master Schedule:

Navigate to Option 1: Lesson Scheduling & Management.

Select Option 4: Log Teacher Leave to record a sick or emergency day.

Select Option 5: Log Student Makeup Request to log a future makeup date for a student.

---

## Iteration 3
---

Functional Requirements (FR)

FR-4.1 Viewing baseline student progress attributes https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/7

FR-4.2 Enforcing instructor approval for tier promotion https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/8

FR-4.3 Update Instructor Approval for Progression https://github.com/thejpala/cs690-finalproject-gracemusicschool/issues/9

### 6.1 Student Levels & Progression
The application tracks academic progress for every student on a per-instrument basis. Because skill levels dictate the curriculum, the system enforces a strict progression policy: A student cannot be promoted to the next tier without explicit sign-off from their instructor.

Viewing Progress Attributes:

From the Main Menu, select Option 5: Student Levels & Progression.

Select Option 1: View Student Progress Attributes.

The system will display a roster of all active enrollments, showing the student's name, their current instrument tier (e.g., "Level 1 Guitar"), and their Instructor Progress Approval flag ([APPROVED] or [NOT APPROVED]).

### 6.2 Updating the Instructor Approval Flag:
When an instructor informs administration that a student is ready to advance:

From the Progression menu, select Option 2: Update Instructor Progress Approval Flag.

Select the specific student and instrument enrollment from the dropdown.

Change the evaluation state from NOT APPROVED to APPROVED.

### 6.3 Promoting a Student:

From the Progression menu, select Option 3: Promote Student Skill Level.

Select the student/enrollment you wish to promote.

The Gatekeeper Engine:

If the student's flag is NOT APPROVED, the system will deny the promotion and keep the student at their current level.

If the student's flag is APPROVED, the system will successfully advance them to the next tier.

Note: Upon a successful promotion, the system automatically resets their approval flag back to NOT APPROVED for their new tier!