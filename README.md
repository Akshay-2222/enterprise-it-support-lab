# Enterprise IT Support & Cloud Operations Lab

A hands-on infrastructure lab simulating real-world L1/L2 cloud support operations on AWS EC2 — covering incident detection, diagnosis, resolution, and full Jira lifecycle management across 5 production-equivalent failure categories.

---

## What This Lab Simulates

This lab replicates the daily workflow of a cloud support or NOC engineer: monitoring a live Ubuntu EC2 instance via CloudWatch, receiving SNS alerts on threshold breaches, diagnosing failures using Linux CLI tools, and managing the full incident lifecycle in Jira — from ticket creation through root cause analysis to closure.

---

## Incident Categories Covered

| # | Incident Type | Diagnostic Tools Used | Resolution Approach |
|---|---|---|---|
| 1 | CPU Spike | `top`, `ps aux` | Identified high-CPU process, terminated runaway PID |
| 2 | Disk Exhaustion | `df -h` | Located disk usage culprit, cleared files to restore capacity |
| 3 | DNS Resolution Failure | `ping`, `nslookup` | Verified DNS config, confirmed resolution path |
| 4 | SSH Access Error | `ssh`, Security Group review | Checked key permissions and inbound port 22 rules |
| 5 | Nginx Service Outage | `systemctl status nginx`, `systemctl restart nginx` | Restarted service, verified recovery |

---

## Incident Workflow

```
CloudWatch Alarm Triggered
        ↓
SNS Email Notification Received
        ↓
Jira Ticket Created
        ↓
Linux CLI Diagnosis
        ↓
Root Cause Identified → Fix Applied
        ↓
RCA Documented in Jira
        ↓
Ticket Closed
```

---

## Monitoring & Alerting Setup

**CloudWatch Alarms configured:**
- CPU Utilisation threshold breach → SNS alert triggered
- Alert delivered via SNS email subscription within 2 minutes

**Detection-to-alert time: under 2 minutes.**

---

## Evidence — Incident Walkthrough

### Step 1 — CloudWatch Alarm Triggered
![CloudWatch Alarm](screenshots/01-cloudwatch-alarm.png)

### Step 2 — SNS Email Notification Received
![SNS Email](screenshots/02-sns-email.png)

### Step 3 — Jira Ticket Created
![Jira Ticket](screenshots/03-jira-ticket.png)

---

### Incident — CPU Spike
**Detected:** High CPU utilisation alarm triggered

![CPU High](screenshots/04-cpu-high.png)

**Resolved:** Process identified via `top`, terminated, CPU normalised

![CPU Fixed](screenshots/05-cpu-fixed.png)

---

### Incident — Disk Exhaustion
**Detected:** Disk usage at critical level confirmed via `df -h`

![Disk Before](screenshots/06-disk-before.png)

**Resolved:** Files cleared, disk usage restored to healthy level

![Disk After](screenshots/07-disk-after.png)

---

### Incident — Nginx Service Outage
**Detected:** Nginx service down, web requests failing

![Nginx Down](screenshots/08-nginx-down.png)

**Diagnosed:** Service status checked via `systemctl status nginx`

![Nginx Status](screenshots/09-nginx-status.png)

**Resolved:** Service restarted, confirmed running

![Nginx Fixed](screenshots/10-nginx-fixed.png)

---

### RCA and Ticket Closure — Jira
All investigation steps, root cause findings, and resolution actions documented in Jira comments before ticket closure — following standard L1/L2 handoff format.

![Jira Comments](screenshots/11-jira-comments.png)

---

## Tech Stack

| Category | Tool |
|---|---|
| Cloud | AWS EC2 (Ubuntu Linux) |
| Monitoring | AWS CloudWatch |
| Alerting | AWS SNS |
| Ticketing | Jira |
| Linux Diagnostics | top, df -h, systemctl, ping, nslookup, ssh |
| Web Server | Nginx |

---

## Repository Structure

```
enterprise-it-support-lab/
├── aws-monitoring/         # CloudWatch alarm configs and SNS setup
├── jira/                   # Jira ticket exports and RCA documentation
├── linux-issues/           # Per-incident diagnosis notes and commands
├── networking/             # DNS and SSH troubleshooting references
├── screenshots/            # Evidence screenshots for each incident stage
└── README.md
```

---

## Skills Demonstrated

- L1/L2 incident detection, triage, and resolution workflows
- AWS CloudWatch monitoring and SNS alerting configuration
- Linux system diagnostics using production-standard CLI tools
- Jira-based incident lifecycle management including RCA documentation
- Runbook documentation for recurring infrastructure incident types

---

## Author

**Akshay Kumar Surabathula**
Aspiring Cloud Support Engineer | AWS Certified Cloud Practitioner
[GitHub](https://github.com/Akshay-2222) · [LinkedIn](https://linkedin.com/in/akshay-kumar-surabathula)
