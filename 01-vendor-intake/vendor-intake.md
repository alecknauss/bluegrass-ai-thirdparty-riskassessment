# AI Third-Party Vendor Intake Assessment

**Organization:** Bluegrass Health Technologies (BHT)  
**Vendor:** SummitAI Solutions  
**Product:** SummitAI Enterprise Assistant  
**Assessment:** Type: AI Third-Party Risk Assessment  
**Assessment Status:** Intake Review  
**Prepared By:** Alec Knauss  
**Classification:** Portfolio Project - Fictional Scenario  

---

## 1. Executive Overview

Bluegrass Health Technologies (BHT) is evaluating SummitAI
Solutions as a potential provider of enterprise generative AI
capabilities.

The proposed solution, SummitAI Enterprise Assistant, would
enable employees to summarize internal business documents,
vendor contracts, and operational policies.

The solution may process confidential business information
and employee personally identifiable information (PII).

Protected health information (PHI) is explicitly prohibited
during the initial deployment.

The purpose of this assessment is to identify potential
security, privacy, operational, and AI-specific risks
associated with onboarding SummitAI Solutions.

The assessment will determine whether the proposed solution
meets BHT's security requirements and whether additional
controls or remediation activities are necessary before
production deployment.
---

## 2. Vendor Information

| Field | Details |
|---|---|
| Vendor Name | SummitAI Solutions |
| Product Name | SummitAI Enterprise Assistant |
| Vendor Type | Generative AI SaaS Provider |
| Service Category | Enterprise AI Productivity |
| Hosting Model | Vendor-Managed Cloud |
| Business Owner | Director of Business Operations |
| Contract Term | Proposed 12-Month Agreement |
| Estimated Users | 150 Employees |
| Business Criticality | Moderate - Pending Validation |
| Assessment Status | Initial Intake |
| Vendor Approval Status | Pending Security Review |
---

## 3. Business Use Case

### 3.1 Business Objective

BHT intends to implement SummitAI Enterprise Assistant
to improve operational efficiency through AI-assisted
document summarization.

The application will support employees by generating
summaries of internal business documentation.

### 3.2 Approved Use Cases Under Consideration

The following use cases are proposed for evaluation:

- Summarization of internal operational policies.
- Summarization of vendor contracts.
- Summarization of internal business procedures.
- Retrieval of information from authorized document repositories.

### 3.3 Prohibited Use Cases

The following activities are excluded from the initial
deployment:

- Processing protected health information (PHI).
- Uploading customer medical records.
- Making autonomous business decisions.
- Granting the AI application unrestricted access to
  internal systems.
- Processing information outside approved data classifications.

### 3.4 Expected Business Benefits

- Reduced time spent reviewing lengthy documents.
- Improved access to internal operational knowledge.
- Increased employee productivity.
- More efficient internal information retrieval.
---

## 4. Data Classification and Handling

### 4.1 Data Categories

| Data Category | Classification | Processing Status |
|---|---|---|
| Public Business Information | Public | Proposed |
| Internal Operational Policies | Internal | Proposed |
| Vendor Contracts | Confidential | Proposed |
| Employee PII | Confidential | Proposed - Subject to Privacy Review |
| Customer Financial Information | Restricted | Prohibited |
| Protected Health Information (PHI) | Restricted | Prohibited |
| Authentication Credentials | Restricted | Prohibited |

### 4.2 Data Processing Activities

SummitAI Enterprise Assistant may process information
through the following activities:

1. Employee-submitted prompts.
2. Uploaded business documents.
3. Retrieval from approved internal repositories.
4. AI-generated summaries and responses.
5. Application logging and monitoring.

### 4.3 Data Retention

The following requirements must be validated:

- Vendor retention periods for prompts and responses.
- Retention periods for uploaded documents.
- Availability of customer-configurable retention settings.
- Data deletion procedures.
- Backup retention and deletion timelines.
- Whether customer data is used for model training.

### 4.4 Data Residency

The vendor must disclose:

- Primary hosting locations.
- Backup and disaster recovery locations.
- Countries where customer data may be processed.
- Locations of relevant subprocessors.

### 4.5 Data Protection Requirements

The vendor must demonstrate appropriate controls for:

- Encryption in transit and at rest.
- Logical separation of customer data.
- Access restrictions.
- Secure deletion.
- Data retention management.
- Prevention of unauthorized model training.
---

## 5. System Integrations and Access Requirements

### 5.1 Proposed Integrations

| Integration | Purpose | Access Requirement |
|---|---|---|
| Corporate Identity Provider | User Authentication | SSO |
| Internal Document Repository | Document Retrieval | Scoped Read Access |
| Audit Logging Platform | Security Monitoring | Log Export |
| Vendor Administration Console | Platform Management | Restricted Administrative Access |

### 5.2 Identity and Access Management Requirements

The solution must support:

- Enterprise single sign-on (SSO).
- Role-based access control (RBAC).
- Multi-factor authentication for privileged access.
- Least-privilege access.
- User provisioning and deprovisioning.
- Administrative activity logging.
- Periodic access reviews.

### 5.3 AI-Specific Access Control Considerations

The assessment must determine:

- Whether the AI assistant respects existing document permissions.
- Whether users can retrieve documents they are not authorized to access.
- Whether the AI application uses privileged service accounts.
- Whether AI-generated responses could expose restricted information.
- Whether access permissions are enforced at the retrieval layer.
- Whether the application can perform actions beyond its intended purpose.
---

## 6. Proposed Data Flow

The following data flow represents the proposed
application architecture and requires vendor validation.

### Step 1: User Authentication

An employee authenticates to SummitAI Enterprise
Assistant through BHT's corporate identity provider.

### Step 2: User Request

The employee submits a prompt requesting a summary
of an authorized business document.

### Step 3: Document Retrieval

The application retrieves the requested information
from an approved internal document repository.

Document retrieval must respect the requesting
user's existing permissions.

### Step 4: AI Processing

The retrieved information is transmitted to the
AI processing environment.

The vendor must disclose whether processing occurs
within its own infrastructure or through subprocessors.

### Step 5: Response Generation

The AI model generates a response based on the
authorized information.

### Step 6: Response Delivery

The generated response is returned to the
authenticated employee.

### Step 7: Logging and Retention

Relevant activity is recorded according to
approved logging and retention requirements.

### Trust Boundaries

The assessment must evaluate the following boundaries:

1. BHT identity provider to SummitAI application.
2. BHT document repository to SummitAI integration.
3. SummitAI application to underlying AI model provider.
4. SummitAI processing environment to vendor storage.
5. SummitAI application to the employee's browser.
---

## 8. Required Security Assessment Evidence

The following documentation will be requested
during the formal vendor security assessment.

| Evidence ID | Requested Evidence | Assessment Purpose |
|---|---|---|
| EV-001 | SOC 2 Type II Report | Evaluate independent security assurance |
| EV-002 | Information Security Policies | Evaluate security governance |
| EV-003 | Data Retention and Deletion Policy | Evaluate data lifecycle controls |
| EV-004 | AI Model Security Testing Summary | Evaluate AI-specific security testing |
| EV-005 | Identity and Access Management Documentation | Evaluate authentication and authorization |
| EV-006 | Incident Response Plan | Evaluate incident management capabilities |
| EV-007 | Subprocessor Register | Evaluate downstream third-party exposure |
| EV-008 | Data Processing Agreement | Evaluate contractual privacy obligations |
| EV-009 | AI Model Training and Data Usage Policy | Evaluate customer data usage |
| EV-010 | Architecture and Data Flow Documentation | Validate processing and integration architecture |

### Evidence Review Requirements

Evidence must be evaluated for:

- Relevance to the proposed service.
- Scope of systems and services covered.
- Document currency.
- Control implementation.
- Identified exceptions or limitations.
- Applicability to AI-specific risks.

Vendor statements alone will not automatically
be considered sufficient evidence of control
effectiveness.
---

## 10. Preliminary Assessment Determination

**Assessment Phase:** Vendor Intake

**Vendor Approval Status:** Pending

**Production Deployment:** Not Authorized

**Initial Assessment Determination:**
Additional security and privacy due diligence is required.

### Outstanding Assessment Activities

- [ ] Complete AI vendor security questionnaire.
- [ ] Obtain and review supporting security evidence.
- [ ] Validate proposed data flows.
- [ ] Confirm AI model provider and subprocessor relationships.
- [ ] Evaluate identity and access management controls.
- [ ] Review data retention and model training practices.
- [ ] Complete inherent risk assessment.
- [ ] Evaluate control effectiveness.
- [ ] Calculate residual risk.
- [ ] Document required remediation.
- [ ] Obtain formal approval or risk acceptance.

### Next Assessment Phase

The next phase will consist of a formal AI vendor
security questionnaire and supporting evidence review.

Assessment findings will be documented in the
AI Third-Party Risk Assessment Workbook.

---

## Disclaimer

This document was created as part of an independent
cybersecurity portfolio project.

Bluegrass Health Technologies and SummitAI Solutions
are fictional organizations.

All business scenarios, vendor information, and
assessment details are simulated for educational
and professional development purposes.

No actual vendor security assessment has been performed.
