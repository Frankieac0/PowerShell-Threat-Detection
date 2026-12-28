# PowerShell Threat Detection — Screenshot Evidence

This is a curated, chronological evidence set from Frank Coleman's controlled Windows/Splunk lab on November 30, 2026. The original lab figure numbers are retained where already assigned (gaps reflect omitted duplicate or intermediate screenshots); the alert-validation sequence is numbered 57–61. All images are derived from the saved lab screenshots. Some contain opaque redactions of host, user, and other internal identifiers, or are cropped to exclude unrelated browser and desktop areas. Search logic, event counts, technique IDs, severity, and test results have not been changed.

## 1. Logging, test activity, and data collection

| Figure | Screenshot | What it demonstrates |
|---|---|---|
| 04 | [Script block logging verification](04_script_block_logging_verification.png) | Windows PowerShell Operational log and enabled `EnableScriptBlockLogging = 1`; the initial command typo is retained alongside the corrected command. |
| 10 | [Comprehensive module logging](10_comprehensive_module_logging.png) | `EnableModuleLogging = 1` and the module-name wildcard `*`. |
| 11 | [Controlled process enumeration](11_controlled_process_enumeration.png) | Output from legitimate Windows process discovery in the lab. |
| 31 | [Universal Forwarder event log collection](31_forwarder_event_log_collection.png) | Configured the forwarder to collect Security, System, and PowerShell Operational logs into the main index. |
| 34 | [PowerShell telemetry ingestion](34_powershell_event_ingestion.png) | Splunk receives 262 PowerShell Operational events in the observed test window. |
| 35 | [Event ID distribution](35_event_id_distribution.png) | Includes 110 Event ID 4104 script-block records and 73 Event ID 4103 module-logging records. |
| 36 | [Script block content analysis](36_script_block_content_analysis.png) | SPL isolates Event ID 4104 and displays captured PowerShell script-block content. |

## 2. Detection engineering and behavioral investigation

| Figure | Screenshot | What it demonstrates |
|---|---|---|
| 41 | [Optimized command extraction](41_command_extraction_optimization.png) | Command extraction succeeds for all 73 sampled Event ID 4103 records. |
| 46 | [MITRE ATT&CK technique mapping](46_mitre_attack_technique_mapping.png) | Maps `Get-Process` (T1057), `Get-Service` (T1007), and `Get-WinEvent` (T1654). |
| 47 | [Investigation timeline](47_mitre_attack_investigation_timeline.png) | Five timestamped, mapped discovery events with host/user attribution fields (values redacted). |
| 49 | [Rolling-window correlation](49_rolling_window_discovery_correlation.png) | Correlates distinct discovery techniques across a rolling 30-minute window. |
| 51 | [Severity classification](51_behavioral_severity_classification.png) | A correlated set of three distinct techniques receives High severity. |
| 53 | [Multi-episode detection validation](53_multi_episode_detection_validation.png) | Identifies two independent High-severity activity episodes, each with three distinct techniques. |
| 56 | [Saved behavioral detection report](56_saved_report_validation.png) | Confirms the saved report displays both correlated episodes and their underlying counts. |

## 3. Scheduled alert and validation

| Figure | Screenshot | What it demonstrates |
|---|---|---|
| 57 | [Scheduled alert configuration](57_scheduled_alert_configuration.png) | Five-minute cron schedule, 35-minute lookup, results > 0, per-result trigger, 30-minute throttling on host/user/severity, and a High static alert action. |
| 58 | [Enabled alert confirmation](58_enabled_alert_confirmation.png) | The named scheduled alert is enabled and configured to record triggered alerts. |
| 59 | [Scheduler execution and suppression](59_scheduler_execution_and_suppression.png) | Eight successful scheduled searches; two fired alerts and six suppressed duplicate notifications. |
| 60 | [Trigger history](60_trigger_history.png) | Confirms the first alert fired at 7:30 PM and another at 8:05 PM. |
| 61 | [Second alert — fresh activity](61_fresh_activity_second_alert.png) | Fresh activity at approximately 8:02 PM is correlated into three distinct techniques and classified High, confirming that firing resumed on new activity. |

## Validation summary

- **8/8 scheduled searches succeeded.**
- **2 alerts fired; 6 duplicate notifications were suppressed.**
- The second alert matched fresh activity, not simply the first test event.
- These figures are controlled lab observations, not production detection coverage or performance. The suppression configuration can also suppress genuinely new activity with the same host, user, and severity within the throttling period. The exact suppression-expiry boundary was not established.

[Return to the project overview](../README.md)
