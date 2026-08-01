# Nmap Learning Notes

> Personal notes from my hands-on practice using Nmap against a Metasploitable2 virtual machine in a controlled lab environment.

---

# Lab Environment

## Attacker Machine

- Kali Linux
- Nmap installed
- Metasploit Framework

## Target Machine

- Metasploitable2
- Running on VirtualBox
- Intentionally vulnerable for security training

---

# Objective

The goal of this exercise was to practice reconnaissance by:

- Discovering live hosts
- Identifying open ports
- Detecting running services
- Determining service versions
- Running vulnerability detection scripts
- Researching CVEs
- Exploiting a known vulnerability in a controlled environment using Kali Linux

---

# Initial Scan

I first performed a basic scan against the Metasploitable2 machine.

```bash
nmap <target-ip>
```

This revealed multiple open ports and services running on the target.

Some of the ports discovered included:

| Port | Service |
|------|---------|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | RPC |
| 139 | NetBIOS |
| 445 | SMB |
| 3306 | MySQL |
| 5432 | PostgreSQL |

Metasploitable2 intentionally exposes many vulnerable services, making it ideal for practicing reconnaissance and exploitation.

---

# Service Version Detection

To identify the software versions running on each service, I used:

```bash
nmap -sV <target-ip>
```

The scan revealed that port **21** was running:

```
vsftpd 2.3.4
```

Version detection is important because software versions can often be matched with publicly known vulnerabilities.

---

# Vulnerability Scanning

Next, I used the Nmap Scripting Engine (NSE) to search for known vulnerabilities.

Example:

```bash
nmap --script vuln <target-ip>
```

The vulnerability scripts identified that the FTP service (**vsftpd 2.3.4**) had a known security issue.

From the scan results, I researched the associated **CVE (Common Vulnerabilities and Exposures)** entry to better understand the vulnerability, its impact, and available exploits.

---

# Researching the Vulnerability

After identifying the vulnerable service, I researched:

- Software version
- Vulnerability description
- Associated CVE
- Available exploit modules
- How the vulnerability works

This step helped me understand how attackers identify exploitable services after performing reconnaissance.

---

# Exploitation

Using Kali Linux and the Metasploit Framework, I searched for an exploit matching the vulnerable FTP service.

After configuring the required parameters (such as the target IP), I successfully exploited the vulnerable service in the lab environment and obtained access to the target machine.

This demonstrated how reconnaissance data gathered by Nmap can be used during later stages of a penetration test.

---

# Other Scans Performed

In addition to scanning port 21, I experimented with several other Nmap scan types.

## SYN Scan

```bash
nmap -sS <target-ip>
```

Used to perform a fast TCP SYN scan.

---

## Service Detection

```bash
nmap -sV <target-ip>
```

Identified software versions running on open ports.

---

## OS Detection

```bash
nmap -O <target-ip>
```

Attempted to identify the operating system of the target.

---

## Aggressive Scan

```bash
nmap -A <target-ip>
```

Collected:

- Service versions
- Operating system information
- Default NSE script results
- Traceroute information

---

## Default NSE Scripts

```bash
nmap -sC <target-ip>
```

Executed default scripts to gather additional information about running services.

---

## Vulnerability Scan

```bash
nmap --script vuln <target-ip>
```

Checked services for known vulnerabilities using available NSE scripts.

---

# What I Learned

Through this exercise, I learned that:

- Nmap is an essential reconnaissance tool for penetration testing.
- Service version detection is valuable for identifying outdated or vulnerable software.
- NSE scripts can automate vulnerability discovery.
- CVEs provide detailed information about publicly known security issues.
- Reconnaissance is a critical step before attempting exploitation.
- Different Nmap scan types reveal different information about a target.
- Metasploit can leverage vulnerabilities discovered during reconnaissance in an authorized lab environment.

---

# Key Takeaways

- Reconnaissance is the foundation of penetration testing.
- Accurate service enumeration makes vulnerability research easier.
- Knowing software versions allows mapping services to known CVEs.
- Nmap and Metasploit complement each other during security assessments.
- Hands-on practice with Metasploitable2 provides valuable experience in identifying and understanding common vulnerabilities.

---

# Commands Used

```bash
# Basic scan
nmap <target-ip>

# SYN scan
nmap -sS <target-ip>

# Version detection
nmap -sV <target-ip>

# Default scripts
nmap -sC <target-ip>

# Vulnerability scan
nmap --script vuln <target-ip>

# OS detection
nmap -O <target-ip>

# Aggressive scan
nmap -A <target-ip>
```

---

# Note

All activities described in these notes were performed in a controlled laboratory environment using Kali Linux and the intentionally vulnerable Metasploitable2 virtual machine. These techniques should only be used on systems for which you have explicit authorization to test.
