# Testing Results – Snort Network Intrusion Detection System (NIDS)

## 1. Testing Overview

The Network Intrusion Detection System was tested using Snort 2.9.20 in a controlled virtual lab environment.

Parrot Security OS was configured as the IDS sensor, while Windows 10 was used as the test machine to generate network traffic.

The objective was to verify the functionality of custom Snort detection rules by generating different types of network traffic and observing the corresponding security alerts.

## 2. Test Cases

### Test Case 1: ICMP Ping Detection
- **Objective:** Detect ICMP echo requests.
- **Testing:** Generated ping traffic from Windows 10 to Parrot Security OS.
- **Expected Alert:** `ICMP Ping Detected`

### Test Case 2: TCP SYN Port Scan Detection
- **Objective:** Detect repeated TCP SYN packets indicating possible port scanning.
- **Testing:** Generated TCP SYN scan traffic using Nmap.
- **Expected Alert:** `TCP SYN Port Scan Detected`

### Test Case 3: UDP Traffic Detection
- **Objective:** Detect UDP network traffic.
- **Testing:** Generated UDP traffic between the lab machines.
- **Expected Alert:** `UDP Traffic Detected`

### Test Case 4: HTTP Traffic Detection
- **Objective:** Detect HTTP communication.
- **Testing:** Accessed the HTTP server running on Parrot Security OS from Windows 10.
- **Expected Alert:** `HTTP Traffic Detected`

### Test Case 5: Directory Traversal Detection
- **Objective:** Identify directory traversal patterns in HTTP traffic.
- **Testing:** Generated an HTTP request containing the `../` pattern.
- **Expected Alert:** `Directory Traversal Detected`

### Test Case 6: SQL Injection Pattern Detection
- **Objective:** Identify SQL injection-related patterns in HTTP traffic.
- **Testing:** Generated an HTTP request containing the `UNION` keyword.
- **Expected Alert:** `SQL Injection Detected`

### Test Case 7: SSH Connection Detection
- **Objective:** Detect SSH connection traffic.
- **Testing:** Initiated an SSH connection from Windows 10 to Parrot Security OS.
- **Expected Alert:** `SSH Connection Detected`

### Test Case 8: UDP Port Scan Detection
- **Objective:** Detect repeated UDP packets that may indicate UDP port scanning.
- **Testing:** Generated UDP scanning traffic using Nmap.
- **Expected Alert:** `UDP Port Scan Detected`

## 3. Testing Summary

| No. | Test Scenario | Expected Alert | Result |
|---:|---|---|---|
| 1 | ICMP Ping Detection | ICMP Ping Detected | Successful |
| 2 | TCP SYN Port Scan | Possible TCP SYN Port Scan Detected | Successful |
| 3 | UDP Traffic Detection | UDP Traffic Detected | Successful |
| 4 | HTTP Traffic Detection | HTTP Traffic Detected | Successful |
| 5 | Directory Traversal Detection | Possible Directory Traversal Detected | Successful |
| 6 | SQL Injection Detection | Possible SQL Injection Detected | Successful |
| 7 | SSH Connection Detection | SSH Connection Detected | Successful |

## 4. Conclusion

All the configured detection scenarios were successfully tested in the controlled virtual lab environment.

Snort generated alerts for the configured network traffic patterns, demonstrating the functionality of the custom detection rules and the effectiveness of the lab setup for basic network intrusion detection.
