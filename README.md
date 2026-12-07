# Network Intrusion Detection System (NIDS) Using Snort 2.9.20

## Project Overview

This project demonstrates the implementation of a Network Intrusion Detection System (NIDS) using **Snort 2.9.20** in a virtual lab environment.

Snort is configured on Parrot Security OS to monitor network traffic and detect suspicious activities generated from a Windows 10 test machine. Custom detection rules are used to identify different types of network traffic and potential attack patterns.

The main objective is to understand network monitoring, signature-based intrusion detection, and security alert analysis.

## Project Objectives

- Set up a network intrusion detection lab using Snort.
- Configure Snort to monitor network traffic.
- Create custom rules for detecting suspicious activities.
- Generate controlled test traffic from Windows 10.
- Monitor and analyze Snort alerts.
- Document the testing process and detection results.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Snort 2.9.20 | Network intrusion detection |
| Parrot Security OS | IDS sensor |
| Windows 10 | Test machine |
| Nmap | Network scanning and traffic generation |
| VirtualBox | Virtual lab environment |
| Python HTTP Server | HTTP traffic testing |

## Lab Architecture

The project uses two virtual machines:

- **Parrot Security OS:** Runs Snort and monitors network traffic.
- **Windows 10:** Generates controlled test traffic to verify detection rules.

### Network Configuration

| Machine | IP Address | Role |
|---|---|---|
| Parrot Security OS | `10.27.130.181` | Snort IDS Sensor |
| Windows 10 | `10.27.130.237` | Test Machine |

## Detection Scenarios

The custom Snort rules are designed to detect the following activities:

1. **ICMP Ping Detection** – Identifies ICMP echo requests.
2. **TCP SYN Port Scan Detection** – Detects repeated TCP SYN packets that may indicate port scanning.
3. **UDP Traffic Detection** – Identifies UDP traffic between the lab machines.
4. **HTTP Traffic Detection** – Monitors HTTP traffic directed to the test web server.
5. **Directory Traversal Detection** – Identifies the `../` pattern in HTTP traffic.
6. **SQL Injection Pattern Detection** – Identifies the `UNION` keyword in HTTP traffic.
7. **SSH Connection Detection** – Detects SSH connection traffic.

## Evidence

The `screenshots/` directory contains evidence of the detection alerts generated during testing.

Each screenshot corresponds to a detection scenario configured in Snort.

## Key Learnings

- Understanding the fundamentals of Network Intrusion Detection Systems.
- Installing and configuring Snort.
- Writing and managing custom Snort detection rules.
- Understanding network traffic and packet inspection.
- Performing controlled network testing.
- Analyzing intrusion detection alerts.

## Limitations

- This project implements an **IDS**, not an IPS.
- Snort generates alerts but does not automatically block traffic.
- Detection is based on the configured signature rules.
- Directory traversal and SQL injection rules use basic pattern matching and are not complete vulnerability detection mechanisms.

## Conclusion

This project provided practical experience in configuring Snort as a Network Intrusion Detection System, monitoring network traffic, creating custom detection rules, and analyzing security alerts in a controlled virtual environment.

## Author

**MANKAR KISHORE BABU**

