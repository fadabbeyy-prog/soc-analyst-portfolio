
# Project 02 — Windows Security Event Investigation

## 1. Overview

This project investigates Windows Security Event Logs to identify and assess failed authentication attempts on a Windows 11 computer.

The investigation focuses on Event ID 4625 (Failed Logon), examining failure reasons, authentication details, source addresses, timestamps, and user confirmation.

## 2. Objectives

- Investigate failed Windows logon events.
- Understand Windows authentication failure codes.
- Examine logon types and source network addresses.
- Identify potentially suspicious authentication patterns.
- Distinguish recognised user activity from unverified activity.
- Document investigation findings and recommendations.

## 3. Tools Used

- Windows 11
- Windows Event Viewer
- Windows Security Logs
- GitHub

## 4. Investigation Scope

The Windows Security log was filtered using Event ID 4625.

A total of six failed logon events were identified.

The events occurred between 29 November and 4 December 2026.

## 5. Event Analysis

The investigated events contained the following authentication failure information:

| Field | Observed value |
|---|---|
| Event ID | 4625 |
| Failure reason | Unknown username or bad password |
| Status | 0xC000006D |
| Sub-status | 0xC000006A |
| Logon type (inspected event) | 2 — Interactive |
| Source address (five inspected events) | 127.0.0.1 |

The sub-status 0xC000006A indicates an incorrect password.

The address 127.0.0.1 is the local loopback address. It indicates that the recorded authentication request originated locally rather than from an external IP address.

## 6. Investigation Timeline

| Date | Time | Event ID | User recognition | Assessment |
|---|---|---|---|---|
| 29 Nov 2026 | 11:41:27 | 4625 | Unsure | Unverified |
| 29 Nov 2026 | 13:23:39 | 4625 | Unsure | Unverified |
| 29 Nov 2026 | 15:15:16 | 4625 | Unsure | Unverified |
| 2 Dec 2026 | 13:56:08 | 4625 | Confirmed | Recognised activity |
| 3 Dec 2026 | 13:57:35 | 4625 | Confirmed | Recognised activity |
| 4 Dec 2026 | 10:28:08 | 4625 | Confirmed | Recognised activity |

## 7. Key Findings

Six failed logon events were identified.

All six inspected events showed the incorrect-password sub-status 0xC000006A.

Three events were recognised by the computer user as their own activity.

Three events could not be confirmed by the user and therefore remain unverified.

All six inspected events showed the source address 127.0.0.1. The source address for the sixth event requires further validation.

The presence of svchost.exe in the inspected event's process information does not, by itself, indicate malicious activity.

## 8. SOC Analyst Assessment

The investigation identified three recognised failed authentication attempts and three unverified attempts.

The unverified events require further investigation before they can be classified as legitimate or suspicious.

The available evidence does not establish a successful account compromise or confirm a brute-force attack.

**Initial assessment: Further investigation required.**

## 9. Recommended Actions

- Review the full details of the three unverified events.
- Verify the source address and authentication details for the remaining event.
- Examine related successful logon events (Event ID 4624).
- Check for account lockout events (Event ID 4740).
- Investigate recurring authentication failures and their originating processes.
- Continue monitoring Windows Security logs for unusual authentication activity.

## 10. Evidence

The following screenshots document the investigation:

### I. Filtered Failed Logon Events

![Filtered Windows Security Events](./failed-logon-events.png.png)

### II. Failed Logon Event Details

![Windows Event 4625 Details](./failed-logon-event-details.png.png)

The original EVTX export was retained locally for investigation purposes and is not included in this public repository.

## 11. Limitations

This investigation was conducted on a single Windows 11 computer.

The available evidence represents a limited set of failed authentication events and does not establish malicious intent.

User confirmation was used as one part of the assessment, but further technical validation is required for the unverified events.

## 12. Conclusion

This project demonstrates practical investigation of Windows Security Event Logs using Event Viewer.

It covers failed logon identification, authentication failure codes, source address analysis, event timelines, and evidence-based SOC assessment.

The investigation highlights the importance of validating suspicious activity before classifying it as a security incident.
