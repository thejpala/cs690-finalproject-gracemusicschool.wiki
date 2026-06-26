# Grace's Music School - System Deployment & Operations Manual

## 1. Target Environment Deployment Prerequisites
The deployment model operates on a cross-platform architecture requiring zero complex database engines or external server instances.

### 1.1 Supported Operating Systems
* Microsoft Windows 10 / 11 (x64, ARM64)
* Apple macOS 12.0 Monterey or higher (Intel / Apple Silicon)
* Linux Distributions (Ubuntu 20.04+, Debian 11+, RHEL 8+)

### 1.2 Underlying Execution Runtime Dependencies
The target machine must host a functioning installation of the runtime engine. 
* **Minimum Requirement**: .NET Runtime 6.0+ or .NET SDK 6.0+
* **Verification Command**: Open a shell terminal and execute:
```
  dotnet --list-runtimes
```

Ensure Microsoft.NETCore.App appears within the console listing output.


## 2. Directory Topography & Binary Package Layout
A deployment archive for v1.0.0 includes the following structural layout components:

```
GraceMusic-v1.0.0/
├── run.sh                          # High-level bootstrapper script for Linux/macOS
├── GraceMusic.UI/                  # Main presentation binaries folder
│   ├── GraceMusic.UI.csproj
│   ├── Program.cs
│   └── data/                       # Local flat file storage repository
│       ├── students.csv
│       ├── teachers.csv
│       ├── rooms.csv
│       ├── instruments.csv
│       ├── enrollments.csv
│       └── lessons.csv
├── GraceMusic.Core/                # Internal business logic project assembly
└── GraceMusic.Infrastructure/      # Data access layer project assembly
```

## 3. Provisioning & Installation Walkthrough
Step 1: Unpack Application Binaries
Download the system distribution archive GraceMusic-v1.0.0.zip and extract its contents into your target target storage location (e.g., /opt/gracemusic/ or C:\Program Files\GraceMusic\).

Step 2: Configure Execute Permissions (Linux / macOS systems)
Elevate permissions on the shortcut boot script layer to ensure executable accessibility rights:

```bash
cd /path/to/extracted/GraceMusic-v1.0.0
chmod +x run.sh
```
Step 3: Initialize Data Directory
The application relies on write access to its inner tracking repository folder. Ensure the operational workspace user account possesses full read/write directory permissions for the GraceMusic.UI/data/ folder path. If missing on initial launch, the infrastructure layer will automatically create the required path files with default empty states.

## 4. Launch Instructions
Method A: Linux and macOS Platforms (Terminal Script execution)
Navigate directly to the extracted folder directory space and run the native boot helper tool script:
```bash
./run.sh
```

Method B: Universal Cross-Platform Execution (All Operating Systems)
Execute the launch target manually using the underlying compiler tools from your primary home root architecture path folder directory:

```
dotnet run --project GraceMusic.UI
```