# Enterprise Security Assessment Report

**Analyst:** Keith Jackson
**Assessment Date:** December 2, 2026
**Environment:** Enterprise Active Directory Home Lab
**Assessment Type:** Security Configuration and Hardening

## 1. Executive Summary

A security assessment was performed against a simulated enterprise Active Directory environment consisting of a Windows Server 2025 domain controller and a Windows 11 workstation.

The objective was to identify security configuration weaknesses, implement appropriate security controls, and validate their effectiveness.

## 2. Assessment Scope

- DC01: 192.168.100.10
- WS01: 192.168.100.20
- Domain: corp.example.test
- Network: 192.168.100.0/24

All testing was conducted within an isolated virtual network.

## 3. Security Findings

### Finding 01 - Insufficient Password Length

Risk Rating: Medium

Initial Configuration:
- Minimum password length: 7 characters

Risk:
Short passwords increase susceptibility to password guessing and cracking attacks.

Remediation:
- Increased minimum password length to 14 characters.
- Verified password complexity requirements.
- Verified password history of 24 passwords.

Status: Remediated

### Finding 02 - Disabled Account Lockout

Risk Rating: High

Initial Configuration:
- Account lockout threshold: 0

Risk:
Unlimited failed authentication attempts increase exposure to brute-force attacks.

Remediation:
- Account lockout threshold: 5 attempts
- Account lockout duration: 15 minutes
- Reset account lockout counter: 15 minutes

Validation:
Simulated failed authentication attempts and observed Windows Security Event ID 4740.

Status: Remediated

### Finding 03 - Workstation Security Baseline

Risk Rating: Medium

Remediation:
- Created a centralized workstation security GPO.
- Configured a 300-second inactivity limit.
- Configured secure interactive logon requirements.
- Verified Windows Firewall profiles.
- Verified default inbound blocking and outbound allowance.

Status: Security baseline implemented

### Finding 04 - Security Auditing Coverage

Risk Rating: Medium

Remediation:
Configured advanced security auditing for:

- User account management
- Security group management
- Credential validation
- Kerberos authentication
- Logon activity
- Account lockout
- Process creation
- Directory service changes

Validation:
Reviewed Windows Security logs and investigated a simulated account lockout event.

Status: Auditing configured

### Finding 05 - Departmental Access Control

Risk Rating: High

Risk:
Excessive permissions could expose sensitive departmental information to unauthorized employees.

Remediation:
- Created departmental Active Directory security groups.
- Configured SMB share permissions.
- Configured NTFS permissions.
- Applied role-based access control.
- Enforced the principle of least privilege.

Validation:
Tested authorized and unauthorized departmental access using simulated employee accounts.

Status: Access controls implemented and tested

## 4. Security Control Improvements

| Control | Before | After |
|---|---|---|
| Minimum Password Length | 7 | 14 |
| Lockout Threshold | Disabled | 5 attempts |
| Lockout Duration | 10 minutes | 15 minutes |
| Workstation Inactivity Policy | Not configured in lab GPO | 300 seconds |
| Departmental Access | Not implemented | Group-based RBAC |
| Security Auditing | Baseline | Expanded coverage |

## 5. Security Framework Alignment

The implemented controls support the following NIST SP 800-53 security control objectives:

- AC-2: Account Management
- AC-3: Access Enforcement
- AC-6: Least Privilege
- AC-7: Unsuccessful Logon Attempts
- AC-11: Device Lock
- AU-2: Event Logging
- AU-6: Audit Record Review, Analysis, and Reporting
- IA-5: Authenticator Management
- CM-6: Configuration Settings

This mapping illustrates control alignment and does not constitute formal compliance certification.

## 6. Residual Risk and Recommendations

- Implement centralized SIEM monitoring.
- Conduct authenticated vulnerability assessments.
- Establish a recurring patch management process.
- Implement backup and recovery testing.
- Use a dedicated member server for production file sharing.
- Evaluate endpoint detection and response capabilities.
- Periodically review user permissions and security group memberships.

## 7. Conclusion

The enterprise lab was hardened through centralized identity management, Group Policy, password security, account lockout enforcement, security auditing, and role-based access control.

Validation activities demonstrated the effectiveness of selected security controls against unauthorized access and repeated failed authentication attempts.

The environment provides a foundation for future SIEM monitoring, vulnerability management, and security operations exercises.
