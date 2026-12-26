
# Project 03: Brute-Force Attack Detection Using Splunk

## Project Overview

This project demonstrates a SOC analyst workflow for detecting, investigating, and monitoring potential brute-force authentication attacks using Splunk Enterprise.

The investigation involved analysing synthetic Windows authentication logs, identifying suspicious login patterns, developing SPL detection logic, configuring an automated security alert, and validating alert performance after tuning.

## Tools and Technologies

- Splunk Enterprise (SIEM)
- Search Processing Language (SPL)
- Windows Security Event IDs
- CSV authentication logs
- GitHub
- MITRE ATT&CK Framework

## Project Objectives

- Identify repeated failed authentication attempts.
- Investigate suspicious source IP addresses and targeted accounts.
- Calculate the duration of suspicious authentication activity.
- Identify successful authentication following repeated failures.
- Develop a threshold-based brute-force detection rule.
- Configure an automated security alert.
- Reduce unnecessary repeated alerts through alert tuning.
- Validate detection effectiveness using fresh simulated events.

## Lab Environment and Dataset

The investigation was conducted in a controlled Splunk Enterprise lab using synthetic authentication logs.

The original dataset contains 12 authentication events.

| Event ID | Description | Count |
|---|---|---:|
| 4625 | Failed authentication | 10 |
| 4624 | Successful authentication | 2 |
| Total | Authentication events | 12 |

Dataset: [brute_force_auth_logs.csv](brute_force_auth_logs.csv)

The IP addresses used in this project are reserved for documentation and simulation purposes. No real systems or user accounts were attacked.

## 1. Failed Authentication Investigation

The following SPL query was used to identify failed authentication attempts by source IP address.

```spl
source="brute_force_auth_logs.csv" EventID=4625
| stats count as Failed_Attempts by SourceIP
| sort - Failed_Attempts
```

### Investigation Findings

| Source IP | Failed Attempts | Assessment |
|---|---:|---|
| 203.0.113.50 | 9 | Suspicious authentication activity |
| 198.51.100.20 | 1 | Below detection threshold |

The source IP address 203.0.113.50 generated nine failed authentication attempts targeting the Administrator account.

![Failed authentication visualization](splunk-failed-login-visualization.png)

## 2. Brute-Force Detection Rule

A threshold-based detection rule was developed to identify five or more failed authentication attempts from the same source IP address against the same user account within a fixed five-minute interval.

```spl
source="brute_force_auth_logs.csv" EventID=4625
| bin _time span=5m
| stats count as Failed_Attempts by _time SourceIP Username
| where Failed_Attempts >= 5
| sort - Failed_Attempts
```

Detection rule file: [brute_force_detection.spl](brute_force_detection.spl)

### Detection Results

| Field | Result |
|---|---|
| Date | 17 December 2026 |
| Detection window | 10:00–10:05 |
| Source IP | 203.0.113.50 |
| Target account | Administrator |
| Failed attempts | 9 |
| Detection threshold | 5 |
| Assessment | Potential brute-force attack |

![Five-minute brute-force detection](splunk-brute-force-5-minute-detection.webp)

## 3. Attack Duration Analysis

The duration of the suspicious authentication activity was calculated using the earliest and latest failed login timestamps.

```spl
source="brute_force_auth_logs.csv" SourceIP="203.0.113.50" EventID=4625
| stats count as Failed_Attempts earliest(_time) as First_Failure latest(_time) as Last_Failure by SourceIP Username
| eval Duration_Seconds=round(Last_Failure-First_Failure,0)
| convert ctime(First_Failure) ctime(Last_Failure)
| table SourceIP Username Failed_Attempts First_Failure Last_Failure Duration_Seconds
```

| Metric | Result |
|---|---|
| First failed login | 10:00:01 |
| Last failed login | 10:01:53 |
| Total failed attempts | 9 |
| Duration | 112 seconds |
| Duration in minutes | 1 minute 52 seconds |

The concentration of failed authentication attempts within a short period was consistent with potential brute-force activity.

![Attack duration analysis](brute-force-attack-duration.png)

## 4. Potential Account Compromise

Further investigation identified a successful authentication event following nine consecutive failed login attempts.

| Indicator | Finding |
|---|---|
| Source IP | 203.0.113.50 |
| Target account | Administrator |
| Failed attempts | 9 |
| Last failed login | 10:01:53 |
| Successful login | 10:02:07 |
| Successful authentication Event ID | 4624 |
| Time between last failure and success | 14 seconds |

A successful login following repeated authentication failures is a significant security indicator that warrants further investigation.

This pattern suggests potential credential compromise but does not independently confirm that an account was compromised.

![Successful login following repeated failures](successful-login-after-nine-failures.png)

## 5. Automated Security Alert

An automated Splunk alert was configured to identify authentication activity exceeding the detection threshold.

| Configuration | Setting |
|---|---|
| Alert name | SOC - Brute Force Login Detection |
| Alert type | Scheduled |
| Cron expression | `*/5 * * * *` |
| Execution frequency | Every five minutes |
| Detection threshold | Five failed attempts |
| Trigger condition | Number of results greater than zero |
| Trigger frequency | Once per matching execution |
| Severity | High |
| Alert action | Add to Triggered Alerts |
| Alert expiration | 24 hours |

The alert successfully generated a notification when suspicious authentication activity was identified.

![Triggered alert results](splunk-triggered-alert-results.png)

## 6. Alert Tuning and Optimization

During initial testing, the alert repeatedly detected the same historical authentication events because its search time range was configured as All time.

This behaviour could contribute to alert fatigue in a SOC environment.

The alert was optimized by restricting the search time range to the last five minutes while retaining the existing detection threshold and scheduled execution frequency.

| Configuration | Before Tuning | After Tuning |
|---|---|---|
| Search time range | All time | Last 5 minutes |
| Execution frequency | Every 5 minutes | Every 5 minutes |
| Detection threshold | 5 | 5 |
| Historical duplicate alerts | Observed | No longer observed during validation |

![Optimized alert schedule](splunk-alert-optimized-schedule.png)

### Scheduler Validation

Splunk internal scheduler logs were examined to verify that the alert continued executing successfully after optimization.

```spl
index=_internal sourcetype=scheduler
savedsearch_name="SOC - Brute Force Login Detection"
| table _time savedsearch_name status result_count
| sort - _time
```

The scheduler returned successful executions with zero matching results after tuning, demonstrating that the alert continued running without repeatedly reporting the original historical activity.

![Scheduler validation](splunk-scheduler-validation.png)

## 7. Post-Tuning Alert Validation

A separate controlled test was conducted on 26 December 2026 to verify that the optimized alert retained its ability to detect new suspicious authentication activity.

Six synthetic failed authentication events were imported into Splunk using a different documentation-only source IP address.

The original investigation dataset was preserved unchanged.

A dedicated source type, `soc_csv_fresh_test`, was configured to assign current ingestion timestamps to the simulated events. This timestamp behaviour was used exclusively for the controlled validation exercise.

### Validation Results

| Field | Result |
|---|---|
| Test date | 26 December 2026 |
| Source IP | 192.0.2.75 |
| Target account | Administrator |
| Event ID | 4625 |
| Simulated failed attempts | 6 |
| Detection threshold | 5 |
| Ingestion timestamp | 02:27:16 |
| Detection window | 02:25–02:30 |
| Automatic alert trigger | 02:30:02 |
| Time from ingestion to alert | 2 minutes 46 seconds |
| Matching detection results | 1 |
| Validation outcome | PASSED |

The existing scheduled alert automatically detected the new simulated activity without requiring changes to the SPL detection rule.

![Post-tuning alert validation](splunk-post-tuning-alert-validation.png)

This test demonstrated that alert tuning reduced repeated historical notifications while preserving detection capability for the tested scenario.

## 8. MITRE ATT&CK Mapping

| Field | Classification |
|---|---|
| Tactic | Credential Access |
| Technique | Brute Force |
| Technique ID | T1110 |
| Relevant sub-technique | Password Guessing (T1110.001) |

The simulated authentication pattern is consistent with the MITRE ATT&CK Brute Force technique.

Reference: [MITRE ATT&CK - Brute Force](https://attack.mitre.org/techniques/T1110/)

## 9. Recommended Incident Response Actions

In a real SOC environment, the following actions would be considered:

- Validate the alert and investigate the source IP address.
- Review successful and failed authentication events.
- Investigate the targeted Administrator account.
- Review account activity following successful authentication.
- Escalate suspected credential compromise.
- Consider blocking malicious source IP addresses where appropriate.
- Reset compromised credentials and revoke active sessions where justified.
- Enforce multi-factor authentication.
- Review account lockout and password policies.
- Document investigation findings and response actions.

These are recommended response actions and were not performed against real systems during this simulation.

## 10. Limitations and Future Improvements

- The investigation used synthetic authentication logs rather than live production telemetry.
- The detection rule uses fixed five-minute buckets, which may miss activity distributed across bucket boundaries.
- Legitimate repeated authentication failures may generate false positives.
- Distributed and low-frequency brute-force activity may require additional detection logic.
- The fresh-event validation used ingestion timestamps rather than original authentication timestamps.
- Delayed log ingestion may cause events to fall outside the scheduled search window.
- Production deployment would require further testing, threshold calibration, and environmental baselining.

Future improvements could include rolling-window detection, delayed-ingestion handling, distributed attack detection, and correlation between failed and successful authentication events.

## 11. Skills Demonstrated

- Security Information and Event Management (SIEM)
- Splunk Enterprise administration
- SPL query development
- Windows authentication log analysis
- Brute-force attack detection
- Security event correlation
- Detection engineering
- Security alert configuration
- Alert tuning and optimization
- Scheduler log analysis
- Detection validation
- MITRE ATT&CK mapping
- Incident response recommendations
- Technical investigation documentation

## 12. Project Outcome

Successfully investigated simulated brute-force authentication activity, developed a threshold-based SPL detection rule, configured an automated high-severity security alert, and validated the optimized alert using a separate synthetic test dataset.

The project demonstrates a practical SOC workflow covering investigation, detection engineering, automated monitoring, alert tuning, and post-tuning validation.

**Project Status: Completed**

---

Part of my SOC Analyst Portfolio, documenting hands-on cybersecurity investigations and defensive security lab exercises.
