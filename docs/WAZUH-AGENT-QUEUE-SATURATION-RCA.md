# Wazuh agent queue saturation — incident investigation and RCA

Date: 2026-11-30 (IST). Scope: WIN-01, agent 001, isolated cyber range. Status: immediate remediation validated under observed workload; underlying trigger and historical loss remain unverified.

## Incident and evidence

November 27: Windows Security records 56253/56254 existed locally but were absent from the inspected manager archive. Queue full (203) at 11:34:20, flooding (204) at 11:34:34, recovery (205) at 11:35:14. Saturation is a plausible contributor, not proof of specific drops.

November 30: queue warning (202) 12:35:22, full (203) 12:35:40, normal (205) 12:36:09. Configuration last written 12:40:28; agent process started 12:41:10. Approved change: enabled buffer, queue_size 5000 -> 20000, events_per_second unchanged at 500. No intentional telemetry exclusions or rule changes.

## Historical telemetry analysis

Read-only PowerShell Get-WinEvent queries against Microsoft-Windows-Sysmon/Operational, grouped by TimeCreated minute and second, and XML EventData Image.

Minute counts 12:25–12:40: 24, 26, 28, 28, 129, 24, 28, 24, 24, 646, 7490, 183, 26, 89, 1880, 66.

Peak seconds during 12:35 (seconds: counts): 17:1114, 37:919, 16:826, 19:795, 38:730, 09:719, 08:396, 18:365, 15:321, 36:228. Six seconds exceeded 500 EPS; peak approximately 2.23 times configured transmission limit. Event generation is not identical to agent ingestion.

Historical Image grouping: Sysmon64.exe 5347; powershell.exe 505; Explorer.EXE 355; consent.exe 347; svchost.exe 329; smartscreen.exe 162. Sysmon accounts for approximately 71.4% of the 7490 minute events. A subsequent XML text-match query for Sysmon64.exe returned 5346 Event 12 (registry object create/delete) and one Event 22 (DNS query). This text match is not a strict Image-field/event-ID join.

Current ten-minute channel sample: Security 49, Sysmon 2370, System 0, Application 2. A separate rolling sample showed Sysmon ID 12 dominant (1417), followed by ID 7 (463), ID 13 (223), ID 11 (163). Another rolling sample attributed 892 ID 12 events to Sysmon64.exe. Registry targets included WinTrust Software Publishing and Windows certificate stores (Disallowed, CRLs, CTLs). These suggest trust-verification activity but do not establish the precise historical trigger. Rolling samples are distinct, not a single joined dataset.

## Validation

| Time IST | Status | Buffered events | Generated | Sent (includes control messages) |
|---|---|---:|---:|---:|
| 13:53:12 (last ACK) | connected | 402 | 37338 | 37154 |
| 13:55:45 | connected | 0 | 37919 | 38144 |
| 13:56:49 | connected | 0 | 37999 | 38227 |
| 13:56:59 | connected | 0 | 38103 | 38332 |

Read-only verification: inspect client_buffer in ossec.conf, read wazuh-agent.state, compare config LastWriteTime with WazuhSvc process StartTime. Dashboard search agent.name:"WIN-01" AND rule.id:("202" OR "203" OR "204" OR "205") showed no later queue warnings through the inspected 13:52 view.

Controlled replay already documented in [WinRM investigation](AD-LATERAL-MOVEMENT-WINRM-INVESTIGATION.md): basic telemetry 3/3 in archive and alerts; Administrator four 100107 alerts; Alice zero 100107 and four 67027 alerts. These are test-specific observations, not global detection rates.

## Assessment and limitations

High confidence that bursty Sysmon registry telemetry contributed to queue pressure. The exact cause of saturation is not proven: collection/backlog timing, other channels and actual drain rate were not measured. Specific historical event losses, equivalent-peak-load resilience and long-term reliability remain unverified. The buffer drained and remained empty across observed samples following the approved change. No claim that all historical missing events were recovered.

Retain Sysmon registry coverage; no filtering proposed without impact assessment and approval. If recurrence occurs, measure agent queue and manager processing alongside event generation before tuning. No new DET number, firewall change or Stage D progression.

## Resume gate

Review WinRM response/cleanup scope, alert cardinality, cross-rule correlation and measurable acceptance criteria before further changes. See [project state](PROJECT-STATE.md).
