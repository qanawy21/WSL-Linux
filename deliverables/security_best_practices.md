# Linux File System Security & Best Practices

Welcome to the security companion guide for your AuraCore Boot Camp onboarding! Because Linux is **open source** and powers our servers, edge devices, and IoT infrastructure, it relies on a strict built-in permission model to keep files, scripts, and sensitive data safe.

This guide introduces two essential habits you will use every day in the **command line interface**: interpreting directory permissions and keeping your sensitive data safely isolated in your `/home` directory.

---

## 1. Understanding Directory Permissions with `ls -l`

In a graphical operating system, you typically right-click a file or folder to inspect its security properties. In Linux, you use the `ls` command with the `-l` (long listing format) flag to view detailed security information—including **read**, **write**, and **execute** rights—for every file and directory in your current location:

```bash
ls -l
```

### Example Output

```text
-rw-r--r-- 1 trainee trainee 4096 Dec 16 10:00 sensor_data.csv
drwxr-xr-x 2 trainee trainee 4096 Dec 16 10:05 iot_projects
```

### How to Read the Permission String

Focus on the 10-character string on the far left (for example, `drwxr-xr-x`). It breaks down into four parts:

1. **Character 1 — File Type:**
   * `d` indicates a **directory** (folder), such as `iot_projects`.
   * `-` indicates a **regular file**, such as `sensor_data.csv`.
2. **Characters 2–4 — Owner Permissions:**
   * Permissions granted to the user who owns the file or directory (here, `trainee`).
   * In `drwxr-xr-x`, the owner has `rwx` (read, write, and execute).
3. **Characters 5–7 — Group Permissions:**
   * Permissions granted to other users who belong to the same assigned group.
   * In `drwxr-xr-x`, the group has `r-x` (read and execute, but no write access).
4. **Characters 8–10 — Others Permissions:**
   * Permissions granted to everyone else on the system.
   * In `drwxr-xr-x`, others have `r-x` (read and execute only).

### What `r`, `w`, and `x` Mean

| Symbol | Permission | Meaning for Files | Meaning for Directories |
| :--- | :--- | :--- | :--- |
| `r` | **Read** | View or copy the file's contents | List the names of files inside the directory (e.g., with `ls`) |
| `w` | **Write** | Modify or delete the file's contents | Create, rename, or delete files inside the directory |
| `x` | **Execute** | Run the file as a program or script | Enter (`cd`) into the directory and access its contents |
| `-` | **None** | Permission is not granted | Permission is not granted |

*Tip: You can combine flags! Running `ls -la` displays the long-format permission details for all files, including hidden configuration files.*

---

## 2. Security Guideline: Store Sensitive Data in `/home`, Never in the `root` Directory

The Linux file system starts at a single top-level directory called the **root** directory, represented by a forward **slash** (`/`). Beneath `/` sit critical system directories (such as `/bin`, `/etc`, and `/var`) alongside `/home`, where each user receives a dedicated personal workspace at `/home/your_username`.

### Mandatory Policy

> **Always store all sensitive data, credentials, IoT datasets, scripts, and project files within your user's `/home` directory—never in the `root` directory (`/`) or system-level directories.**

### Why `/home` Isolation Matters

* **Access Control & User Isolation:** Your `/home` directory is owned by your user account and enforces proper ownership and permission boundaries by default. Storing sensitive data in the **root** directory (`/`) or shared system paths bypasses this personal isolation, increasing the risk that other users or system processes can accidentally read, modify, or expose confidential files.
* **Protecting System Stability:** The **root** directory and its system subdirectories house essential operating system binaries, libraries, and configuration files. Writing project files, running experiments, or accidentally overwriting files outside `/home` can corrupt your WSL environment and break critical system tools.
* **Principle of Least Privilege:** Modifying the **root** directory typically requires elevated administrative privileges (`sudo`). Working inside `/home` lets you develop safely under your standard user account without risking unintended system-wide changes.

---

## Quick Security Checklist for Day 1

* Verify you are in your home directory (`pwd` should show `/home/your_username`) before creating new files or cloning repositories.
* Run `ls -l` regularly to check who has read, write, and execute rights on your project directories and data files.
* Keep sensitive files strictly inside `/home/your_username` and avoid saving personal or project data under `/` or system directories.

Following these habits from day one will keep your WSL workspace clean, secure, and ready for AuraCore's connected infrastructure projects!
