# Project 4: Linux Server Administration Fundamentals

## Project Overview

This project demonstrates foundational Linux server administration skills, including command-line navigation, user and group management, file permissions, directory management, and system services.

## Skills Demonstrated

- Linux command-line navigation
- File and directory management
- User and group administration
- File ownership and permissions
- Linux system services
- Basic server administration
- Technical documentation

## Day 1: Linux System Identification

### Objective
Identify the Linux operating system, kernel, system architecture, user account, working directory, and command-line shell.

### Environment
- Platform: LabEx Linux Training Environment
- Operating System: Ubuntu 22.04.4 LTS
- Kernel Version: 6.8.0-151-generic
- Architecture: x86_64
- Hostname: LabEx container hostname

### System Identification Results

| Command | Result |
|---|---|
| `cat /etc/os-release` | Ubuntu 22.04.4 LTS |
| `uname -r` | 6.8.0-151-generic |
| `hostname` | 6b1ef2b49ef2ac81a38d9ca0 |
| `uname -m` | x86_64 |
| `whoami` | labex |
| `id` | UID 5000; primary group labex |
| `pwd` | /home/labex/project |
| `ls -la` | Confirmed the working directory had no visible project files |
| `echo $SHELL` | /usr/bin/zsh |

### Skills Practiced
- Identifying Linux distribution and version
- Checking kernel information
- Identifying system architecture
- Inspecting user and group information
- Navigating and inspecting directories
- Identifying the active command-line shell

### Day 1 Outcome
Successfully completed foundational Linux system identification using command-line utilities in an Ubuntu training environment.

*Environment note: All observations were collected in a simulated LabEx training environment, not a production server.*
## Day 2: Linux File and Directory Administration

### Objective
Practice basic Linux file and directory management using command-line utilities.

### Practical Exercise

Created an `operations` directory and a server status file.

| Command | Task Completed |
|---|---|
| `mkdir` | Created an operations directory |
| `ls -ld` | Verified directory permissions and ownership |
| `touch` | Created a server status file |
| `ls -l` | Inspected file details |
| `echo` | Added a server status message |
| `cat` | Read and verified file contents |
| `mv` | Renamed the file |

### Final Result
- Directory: `operations`
- File: `linux-server-status.txt`
- File contents: Linux server status: Operational
- File size: 33 bytes

### Skills Practiced
- Linux directory creation and inspection
- File creation and management
- Writing and reading file contents
- Renaming files
- Basic Linux permissions inspection

### Day 2 Outcome
Successfully completed a practical Linux file and directory administration exercise in the LabEx Ubuntu training environment.

*All activities were performed in a simulated training environment.*
## Day 3: Linux File Permissions

### Objective
Practice inspecting and modifying Linux file permissions.

### Practical Exercise

Inspected and modified permissions on `operations/linux-server-status.txt`.

| Command | Task |
|---|---|
| `ls -l` | Inspected existing file permissions |
| `chmod 600` | Restricted file access to the owner |
| `ls -l` | Verified updated permissions |

### Permission Results

- Initial permissions: `-rw-rw-r--`
- Updated permissions: `-rw-------`
- Owner: Read and write
- Group: No access
- Others: No access

### Skills Practiced
- Understanding Linux permission notation
- Modifying file permissions with chmod
- Verifying access permissions
- Applying basic file security practices

### Day 3 Outcome
Successfully modified and verified Linux file permissions in the LabEx Ubuntu training environment.

*All activities were performed in a simulated training environment.*
