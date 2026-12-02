# Enterprise Active Directory Security Lab

## Project Overview

Designed, deployed, configured, and secured a simulated enterprise Windows environment using Active Directory Domain Services, Group Policy, role-based access control, and Windows security auditing.

This project demonstrates hands-on experience with enterprise identity management, endpoint hardening, access control, and security incident investigation.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | DC01 |
| Server OS | Windows Server 2025 Standard |
| Client Workstation | WS01 |
| Client OS | Windows 11 Education |
| Active Directory Domain | corp.example.test |
| Internal Network | EnterpriseLab |
| Network Subnet | 192.168.100.0/24 |
| Domain Controller IP | 192.168.100.10 |
| Workstation IP | 192.168.100.20 |

## Project Objectives

- Deploy an enterprise Active Directory environment.
- Configure centralized authentication and DNS.
- Implement organizational units and security groups.
- Manage departmental user accounts.
- Enforce security baselines through Group Policy.
- Harden password and account lockout policies.
- Configure Windows security auditing.
- Investigate a simulated account lockout incident.
- Implement and validate role-based access control.

## Active Directory Structure

- IT
- HR
- Finance
- Workstations
- Servers
- Security Groups

Six simulated employee accounts were created across three departments.

Departmental security groups:

- GG_IT
- GG_HR
- GG_Finance

## Security Hardening Results

| Security Control | Before | After |
|---|---|---|
| Minimum Password Length | 7 characters | 14 characters |
| Account Lockout Threshold | Disabled | 5 failed attempts |
| Account Lockout Duration | 10 minutes | 15 minutes |
| Firewall Profiles | Baseline | Enabled and verified |
| Workstation Inactivity Limit | Not configured in lab GPO | 5 minutes |
| Security Auditing | Baseline | Expanded audit policy |

## Security Incident Investigation

Simulated repeated failed authentication attempts to trigger an Active Directory account lockout.

Investigated Windows Security Event ID 4740 on the domain controller and performed account recovery procedures.

## Role-Based Access Control

Configured departmental SMB file shares and NTFS permissions using Active Directory security groups.

| Department | IT Share | HR Share | Finance Share |
|---|---|---|---|
| IT | Allow | Deny | Deny |
| HR | Deny | Allow | Deny |
| Finance | Deny | Deny | Allow |

Access testing was conducted using departmental user accounts to validate least privilege and separation of access.

## Tools and Technologies

- Windows Server 2025
- Windows 11 Education
- Active Directory Domain Services
- PowerShell
- Group Policy Management
- Windows Defender Firewall
- Windows Event Viewer
- Advanced Audit Policy
- SMB and NTFS Permissions
- Oracle VirtualBox
- GitHub

## Skills Demonstrated

- Identity and Access Management (IAM)
- Enterprise System Administration
- Security Hardening
- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Security Log Analysis
- Incident Investigation
- Windows Security Administration
- Network Configuration
- Technical Documentation

## Security Disclaimer

All configurations and security testing were performed in an isolated, authorized virtual home lab using simulated employee accounts.

## Author

Keith Jackson

Cybersecurity | Information Technology | Network Security
