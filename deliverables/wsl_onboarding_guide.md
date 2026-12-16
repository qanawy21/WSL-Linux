**Subject:** Welcome to the Boot Camp! Your Step-by-Step WSL & Linux Onboarding Guide

Hi Team,

Welcome to the AuraCore Technologies Boot Camp! We are thrilled to have you join our upcoming cohort. As you prepare to build and manage our IoT devices and connected edge computing infrastructure, your first milestone is building a rock-solid foundation in our operating systems environment.

If you have only ever used a graphical user interface (GUI) with windows, icons, and mouse clicks, don't worry—this guide is written specifically for beginners. Because Linux is **open source** and heavily inspired by Unix, it is the standard operating system across our servers and connected devices. To replicate that environment on your company-issued Windows laptops, we use the **Windows Subsystem for Linux (WSL)**, which lets you interact with Linux directly through a **command line interface** (CLI).

Follow the steps below at your own pace to get set up and comfortable in your new terminal environment.

---

## 1. Enabling and Opening WSL: 3-Step Configuration Checklist

Before you can run Linux commands, you need to enable and launch WSL on your Windows laptop using the standard **command line interface**:

1. **Open PowerShell as Administrator:** Click the Windows **Start** menu, type `PowerShell`, right-click **Windows PowerShell**, and select **Run as administrator**.
2. **Install WSL via the Command Line:** In the Administrator PowerShell window, run the following command and press **Enter**:
   ```bash
   wsl --install
   ```
   *This single command enables the required Windows Subsystem for Linux features and installs the default Linux distribution (Ubuntu).*
3. **Restart and Launch WSL:** Restart your laptop when prompted so Windows can finish applying the changes. Once you log back in, open **Windows Terminal** (or **PowerShell**) and type `wsl`—or search for **Ubuntu** in the Start menu—to launch your Linux **command line interface**. When prompted on first launch, create your Linux username and password.

> **Need extra setup help?** Check out Microsoft's official guide: [Install Linux on Windows with WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

---

## 2. Navigating the Linux File System

Once your WSL terminal opens, you will use text commands instead of clicking through folders. Unlike Windows, which organizes files under drive letters like `C:\` and separates folders with backslashes, Linux organizes everything into one unified tree using a forward **slash** (`/`).

### Key Locations to Know
* **The `root` Directory (`/`):** The very top of the entire Linux file system is called the **root** directory, represented by a single forward **slash** (`/`). All system and user files live beneath it.
* **Your Home Directory (`~`):** Represented by the tilde symbol (`~`) and located at `/home/your_username`, this is your personal workspace where you should store all boot camp projects, scripts, and data.

### Essential Navigation Commands
* `pwd` (**Print Working Directory**): Shows the exact folder path you are currently in.
* `cd` (**Change Directory**): Moves you into a different folder.

```bash
# Check your current location
pwd
# Example output: /home/trainee

# Move into a specific directory
cd /var/log

# Move up one directory level
cd ..

# Return directly to your home directory
cd ~
```

---

## 3. Listing Files and Finding Hidden Files with `ls`

To see what is inside your current directory, use the `ls` (list) command.

In Linux, important configuration files (such as `.bashrc` or `.profile`) are hidden by default. You can recognize a hidden file because its name begins with a dot (`.`). Running `ls` by itself only displays standard visible files and folders.

To reveal hidden files, use the **`ls -a`** syntax. The `-a` flag stands for **all**, telling `ls` to include every hidden file and directory in the output:

```bash
# List visible files and directories only
ls

# Reveal all files, explicitly including hidden files (dotfiles)
ls -a
```

*Tip: When you run `ls -a`, you will also see `.` (your current directory) and `..` (the parent directory) at the top of the list—that is completely normal in Linux!*

---

## 4. Getting Help When You Are Stuck (`--help` vs. `man`)

Nobody memorizes every Linux command and option, and you don't need to either! Linux includes built-in documentation right inside the terminal so you can look up syntax anytime:

* **Quick Syntax Checks (`--help`):** Append `--help` to a command when you need a brief, scannable summary of its usage and common flags. **`--help` is used for quick syntax checks** directly in your terminal output.
* **Detailed Manuals (`man`):** Type `man` (short for *manual*) followed by a command name when you want in-depth explanations, examples, and a full list of options. **`man` is used for detailed manuals** and opens a dedicated full-screen reader.
  * Use the **Up/Down arrow keys** or **Spacebar** to scroll through the manual.
  * Press **`q`** at any time to quit the manual and return to your terminal prompt.

```bash
# Quick syntax check for the ls command
ls --help

# Detailed manual page for the ls command
man ls
```

> **Want more practice?** Explore Ubuntu's beginner tutorial: [Basic Linux Commands for Beginners](https://ubuntu.com/tutorials/command-line-for-beginners).

---

## Next Steps

You're off to a great start! Before Day 1, please also read the accompanying **`security_best_practices.md`** guide. It walks through how to inspect file and directory permissions and explains why keeping your data inside your `/home` directory is critical for security and system stability.

If you run into any issues while setting up WSL, don't hesitate to reach out on `#bootcamp-support`. We are excited to see you next week!

Best regards,

**Elena Rostova**  
Senior Infrastructure Architect  
AuraCore Technologies
