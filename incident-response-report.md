# Security Incident Response Report

## Incident Information

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Analyst | Keith Jackson |
| Date | December 2, 2026 |
| Incident Type | Simulated Brute-Force Authentication |
| Severity | Medium |
| Status | Closed - Laboratory Exercise |
| Detection Source | Windows Security Event Log |
| Event ID | 4740 |
| Target Account | amorgan |
| Source Workstation | WS01 |
| Domain Controller | DC01 |

## 1. Executive Summary

A simulated authentication incident was conducted within an isolated enterprise Active Directory environment.

Repeated invalid authentication attempts were performed against a designated test account to validate account lockout policies, security auditing, and incident investigation procedures.

## 2. Incident Detection

The domain controller recorded Windows Security Event ID 4740, indicating that a user account had been locked out.

The event was observed using Windows Event Viewer.

Event details:

- Event ID: 4740
- Log: Security
- Task Category: User Account Management
- Computer: DC01.corp.example.test
- Timestamp: December 2, 2026, 10:55:57 AM

## 3. Investigation

The investigation included:

- Reviewing Windows Security logs.
- Identifying the account lockout event.
- Reviewing affected account information.
- Examining the configured account lockout policy.
- Correlating the event with simulated failed authentication attempts.
- Checking the affected account status.

## 4. Root Cause

The incident was intentionally generated through repeated incorrect password submissions against a simulated employee account.

The account lockout policy was configured to activate after five failed authentication attempts.

No actual unauthorized compromise occurred.

## 5. Containment

The Active Directory account lockout policy restricted authentication for the affected account.

Configured security controls:

- Account lockout threshold: 5 attempts
- Account lockout duration: 15 minutes
- Lockout counter reset: 15 minutes

These controls help restrict repeated password guessing attempts.

## 6. Recovery

Recovery procedures included:

- Reviewing the affected account in Active Directory.
- Checking the account lockout status.
- Performing administrative account recovery as needed.

## 7. MITRE ATT&CK Alignment

Technique: T1110 - Brute Force

Sub-technique: T1110.001 - Password Guessing

The simulated activity represents repeated password guessing attempts. An account lockout event alone does not establish that a real brute-force attack has occurred.

## 8. Lessons Learned

- Centralized authentication enables consistent security policy enforcement.
- Account lockout policies can restrict repeated password guessing.
- Windows Security logs provide evidence for incident investigations.
- Authentication events should be correlated before determining malicious intent.
- Excessively restrictive lockout policies may introduce denial-of-service risks.
- Centralized SIEM monitoring would improve detection and alerting.

## 9. Recommendations

- Implement centralized security log collection.
- Configure SIEM alerts for repeated failed authentication.
- Correlate Event IDs 4625, 4771, 4776, and 4740.
- Monitor suspicious authentication patterns across multiple accounts.
- Establish documented incident response procedures.
- Evaluate multifactor authentication where supported.

## 10. Conclusion

The simulated incident demonstrated the operation of Active Directory account lockout controls and Windows security auditing.

The exercise provided practical experience in security event detection, incident analysis, containment, account recovery, and incident documentation.

All testing was performed within an isolated and authorized virtual home lab.
