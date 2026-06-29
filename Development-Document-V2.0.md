# Grace's Music School - System Deployment & Operations Manual (v1.0.0)

## 1. Overview
Welcome to Grace's Music School! This guide explains how to install and launch the administrative application. 

This application is distributed as a **self-contained executable**. This means you do not need to install any external programming frameworks, databases, or third-party tools to run it. Everything you need is bundled directly into the download. Additionally, the application uses local files for data storage, ensuring complete privacy and portability.

---

## 2. Download and Extraction

### Step 1: Download the Release
From this [distribution folder](https://github.com/thejpala/cs690-finalproject-gracemusicschool/tree/main/GraceMusic/publish) Download the distribution archive (`.zip` file) that matches your computer's Operating System:
* **Windows**: [GraceMusic-windows-v2.0.0.zip](https://github.com/thejpala/cs690-finalproject-gracemusicschool/blob/main/GraceMusic/publish/GraceMusic-windows-v2.0.0.zip)
* **macOS**: [GraceMusic-macos-v2.0.0.zip](https://github.com/thejpala/cs690-finalproject-gracemusicschool/blob/main/GraceMusic/publish/GraceMusic-macos-v2.0.0.zip)
* **Linux**: [GraceMusic-linux-v2.0.0.zip](https://github.com/thejpala/cs690-finalproject-gracemusicschool/blob/main/GraceMusic/publish/GraceMusic-linux-v2.0.0.zip)

`If the file doesn't automatically download, please click on the 'Download Raw File' button to download the file`

### Step 2: Extract the Files (Crucial Step)
You must extract the `.zip` archive to a permanent location on your computer (for example, your `Documents` or `Desktop` folder). 
* **Windows**: Right-click the `.zip` file and select **Extract All...**
* **macOS**: Double-click the `.zip` file to expand it.
* **Linux**: Right-click and select **Extract Here**, or use the `unzip` command in your terminal.

> **CRITICAL WARNING:** Do not run the application directly from inside the unextracted ZIP window. The application needs to be able to create and save data files, which it cannot do from inside a compressed archive.

---

## 3. Running the Application

### For Windows Users
1. Open your newly extracted folder.
2. Double-click the **`GraceMusic.UI.exe`** file to launch the application.
3. *Note: Because this is a custom application, Windows SmartScreen might display a "Windows protected your PC" warning. If this happens, click **More info** and then click **Run anyway**.*

### For macOS Users
1. Open the **Terminal** application (you can find it using Spotlight Search by pressing `Cmd + Space` and typing "Terminal").
2. Navigate to your extracted folder using the `cd` command. 
3. Grant the application permission to run (you only need to do this once):
   ```bash
   chmod +x GraceMusic.UI
   ```
4. To let mac run an application developed by a non apple developer you will have to run the following
```
xattr -d com.apple.quarantine GraceMusic.UI
```
5. Launch the application:
   ```bash
   ./GraceMusic.UI
   ```

### For Linux Users
1. Open your terminal application.
2. Navigate to your extracted folder using the `cd` command:
3. Grant the application permission to execute (you only need to do this once):
   ```bash
   chmod +x GraceMusic.UI
   ```
4. Launch the application:
   ```bash
   ./GraceMusic.UI
   ```

---

## 4. Data Storage & Backups

### How Your Data is Stored
When you run the application for the very first time, it will automatically create a `data/` folder in the exact same directory as the application executable. Inside this folder, it generates the underlying database files (e.g., `students.csv`, `teachers.csv`, `lessons.csv`).

> **WARNING:** Do not open or edit these `.csv` files using external spreadsheet software (like Microsoft Excel) while the application is running. Doing so locks the files and will crash the application when it attempts to save a new booking or registration.

### How to Backup Your System
Because the entire database lives inside that single `data/` folder, backing up your school's records is incredibly simple:
1. Close the Grace's Music School application.
2. Right-click the `data/` folder and copy it to a secure location (such as a USB flash drive, Google Drive, or Dropbox).
3. **To restore data:** Simply replace the existing `data/` folder with your backup copy. The application will instantly load your restored state the next time you launch it.