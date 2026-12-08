# soc-lab-mini-project-1
# SOC Lab Mini Project
## Kali Linux SOC Lab: System Hardening, Security Validation & Recovery

## 1. Project Overview

This project demonstrates the implementation of a basic Security Operations Center (SOC) lab using Kali Linux in a VirtualBox virtual machine.

The primary objective is to understand how system hardening, security monitoring, audit logging, access control, firewall configuration, and recovery procedures work in a practical Linux environment.

The lab simulates basic security operations performed by a SOC analyst, including monitoring system activities, identifying suspicious authentication attempts, detecting unauthorized file modifications, and validating security controls.

### Project Details

- **Operating System:** Kali Linux
- **Environment:** Oracle VirtualBox
- **Domain:** Cybersecurity / Security Operations Center (SOC)
- **Project Type:** Hands-on Security Lab
- **Focus Areas:** Linux Hardening, Log Monitoring, Auditing, Access Control, and Incident Detection

### Why I Chose This Project

I chose this project to gain practical experience in cybersecurity and understand how SOC teams monitor and secure systems. It provides hands-on exposure to Linux security tools, system auditing, firewall management, authentication monitoring, and incident investigation.

---

## 2. Lab Environment and Base System

The lab was configured using Kali Linux running inside Oracle VirtualBox.

### Virtual Machine Configuration

- **Operating System:** Kali Linux (Version: Add your version)
- **Hypervisor:** Oracle VirtualBox
- **CPU:** Add allocated CPU cores
- **RAM:** Add allocated memory
- **Storage:** Add allocated disk size
- **Network Configuration:** Add your network mode (NAT / Bridged / Host-only)

### Initial System Verification

The following checks were performed to understand the initial system configuration.

```bash
cat /etc/os-release
uname -r
hostnamectl
ip addr
ip route
free -h
df -h
```

### Evidence

**Figure 1: Kali Linux Version and Kernel**

![OS Version](screenshots/01-os-version.png)

**Figure 2: Initial Network Configuration**

![Network Configuration](screenshots/03-network-initial.png)

---

## 3. Security Tools Installed

The following tools were installed and configured to implement basic security monitoring and protection.

| Tool | Purpose |
|---|---|
| rsyslog | Collects and stores system and authentication logs |
| auditd | Monitors system events, file modifications, and privileged activities |
| UFW | Manages firewall rules and controls network traffic |
| Fail2ban | Detects repeated failed authentication attempts and blocks offending IP addresses |
| OpenSSH Server | Provides secure remote access through SSH |

### Installation

```bash
sudo apt update
sudo apt full-upgrade -y

sudo apt install rsyslog auditd ufw fail2ban openssh-server -y
```

### Service Verification

```bash
sudo systemctl status rsyslog
sudo systemctl status auditd
sudo systemctl status fail2ban
sudo systemctl status ssh
```

### Evidence

**Figure 3: Security Services Status**

![Services](screenshots/06-services.png)

---

## 4. System Hardening

System hardening involves reducing security vulnerabilities by configuring the operating system according to security best practices.

### 4.1 Security Updates

**Objective:** Ensure the system has the latest available security updates and package fixes.

**Implementation:**

```bash
sudo apt update
sudo apt full-upgrade -y
```

**Verification:**

```bash
apt list --upgradable
```

**Expected Result:** The system should be updated with available package upgrades.

### 4.2 Firewall Configuration (UFW)

**Objective:** Restrict unauthorized incoming network connections using firewall rules.

**Implementation:**

Set the default incoming policy to deny and outgoing policy to allow.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH access:

```bash
sudo ufw allow OpenSSH
```

Enable the firewall:

```bash
sudo ufw enable
```

**Verification:**

```bash
sudo ufw status verbose
```

**Expected Result:**
- Incoming connections are denied by default.
- Outgoing connections are allowed.
- SSH connections are permitted.
- Only explicitly allowed incoming traffic is accepted.

**Evidence:**

![UFW Configuration](screenshots/08-ufw-rules.png)

### 4.3 User and Privilege Management

**Objective:** Follow the principle of least privilege by ensuring users have only the permissions required for their responsibilities.

**Implementation:**

Review existing users:

```bash
cat /etc/passwd
```

Check the current user:

```bash
whoami
id
```

Review sudo privileges:

```bash
sudo -l
```

**Expected Result:**
- The SOC analyst account should operate as a standard user.
- Administrative privileges should be used only when required.
- Unnecessary sudo access should be avoided.

---

## 5. Security Validation and Testing

Security validation was performed to verify whether the implemented security controls were functioning as expected.

### 5.1 Audit Logging – File Modification Monitoring

**Objective:** Detect modifications to the Linux account database file `/etc/passwd`.

**Implementation:**

Add an audit rule:

```bash
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
```

Where:
- `-w` specifies the file to monitor.
- `-p wa` monitors write and attribute changes.
- `-k` assigns a searchable audit event key.

**Testing:**

Perform a controlled account creation test:

```bash
sudo useradd soc-test-user
```

Search for the corresponding audit event:

```bash
sudo ausearch -k passwd_changes -i
```

After testing, remove the temporary account:

```bash
sudo userdel soc-test-user
```

**Expected Result:** Auditd should record the account database modification event.

**Observed Result:** Add your actual audit output here.

**Validation Status:** Update after checking the audit logs.

**Evidence:**

![Auditd Event](screenshots/16-auditd-event.png)

### 5.2 File Permission Validation

**Objective:** Verify that sensitive system files have appropriate permissions.

**Implementation:**

```bash
ls -l /etc/passwd
ls -l /etc/shadow
stat /etc/passwd
stat /etc/shadow
```

**Expected Result:**
- `/etc/passwd` should have appropriate read permissions.
- `/etc/shadow` should be restricted to authorized access.
- Standard users should not have permission to modify sensitive account files.

**Observed Result:** Record the actual permission values.

**Validation Status:** Update based on the command output.

### 5.3 System Logging Validation

**Objective:** Verify that system and authentication activities are recorded.

**Implementation:**

Check rsyslog:

```bash
sudo systemctl status rsyslog
```

View authentication logs:

```bash
sudo tail -n 50 /var/log/auth.log
```

Search for failed authentication attempts:

```bash
sudo grep -i "failed password" /var/log/auth.log
```

**Expected Result:** Authentication activities and failed login attempts should be recorded when the relevant logging configuration is enabled.

**Observed Result:** Record the actual log entries.

**Validation Status:** Update after verification.

---

## 6. Recovery and Backup Strategy

Recovery procedures are important for restoring the system to a known secure state after configuration errors or unexpected changes.

### 6.1 VirtualBox Snapshot

A VirtualBox snapshot was created after completing the system hardening process.

**Snapshot Name:** `after-hardening`

**Creation Date:** Add actual date.

**Purpose:** To restore the virtual machine to its previous secured configuration if testing or configuration changes cause problems.

**Recovery Procedure:**

1. Shut down the virtual machine if necessary.
2. Open Oracle VirtualBox.
3. Select the Kali Linux virtual machine.
4. Navigate to Snapshots.
5. Select the `after-hardening` snapshot.
6. Restore the snapshot after confirming that the rollback is appropriate.

**Evidence:**

![VirtualBox Snapshot](screenshots/17-snapshot.png)

### 6.2 Configuration Backup

Important security configuration files should be backed up before making changes.

Example:

```bash
sudo mkdir -p /root/soc-config-backup

sudo cp /etc/ufw/ufw.conf /root/soc-config-backup/
sudo cp /etc/rsyslog.conf /root/soc-config-backup/
sudo cp /etc/fail2ban/jail.conf /root/soc-config-backup/
```

**Restoration Example:**

```bash
sudo cp /root/soc-config-backup/ufw.conf /etc/ufw/
sudo systemctl restart ufw
```

Restore only the relevant configuration files and verify the resulting service configuration.

---

## 7. SOC Demonstration – Authentication Monitoring

This section demonstrates how a SOC analyst can investigate failed SSH authentication attempts.

**Objective:** Identify repeated unsuccessful SSH login attempts through authentication logs.

### Implementation

Generate controlled failed SSH login attempts against the lab machine.

Example:

```bash
ssh invaliduser@localhost
```

Enter an incorrect password when prompted, if applicable.

### Log Investigation

Search authentication logs:

```bash
sudo grep -i "failed password" /var/log/auth.log
```

For systems using the systemd journal:

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

### Fail2ban Verification

Check Fail2ban status:

```bash
sudo fail2ban-client status
```

Check the SSH jail:

```bash
sudo fail2ban-client status sshd
```

**Expected Result:**
- Failed SSH authentication attempts should be recorded.
- Repeated failures should be detected by Fail2ban when the SSH jail is configured and active.
- The offending IP address should be blocked according to the configured jail policy.

**SOC Analyst Observation:**

Authentication logs help identify suspicious login patterns and support investigation of potential brute-force attempts.

---

## 8. Change Management Log

The following table summarizes the major security configuration changes implemented during the project.

| No. | Change | Reason | Implementation | Verification |
|---|---|---|---|---|
| 1 | Installed security tools | Enable monitoring and protection | APT installation | Service status |
| 2 | Enabled UFW firewall | Restrict incoming traffic | UFW rules | UFW status |
| 3 | Configured audit rules | Monitor sensitive file changes | auditctl | ausearch |
| 4 | Reviewed user privileges | Apply least privilege | User and sudo review | id, sudo -l |
| 5 | Verified system logging | Monitor authentication activities | rsyslog | auth.log |
| 6 | Configured recovery snapshot | Support system recovery | VirtualBox snapshot | Snapshot verification |

---

## 9. Key Learnings

Through this hands-on SOC lab, I gained practical experience in:

- Linux system administration and hardening.
- Installing and managing security monitoring tools.
- Configuring firewall rules using UFW.
- Monitoring sensitive file modifications using auditd.
- Understanding authentication logs and failed SSH login attempts.
- Implementing the principle of least privilege.
- Understanding basic brute-force detection using Fail2ban.
- Creating VirtualBox snapshots and restoring configurations.
- Documenting security changes and validating security controls.

---

## 10. Conclusion

This project provided practical exposure to fundamental Security Operations Center activities using Kali Linux.

By implementing system hardening, configuring security monitoring tools, validating audit events, investigating authentication logs, and establishing recovery procedures, I developed a better understanding of how Linux systems can be secured and monitored.

The lab demonstrates the importance of continuous monitoring, access control, security validation, and recovery planning in maintaining a secure computing environment.

---

## 11. Project Structure

```text
soc-lab-mini-project/
│
├── README.md
│
└── screenshots/
    ├── 01-os-version.png
    ├── 03-network-initial.png
    ├── 06-services.png
    ├── 08-ufw-rules.png
    ├── 16-auditd-event.png
    └── 17-snapshot.png
```

---

## Disclaimer

This project was performed in a controlled virtual lab environment for educational and cybersecurity learning purposes. All security testing was conducted on systems under my control or with appropriate authorization.
