# Interested Parties and Context Register

> **Organization:** ClearLedger Systems Inc. (Fictional Scenario)  
> **Document Owner:** VP of Engineering (Interim Information Security Lead)  
> **Version / Status:** 1.0 / Approved  
> **Last Reviewed:** 2026-11-27  
> **Approved By:** Chief Executive Officer (CEO)

---

## 1. Internal and External Context — Clause 4.1

| Context | Issue or Factor | Current Situation / Evidence | Relevance to the ISMS | Source, Assumption, or Follow-Up |
| :--- | :--- | :--- | :--- | :--- |
| Internal | **Organization, people, and ways of working** | 46 employees across 6 functions (18 Engineering/DevOps, 8 Customer Success, 10 Sales/Marketing, 4 Finance/Legal, 4 Product/Ops, 2 Founders) operating in a remote-first model without physical data centers. | Distributed staff require strict endpoint security, strong identity controls, and clear RACI ownership across engineering and business teams. | Confirmed in HR headcount roster; verify BYOD vs. corporate-issued laptop policy (`ISMS-SCOPE-001`). |
| Internal | **Services and business processes** | B2B SaaS platform performing automated treasury and multi-currency invoice reconciliation via nightly ERP batch syncs and real-time banking settlement webhooks. | High integrity and availability requirements; any unauthorized modification or downtime directly impacts customer financial reporting. | Confirmed in product architecture overview (`ISMS-SCOPE-001`). |
| Internal | **Technology and information** | Single AWS production account hosting IAM, S3 (`clearledger-prod-invoices`), EC2 (`reconcile-worker-01`), Lambda (`invoice-webhook-processor`), KMS, and Secrets Manager. Stores customer invoice PDFs, bank CSVs, and API credentials. | Defines the core technical boundary of the ISMS. Legacy EC2 and serverless Lambda components require consistent encryption, secret management, and network hardening. | Confirmed in AWS architecture baseline; technical configuration audited in Stage 5. |
| Internal | **Security governance and resources** | No full-time CISO; security ownership sits part-time with the VP of Engineering. Existing policies are unreviewed startup templates from 2 years ago. | Limited dedicated GRC bandwidth creates risk of stalled remediation unless responsibilities are formally delegated and tracked via management reviews. | Confirmed in baseline gap assessment (`GAP-01`); addressed via `POL-ISMS-001` RACI. |
| Internal | **Access, operations, and culture** | All 18 engineers belong to `dev-engineers` with `AdministratorAccess` (`*:*`) in production; lack of formal change control, access reviews, or security training. | High risk of accidental misconfiguration, privilege abuse, or unreviewed production changes (`GAP-02`); requires RBAC, IaC change control, and awareness training. | Confirmed in baseline IAM review; remediated in Stage 6 (`A.5.15`, `A.8.2`, `A.8.32`). |
| External | **Customers and market** | Three enterprise prospects ($1.4M ARR) placed contracts on hold pending ISO/IEC 27001:2022 certification within 6 months. | Certification timeline is a hard commercial constraint; ISMS scope must cover all production services evaluated in enterprise vendor security reviews. | Confirmed by VP Sales pipeline report; validate specific enterprise MSA security addenda. |
| External | **Legal, regulatory, and privacy environment** | Processes B2B corporate invoices and banking transaction records across North American and European enterprise prospects. | Subject to contractual confidentiality obligations, data breach notification timelines, and applicable data privacy laws (e.g., GDPR/CCPA where personal contact data appears on invoices). | Assumption: ClearLedger acts as a Data Processor for customer invoice data; confirm jurisdictions with Legal Counsel. |
| External | **Banking and ERP partners** | Integrates with third-party banking APIs (inbound settlement webhooks) and customer ERP platforms (OAuth/API sync). | Compromised API tokens or unauthenticated webhooks could allow fraudulent ledger entries or unauthorized financial data exposure (`GAP-04`). | Confirmed in integration specs; governed via Secrets Manager/KMS (`A.5.17`, `A.8.24`). |
| External | **Cloud and other suppliers** | Relies on AWS as sole cloud infrastructure provider, plus standard SaaS tooling (e.g., GitHub for source code/IaC). | ClearLedger depends on AWS for physical data center security and underlying hypervisor availability under the AWS Shared Responsibility Model. | Confirmed via AWS Shared Responsibility documentation (`A.5.19`–`A.5.22`). |
| External | **Threats, technology, and business environment** | FinTech SaaS platforms face persistent credential stuffing, exposed cloud storage buckets, public SSH brute-force attacks, and supply-chain risks. | Directly threatens ClearLedger's unencrypted/public S3 bucket (`GAP-03`), plaintext Lambda secrets (`GAP-04`), and `0.0.0.0/0` SSH exposure (`GAP-05`). | Industry threat intelligence (ENISA / OWASP Cloud Top 10); evaluated in `RISK-REG-001`. |

---

## 2. Interested Parties Register — Clause 4.2

| Interested Party | Relationship | Security & Compliance Requirements | Relevant ISMS Reference |
| :--- | :--- | :--- | :--- |
| **Enterprise B2B Customers** | Paying clients and pipeline prospects ($1.4M ARR) whose invoice and banking data ClearLedger processes | ISO/IEC 27001:2022 certification; encryption of financial records at rest and in transit; strict tenant isolation; prompt breach notification; right to audit/review SOC/ISO reports. | `ISMS-SCOPE-001`, `RISK-REG-001`, `SOA-001` (`A.5.14`, `A.8.24`, `A.5.24`) |
| **Banking and ERP API Partners** | External financial institutions and ERP platforms exchanging webhook and sync payloads | Secure storage and rotation of API keys/OAuth secrets (no plaintext hardcoding); authenticated webhook ingestion; coordinated incident reporting if credentials are exposed. | `POL-CRYPTO-001` (`A.5.17`, `A.8.24`, `A.8.28`) |
| **AWS (Cloud Service Provider)** | Infrastructure provider hosting ClearLedger's production environment | Compliance with AWS Acceptable Use Policy; customer adherence to Shared Responsibility Model (securing IAM, S3 ACLs/encryption, Security Groups, and KMS keys). | `ISMS-SCOPE-001` (Sec. 3), `STD-CLOUD-001` (`A.5.19`, `A.5.23`) |
| **Employees and Contractors** | 46 internal personnel who build, operate, support, or administer ClearLedger systems | Adherence to Information Security Policy, Acceptable Use, least-privilege access rules, NDA/confidentiality obligations, and immediate reporting of suspected security events. | `POL-ISMS-001`, `POL-ACCESS-001` (`A.5.15`, `A.6.2`, `A.6.3`, `A.6.8`) |
| **Executive Leadership / Board** | CEO and Founders accountable for governance, funding, and commercial growth | Achievement of ISO 27001 certification within 6 months; visibility into high/critical residual risks; formal risk acceptance sign-off; periodic Management Reviews. | `POL-ISMS-001` (Clause 5.1/5.3), Management Review (`Clause 9.3`) |
| **Data Protection & Financial Regulators** | Supervisory authorities in jurisdictions where enterprise customers operate | Lawful processing of personal identifiers contained in invoices/ERP records; demonstrable technical and organizational safeguards against unauthorized disclosure. | Legal & Regulatory Register (`A.5.31`, `A.5.34`) |

---

## 3. Review Notes and Open Questions

* **Assumptions to validate:**
  * Confirm whether corporate endpoints (laptops) are 100% company-managed MDM devices or include BYOD contractors.
  * Confirm whether ClearLedger processes PCI-DSS cardholder data directly (current assumption: ACH/wire invoice metadata only, excluding raw PAN/CVV card data).
* **Requirements needing applicability review:**
  * Jurisdictional privacy applicability (GDPR Art. 28 Data Processing Addenda vs. US state privacy laws) based on the 3 pending enterprise contracts.
* **Open questions / actions:**
  * Finalize corporate endpoint inventory and MDM enrollment check — **Owner:** DevOps / IT Lead — **Due:** 2026-12-04
  * Confirm breach notification SLA windows (e.g., 24h vs. 72h) across enterprise MSAs — **Owner:** Finance & Legal Lead — **Due:** 2026-12-04
* **Next review trigger or date:**
  * Scheduled annual review on **2027-11-27**, or immediately upon onboarding a new cloud provider, launching a new regulated product module, or experiencing a major security incident.