# Project 5: Linux System Monitoring and Troubleshooting

## Project Overview

This project demonstrates practical Linux system monitoring and troubleshooting skills, including checking system resources, reviewing logs, monitoring processes, and investigating common system issues.

## Skills Demonstrated

- Linux system monitoring
- CPU and memory utilization checks
- Disk space and storage monitoring
- Process management
- Log file review
- Service status checks
- Basic troubleshooting and documentation
## Linux System Monitoring and Troubleshooting

### Objective
Perform basic Linux system monitoring and resource utilization checks using command-line utilities in an Ubuntu training environment.

### Monitoring Activities

| Command | Purpose | Observed Result |
|---|---|---|
| `uptime` | Check system uptime and load averages | 14 days, 12 hours; load averages 0.12, 0.18, 0.19 |
| `free -h` | Inspect memory utilization | 14 GiB total; 10 GiB available |
| `df -h` | Inspect filesystem storage | Root filesystem 1% utilized |
| `ps aux` | Review running processes | Identified initialization, SSH, and desktop services |
| `ps aux \| head -10` | Review process-list summary | Inspected active system processes |
| `du -sh operations` | Measure directory storage | 4.0 KB |

### Operational Findings
- Reviewed system load averages to observe workload levels.
- Examined memory availability and swap configuration.
- Checked filesystem capacity and storage utilization.
- Identified running background services and processes.
- Measured directory storage consumption.

### Skills Demonstrated
- Linux system monitoring
- CPU and system load observation
- Memory and disk utilization checks
- Process inspection
- Basic storage monitoring
- Operational documentation

### Environment
- Platform: LabEx
- Operating System: Ubuntu 22.04.4 LTS
- Tools: Linux command-line utilities

### Project Outcome
Completed foundational Linux system monitoring exercises and documented system resource observations in a simulated Ubuntu training environment.

*All measurements and activities were collected in a LabEx training environment, not a production server.*
