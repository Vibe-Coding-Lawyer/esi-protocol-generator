# SKILL: document-review-protocol

## Purpose
Generates defensible, matter-specific document review protocols grounded in
publicly available frameworks (EDRM, Sedona Conference, federal model ESI
orders, published case law). Covers the full review lifecycle from planning
through production, with provisions for technology-assisted review and
GenAI-assisted workflows.

### Public Sources
This skill synthesizes the following public-domain and freely available
frameworks — no client-confidential material is used:

- EDRM Model (Review Guide, TAR Guidelines 2019)
- Sedona Conference: Principles 3rd Ed., Search & Retrieval Commentary,
  Achieving Quality Commentary, Negotiating Search Protocols Nutshell,
  TAR Case Law Primer 2nd Ed.
- Federal model ESI orders: N.D. Cal., S.D.N.Y. (Judge Parker), D. Del.,
  W.D. Wash., D. Md. (Judge Grimm), DOJ/JETWG Criminal ESI Protocol
- Court-approved TAR protocols: Rio Tinto v. Vale (S.D.N.Y. 2015),
  Da Silva Moore v. Publicis (S.D.N.Y. 2012), Winfield v. City of New York
  (S.D.N.Y. 2017)
- Future Society/IEEE Model Protocol for ESI (2023)
- DISCO: ESI Review Protocols for GenAI (2025)
- DEED Review Protocol Template v1.0 (Canada)
- EDRM Streamlined Privilege Log Protocol (Draft 2020)
- FRCP Rules 26, 34, 37(e), FRE 502(d)

---

## Protocol Structure

A complete document review protocol contains the following sections.
When generating a protocol, adapt each section to the matter type,
volume, and complexity described by the user.

---

## 1. Scope and Definitions

### 1.1 Matter Description
- Case caption and court (if filed)
- Nature of dispute or investigation
- Anticipated document volume (order of magnitude)
- Number of parties and producing parties

### 1.2 Key Definitions
Define these terms in every protocol to prevent disputes:

| Term | Definition |
|---|---|
| **Document** | Any ESI or hard-copy material, including email, attachments, instant messages, text messages, voicemail, databases, spreadsheets, presentations, images, and metadata |
| **Custodian** | An individual identified as likely to possess relevant documents |
| **Non-Custodial Data Source** | Shared drives, databases, collaboration platforms (SharePoint, Slack, Teams channels), or enterprise systems not attributable to a single custodian |
| **Document Family** | A parent document and all attachments, embedded files, or containers associated with it |
| **Duplicate** | A document with identical hash value (MD5 or SHA-1) to another document in the collection |
| **Near-Duplicate** | A document with substantially similar content but non-identical hash (e.g., differ by metadata, header, or minor edits) |
| **Responsive** | A document that falls within the scope of the requests for production and is relevant to one or more claims or defenses |
| **Privilege** | Attorney-client privilege, work product protection, or other applicable privilege or immunity |

### 1.3 Temporal Scope
- Define the relevant date range
- Specify which date field controls (Date Sent, Date Created, Date Modified,
  or Date Received)
- Preserve right to challenge temporal boundaries if warranted by
  subsequently discovered information
- Reference: D. Del. Default Standard (10-search-term, 10-custodian defaults
  as a proportionality baseline)

### 1.4 Custodian Identification
- List agreed-upon custodians by name and role
- Specify the process for adding custodians (meet-and-confer required)
- For matters with large custodian populations, establish a phased approach:
  priority custodians first, secondary custodians upon showing of need
- Reference: W.D. Wash. Model ESI Agreement (5-custodian identification
  with non-custodial source disclosure)

### 1.5 Data Sources
Identify all sources to be collected:

**Custodial:**
- Email (Exchange, Gmail, archived PSTs)
- Local drives and laptops
- Mobile devices (text, messaging apps)
- Personal cloud storage used for business (Google Drive, Dropbox, iCloud)
- Home office equipment

**Non-Custodial:**
- Shared network drives
- SharePoint / Teams / Slack / Confluence
- Enterprise databases and applications (ERP, CRM, financial systems)
- Backup tapes (identify but do not collect unless specifically agreed)
- Third-party hosted data (vendor systems, SaaS platforms)

**Expressly Excluded** (unless otherwise agreed):
- Voicemail
- Backup tapes (absent specific showing)
- Data held by third parties absent subpoena
- Structured database fields absent specific request
- Ephemeral messaging platforms where data has not been preserved

---

## 2. Preservation

### 2.1 Legal Hold
- Litigation hold notice issued to all custodians and IT within [X] business
  days of triggering event
- Hold notice must instruct custodians to preserve all documents within the
  defined scope, suspend auto-delete policies, and disable routine
  destruction schedules
- IT must suspend any automated deletion, archiving, or overwrite policies
  for affected systems
- Reference: Sedona Commentary on Legal Holds, 2nd Ed. (2019)

### 2.2 Preservation of Specific Data Types

**Ephemeral and Auto-Delete Messaging:**
- Identify all messaging platforms in use (Signal, WhatsApp, Slack with
  retention policies, Teams with deletion policies, disappearing iMessage)
- Immediately disable auto-delete on all accounts used for business
- Document what has already been deleted and when
- Preserve existing records before any scheduled deletion cycle
- Reference: SEC enforcement actions on off-channel communications
  (2021-present)

**Cloud and SaaS Data:**
- Coordinate with IT to enable litigation hold features in cloud platforms
  (Microsoft 365 In-Place Hold, Google Vault, Slack Enterprise Grid
  Legal Hold)
- Document which platforms support native legal hold and which require
  manual preservation

**Mobile Devices:**
- Determine whether company MDM (Mobile Device Management) enables
  remote preservation
- If personal devices contain relevant data (BYOD), coordinate forensic
  imaging with custodian consent or court order

### 2.3 Preservation Log
Document all preservation actions:
- Date hold issued
- Custodians notified (with confirmation receipt)
- Systems placed on hold
- IT actions taken (auto-delete suspended, backups secured)
- Any gaps or issues encountered
- Periodic hold reminders and re-certifications

---

## 3. Collection

### 3.1 Collection Methodology
- All electronic documents must be collected using forensically sound
  methods that preserve metadata
- Do not simply copy files — metadata (creation date, modification date,
  author, recipients) is often as important as content
- Use a qualified e-discovery vendor or internal e-discovery team
- Self-collection by custodians is disfavored; if used, document the
  instructions provided and the custodian's confirmation of completeness
- Reference: Sedona Principles, 3rd Ed. (Principle 6: responding parties
  are best situated to evaluate procedures for preserving and producing
  their own ESI)

### 3.2 Chain of Custody
Maintain a chain of custody log for all collections documenting:
- Custodian name and role
- Date and time of collection
- Collecting person or vendor
- Systems, accounts, and devices collected
- Collection method and tool used
- Hash values for collected media
- Storage location and access controls
- Any anomalies or gaps

### 3.3 Third-Party Collections
For data held by third parties (cloud vendors, former employees, co-parties):
- Issue preservation letters to third parties holding relevant data
- If third party will not cooperate voluntarily, assess subpoena or
  court order
- Document all outreach and responses

---

## 4. Processing

### 4.1 Processing Specifications
- **De-duplication**: Global de-duplication by MD5 or SHA-1 hash across all
  custodians (or per-custodian de-duplication if custodian-level production
  required)
- **De-NISTing**: Remove system and application files using the NIST NSRL
  hash list
- **Email threading**: Identify and group email threads; parties may agree
  to review only the most inclusive thread member (reference: Percipient
  Issue 6)
- **Language identification**: Flag non-English documents for specialized
  review
- **Exception handling**: Documents that fail to process (corrupted, password-
  protected, encrypted) must be logged and reported to all parties

### 4.2 Search Methodology
Specify the search method(s) to be used. Options include (may be combined):

**Keyword Search:**
- Agreed search terms applied to document text and metadata fields
- Boolean operators, proximity operators, and stemming rules specified
- Mechanism for proposing additional search terms (meet-and-confer)
- Hit reports shared to assess term effectiveness before full review
- Reference: Sedona Nutshell on Negotiating E-Discovery Search Protocols

**Concept / Analytics-Based Culling:**
- Concept clustering, email threading visualization, communication pattern
  analysis
- Used to prioritize review batches and identify key documents early

**Technology-Assisted Review (TAR):**
- See Section 6 below

**GenAI-Assisted Review:**
- See Section 7 below

### 4.3 Processing Log
Document all processing steps:
- Total documents ingested
- Documents removed by de-duplication (count)
- Documents removed by de-NISTing (count)
- Documents removed by date filter (count)
- Documents remaining after culling
- Exception file count and disposition
- Search term hit counts (per term and aggregate)

---

## 5. Review Workflow

### 5.1 Review Levels

**First-Pass Review (Level 1):**
- Conducted by: review attorneys (staff or contract)
- Determinations: Responsive / Non-Responsive / Needs Further Review
- Preliminary privilege flags
- Issue coding (tag to specific requests or issues)
- Hot document flags for immediate escalation
- Target throughput: establish rate based on document complexity
  (typical range: 40-80 docs/hour for simple email, 20-40 docs/hour
  for complex or technical documents)

**Second-Pass Review (Level 2):**
- Conducted by: senior review attorneys or case team associates
- Review of all privilege-flagged documents
- Review of all "Needs Further Review" documents
- Review of hot documents for case strategy
- Confirm or override Level 1 coding decisions

**Privilege Review (Level 3):**
- Conducted by: senior attorney with privilege expertise
- Final privilege determination (AC / WP / both / none)
- Draft privilege log entries (see Section 8)
- Identify any crime-fraud exception or at-issue waiver risks
- Escalate ambiguous privilege calls to supervising attorney

**Quality Control Review:**
- See Section 9 below

### 5.2 Coding Schema

Define a consistent coding schema before review begins. At minimum:

| Field | Values | Notes |
|---|---|---|
| Responsiveness | Responsive / Non-Responsive / Further Review | Binary final determination required |
| Privilege | Not Privileged / AC / WP / AC+WP / Redact | AC = Attorney-Client; WP = Work Product |
| Confidentiality | Not Confidential / Confidential / Highly Confidential / AEO | Per protective order designations |
| Issues | [Matter-specific issue tags] | Map to RFPs or investigation topics |
| Hot Document | Yes / No | Immediate escalation to case team |
| Key Document | Yes / No | Important but not "hot" — for case team review |

### 5.3 Review Instructions and Training

Before review begins:
- Distribute written review protocol to all reviewers
- Conduct live training session covering:
  - Case background (sufficient for informed coding, without revealing
    strategy)
  - Coding schema with examples
  - Privilege identification guidance (who are the attorneys? what are
    the relevant entities?)
  - Escalation procedures
  - Platform-specific instructions (batching, tagging, shortcuts)
- Provide reference materials:
  - List of attorneys and law firms (for privilege identification)
  - Key custodian list with roles
  - Timeline of key events
  - Glossary of industry-specific terms
- Document training attendance and materials provided

### 5.4 Reviewer Communication

- Designate a review manager as single point of contact for reviewer
  questions
- Establish a daily or regular cadence for:
  - Question log review and resolution (circulate answers to all reviewers)
  - Coding consistency checks
  - Volume and throughput reporting
- All substantive coding guidance must be documented and distributed
  to the full review team — no oral-only guidance

### 5.5 Batching Strategy

Organize review batches to maximize consistency and efficiency:
- **By custodian**: reviewers develop familiarity with a custodian's
  communication patterns and vocabulary
- **By date range**: chronological review builds narrative understanding
- **By search term hit**: group documents matching the same terms for
  consistent treatment
- **By priority**: hot custodians and date ranges first; lower-priority
  batches later (supports rolling production)

---

## 6. Technology-Assisted Review (TAR)

### 6.1 When to Use TAR
TAR is appropriate when:
- Document volume exceeds what linear review can handle within the
  case timeline and budget
- The responsiveness determination is primarily a relevance judgment
  (not a complex multi-issue coding task)
- A subject matter expert (SME) is available to serve as the seed set
  reviewer and to validate results
- Reference: EDRM TAR Guidelines (2019), 4 chapters, 50 pages

### 6.2 TAR 1.0 vs. TAR 2.0 (CAL)

**TAR 1.0 (Simple Passive Learning / SPL):**
- Train on a random seed set, then apply model to full corpus
- Requires upfront investment in seed set coding
- Model is trained once (or in limited iterations)
- Transparency: seed set can be shared with opposing party
- Reference: Da Silva Moore v. Publicis (2,399-doc seed set, seven
  iterative rounds)

**TAR 2.0 (Continuous Active Learning / CAL):**
- Model learns continuously as reviewers code documents
- No separate seed set — every reviewed document trains the model
- Prioritizes the most likely responsive documents for review first
- More efficient for large, heterogeneous collections
- Transparency: validation through statistical sampling rather than
  seed set disclosure
- Reference: Rio Tinto v. Vale (court approved CAL protocol, appended
  to opinion at 306 F.R.D. 125)

### 6.3 TAR Protocol Requirements

Any TAR protocol should address:

1. **Tool identification**: Name the TAR platform and version
2. **Workflow selection**: TAR 1.0, TAR 2.0/CAL, or hybrid
3. **SME reviewer**: Identify the subject matter expert who will train
   the model (typically a senior attorney on the case team)
4. **Training methodology**: How documents are selected for training
   (random sample, judgmental sample, or continuous active learning)
5. **Validation methodology**: Statistical sampling protocol, including
   sample size, confidence level, and margin of error
6. **Target metrics**: Agreed recall and precision targets
   (see Section 6.4)
7. **Stopping criteria**: When is the TAR process complete?
   (e.g., when recall target is met, or when richness of unreviewed
   documents falls below a threshold)
8. **Transparency**: What information will be shared with opposing
   counsel? (methodology, validation results, seed set, or none)
9. **Privilege override**: TAR does not replace human privilege review;
   all documents identified as potentially responsive must undergo
   human privilege review before production
10. **Documentation**: Maintain a TAR log documenting each training
    round, validation result, and model adjustment

### 6.4 Validation Metrics

| Metric | Definition | Typical Target |
|---|---|---|
| **Recall** | Percentage of all responsive documents in the collection that were identified by the review | 75-80% minimum (reference: DISCO GenAI protocol; Sedona suggests 75% is reasonable) |
| **Precision** | Percentage of documents identified as responsive that are actually responsive | Varies; lower precision = more over-inclusion = higher review cost but lower risk of missing documents |
| **F1 Score** | Harmonic mean of precision and recall | Used as a balanced measure when both matter |
| **Elusion** | Percentage of responsive documents in the set classified as non-responsive | Measures what was missed; complement of recall applied to the discard pile |

**Validation sampling:**
- Draw a statistically random sample from the documents classified as
  non-responsive
- Senior attorney reviews the sample for responsiveness
- Calculate elusion rate
- If elusion exceeds the agreed threshold, additional training rounds
  are required
- Reference: Winfield v. City of New York (court ordered 300-document
  random sample for validation)

### 6.5 Defensibility Documentation

Maintain a TAR defensibility record:
- Date and description of each training round
- Number of documents coded in each round
- Recall, precision, and F1 at each measurement point
- Validation sample results
- Any adjustments to the model or workflow
- Final metrics at completion
- Reference: Sedona TAR Case Law Primer, 2nd Ed. (85 cases cataloged)

---

## 7. GenAI-Assisted Review

### 7.1 Scope of GenAI Use

GenAI (large language models) may be used to augment the review workflow
in the following ways:

**Generally no disclosure required:**
- Internal research and case assessment
- Summarization of reviewed documents for case team use
- Drafting privilege log descriptions
- Generating reviewer training materials
- QC assistance (identifying potential coding inconsistencies)

**Disclosure and/or meet-and-confer recommended:**
- Using GenAI to classify documents as responsive or non-responsive
- Using GenAI to prioritize documents for human review
- Using GenAI to identify privileged documents
- Any use of GenAI that replaces or substantially reduces human review

Reference: DISCO ESI Review Protocols for GenAI (2025); evolving
standards — disclosure obligations may change as courts address GenAI
in discovery

### 7.2 GenAI Protocol Provisions

If GenAI is used for responsiveness classification:

**Transparency provision (sample language):**
> The producing party may use Generative AI ("GenAI") tools to assist
> in identifying potentially responsive documents. If any party uses
> GenAI for document classification, that party shall offer to meet
> and confer regarding the methodology, including the AI tool used,
> the prompts or instructions provided, and the validation methodology
> applied.

**Validation provision (sample language):**
> The producing party shall conduct validation testing using statistical
> sampling methodologies. The target recall rate shall be no less than
> 75%, with the requisite error margin incorporated into the result.

**Human oversight provision (sample language):**
> AI shall augment, not replace, human judgment and decision-making.
> All documents identified as potentially privileged by any method
> (human, TAR, or GenAI) must undergo human attorney review before
> any privilege determination is final. No document shall be produced
> or withheld based solely on GenAI classification without human review.

### 7.3 GenAI Risk Considerations

- **Hallucination risk**: GenAI may misclassify documents or generate
  inaccurate privilege log descriptions. Human QC is mandatory.
- **Prompt sensitivity**: Classification results may vary based on prompt
  construction. Document all prompts used.
- **Model updates**: If the underlying model is updated during the review,
  document the change and assess whether re-validation is needed.
- **Confidentiality**: Confirm that the GenAI tool's data handling complies
  with the protective order. Assess whether documents are transmitted
  to third-party servers and whether the vendor's terms permit use of
  client data for model training.
- **Preservation of AI interactions**: GenAI prompts and outputs used in
  the review may themselves be discoverable ESI. Establish a retention
  policy for AI interaction logs.
- Reference: Future Society/IEEE Model Protocol for ESI (2023) —
  statistical validation framework for AI-assisted review

---

## 8. Privilege Log

### 8.1 Privilege Log Format

Standard privilege log fields:

| Field | Description |
|---|---|
| Log Entry Number | Sequential identifier |
| Bates Begin | Beginning Bates number of withheld/redacted document |
| Bates End | Ending Bates number |
| Date | Date of the document |
| Author | Name and title of author |
| Recipients | Names and titles (including CC and BCC) |
| Document Type | Email, memo, letter, note, presentation, etc. |
| Description | Non-revealing description of the subject matter sufficient to assess the privilege claim |
| Privilege Basis | AC (attorney-client) / WP (work product) / AC+WP / Other |
| Withheld or Redacted | W = entirely withheld; R = produced with redactions |

### 8.2 Privilege Log Efficiencies

To reduce privilege log burden while maintaining defensibility:

- **Categorical logging**: For large volumes of clearly privileged
  communications (e.g., all emails between in-house counsel and outside
  counsel about the litigation), propose categorical descriptions rather
  than document-by-document entries. Must be negotiated with opposing
  counsel or approved by court.
- **Email thread logging**: Log only the most inclusive email in a thread
  rather than each component message
- **Rule 502(d) order**: Seek a court order providing that inadvertent
  production does not waive privilege. This is a safety net, not a
  substitute for diligent privilege review.
- Reference: EDRM Streamlined Privilege Log Protocol (Draft 2020)

### 8.3 Privilege Log Timing

- Privilege logs may be produced on a rolling basis concurrent with
  document productions
- If producing a final privilege log, coordinate timing with the
  discovery schedule
- Do not delay production solely to complete the privilege log —
  produce documents and supplement the privilege log

---

## 9. Quality Control

### 9.1 QC Framework

Quality control is not optional. Review without QC is indefensible.

**QC must occur at every stage:**

| Stage | QC Measure | Owner |
|---|---|---|
| Pre-review | Verify processing accuracy (sample processed docs against originals) | E-discovery manager |
| During review | Inter-reviewer consistency checks (same docs coded by multiple reviewers) | Review manager |
| During review | Throughput monitoring (flag outlier speeds — too fast or too slow) | Review manager |
| During review | Spot-check random samples from each reviewer's work (minimum 10% sample) | Senior attorney |
| Post-review | Statistical sample of non-responsive documents reviewed by senior attorney | Supervising attorney |
| Pre-production | Privilege sweep of entire production set (search for attorney names, law firm names, "privileged," "confidential") | Privilege reviewer |
| Pre-production | Verify redactions are applied (not just overlaid — confirm text is removed) | E-discovery manager |
| Pre-production | Confirm Bates numbering is sequential and complete | E-discovery manager |
| Pre-production | Verify production format matches agreed specifications | E-discovery manager |

Reference: Sedona Commentary on Achieving Quality in the E-Discovery
Process (2013)

### 9.2 Reviewer Accuracy Metrics

Track and document:
- **Agreement rate**: Percentage of QC-reviewed documents where the QC
  reviewer agrees with the original coding decision
- **Overturn rate**: Percentage of documents where QC changes the coding
- **Per-reviewer metrics**: Track accuracy by reviewer to identify
  reviewers who need additional training or removal
- **Threshold**: If a reviewer's overturn rate exceeds [15-20%], require
  re-training and re-review of that reviewer's prior work

### 9.3 Escalation Protocol

Define clear escalation paths:
- **Reviewer to review manager**: Ambiguous responsiveness calls, unfamiliar
  document types, foreign-language documents
- **Review manager to senior attorney**: Privilege questions, hot documents,
  coding guidance that affects the entire review
- **Senior attorney to supervising partner**: Documents suggesting
  undisclosed issues, crime-fraud concerns, potential spoliation evidence
- **All levels**: Anything that could change the scope of the review,
  the litigation hold, or the case strategy

---

## 10. Production

### 10.1 Production Format

Agree on production specifications before review begins:

| Specification | Options | Notes |
|---|---|---|
| **Image format** | TIFF (single-page, Group IV) or PDF | TIFF is standard for litigation; PDF acceptable by agreement |
| **Native production** | Spreadsheets, presentations, audio/video produced in native format | Some file types lose meaning when converted to TIFF |
| **Text** | Extracted text (for native files) or OCR text (for imaged documents) | Extracted text preferred; OCR as fallback |
| **Metadata** | Agreed metadata fields in load file (DAT, CSV, or XML) | At minimum: Custodian, Date Sent, From, To, CC, BCC, Subject, File Name, File Path, Hash |
| **Load file format** | Concordance DAT, Relativity, or other agreed format | Specify delimiter and encoding |
| **Bates numbering** | Prefix-Number format (e.g., ABC-00000001) | Agree on prefix, number of digits, and whether Bates applies to native files |
| **Redactions** | Burned-in redactions on TIFF/PDF; redaction log if requested | Confirm redactions remove underlying text (not just overlay) |
| **Color** | Color TIFF/PDF for documents where color is significant | Default is black-and-white; color by request |

### 10.2 Production Checklist

**Pre-Production:**
- [ ] Scope confirmed with opposing counsel (written confirmation)
- [ ] All responsive, non-privileged documents identified
- [ ] Privilege review complete
- [ ] Privilege log prepared and reviewed by supervising attorney
- [ ] Production format confirmed
- [ ] Redactions verified (text removed, not just overlaid)
- [ ] Bates numbering applied and verified (sequential, no gaps)
- [ ] Hash values generated for all electronic productions
- [ ] QC review complete and documented
- [ ] Confidentiality designations applied per protective order

**Transmittal:**
- [ ] Cover letter prepared (Bates range, document count, any
      reservations or limitations)
- [ ] Production transmitted via agreed secure method
- [ ] Transmittal record retained

**Post-Production:**
- [ ] Production copy retained in matter file
- [ ] Bates log updated
- [ ] Opposing counsel confirmation of receipt
- [ ] Production noted in privilege log (for clawback reference)
- [ ] Internal case team notified of production contents

### 10.3 Rolling Productions

- Rolling productions are preferred to reduce burden and provide
  opposing counsel with documents on a reasonable schedule
- Establish a production schedule (e.g., bi-weekly or monthly)
- Prioritize production of hot custodians and key date ranges
- Each rolling production should include an updated privilege log
  (or privilege log entries for that production)

### 10.4 Clawback

- Seek a Rule 502(d) order at the earliest opportunity (ideally at
  the Rule 26(f) conference or initial case management conference)
- If privileged documents are inadvertently produced:
  1. Immediately notify opposing counsel and request return or
     destruction
  2. Document the clawback request in writing
  3. Identify the basis for the privilege claim
  4. Assess whether the inadvertent production constitutes a subject
     matter waiver under Rule 502(b) factors
- Reference: S.D.N.Y. Model Rule 502(d) Order (Judge Parker)

---

## 11. Dispute Resolution

### 11.1 Meet-and-Confer Obligations
- Before raising any discovery dispute with the court, parties must
  meet and confer in good faith
- Document all meet-and-confer communications
- Follow up every phone call with a confirming email
- Reference: Sedona Cooperation Proclamation

### 11.2 Protocol Modification
- Either party may propose modifications to the protocol as
  circumstances change
- Modifications require written agreement or court order
- Include an escape clause: if new information materially changes
  the scope or complexity of the review, the parties shall promptly
  meet and confer to assess whether the protocol should be amended

### 11.3 Dispute Escalation
- Unresolved disputes regarding the protocol should be raised with
  the court via letter motion or discovery conference, not by
  unilateral deviation from the protocol
- Reference: Progressive Casualty v. Delaney (unilateral switch to
  TAR violated agreed ESI protocol)

---

## 12. Proportionality

All protocol decisions should be assessed through the lens of
proportionality under FRCP Rule 26(b)(1):

1. The importance of the issues at stake
2. The amount in controversy
3. The parties' relative access to relevant information
4. The parties' resources
5. The importance of the discovery in resolving the issues
6. Whether the burden or expense outweighs its likely benefit

A document review protocol that imposes disproportionate burden is
neither required nor defensible. Scale the protocol to the matter.

Reference: Sedona Commentary on Proportionality in Electronic
Discovery (2017); 2015 FRCP Amendments Advisory Committee Notes
