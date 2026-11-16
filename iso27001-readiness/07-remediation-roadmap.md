# 90-Day Remediation Roadmap

The roadmap sequences the most important readiness gaps by risk, dependency, and practical implementation effort.

> **Status note:** This roadmap began as a simulated plan. The MFA action has since completed a simulated corrective-action and retest cycle; the remaining actions are planned. Completion requires reviewed evidence and control testing.

## Current Status Rollforward

| Roadmap action | Current status | Validation |
|---|---|---|
| Company-wide MFA on critical systems | Complete — simulated remediation and retest | 108 of 108 accounts enforced; 3 initial exceptions reduced to 0; residual risk 10 (Medium) supported |
| Remaining roadmap actions | Planned | Require implementation evidence, testing, and risk-owner review |

## First 30 days

- **Completed and monitoring:** Require company-wide MFA on critical systems. See the [corrective-action and retest workpaper](11-mfa-corrective-action-retest.md).
- **Planned:** Formalize the HR-to-IT offboarding workflow.
- **Planned:** Define vulnerability-remediation timelines and escalation.

**Expected outcomes:** Reduced account-compromise exposure, repeatable termination controls, and accountable vulnerability handling.

## Days 31–60

- Perform an AWS security-configuration review.
- Implement quarterly access reviews.
- Centralize important security logging and alerting.
- Conduct an incident-response tabletop exercise.

**Expected outcomes:** Better cloud assurance, access governance, threat detection, and tested response roles.

## Days 61–90

- Formalize vendor risk tiering and security questionnaires.
- Strengthen recurring security-awareness and phishing exercises.
- Perform and document a backup-restoration test.

**Expected outcomes:** Risk-based supplier oversight, measurable human-risk controls, and recovery assurance.

## Ongoing activities

- Quarterly access reviews
- Vulnerability scanning and patch monitoring
- Vendor reassessment
- Security awareness
- Backup testing
- Risk-register updates
- Annual policy review
- Incident-response exercises

## Completion criteria

An action should move from **Planned** to **Complete** only when:

1. The control or process is implemented.
2. The accountable owner reviews the result.
3. Evidence is retained and linked to the requirement.
4. Testing confirms the control is designed and operating as intended.
5. The associated residual risk is reassessed and formally accepted or treated further.

## Related artifacts

- [Risk treatment plan](03-risk-treatment-plan.md)
- [Evidence register](05-evidence-register.md)
- [MFA corrective-action validation and retest](11-mfa-corrective-action-retest.md)
- [MFA risk traceability case study](../case-studies/mfa-risk-traceability.md)
