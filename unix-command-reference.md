# Unix Command Reference

**Course:** IFT 250 — Introduction to UNIX Utilities  
**Institution:** Arizona State University  
**Environment:** Live ASU Unix Server (`general.opsprod.asu.edu`)

---

## Overview

This reference documents core bash commands practiced on a live Unix server environment at Arizona State University. Commands were executed as user `rmbake15` on ASU's production server, building real-world command-line proficiency beyond simulated environments.

---

## Live Server Session

Connected to ASU's Unix server via **PuTTY over SSH** and performed the following operations in a real production environment:

```bash
# Directory navigation
ls          # List directory contents
ls -alR     # List all files recursively with permissions and sizes
cd          # Change directory
cd ..       # Move up one directory level

# File and directory management
echo "" > homework/homework.0    # Create empty files
echo "" > homework/homework.1
echo "" > labs/labs.0
echo "" > labs/labs.1
mkdir                            # Create directories
rmdir discussion.0               # Remove empty directory
rm discussion.0                  # Remove file

# Help and documentation
man         # Display manual page for any command
man man     # Display manual for the man command itself
--help      # Display quick help for commands
-help       # Alternative help flag

# Session history
history     # Display full command history
```

---

## File Permission System

Understanding Unix file permissions is critical for system security and administration.

```bash
# Permission format: [type][owner][group][other]
# Example: drwxr-xr-x

d           # Directory (- for file)
rwx         # Read, Write, Execute
r-x         # Read, Execute (no write)
r--         # Read only

# From live server output:
drwxrwxrwx  # Full permissions for all (owner/group/other)
drwxr-xr-x  # Owner full, group/other read+execute only
-rw-rw-r--  # File: owner/group read+write, other read only
```

---

## Directory Structure (Live Server)

```
rmbake15@general18:~$
.
├── .bash_history      # Command history file (94 bytes)
├── .lesshst           # Less command history
├── Backup/            # Backup directory
├── discussions/       # Course discussion files
│   ├── discussion.0
│   └── discussion.1
├── homework/          # Homework submissions
│   ├── homework.0
│   └── homework.1
└── labs/              # Lab files
    ├── labs.0
    └── labs.1
```

---

## Vi Editor — Basic Commands

Used vi to create plain text files on the Unix server.

```bash
# Open/create a file
vi filename.txt

# Vi modes
i           # Enter INSERT mode (start typing)
Esc         # Return to COMMAND mode

# Saving and exiting
:w          # Save (write)
:q          # Quit
:wq         # Save and quit
:q!         # Quit without saving

# Navigation (command mode)
h j k l     # Left, down, up, right
gg          # Go to top of file
G           # Go to bottom of file
```

---

## ASCII vs Binary File Comparison

**Key finding from coursework:**

| File Type | Example | Size | Contents |
|---|---|---|---|
| Plain ASCII (.txt) | `longfellow.vi.txt` | Small | Raw characters only |
| Word Processor (.docx) | `longfellow_wp.docx` | Much larger | Text + formatting + metadata + styles |

The same poem entered in both formats produced dramatically different file sizes — demonstrating why plain text files are preferred for scripts, config files, and log files in Unix/Linux environments.

---

## Cybersecurity Applications

| Command | Security Use Case |
|---|---|
| `ls -alR` | Audit file permissions across directory trees |
| `history` | Review command history during incident investigation |
| `man` | Reference documentation for unfamiliar commands safely |
| `rm` / `rmdir` | Evidence of file deletion in forensic analysis |
| `echo >` | Creating files — can be used in scripts for log generation |

---

[← Back to Portfolio](README.md)
