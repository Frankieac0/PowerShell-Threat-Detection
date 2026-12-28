# PowerShell Threat Detection and Investigation Using Splunk

## Project Overview

This hands-on cybersecurity lab demonstrates the development, implementation, and validation of a behavioral threat detection system using Splunk Enterprise and Windows PowerShell event logs.

The project simulates discovery activity commonly associated with adversary reconnaissance and demonstrates how a Security Operations Center (SOC) analyst can detect, correlate, and investigate suspicious PowerShell activity.

## Project Objectives

- Collect and analyze Windows PowerShell event logs.
- Extract command names and user information using SPL.
- Map PowerShell activity to MITRE ATT&CK techniques.
- Correlate multiple discovery techniques within a rolling 30-minute window.
- Assign severity based on the number of distinct techniques detected.
- Configure automated scheduled alerts.
- Reduce duplicate alerts through throttling.
- Validate alert execution, suppression, and subsequent triggering.

## Tools and Technologies

- Windows 11
- Windows PowerShell
- Splunk Enterprise 10.2.2
- Splunk Search Processing Language (SPL)
- Windows PowerShell Event ID 4103
- MITRE ATT&CK Framework
- GitHub

## MITRE ATT&CK Technique Mapping

| PowerShell Command | Technique ID | Technique Name |
|---|---|---|
| Get-Process | T1057 | Process Discovery |
| Get-Service | T1007 | System Service Discovery |
| Get-WinEvent | T1654 | Log Enumeration |

## PowerShell Commands and Their Purpose

### Get-Process

Enumerates running processes on the Windows system.

### Get-Service

Identifies installed Windows services and their current status.

### Get-WinEvent -LogName System -MaxEvents 5

Retrieves the five most recent events from the Windows System event log.

These commands were executed in a controlled lab environment to simulate discovery behavior without performing malicious actions.

## Behavioral Detection Logic

The detection search correlates PowerShell activity by host and user, identifies activity episodes, and counts distinct MITRE ATT&CK techniques within a rolling 30-minute window.

### Severity Classification

| Distinct Techniques | Severity |
|---|---|
| 1 | Below alert threshold |
| 2 | Medium |
| 3 or more | High |

## Automated Alert Configuration

| Setting | Configuration |
|---|---|
| Alert Name | PowerShell Multi-Technique Behavioral Alert |
| Alert Type | Scheduled |
| Cron Expression | */5 * * * * |
| Search Time Range | Last 35 minutes |
| Trigger Condition | Number of results greater than 0 |
| Trigger Mode | For each result |
| Throttling | Enabled |
| Suppression Period | 30 minutes |
| Suppression Fields | host, PowerShellUser, Severity |
| Alert Action | Add to Triggered Alerts |
| Alert Action Severity | High |

## Detection and Alert Validation

Testing was conducted on November 30, 2026.

The initial alert successfully triggered at 7:30 PM after detecting three distinct MITRE ATT&CK discovery techniques.

Subsequent scheduled executions identified matching activity but suppressed duplicate alerts during the configured throttling period.

A second alert successfully triggered at 8:05 PM.

### Validation Results

| Scheduled Execution | Result |
|---|---|
| 7:30 PM | Alert triggered |
| 7:35 PM | Alert suppressed |
| 7:40 PM | Alert suppressed |
| 7:45 PM | Alert suppressed |
| 7:50 PM | Alert suppressed |
| 7:55 PM | Alert suppressed |
| 8:00 PM | Alert suppressed |
| 8:05 PM | Alert triggered |

All eight scheduled executions reported successful status.

## Investigation Findings

- PowerShell discovery activity was successfully identified.
- Three distinct MITRE ATT&CK techniques were correlated.
- The detection assigned a High severity classification.
- Automated alert scheduling operated successfully.
- Alert throttling prevented repeated notifications.
- Subsequent alert triggering was successfully validated.
- Splunk internal scheduler logs provided evidence of alert execution and suppression.

## Skills Demonstrated

- Security Information and Event Management (SIEM)
- SOC alert investigation
- Detection engineering
- Threat hunting
- Windows event log analysis
- PowerShell activity analysis
- SPL query development
- Regular expression field extraction
- Behavioral correlation
- MITRE ATT&CK mapping
- Alert tuning and suppression
- Security investigation documentation

## Limitations

The monitored PowerShell commands also have legitimate administrative uses. Detection of these commands does not independently establish malicious intent.

The detection currently covers three discovery techniques and requires additional testing before production deployment.

The Splunk alert action uses a fixed High severity, while the search results calculate severity dynamically.

The throttle can also suppress new activity with the same host, user and severity within its configured window; the exact expiration boundary and production coverage were not established by the lab.

## Screenshots and Supporting Evidence

The [screenshot evidence index](screenshots/README.md) includes 19 labeled and privacy-reviewed lab images, organized into logging and data collection, behavioral detection, and alert validation.

**Key evidence:**

- [PowerShell event ingestion](screenshots/34_powershell_event_ingestion.png)
- [MITRE ATT&CK technique mapping](screenshots/46_mitre_attack_technique_mapping.png)
- [Multi-episode behavioral detection](screenshots/53_multi_episode_detection_validation.png)
- [Scheduled alert configuration](screenshots/57_scheduled_alert_configuration.png)
- [Scheduler execution and suppression](screenshots/59_scheduler_execution_and_suppression.png)
- [Trigger history](screenshots/60_trigger_history.png)
- [Fresh activity detected by second alert](screenshots/61_fresh_activity_second_alert.png)

The controlled test showed eight successful scheduled searches, two alert firings and six suppressed duplicate notifications. Standalone SPL query files and the detailed investigation report remain to be added.

## Project Status

Technical implementation and lab validation completed.

Screenshot evidence organized and uploaded; remaining portfolio documentation is in progress.

## Disclaimer

This project was conducted in a controlled cybersecurity lab environment for educational and defensive security purposes.
