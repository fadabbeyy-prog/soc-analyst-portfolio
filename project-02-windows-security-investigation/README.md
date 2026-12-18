
# Project 02 — Windows Security Event Investigation

## 1. Overview

This project demonstrates a practical investigation of Windows Security Event Logs using a controlled authentication test environment on Windows 11.

A dedicated local test account, SOC-LabUser, was created to generate and investigate failed and successful login activity.

The investigation focuses on identifying authentication events, examining failure codes, interpreting logon types, and documenting findings using Windows Event Viewer.

## 2. Objectives

- Investigate failed login events (Event ID 4625).
- Investigate successful login events (Event ID 4624).
- Understand Windows authentication status and sub-status codes.
- Identify interactive logon activity.
- Distinguish user authentication events from background SYSTEM activity.
- Capture evidence and document investigation findings.

## 3. Tools Used

- Windows 11
- Windows Event Viewer
- Windows Security Logs
- Local Windows test account
- GitHub

## 4. Lab Environment

A dedicated standard local Windows account was created:

**Test account:** SOC-LabUser

The account was used to perform controlled authentication tests without deliberately locking or modifying the normal user account.

## 5. Test 1 — Failed Login Investigation

An intentionally incorrect password was entered once for the SOC-LabUser account.

Windows Security recorded the attempt as Event ID 4625.

### Observed Event Details

| Field | Observed value |
|---|---|
| Event ID | 4625 |
| Account Name | SOC-LabUser |
| Date | 17 December 2026 |
| Time | 17:01:57 |
| Failure Reason | Unknown user name or bad password |
| Status | 0xC000006D |
| Sub-status | 0xC000006A |
| Result | Audit Failure |

### Analysis

The sub-status code 0xC000006A indicates an incorrect password.

The event confirms that Windows Security auditing recorded the controlled failed authentication attempt against the SOC-LabUser account.

## 6. Test 2 — Successful Login Investigation

The correct password was subsequently entered for SOC-LabUser.

Windows Security recorded the successful authentication as Event ID 4624.

### Observed Event Details

| Field | Observed value |
|---|---|
| Event ID | 4624 |
| Account Name | SOC-LabUser |
| Date | 17 December 2026 |
| Time | 17:20:58 |
| Logon Type | 2 — Interactive |
| Elevated Token | No |
| Impersonation Level | Impersonation |
| Result | Audit Success |

### Analysis

The New Logon section confirmed that SOC-LabUser was the account successfully authenticated.

Logon Type 2 indicates an interactive logon.

The Impersonation Level describes the security context available to a process and does not, by itself, indicate malicious impersonation.

## 7. Understanding Windows Authentication Events

| Event ID | Description | Investigation purpose |
|---|---|---|
| 4624 | Successful logon | Identify successful authentication |
| 4625 | Failed logon | Identify unsuccessful authentication attempts |
| 4740 | Account locked out | Investigate account lockout activity |

These event IDs are useful when investigating Windows authentication activity.

## 8. Key Findings

The controlled investigation produced the following results:

1. An incorrect password generated Event ID 4625 for SOC-LabUser.
2. The failed authentication contained status 0xC000006D and sub-status 0xC000006A.
3. A subsequent successful sign-in generated Event ID 4624 for SOC-LabUser.
4. The successful login used Logon Type 2 (Interactive).
5. Multiple Event ID 4624 records were present, demonstrating the importance of inspecting the New Logon account rather than relying on the event ID alone.

## 9. Account Lockout Investigation

Event ID 4740 was identified as the Windows account lockout event of interest.

A controlled account lockout was not deliberately triggered during this investigation.

Further testing of account lockout behaviour remains outstanding.

## 10. Recommendations

- Monitor repeated failed authentication attempts.
- Investigate unexpected successful logons following failed attempts.
- Review account names, logon types, timestamps and source addresses.
- Correlate authentication events when investigating suspicious activity.
- Monitor account lockout events.
- Preserve relevant Windows Security event evidence.

## 11. Evidence Screenshots

### Failed Login — Event ID 4625

![Controlled failed login details](./controlled-failed-logon-4625.png)

### Failed Login Results

![Failed login results](<./Failed login results list.png>)

### Successful Login — Event ID 4624

![Successful login details](<./Successful login details — Event 4624.png>)

### Successful Login Results

![Successful login results](./controlled-successful-logon-list.png)

## 12. Limitations

This investigation was conducted on a single Windows 11 computer using a local test account.

The tests demonstrate controlled authentication behaviour and do not represent a full enterprise security incident.

Account lockout testing, remote authentication analysis, and additional correlation activities remain outstanding.

## 13. Conclusion

This project demonstrates practical Windows Security Event Log investigation using Event Viewer.

The controlled tests successfully generated and identified failed and successful authentication events.

The investigation provided practical experience interpreting Windows authentication events, examining security status codes, understanding logon types, and documenting evidence.

The project demonstrates foundational SOC Analyst skills in Windows authentication monitoring and security event investigation.
