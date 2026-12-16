![Linux & WSL Onboarding Banner](./cover.jpg)

# Linux & WSL Onboarding — AuraCore Technologies

> **Program:** Full-Stack Software Development — Sprints  
> **Focus:** Windows Subsystem for Linux (WSL), Linux CLI Essentials, File System Navigation & Security Best Practices

---

## 📌 Project Overview

This repository contains the onboarding documentation and security guidelines prepared for incoming trainees at **AuraCore Technologies** ahead of their Boot Camp on IoT devices and connected edge computing infrastructure.

The goal of this task is to help beginners transition smoothly from a Graphical User Interface (GUI) to a Linux **Command Line Interface (CLI)** using **Windows Subsystem for Linux (WSL)** while adopting strong file system security habits from Day 1.

---

## 📂 Repository Structure

```text
.
├── cover.jpg                          # Project cover banner
├── README.md                          # Project overview and documentation
├── deliverables/
│   ├── wsl_onboarding_guide.md        # Step-by-step WSL setup & Linux CLI onboarding guide
│   └── security_best_practices.md     # File permissions (ls -l) & /home isolation security guide
├── onboarding_template-md.md          # Reference onboarding template
├── linux_essentials_reference-md.md   # Linux essentials quick reference
└── filesystem_security_basics-md.md   # File system security basics reference
```

---

## 🚀 Key Deliverables

### 1. [WSL & Linux Onboarding Guide](./deliverables/wsl_onboarding_guide.md)
A beginner-friendly, step-by-step guide covering:
- **3-Step WSL Setup Checklist:** Running PowerShell as Administrator, installing WSL (`wsl --install`), restarting, and launching Ubuntu/WSL.
- **Linux File System Navigation:** Understanding the unified directory tree starting at `root` (`/`) versus the personal home directory (`/home/<username>` or `~`), using `pwd` and `cd`.
- **Listing & Hidden Files:** Using `ls` for visible files and `ls -a` to reveal hidden configuration files (dotfiles such as `.bashrc` and `.profile`).
- **Built-in Terminal Documentation:** Knowing when to use `--help` for quick syntax checks versus `man` for comprehensive manual pages.

### 2. [Linux File System Security & Best Practices](./deliverables/security_best_practices.md)
A companion security guide focused on everyday CLI safety:
- **Inspecting Permissions with `ls -l`:** Breaking down the 10-character permission string (file type `d`/`-` + **Owner**, **Group**, and **Others** rights for `r` Read, `w` Write, and `x` Execute).
- **Mandatory `/home` Storage Policy:** Keeping all sensitive data, credentials, datasets, and scripts inside `/home/<username>`—never in the `root` directory (`/`) or system directories—to enforce **user isolation**, **system stability**, and the **principle of least privilege**.
- **Day-1 Security Checklist:** Quick verification habits before creating files or cloning repositories.

---

## 🛠️ Essential Commands Covered

| Command | Purpose |
| :--- | :--- |
| `wsl --install` | Enables WSL and installs the default Linux distribution (Ubuntu) |
| `pwd` | Prints the current working directory path |
| `cd <path>` / `cd ~` / `cd ..` | Navigates directories, returns home, or moves up one level |
| `ls` / `ls -a` | Lists visible files / reveals all files including hidden dotfiles |
| `ls -l` / `ls -la` | Displays detailed file & directory permissions (`rwx`) |
| `<cmd> --help` | Shows a quick syntax and flag summary |
| `man <cmd>` | Opens the detailed built-in manual page (`q` to quit) |

---

## 🎯 Key Takeaway

Mastering Linux and WSL goes beyond memorizing terminal commands—it builds the operational discipline needed to navigate servers, manage permissions safely, and work confidently in modern software engineering environments.
