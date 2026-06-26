# Grace's Music School - Technical Development & Architecture Manual

## 1. Architectural Blueprint
The system is constructed around **Clean Architecture Principles**, ensuring decoupling between data ingestion frameworks, domain business rules, and consumer-facing presentation logic. The project is split into four decoupled assemblies within the .NET workspace ecosystem.

### 1.1 Project Layout & Component Separation
* **GraceMusic.Core**: The core domain engine. Houses foundational entity models (`Student`, `Teacher`, `Room`, `Enrollment`, `Lesson`), interface definitions (`IRepository<T>`), and core business calculators (`SchedulingService`). It has zero dependencies on data storage frameworks or presentation UI.
* **GraceMusic.Infrastructure**: The persistence abstraction engine. Contains file-based management routines, sequential string ID generators, and defensive parsing mechanisms (`CsvParser`, `FileRepository<T>`).
* **GraceMusic.UI**: The presentation boundary and application Composition Root. Built using `Spectre.Console` to translate application models into interactive stateful CLI components.
* **GraceMusic.Tests**: The isolated verification framework. Uses xUnit and Moq to validate domain logic isolation without touching live storage media.

---

## 2. File Database Schema Design
Data is persisted locally via standardized, human-readable flat CSV tables. The fields are mapped dynamically by the infrastructure layer using positional token matching.

| File Path | Entity Mapping | Column Ordinal Layout & Type Definitions |
| :--- | :--- | :--- |
| `data/students.csv` | `Student` | `0: Id (Str)`, `1: Name (Str)`, `2: Phone (Str)` |
| `data/teachers.csv` | `Teacher` | `0: Id (Str)`, `1: Name (Str)`, `2: Specialty (Str)`, `3: HourlyRate (Dec)`, `4: BaseHours (Str)` |
| `data/rooms.csv` | `Room` | `0: Id (Str)`, `1: Name (Str)`, `2: Capacity (Int)` |
| `data/instruments.csv`| `string` | `0: InstrumentName (Str)` |
| `data/enrollments.csv`| `Enrollment` | `0: Id (Str)`, `1: StudentId (Str)`, `2: Instrument (Str)`, `3: Level (Int)` |
| `data/lessons.csv` | `Lesson` | `0: Id (Str)`, `1: EnrollmentId (Str)`, `2: TeacherId (Str)`, `3: RoomId (Str)`, `4: LessonDate (DateTime/ISO)`, `5: TimeSlot (Str)` |

*Note: String encapsulation logic inside `CsvParser.cs` escapes programmatic text tokens containing literal inline commas via balanced inner double quotes.*

---

## 3. Core Constraints-Solver Algorithm
The programmatic heart of the system is `SchedulingService.GetAvailableTimeSlots()`. It uses a deterministic filter matrix to isolate and generate open operational windows:

```csharp
// High-Level Logical Loop Sequence
1. Parse runtime target Teacher's BaseHours ("HH:mm-HH:mm") into active TimeSpan boundaries.
2. Ingest file state tables for Lessons, matching specifically against target scheduling date.
3. Gather student-linked Enrollment ID matrix tokens to check their concurrent schedule.
4. Execute 30-minute incremental loop iterations across structural boundaries:
   - Check Teacher availability: dailyLessons.Any(l => l.TeacherId == tId && l.TimeSlot == current)
   - Check Room allocation: dailyLessons.Any(l => l.RoomId == rId && l.TimeSlot == current)
   - Check Student cross-booking: dailyLessons.Any(l => activeEnrollmentIds.Contains(l.EnrollmentId) && l.TimeSlot == current)
5. Only intervals surviving all three evaluation gates are added to the available selection pool.
```

## 4. Local Development Lifecycle Commands
4.1 Dependency Installation & Infrastructure Setups
Ensure you have the .NET SDK installed locally. Restore system dependencies using the package manager pipeline:

```
dotnet restore
```

4.2 Compile Project Solution
Build binaries across core, infrastructure, UI execution layers, and testing targets simultaneously:

```
dotnet build
```

4.3 Launch Native Application Suite
Execute the application entry point using target explicit project routing:
```
dotnet run --project GraceMusic.UI
```

## 5. Quality Assurance & Testing Framework
Unit tests utilize the AAA pattern (Arrange, Act, Assert). The data engine layer is mocked entirely using Moq, enabling full validation of validation boundaries, calculation logic, and cancellation states in absolute memory isolation.

To run the full test suite and verify architectural compliance:

```
dotnet test
```

