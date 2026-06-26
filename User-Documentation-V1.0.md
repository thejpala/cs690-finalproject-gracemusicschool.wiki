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

## 4. Module 2: School Registry & Enrollments

### 4.1 Manage Teachers
* **View Roster**: Displays all instructors, their primary musical specialty, and their custom active operational hour configuration.
* **Add New Teacher**: Prompts for name, instrument specialty (utilizing the dynamic instrument catalog), baseline hourly pay rate, and weekly operational hours (defaults to `09:00-17:00` if skipped).
* **Edit Weekly Hours**: Select an instructor to re-configure their weekly operational bounds (e.g., modifying a shift to `13:00-21:00`).

### 4.2 Manage Rooms
* **View Facilities**: Lists all operational instructional rooms and individual structural room capacities.
* **Add New Room**: Generates a new facility entry by prompting for a user-friendly room name and its student capacity limit.

### 4.3 Manage Instruments
* Review the active catalog of taught instruments. Adding a new entry here expands options across teacher specialties and student enrollments instantly.

### 4.4 Manage Students & Enrollments
The system treats student identity and individual instrument training independently. A single student can be enrolled in multiple separate instruments at entirely different skill levels.
* **Add New Student**: Input the student's name and primary contact number. The system will auto-generate a sequential tracking key (`STU-001`, `STU-002`, etc.).
* **Initial Enrollment**: Upon saving a new student, the system prompts you to immediately bind them to an initial instrument enrollment using our interactive selector, establishing their starting tier level.
* **Enroll Existing Student**: Select an established student from the dropdown list, choose an instrument from the catalog, and define their starting training level. The system blocks duplicate enrollments for the exact same instrument.