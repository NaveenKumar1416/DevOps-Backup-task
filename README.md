# Automated Backup System (Bash Project)

## A. Project Overview

This project is a **Bash-based Automated Backup System** that helps you create and manage backups of important files and folders automatically.

It compresses folders into timestamped `.tar.gz` archives, verifies their integrity with checksums, and deletes older backups according to a rotation policy. It also supports configuration files, logging, dry-run mode, restore options, and simulated email notifications.

### Why It Is Useful

* Prevents data loss by keeping regular backups.
* Saves disk space by removing old backups automatically.
* Allows easy restore from previous backups.
* Can be configured easily without changing the script.
* Logs every action for review and troubleshooting.

---

## B. How to Use It

### 1. Installation Steps

1. Clone or download the project:

   ```bash
   git clone https://github.com/<your-username>/backup-system.git
   cd backup-system
   ```
2. Make the script executable:

   ```bash
   chmod +x backup.sh
   ```
3. Open and update the configuration file:

   ```bash
   nano backup.config
   ```

   Adjust paths and settings as needed.

---

### 2. Basic Usage Examples

#### Create a Backup

```bash
./backup.sh /home/user/documents
```

Creates a compressed backup of the `documents` folder and stores it in the configured backup directory.

#### Dry Run Mode

```bash
./backup.sh --dry-run /home/user/documents
```

Shows what the script *would* do without actually creating or deleting anything.

#### List Available Backups

```bash
./backup.sh --list
```

Displays all backups with their file sizes and creation dates.

#### Restore a Backup

```bash
./backup.sh --restore backup-2025-11-03-1430.tar.gz --to /home/user/restored_files
```

Extracts the selected backup into the specified restore directory.

#### Run Only the Cleanup (Rotation)

```bash
./backup.sh --prune-only
```

Deletes old backups based on the retention policy.

---

### 3. All Command Options

| Option             | Description                              |
| ------------------ | ---------------------------------------- |
| `/path/to/folder`  | Folder to back up                        |
| `--dry-run`        | Shows actions without executing them     |
| `--list`           | Lists all available backups              |
| `--restore <file>` | Restores a specific backup               |
| `--to <folder>`    | Destination for restore                  |
| `--prune-only`     | Runs cleanup without making a new backup |
| `--help`           | Displays help message                    |

---

## C. How It Works

### 1. Backup Creation Process

* The user provides a folder to back up.
* The script creates a compressed `.tar.gz` archive using `tar`.
* A timestamp is added to the filename (e.g., `backup-2025-11-03-1430.tar.gz`).
* A SHA256 checksum file is generated to ensure data integrity.
* Verification ensures the archive is not corrupted.

### 2. Rotation Algorithm (Deleting Old Backups)

The script automatically deletes backups to save space based on a **retention policy**:

* Keeps the last **7 daily backups**
* Keeps the last **4 weekly backups**
* Keeps the last **3 monthly backups**

Older backups beyond these limits are deleted automatically.

### 3. Checksum Verification

After a backup is created:

* A checksum file (`.sha256`) is generated.
* The checksum is verified against the archive to confirm it is not corrupted.
* A test extraction is performed using `tar -tzf` to ensure archive integrity.

### 4. Folder Structure

```
backup-system/
├── backup.sh              # Main script
├── backup.config          # Configuration file
├── backup.log             # Log file
├── backups/               # Backup archives (.tar.gz and .sha256)
└── email.txt              # Simulated notification file
```

---

## D. Design Decisions

### Configuration File

All settings (destination, exclusions, rotation policy, etc.) are kept in `backup.config` so users can modify behavior without editing the main script.

### Logging

Every operation (success or failure) is logged to `backup.log` with timestamps for easy debugging and auditing.

### Dry Run Mode

This mode allows safe testing of what the script will do before actually performing any operation.

### Lock File

A lock file `/tmp/backup.lock` prevents multiple instances of the script from running simultaneously, avoiding file corruption or overlapping tasks.

### Error Handling

The script checks for:

* Missing or unreadable source folder
* Missing configuration file
* Insufficient disk space
* Permission errors
* Interrupted executions (lock removal on exit)

### Simulated Notifications

Instead of sending actual emails, messages are written to a file named `email.txt` for testing and simulation purposes.

---

## E. Testing

### 1. Test Environment Setup

Create a sample folder:

```bash
mkdir -p testdata/project
echo "Important data" > testdata/project/file1.txt
```

### 2. Creating a Backup

```bash
./backup.sh testdata/project
```

**Expected Output:**

* `backups/backup-YYYY-MM-DD-HHMM.tar.gz`
* `backups/backup-YYYY-MM-DD-HHMM.tar.gz.sha256`
* Log entries in `backup.log`

### 3. Multiple Backups Over Time

Simulate multiple days using `FORCE_NOW` in `backup.config`:

```bash
FORCE_NOW="2025-11-01 10:00"
./backup.sh testdata/project
FORCE_NOW="2025-11-02 10:00"
./backup.sh testdata/project
```

### 4. Automatic Deletion

When backups exceed the configured limit, older archives are deleted automatically.

### 5. Restore Test

```bash
./backup.sh --restore backup-2025-11-02-1000.tar.gz --to restored_folder
```

### 6. Dry Run Test

```bash
./backup.sh --dry-run testdata/project
```

Shows what will happen without making changes.

### 7. Error Handling Test

```bash
./backup.sh /nonexistent/folder
```

Outputs an error message without crashing.

---

## F. Known Limitations

* The script creates **full backups** each time (incremental backups not implemented yet).
* Actual email notifications are **simulated**, not sent.
* Weekly and monthly rotation use a simplified logic based on date naming.
* Designed for **Linux** systems using GNU utilities (`tar`, `sha256sum`, `date`, `df`).
* Not optimized for very large datasets (can be improved with incremental features).

---

## Summary

This Bash project demonstrates how to automate system backups effectively. It includes compression, verification, cleanup, and restore features — all configurable through a single file. The script is simple, modular, and follows DevOps-style automation principles with strong error handling and logging.

