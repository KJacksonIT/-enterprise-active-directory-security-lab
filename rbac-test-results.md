# Role-Based Access Control Validation Report

**Analyst:** Keith Jackson
**Date:** December 2, 2026
**Environment:** Enterprise Active Directory Home Lab
**Test Type:** Access Control Validation

## 1. Objective

Implement and validate role-based access control within a simulated enterprise environment, ensuring employees can access authorized departmental resources while restricting unauthorized access.

## 2. Active Directory User Accounts

| Employee | Username | Department | Security Group |
|---|---|---|---|
| James Carter | jcarter | IT | GG_IT |
| Alex Morgan | amorgan | IT | GG_IT |
| Sarah Johnson | sjohnson | HR | GG_HR |
| Emily Davis | edavis | HR | GG_HR |
| Michael Wilson | mwilson | Finance | GG_Finance |
| David Brown | dbrown | Finance | GG_Finance |

## 3. Resource Configuration

| Shared Resource | Authorized Group |
|---|---|
| \\DC01\IT | CORP\GG_IT |
| \\DC01\HR | CORP\GG_HR |
| \\DC01\Finance | CORP\GG_Finance |

Departmental resources were secured using both SMB share permissions and NTFS permissions.

## 4. Permission Configuration

### SMB Share Permissions

- Administrators: Full Control
- Authorized Departmental Group: Change
- Unauthorized Departments: No access granted

### NTFS Permissions

- SYSTEM: Full Control
- Administrators: Full Control
- Authorized Departmental Group: Modify
- Unauthorized Departments: No access granted

## 5. Access Control Test Results

| Test ID | User | Resource | Expected | Observed | Result |
|---|---|---|---|---|---|
| RBAC-001 | jcarter | IT | Allow | Allow | PASS |
| RBAC-002 | jcarter | HR | Deny | Deny | PASS |
| RBAC-003 | jcarter | Finance | Deny | Deny | PASS |
| RBAC-004 | sjohnson | IT | Deny | Deny | PASS |
| RBAC-005 | sjohnson | HR | Allow | Allow | PASS |
| RBAC-006 | sjohnson | Finance | Deny | Deny | PASS |
| RBAC-007 | mwilson | IT | Deny | Deny | PASS |
| RBAC-008 | mwilson | HR | Deny | Deny | PASS |
| RBAC-009 | mwilson | Finance | Allow | Allow | PASS |

## 6. Validation Summary

- Total access tests: 9
- Successful tests: 9
- Failed tests: 0
- Test pass rate: 100%

Authorized users were able to access their departmental resources.

Unauthorized cross-departmental access was restricted.

## 7. Security Principles Demonstrated

- Role-Based Access Control
- Principle of Least Privilege
- Separation of Duties
- Centralized Identity Management
- Authentication and Authorization
- Defense in Depth

## 8. NIST SP 800-53 Control Alignment

- AC-2: Account Management
- AC-3: Access Enforcement
- AC-5: Separation of Duties
- AC-6: Least Privilege

This mapping demonstrates relevant control objectives rather than formal compliance certification.

## 9. Recommendations

- Conduct periodic user access reviews.
- Remove unnecessary security group memberships.
- Monitor sensitive file access through security auditing.
- Establish employee onboarding and offboarding procedures.
- Host departmental file shares on a dedicated member server in production.
- Integrate security events with centralized SIEM monitoring.

## 10. Conclusion

Departmental access controls were successfully implemented and validated using Active Directory security groups, SMB share permissions, and NTFS permissions.

The reported test results demonstrated effective enforcement of least privilege and departmental access restrictions within the simulated enterprise environment.
