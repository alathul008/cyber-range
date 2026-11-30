# AD/Lateral-Movement Scenario — WinRM Evidence Record

## Status

**Evidence captured; scenario remains in Stage C planning/validation. No DET number assigned.**

This record documents the controlled WinRM activity performed on 2026-10-09 using ARCH-01 and WIN-01. It does not mark a new detection objective complete and does not replace DET-001 through DET-021.

## Scope and Objective

Validate whether a controlled remote Windows Remote Management (WinRM) session from the lab ATTACK zone to the lab ENTERPRISE endpoint produces observable network and Windows process telemetry in Wazuh.

- Operator: ARCH-01 — `10.10.30.100`
- Target: WIN-01 — `10.10.20.100`
- Domain: `corp.home.arpa` / `CORP`
- Transport: TCP destination port `5985` (WinRM HTTP)
- Monitoring: Wazuh on WAZUH-01; WIN-01 agent `001`

## Controlled Activity

A successful Evil-WinRM session was established from ARCH-01 to WIN-01 using `CORP\Administrator`. During the session, benign commands including `whoami` and `hostname` were executed. The session was then exited.

This was authorized activity in the isolated cyber range. The evidence below is from observed logs; it does not imply malicious intent.

## Observed Evidence

### 1. Sysmon network connection and Wazuh rule 92110

Wazuh generated native rule `92110` with description:

`Detected WinRM activity from 10.10.30.100 to 10.10.20.100`

Observed fields:

- Agent: `WIN-01` (agent ID `001`)
- Sysmon Event ID: `3`
- Event UTC time: `2026-10-09 07:00:15.404Z`
- Source: `10.10.30.100:34504`
- Destination: `10.10.20.100:5985`
- Protocol: TCP
- Initiated: false
- Process image: `System`
- Wazuh alert timestamp: `2026-10-09T07:00:37.098Z`
- Native ATT&CK metadata: `T1021.006 — Windows Remote Management` (Lateral Movement)

The rule establishes that the observed network connection matched Wazuh's WinRM detection. The technique mapping is native rule metadata; it is not, by itself, proof of malicious activity.

### 2. Windows Security privileged-logon telemetry

The test's observed Windows Security events included:

- Event ID `4672`: special privileges assigned to a new logon.
- Event ID `4688`: process creation.

The previously inspected event records showed the privileged account `CORP\Administrator` and Logon ID `0x4c69ba` for the relevant 4672/4688 sequence.

### 3. Custom rule 100107

Wazuh generated custom rule `100107`:

`Privileged logon followed by process creation on Windows endpoint.`

Two alerts were observed during the 07:00 UTC test:

- Alert timestamp: `2026-10-09T07:00:40.484Z`; Event ID 4688; process `whoami.exe`; Logon ID `0x4c69ba`; parent `wsmprovhost.exe`.
- Alert timestamp: `2026-10-09T07:00:40.505Z`; Event ID 4688; process `conhost.exe`; Logon ID `0x4c69ba`.

These records show that rule 100107 fired for process-creation events under the recorded Logon ID. The rule is process/correlation telemetry; the two alerts are not a single cross-event alert joining rule 92110 to rule 100107.

## ATT&CK Mapping

- **T1021.006 — Windows Remote Management:** present as native metadata on Wazuh rule 92110 for the observed connection to TCP 5985.
- No claim of malicious behavior is made. The session was intentionally generated as a controlled lab test.
- No additional ATT&CK technique is claimed from these records alone.

## Investigation Pivots

Use these observed pivots to reproduce the investigation:

1. Wazuh agent: `001` / `WIN-01`.
2. Source/destination: `10.10.30.100 → 10.10.20.100:5985`.
3. Sysmon Event ID 3 event time: `2026-10-09 07:00:15.404Z`.
4. Windows Security Logon ID: `0x4c69ba`.
5. Process chain: `wsmprovhost.exe → whoami.exe`, plus `conhost.exe`.
6. Wazuh rule IDs: `92110`, `100107`.

## Validation Assessment

| Check | Result | Evidence boundary |
|---|---|---|
| WinRM network telemetry | PASS | Sysmon Event ID 3 and rule 92110 observed |
| Windows process telemetry | PASS | Security Event ID 4688 observed |
| Privileged-logon/process rule | PASS for observed test | Rule 100107 fired on qualifying process events |
| Cross-rule end-to-end correlation (92110 + 100107) | NOT VALIDATED | The records are separate alerts; no single correlation joins them |
| Negative test for this scenario | NOT RECORDED HERE | Do not claim a negative validation from this test |
| Response/containment validation | NOT PERFORMED | No response metric is claimed |
| Replay metrics / false-positive rate | NOT MEASURED | No performance metric is claimed |

## Detection Gaps and Next Work

1. Review the relevant raw archived events alongside the alerts to preserve a reproducible timeline.
2. Investigate whether a useful correlation between WinRM network activity and the corresponding Windows logon/process events can be reliably established with available identifiers. Do not assume that timing alone proves a relationship.
3. Define a benign negative/control test and record its actual result before claiming specificity.
4. Decide on an alert unit and evaluate rule 100107 alert cardinality; multiple qualifying process events can produce multiple alerts.
5. Define response actions, detection improvement, replay criteria, and measurable outcomes before considering the scenario complete.

## Network Exception Note

During this test, temporary lab firewall exceptions were used to permit ARCH-01 to reach WIN-01 on TCP 5985. They are intentionally **not declared removed** in this record. Keep them scoped to the lab scenario and review them when the next scenario's required access is defined. VMnet0 remains the real-LAN bridged network and must not be used to expose vulnerable lab targets.

## Evidence Integrity

This record reflects the alert output inspected on 2026-10-09. It records only observed events and explicitly marks unperformed or unvalidated work. No new DET number is assigned.


## 2026-10-26 Rule 100107 Gate Review

This is a documentation/evidence review checkpoint; no Wazuh rule, endpoint permission, firewall, or VMware setting was changed.

### Confirmed from the existing repository record

The documented DET-019 definition of rule `100107` is:

```xml
<rule id="100107" level="12" frequency="2" timeframe="60">
  <if_matched_sid>67028</if_matched_sid>
  <same_field>win.eventdata.subjectLogonId</same_field>
  <if_sid>67027</if_sid>
</rule>
```

The documented logic depends on the native rule `67028` (Security Event 4672), the current-event parent `67027` (Security Event 4688), and a matching `win.eventdata.subjectLogonId` within the configured correlation window. It is **not** a general 4624-to-process rule, and Sysmon Event 1 or Event 3 alone does not satisfy its documented 4672/4688 conditions.

The already-recorded Alice evidence identifies Logon ID `0x6e737d` in the successful 4624 and process-creation evidence, while the documented search found no `100107` alert for that ID. This absence does not, by itself, prove why the rule did not fire.

### Root-cause status: NOT YET CONCLUSIVE

The next evidence gate is to check for a rule `67028` / Event 4672 record on WIN-01 whose `subjectLogonId` is `0x6e737d`, around the Alice session time. The current runtime contents of `/var/ossec/etc/rules/local_rules.xml` have not been independently re-read during this checkpoint, so the repository's documented rule definition must not be treated as fresh proof of the active configuration.

- If no matching 4672 exists, the documented correlation prerequisite was absent for that session.
- If one exists, compare its actual field value and timestamp with the qualifying 4688 events and check the deployed rule configuration before assigning a cause.

No rule change is proposed or authorized at this stage.


### Follow-up evidence — 4672 username and Logon ID searches

On 2026-10-26, the Wazuh Threat Hunting Events view was queried for `agent.name:WIN-01 AND rule.id:67028` across the last 90 days. It returned 130 hits. The inspected event was Windows Security Event 4672, Record ID 50179, account `CORP\\Administrator`, Logon ID `0x43b36e`, with original Windows event time `2026-10-10T04:58:24.4744393Z`.

Two narrower searches returned no results:
- `agent.name:WIN-01 AND rule.id:67028 AND data.win.eventdata.subjectLogonId:"0x6e737d"`
- `agent.name:WIN-01 AND rule.id:67028 AND data.win.eventdata.subjectUserName:alice`

These results establish only that the selected Wazuh view returned no hits for those exact filters. They do not yet prove Alice had no Event 4672 because username/field representation and time/index scope have not been independently ruled out. Root cause remains unconfirmed. Next, search WIN-01 events by both 4624 target account and 4672/4688 subject account fields without restricting the rule ID.

## 2026-11-27 — Fresh WinRM validation (historical checkpoint)

This checkpoint superseded the October investigation and is now historical. Historical observations above are retained as documentation, not as currently searchable telemetry. Stage C remains open; no DET-022 is assigned.

### Baseline and cleanup
- KALI-01 replaced ARCH-01 on the established ATTACK segment (VMnet4), using 10.10.30.100. Evil-WinRM v4.1 installed and verified.
- FW-01, DC-01, WAZUH-01 and WIN-01 were started; Kali was subsequently started for the test.
- With user-requested cleanup, September/October rotated local archive and alert files and 14 explicitly identified September/October alert indices were deleted. November files/index were preserved. Local archives decreased from about 4.9 GB to 303 MB; alerts from 260 MB to 3.7 MB. Physical disk reclamation was not verified (df still showed about 23 GB available). Pre-cleanup snapshot was recommended but not confirmed.
- Manager, indexer and Filebeat reported active. The remaining alert index `wazuh-alerts-4.x-2026.11.27` was green with 505 documents at verification. No archive indices were returned by the index listing. Windows Security logs were not cleared.
- WIN-01 WinRM was stopped; an attempted start under Alice failed. An elevated start succeeded, TCP 5985 listened, and Kali's TCP connectivity test succeeded. No firewall, VMware, membership, endpoint ACL or Wazuh rule changes were made during this checkpoint. Service was started, not reconfigured.

### Controlled activity
- Test start: 2026-11-27 06:01:53 UTC (11:31:53 IST).
- Authorized password-authenticated sessions from KALI-01 to WIN-01 using CORP\\Administrator and CORP\\alice succeeded; `whoami` and `hostname` returned the respective identities and WIN-01. Session closure was not independently verified.
- Wazuh search for rules 92110, 100107 and 67028 returned two 92110 alerts (11:34:30.516/.537 IST), one 67028 alert (11:34:29.059 IST), and zero 100107 alerts. These are search results, not total coverage guarantees. The two network alerts were not individually attributed to accounts.
- Wazuh 4624 search for network logons from 10.10.30.100 showed Administrator (0x14517f7, elevated token Yes) and Alice (0x14ed565 and 0x154d806, elevated token No). Native rule 92652 labels possible pass-the-hash; password authentication was used, so this label is not proof of pass-the-hash.

### Session correlation evidence
| Account / session | Wazuh observations |
|---|---|
| Administrator 0x14517f7 | 4624 and 4672 (67028), no matching 4688 found in searched results |
| Administrator 0x140db52 | Four 4688 (67027) events, no matching 4624/4672 found in searched results |
| Alice 0x14ed565 | 4624; four 4688 events (whoami.exe, HOSTNAME.EXE, two conhost.exe); no matching 4672 found |
| Alice 0x154d806 | 4624; no matching 4672/4688 found in supplied search |

Administrator process events on 0x140db52: Wazuh timestamps 11:34:29.094, .109, .155, .171 IST; whoami.exe and HOSTNAME.EXE were children of wsmprovhost.exe; the two conhost.exe events were children of the respective commands. Alice process events on 0x14ed565: 11:35:35.032, .047, .128, .140 IST.

### Raw Windows Security evidence — decisive correction

An elevated read-only Get-WinEvent query for both Administrator IDs returned:

| Windows time (IST) | Event | Record ID | Logon ID |
|---|---|---|---|
| 11:32:31 | 4672 | 56253 | 0x140db52 |
| 11:32:31 | 4624 | 56254 | 0x140db52 |
| 11:32:50 | 4672 | 56274 | 0x14517f7 |
| 11:32:50 | 4624 | 56275 | 0x14517f7 |

Both 4624 records were Administrator, Logon Type 3, ElevatedToken %%1842, LinkedLogonId 0x0. Thus Windows DID generate a matching 4672 for the process session 0x140db52. The previous inference that this session lacked special privileges is superseded. The reason its 4624/4672 were not found in indexed alerts remains unresolved. Windows event time and Wazuh alert time must not be mixed when evaluating the documented 60-second correlation window. Raw 4688 timestamps and deployed rule 100107 have not yet been checked. Alice's absence of 4672 in Wazuh does not prove absence in raw Windows logs.

### Resume gate — exact next action
In Wazuh Threat Hunting, select an absolute range covering November 27, 2026 11:30–11:45 IST (06:00–06:15 UTC), and run:

```text
agent.name:"WIN-01" AND data.win.system.eventRecordID:("56253" OR "56254" OR "56274" OR "56275")
```

Add eventRecordID, eventID, rule.id, subjectLogonId, targetLogonId and original event time (data.win.system.systemTime) columns as needed. Compare exact record IDs before checking manager archives, raw 4688 timestamps or the active rule. Do not replay October logs or repeat the completed queries. No rule/permission changes until the cause is established and approval obtained. Detection improvement, replay, response validation, cross-rule correlation, alert cardinality and scenario metrics remain open. User paused after the raw Windows evidence.

## 2026-11-30 — Controlled replay after agent buffer tuning

- Historical WIN-01 Security records 56253/56254 (session 0x140db52) existed locally but were absent from the inspected November 27 raw archive; 56274/56275 were present. Record IDs 56244–56265 were absent in that inspected archive, not a proven drop count.
- November 27 dashboard queue alerts: full (203) 11:34:20 IST, subsequent records archived 11:34:29, flooded (204) 11:34:34, recovered (205) 11:35:14. Saturation is the leading hypothesis, not proven causality for specific missing records.
- Approved WIN-01 agent configuration change: queue_size 5000 to 20000, events_per_second 500 unchanged, buffer enabled. Agent group default; no client_buffer block found in searched shared agent.conf files. Backup path: ossec.conf.pre-buffer-tuning.bak (backup command provided; existence not independently confirmed). WazuhSvc running after restart; manager agent 001 Active, version 4.14.7. No rule, firewall, group or VMware changes.
- Basic test: Security 4688 records 58888, 58890, 58891 all present in manager archive and alert JSON under rule 67027 level 3; dashboard returned three matching hits with corresponding timestamps.
- Administrator replay: session 0x749f07, source 10.10.30.100, WIN-01. Windows 4672/4624 records 58914/58915 at 12:52:32 IST; 4688 wsmprovhost record 58916, four command/process records 58917/58918/58921/58922 at 12:52:48. Dashboard returned seven hits with matching event types/timestamps, including four rule 100107 level 12 alerts at 12:52:54. Unique dashboard record IDs were not individually displayed.
- Alice replay: session 0x74f29a, 4624 record 58925, wsmprovhost 58926, four 4688 records 58927/58928/58931/58932. SubjectLogonId query returned four rule 67027 alerts and zero 100107. Positive and negative controls passed for these sessions only. ATT&CK T1021.006 describes the authorized WinRM behavior, not proof of compromise. No cross-rule network correlation validated.
- Queue health query for 12:02–13:02 IST: 202 at 12:35:22, 203 at 12:35:40, 205 at 12:36:09; no 204 or later queue alerts in this window. Subsequent verification established config write 12:40:28 and restart 12:41:10 IST, after the earlier queue alerts. No long-term stability or general false-positive rate claimed.
- Status: controlled privileged correlation replay passed; historical causal attribution, alert cardinality, long-term queue reliability, response validation and cross-rule network correlation remain open. DET-001–021 unchanged; no DET-022 assigned. Stage C remains active; next gate is review of remaining scenario scope and response/cleanup plan before any changes. Temporary firewall exception remains unless separately verified/changed.


## 2026-11-30 — Queue investigation (historical checkpoint)

See [Wazuh queue saturation RCA](WAZUH-AGENT-QUEUE-SATURATION-RCA.md). Configuration written 12:40:28 IST; agent restarted 12:41:10. Historical Sysmon burst 7490 events/minute, peak 1114 EPS, dominant Image Sysmon64.exe (5347); XML match predominantly ID 12. Buffer drained from 402 to zero and stayed empty in observed samples; no later queue warnings through inspected 13:52 view. Immediate remediation validated under observed workload only. Exact trigger, specific historical loss and equivalent peak-load resilience remain unverified. Administrator positive and Alice negative controls passed for the November 30 sessions. Historical next task (completed subsequently): review WinRM response/cleanup scope and acceptance criteria; cross-rule correlation and alert cardinality remain open. No DET-022, Stage D, or rule/firewall change without approval.

## 2026-11-30 — Containment and recovery (latest checkpoint)

- Before containment: WIN-01 WinRM running, TCP 5985 listening, one established connection from KALI-01 and four TimeWait entries. Provider processes PID 472 (CORP\\alice, 12:53:09) and 3524 (CORP\\Administrator, 12:52:32). TCP connection was not individually attributed to either identity.
- User approved temporary service-level containment, rollback Start-Service WinRM. Stop-Service completed at 14:34:31 IST (both displayed timestamps same second; not total response time). Afterward only three TimeWait entries remained, no listener or established connection or wsmprovhost output; WazuhSvc running. Kali nc -vz -w 5 to TCP 5985 timed out; direct old-shell failure not tested. No firewall/AD/rule changes.
- Post-containment dashboard 14:36:27–14:51:27 IST: 12 rule 67027 / Security 4688 hits; original event times visible after containment, confirming fresh telemetry.
- User approved recovery. WinRM running and listener creation 14:54:20 IST; Kali nc -nvz -w 5 returned open. Authorized fresh Administrator session returned corp\\administrator and WIN-01. Session exit not independently confirmed.
- Dashboard 14:43:42–14:58:42 IST returned 26 total hits across rules 92110, 100107, 67028, 67027 (not exclusively recovery hits). Visible post-recovery: four 100107 level 12 alerts at 14:58:07 with subjectLogonId 0x89b862; matching 67028 at 14:57:48; 92110 at 14:57:50 and two at 14:58:23. Separate 67028 at 14:58:21 has ID 0x8a335f. Network alerts are not individually joined to the session; exact account fields not shown in screenshot. Original event times and alert times differ.
- Result: service-level containment and recovery passed within observed scope. No claim of full isolation, direct old-client test, universal telemetry completeness or unified 92110/100107 correlation. Firewall exception remains pending review; historical event-loss attribution and peak-load resilience unverified.
- Service-level WinRM containment and authenticated recovery validated on November 30; post-recovery detection observed. Next gate: assess cross-rule correlation feasibility and alert cardinality using existing evidence; no new rule or replay without scope approval. Temporary firewall exception cleanup remains pending; no DET-022 or Stage D.
