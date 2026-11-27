# ClearLedger Systems | ISO/IEC 27001:2022 Cloud ISMS Portfolio

A fictional Governance, Risk, and Compliance (GRC) portfolio project for **ClearLedger Systems Inc.**, a B2B fintech SaaS company. Its primary purpose is to demonstrate how to translate a business scenario and cloud-security gaps into a scoped Information Security Management System (ISMS), risk treatment, control documentation, and audit and management-review evidence. Cloud tooling supports selected control examples; it is not the focus of the portfolio.

> **Portfolio simulation:** ClearLedger, its employees, customers, systems, findings, and records are fictional. This repository is for demonstration and learning; it is not evidence of a real certification, audit, production deployment, or legal advice. Any control mapping is illustrative and should be validated against the applicable edition of ISO/IEC 27001:2022.

## Business scenario

ClearLedger provides automated treasury and multi-currency invoice reconciliation to mid-market and enterprise customers. Customers connect ERP systems and banking APIs so ClearLedger can match incoming wire and ACH payments to open invoices and produce audit-ready ledger exports.

The fictional organization has **46 employees** and operates a single AWS account for its production reconciliation pipeline. Three enterprise prospects representing **$1.4 million in potential ARR** have made ISO/IEC 27001:2022 certification a contractual prerequisite within six months.

### In-scope cloud environment

| Service | Scenario use |
| --- | --- |
| IAM | Developer identities, service roles, and permissions |
| S3 | Customer invoice PDFs, bank statement CSVs, and reconciliation exports in `clearledger-prod-invoices` |
| EC2 | Legacy Python batch worker, `reconcile-worker-01`, for nightly ERP sync jobs |
| Lambda | `invoice-webhook-processor` for banking-partner settlement notifications |
| Secrets Manager | Intended storage for banking API keys and ERP OAuth client secrets |
| KMS | Intended customer-managed keys for sensitive data at rest |

The project focuses on the ISMS and control environment around this cloud-supported reconciliation service. The final scope should define relevant organizational boundaries, people, processes, technology, interfaces, dependencies, and exclusions.

## Fictional baseline assessment

The starting point is intentionally weak to make the risk assessment and improvement plan concrete. These are scenario assumptions, not discovered facts about a real environment.

| Gap | Baseline condition | Illustrative ISO/IEC 27001:2022 mapping |
| --- | --- | --- |
| **GAP-01 — Governance and scope** | No documented ISMS scope or leadership-approved Information Security Policy; corporate endpoints, HR workflows, and the production AWS SaaS platform have no defined boundary or RACI ownership. | Clauses 4.3, 5.1, 5.2, 5.3; Annex A 5.1, 5.2 |
| **GAP-02 — Identity and access** | All 18 engineers are in a `dev-engineers` IAM group attached directly to `AdministratorAccess` in production, without least privilege, separation of duties, or quarterly access reviews. | Annex A 5.15, 5.18; A.8.2 |
| **GAP-03 — Data protection and cryptography** | The `clearledger-prod-invoices` S3 bucket has no KMS encryption, lacks S3 Block Public Access settings, and permits public read listing. | Annex A 8.11, 8.24 |
| **GAP-04 — Secrets and secure coding** | The `invoice-webhook-processor` Lambda stores banking-partner API tokens in plaintext environment variables rather than retrieving encrypted secrets. | Annex A 5.17, 8.25, 8.28 |
| **GAP-05 — Network security and audit readiness** | The `reconcile-worker-01` EC2 security group allows SSH (TCP/22) from `0.0.0.0/0`; there are no audit records or management-review minutes. | Clauses 9.2, 9.3; Annex A 8.20, 8.22 |

## Project objectives

- Define and document a defensible ISMS context, scope, interested parties, policy, and security objectives.
- Establish a repeatable risk-assessment and risk-treatment approach, with an actionable risk register.
- Evaluate applicable Annex A controls and record inclusion, justification, implementation status, and evidence in a Statement of Applicability (SoA).
- Demonstrate a limited set of cloud control examples as Infrastructure as Code (IaC), while documenting assumptions and validation evidence.
- Create an audit trail that links risks and controls to evidence, findings, corrective actions, and management review.
- Present a credible improvement lifecycle without claiming that documentation alone achieves certification.

## Tools and project emphasis

- **CISO Assistant** will support organizing the ISMS work, such as risks, controls, policies, and evidence.
- **LocalStack** will provide a local AWS-like environment for selected cloud-control demonstrations.
- **`lstk terraform`** will be used for the Implementer IaC workflow; **`lstk aws`** will be used for the Auditor CLI workflow to inspect or validate selected configurations.

These tools are means of producing and reviewing supporting evidence. The portfolio prioritizes GRC reasoning, documented decisions, ownership, traceability, and assurance over building a comprehensive application, reproducing a production AWS environment, or automating every control. CLI output is supporting evidence, not by itself proof of effective control operation or independent audit assurance.

## Six-stage implementation roadmap

The work is intentionally staged so the ISMS and GRC foundations come before technical implementation and audit. **Stage 1 is the current focus.** Stage 4 Terraform code and Stage 5 `lstk aws` audit commands are deferred until those stages; their presence in the roadmap is not a claim that they are complete. No learning resources are included here.

1. **Stage 1 — Organizational context and ISMS scope (Clauses 4 and 5):** establish the organizational context, interested parties, ISMS boundaries, scope, and governance foundations.
2. **Stage 2 — Risk assessment and risk treatment plan (Clause 6 and Clause 8):** define the risk approach, assess information-security risks, and determine treatment actions.
3. **Stage 3 — Statement of Applicability and core policies (Annex A):** document control applicability and rationale, and develop the policies and standards that support the selected controls.
4. **Stage 4 — Technical environment deployment and baseline evidence (`lstk terraform` + CISO Assistant):** implement selected control examples in LocalStack and organize their baseline evidence. Terraform implementation remains deferred until this stage.
5. **Stage 5 — Internal audit and technical verification (Clause 9.2 + `lstk aws`):** assess the ISMS and verify selected technical controls; Auditor CLI commands remain deferred until this stage.
6. **Stage 6 — IaC remediation, verification, and portfolio packaging (Clauses 9.3 and 10):** address findings, verify remediation, capture management review and improvement evidence, and prepare the GitHub/LinkedIn presentation.

## Portfolio contents

| Workstream | Contents |
| --- | --- |
| [01 — Context and scope](./01-context-and-scope/README.md) | [ISMS scope](./01-context-and-scope/ISMS-Scope-Document.md), [context and interested-parties register](./01-context-and-scope/Interested-Parties-and-Context-Register.md), and [top-level Information Security Policy](./01-context-and-scope/Top-Level-Information-Security-Policy.md) |
| [02 — Risk management](./02-risk-management/README.md) | [Risk assessment methodology](./02-risk-management/Risk-Assessment-Methodology.md), [risk register and treatment plan](./02-risk-management/Risk-Register-and-Treatment-Plan.csv), and [information security objectives](./02-risk-management/Information-Security-Objectives.md) |
| [03 — SoA and policies](./03-soa-and-policies/README.md) | [Statement of Applicability](./03-soa-and-policies/Statement-of-Applicability-v1-Baseline.xlsx), [access control policy](./03-soa-and-policies/Access-Control-Policy.md), [cryptography and secrets management policy](./03-soa-and-policies/Cryptography-and-Secrets-Management-Policy.md), and [network and cloud security standard](./03-soa-and-policies/Network-and-Cloud-Security-Standard.md) |
| [04 — Supporting IaC and cloud evidence](./04-terraform-iac/README.md) | Planned selected Terraform control examples and supporting [webhook handler](./04-terraform-iac/webhook_handler.py), with a [baseline apply log](./04-terraform-iac/baseline-apply-log.txt) |
| [05 — Audit evidence](./05-audit-evidence/README.md) | [Internal audit plan and checklist](./05-audit-evidence/Internal-Audit-Plan-and-Checklist.md) and [internal audit report](./05-audit-evidence/Internal-Audit-Report.md) |
| [06 — Remediation and review](./06-remediation-and-review/README.md) | [Management review minutes](./06-remediation-and-review/Management-Review-Minutes.md) and [remediation diff](./06-remediation-and-review/remediation-git-diff.patch) |

The repository layout identifies intended deliverables; a listed file or workstream is not, by itself, evidence that its stage is complete.

## How to explore

1. Start with **01 — Context and scope** to understand the proposed ISMS boundary and organizational context.
2. Follow **02 — Risk management** to see how business impact and the baseline gaps inform risk treatment.
3. Review **03 — SoA and policies** for control applicability, implementation intent, and supporting rules.
4. Inspect **04 — Supporting IaC and cloud evidence** for selected technical examples and how they relate to control objectives.
5. Continue to **05 — Audit evidence** and **06 — Remediation and review** for assurance, corrective action, and continual improvement.

## GRC practices demonstrated

- Connecting business drivers, scope, risks, control objectives, and evidence.
- Separating risk analysis, risk treatment decisions, control applicability, and implementation evidence.
- Recording ownership, review cadence, and accountability rather than relying on technical settings alone.
- Treating audit findings and management review as inputs to corrective action and continual improvement.
- Making assumptions, gaps, and implementation status visible so stakeholders can assess the strength of the evidence.

## Assumptions and limitations

- The scenario describes a fictional single-account AWS environment and is not a complete architecture or control inventory.
- Service configurations and findings are scenario inputs; they must not be interpreted as verified live AWS state.
- IaC examples and logs are portfolio artifacts. Do not apply them to a real AWS account without independent review, environment-specific configuration, testing, and authorization.
- A certification decision requires an appropriately accredited certification body and objective evidence that the ISMS conforms and operates effectively. This portfolio is not a certification.
- Do not add real customer data, credentials, banking tokens, or other sensitive information to this repository.