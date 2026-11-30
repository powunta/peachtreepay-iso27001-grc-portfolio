# PeachtreePay ISO 27001 Interview Playbook

> **Purpose:** Help explain this simulated portfolio project clearly during entry-level GRC interviews. PeachtreePay is fictional, and every account, finding, evidence record, ticket, test result, and management decision is educational portfolio material—not production evidence or paid client work.

## Core Facts to Remember

| Topic | Project fact |
|---|---|
| Organization | Fictional 100-person Atlanta fintech company |
| Framework | ISO/IEC 27001:2022 readiness with selected Annex A controls |
| Risk method | 5 × 5 likelihood-and-impact model |
| Risk population | 15 risks: 1 Critical, 13 High, and 1 Medium inherent risk |
| Gap assessment | 12 areas: 5 Not Implemented and 7 Partial at baseline |
| Selected-control SoA | 15 applicable controls: 2 Implemented and 13 Partial in the current-state sample |
| Strongest risk | Risk 1—account compromise caused by inconsistent MFA; inherent score 20 |
| Initial MFA test | 108 accounts; 105 enforced; 1 approved temporary exception; 2 unsupported exceptions |
| Initial conclusion | Control failed the 100% criterion; residual-risk acceptance was withheld |
| Corrective action | Removed a legacy exclusion, corrected AWS provisioning, enforced MFA, and closed the temporary exception |
| Retest | 108 of 108 enforced; 3 initial exceptions reduced to 0 |
| Final decision | Finding closed; residual risk 10 (Medium); accept with quarterly monitoring |

## 30-Second Recruiter Introduction

> I built a simulated ISO 27001 readiness assessment for a fictional 100-person fintech company. I defined the ISMS scope, assessed 15 information-security risks, completed a 12-area gap assessment, developed a risk treatment plan, mapped selected Annex A controls, and documented evidence expectations. My strongest example is the MFA assurance lifecycle: I tested all 108 in-scope accounts, identified two unsupported exceptions, withheld residual-risk acceptance, validated corrective actions, retested the complete population, and supported closing the finding at a Medium residual-risk level with continued monitoring.

## Two-Minute Project Walkthrough

> I started by defining the business context and ISMS scope, including Microsoft 365, AWS, employee endpoints, customer information, backups, internal applications, and critical third parties. I then used a 5 × 5 likelihood-and-impact method to assess 15 risks. The highest risk was employee account compromise caused by inconsistent MFA, scored 20—Critical.
>
> I performed a 12-area readiness gap assessment and created a treatment plan, selected-control Statement of Applicability, evidence register, policy samples, and 90-day remediation roadmap. I connected each major risk to an owner, treatment, control, expected evidence, and target.
>
> For the MFA risk, I went beyond documenting a planned control. I created a simulated operating-effectiveness test over the complete population of 108 Microsoft 365 and AWS human accounts. The initial test found three accounts without MFA: one had a documented temporary exception, while two had no support or approval. Because the control required 100% enforcement or an approved and monitored exception, I concluded that the control was not operating effectively and did not accept the proposed residual-risk score.
>
> I then documented the root causes and corrective actions, reviewed refreshed configuration reports and ticket references, and retested all 108 accounts. The retest confirmed 108 of 108 accounts enforced and zero active exceptions. That supported closing the finding and reducing likelihood from 4 to 2 while keeping impact at 5, producing a Medium residual score of 10 with quarterly monitoring.
>
> The project taught me that GRC is not only writing policies or mapping controls. It requires connecting business risk, reliable evidence, testing, exceptions, remediation, and an accountable decision.

## End-to-End Artifact Map

| Interview topic | Supporting artifact |
|---|---|
| Scope and business context | [ISO project overview](README.md) |
| Risk identification and scoring | [Risk register](01-risk-register.md) |
| Readiness findings | [Gap assessment](02-gap-assessment.md) |
| Ownership and treatment | [Risk treatment plan](03-risk-treatment-plan.md) |
| Control applicability | [Statement of Applicability sample](04-statement-of-applicability.md) |
| Evidence expectations and validation | [Evidence register](05-evidence-register.md) |
| Governance requirements | [Policy samples](06-policy-samples.md) |
| Remediation prioritization | [90-day roadmap](07-remediation-roadmap.md) |
| Initial operating-effectiveness test | [MFA control-testing workpaper](08-mfa-control-testing-workpaper.md) |
| Framework comparison | [MFA cross-framework mapping](09-mfa-cross-framework-crosswalk.md) |
| Management communication | [Executive summary](10-executive-summary.md) |
| Corrective-action validation | [MFA corrective-action and retest](11-mfa-corrective-action-retest.md) |
| Full risk-to-decision narrative | [MFA traceability case study](../case-studies/mfa-risk-traceability.md) |

## Strongest Professional-Judgment Example

**Situation:** PeachtreePay’s proposed MFA treatment was expected to reduce Risk 1 from 20—Critical to 10—Medium.

**Task:** Determine whether the control evidence supported accepting the lower residual-risk score.

**Action:** Reconciled the complete 108-account population, compared accounts with Microsoft 365 and AWS enforcement reports, evaluated the exception register, and identified two unsupported exceptions. Withheld residual-risk acceptance, documented the findings and root causes, reviewed corrective-action evidence, and retested the complete population.

**Result:** The retest confirmed 108 of 108 accounts enforced and reduced total exceptions from three to zero. The finding was closed, and the simulated risk owner accepted a Medium residual risk with quarterly monitoring.

**Interview takeaway:** The important decision was not the final passing result—it was refusing to call the control effective before the evidence supported that conclusion.

## Likely Interview Questions and Answers

### 1. Why did you choose ISO 27001?

ISO 27001 provides a risk-based structure that connects business context, an ISMS, risk treatment, control applicability, evidence, and continual improvement. I used it because I wanted to demonstrate how a GRC analyst makes defensible decisions rather than simply checking whether controls exist.

### 2. What is the difference between inherent and residual risk?

Inherent risk is the exposure before additional treatment. Residual risk is what remains after treatment is implemented and validated. In this project, the MFA risk began at 4 × 5 = 20—Critical. The planned residual score was 2 × 5 = 10—Medium, but I did not treat that estimate as validated until corrective action and retesting supported the lower likelihood.

### 3. How did you determine whether evidence was sufficient?

I considered relevance, reliability, currency, completeness, and traceability. For MFA, that meant defining the account population, reconciling it to authoritative sources, reviewing dated system-generated enforcement reports, examining the exception register, and linking corrective actions to the original findings.

### 4. Why did the initial MFA test fail if 105 of 108 accounts passed?

The control criterion required 100% enforcement or an approved, documented, time-bound exception with compensating controls. Two accounts lacked MFA and had no supported exception. A high pass percentage did not override the defined control requirement.

### 5. What is a Statement of Applicability?

The SoA records whether Annex A controls are applicable, why they are included or excluded, their implementation status, and associated evidence. My portfolio contains a clearly labeled 15-control sample, not a complete organizational SoA.

### 6. Why did impact remain 5 after MFA remediation?

MFA reduced the likelihood of compromise, but a successful compromise could still cause severe harm involving sensitive information, fraud, service disruption, or lateral movement. Treatment does not automatically reduce every component of a risk score.

### 7. How would this work differ in a real organization?

I would validate scope with stakeholders, obtain authentic system evidence, confirm the assessment period, interview control owners, document approvals, follow the organization’s risk criteria, preserve evidence securely, and obtain formal management acceptance. I would not rely on invented records or make an audit conclusion beyond my authority.

### 8. How did you prioritize remediation?

I considered inherent risk, business impact, dependencies, implementation effort, and the availability of measurable evidence. MFA received immediate priority because it addressed the only Critical risk and could be tested across a clearly defined population.

### 9. What did you learn from the project?

I learned to separate a control requirement from evidence that the control operates. I also learned that residual risk should remain proposed until implementation and testing support it, and that an exception requires documented ownership, approval, duration, and monitoring.

### 10. What would you improve next?

I would validate another High-risk area—such as vulnerability-remediation SLAs or offboarding—and follow the same lifecycle from evidence request through testing and management decision. In a real organization, I would prioritize based on current risk, available evidence, and stakeholder capacity.

## Behavioral Examples

### Tell me about a time you found a problem

Use the initial MFA test. Explain the two unsupported exceptions, why they mattered despite 97.2% coverage, and how you documented rather than minimized them.

### Tell me about a time you made a difficult decision

Use the decision to withhold residual-risk acceptance. Emphasize that the proposed score looked reasonable, but the evidence did not yet support it.

### Tell me about working across teams

Describe how a real remediation would coordinate IT, Security, Cloud, HR, GRC, and the risk owner. Be explicit that the stakeholders in this portfolio are simulated.

### Tell me about explaining technical risk to management

Use the executive summary: translate configuration failures into account-compromise exposure, business impact, prioritized action, and a decision rather than presenting raw technical details.

## Honest Limitations

- This is simulated educational work, not professional audit or consulting experience.
- The SoA covers selected controls rather than all 93 Annex A controls.
- The gap assessment is a sampled readiness review, not a certification audit.
- Only Risk 1 has a complete simulated testing, remediation, and closure lifecycle.
- Risks 2–15 retain proposed residual scores that require implementation evidence and validation.
- The project does not claim that PeachtreePay is certified or that any real systems were tested.

A strong answer acknowledges these limitations and then explains the transferable process and judgment demonstrated.

## Phrases to Use

- “The evidence supported…”
- “I treated the original assessment as a baseline snapshot…”
- “I withheld the residual-risk decision until…”
- “The control criterion required…”
- “This was simulated, so in a real organization I would…”
- “The finding was closed with continued monitoring, not treated as permanently solved.”

## Phrases to Avoid

- “I certified the company.”
- “I audited Microsoft 365 or AWS.”
- “The company became ISO compliant.”
- “I proved there was no security risk.”
- “I worked with actual control owners.”
- “The AI completed the assessment for me.”

If asked about tools, explain that tools helped organize and review the work, while you are responsible for understanding and defending the scope, assumptions, risk logic, evidence criteria, and conclusions.

## Practice Routine

1. Deliver the 30-second introduction without reading.
2. Explain the two-minute walkthrough in your own words.
3. Open one artifact at random and explain why it exists.
4. Answer two questions above using only three or four sentences each.
5. Practice the honest-limitations response.
6. End with the business decision and what you learned.

The goal is not to memorize every sentence. The goal is to explain the same reasoning accurately in different words.
