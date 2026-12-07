# Lab Setup – Network Intrusion Detection System (NIDS)

## 1. Introduction

This project uses a VirtualBox to create a virtual lab environment and the Network Intrusion Detection System (NIDS) monitors network traffic and generates security alerts using Snort 2.9.20.

The lab consists of two virtual machines running in Oracle VirtualBox. Parrot Security OS is configured as the IDS sensor, while Windows 10 is used to generate network traffic for testing the detection rules.

## 2. Lab Environment

### Tools and Technologies

| Component | Description |
|---|---|
| Snort | Version 2.9.20 |
| Parrot Security OS | IDS sensor |
| Windows 10 | Test machine |
| Oracle VirtualBox | Virtualization platform |
| Nmap | Network scanning |
| Python HTTP Server | HTTP traffic testing |

### Virtual Machine Configuration

**Machine 1 – Parrot Security OS**

- Operating System: Parrot Security OS
- Role: Network Intrusion Detection System sensor
- Snort Version: 2.9.20
- IP Address: `10.27.130.181`
- Network Interface: `enp0s3`

**Machine 2 – Windows 10**

- Operating System: Windows 10
- Role: Test machine
- IP Address: `10.27.130.237`

## 3. Lab Architecture

The lab uses two virtual machines connected through a virtual network.

```text
        VirtualBox Network
                |
       ---------------------
       |                   |
       |                   |
  Parrot Security OS    Windows 10
    Snort IDS Sensor     Test Machine
       |                   |
 IP: 10.27.130.181    IP: 10.27.130.237
 Interface: enp0s3
       |
  Network Monitoring
       |
  Snort Detection Rules
       |
   Security Alerts
```

Parrot Security OS monitors network traffic using Snort. Windows 10 generates controlled network traffic to test the configured detection rules.

## 4. Network Configuration

Both virtual machines must be connected to the same VirtualBox network so that they can communicate with each other.

### Check the Parrot OS IP Address

Open the Parrot terminal and execute:

```bash
ip addr
```

Identify the active network interface and verify the assigned IP address.

Expected configuration:

```text
Interface: enp0s3
IP Address: 10.27.130.181
```

### Check the Windows 10 IP Address

Open Command Prompt in Windows 10 and execute:

```cmd
ipconfig
```

Verify that the assigned IPv4 address is:

```text
10.27.130.237
```

### Verify Network Connectivity

From Parrot Security OS:

```bash
ping 10.27.130.237
```

From Windows 10:

```cmd
ping 10.27.130.181
```

Successful communication confirms basic network connectivity between the two machines.

## 5. Snort Configuration

Snort 2.9.20 is installed and configured on Parrot Security OS.

The main configuration file is:

```text
/etc/snort/snort.conf
```

The custom detection rules are maintained in:

```text
/etc/snort/rules/local.rules
```

The project repository also contains a copy of the custom rules:

```text
configuration/local.rules
```

### Configure Local Rules

Ensure that the Snort configuration file includes the local rules file:

```text
include $RULE_PATH/local.rules
```

This allows Snort to load the custom detection rules during startup.

### Validate the Snort Configuration

Run the following command:

```bash
sudo snort -T -c /etc/snort/snort.conf
```

The configuration should validate successfully before starting live monitoring.

## 6. Start Snort Monitoring

To monitor network traffic on the configured interface, execute:

```bash
sudo snort -q -A console -c /etc/snort/snort.conf -i enp0s3
```

Command explanation:

| Option | Description |
|---|---|
| `sudo` | Runs Snort with administrator privileges |
| `-q` | Quiet mode |
| `-A console` | Displays alerts in the console |
| `-c` | Specifies the Snort configuration file |
| `-i enp0s3` | Specifies the network interface to monitor |

Keep Snort running while generating test traffic from the Windows 10 machine.

Use `Ctrl + C` to stop monitoring.

## 7. Testing Preparation

The project includes the following detection scenarios:

1. ICMP Ping Detection
2. TCP SYN Port Scan Detection
3. UDP Traffic Detection
4. HTTP Traffic Detection
5. Directory Traversal Pattern Detection
6. SQL Injection Pattern Detection
7. SSH Connection Detection


Snort monitors the traffic and generates alerts when packets match the configured detection rules.

## 8. Project Configuration Files

The repository contains the following configuration and documentation files:

| File | Description |
|---|---|
| `configuration/local.rules` | Custom Snort detection rules |
| `documentation/labsetup.md` | Lab setup and configuration guide |
| `documentation/testingresults.md` | Detection testing procedures and results |
| `README.md` | Project overview and summary |

## 9. Limitations

- The project implements a Network Intrusion Detection System (IDS).
- Snort monitors network traffic and generates security alerts.
- The configuration does not automatically block or prevent network traffic.
- Detection depends on the configured rules and the traffic visible to the monitoring interface.
- The custom directory traversal and SQL injection rules use basic payload pattern matching.

## 10. Result
The lab environment was successfully configured on Parrot Security OS using Windows 10 as the test machine.
- Snort configuration validation completed successfully.
- Network connectivity between the two virtual machines was verified.
- Custom Snort detection rules were configured.
- Snort successfully monitored network traffic on the configured interface.
- Detection alerts were generated for the configured test scenarios.
The lab successfully demonstrated the use of Snort for network traffic monitoring and signature-based intrusion detection in a controlled virtual environment.

