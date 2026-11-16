# Evidence Register

This register translates control expectations into practical artifacts that an assessor could inspect. In this simulated readiness project, the entries describe **expected evidence** rather than claiming that production evidence exists.

| Control area | Example evidence | What it demonstrates |
|---|---|---|
| MFA | Microsoft 365/AWS MFA configuration report | MFA is enabled for required accounts |
| User provisioning | Approved access request tickets | Access was approved before being granted |
| Access reviews | Quarterly access review records | Permissions are periodically reviewed |
| Offboarding | Termination ticket and disabled-account record | Former employee access was removed |
| Privileged access | Administrator account inventory | Elevated access is restricted and tracked |
| Security awareness | Training completion report | Required training was completed |
| Phishing awareness | Phishing simulation results | Employees are periodically tested |
| Endpoint security | EDR dashboard/report | Endpoints are monitored and protected |
| Encryption | Device encryption compliance report | Company devices use encryption |
| Vulnerability management | Vulnerability scan report | Weaknesses are being identified |
| Patch management | Patch compliance report | Systems are receiving security updates |
| AWS security | Cloud configuration review | Cloud controls were reviewed |
| Logging | System log samples | Relevant security events are recorded |
| Monitoring | SIEM alerts and investigation tickets | Suspicious activity is reviewed |
| Backups | Backup job logs | Critical data is backed up |
| Restore testing | Restoration test record | Backups can actually be recovered |
| Vendor security | Completed vendor questionnaire | Supplier security was evaluated |
| Incident response | Tabletop exercise report | Response procedures were tested |
| Risk management | Risk register and treatment plan | Risks are identified, scored, and tracked |

## MFA Validation Records — Simulated

The following records document the portfolio's completed MFA assurance cycle. They are fictional workpaper evidence, clearly separated from production evidence.

| Record or evidence ID | Simulated validation record | Result and traceability |
|---|---|---|
| E-MFA-01 through E-MFA-05 | Initial population, Microsoft 365 and AWS enforcement reports, exception register, and rollout ticket | [Initial testing](08-mfa-control-testing-workpaper.md) covered 108 accounts and identified three exceptions, including two unsupported exceptions |
| MFA-EX-01 through MFA-EX-03 | Two unsupported exceptions and one approved temporary exception | Corrective actions, owners, and target dates documented |
| E-MFA-R01 through E-MFA-R06 | Corrective-action tickets, refreshed reports, closed exception register, revised provisioning checklist, and owner attestation | [Retest](11-mfa-corrective-action-retest.md) confirmed 108 of 108 accounts enforced and zero active exceptions |
| SIM-SEC-1042 and SIM-SEC-1043 | Corrective-action ticket references | Both unsupported exceptions closed October 12, 2026 |
| SIM-EXC-2026-017 | Updated exception register | Temporary exception closed October 14, 2026; no active exceptions remained |
| MFA workpapers | Initial test and corrective-action retest | Finding closed; residual score 10 (Medium) supported with quarterly monitoring |

These identifiers are simulated and do not represent Jira, ServiceNow, Microsoft 365, AWS, or other production records.

## Evidence-quality checklist

Useful evidence should be:

- **Relevant:** directly supports the control being tested.
- **Reliable:** produced by an authoritative system or approved process.
- **Current:** covers the assessment period.
- **Complete:** includes the expected population, owner, date, and result.
- **Traceable:** can be linked to a risk, control, finding, or remediation item.

A policy shows that a requirement exists. Operational evidence shows whether the requirement is being performed.

## Related artifacts

- [Statement of Applicability sample](04-statement-of-applicability.md)
- [Policy samples](06-policy-samples.md)
- [MFA risk traceability case study](../case-studies/mfa-risk-traceability.md)
