# DOCUMENT REVIEW PROTOCOL

| | |
|---|---|
| **Matter** | In re [Company Name] Securities Investigation |
| **Forum** | SEC Division of Enforcement / S.D.N.Y. (if parallel litigation) |
| **Date** | March 17, 2026 |
| **Version** | 1.0 — Draft |
| **Prepared by** | [Firm Name] — eDiscovery Counsel |
| **Approximate Volume** | ~200,000 documents |
| **Custodians** | 12 |
| **Review Technology** | TAR 2.0 (Continuous Active Learning) + targeted GenAI-assisted workflows |

---

## 1. Scope and Definitions

### 1.1 Matter Description

This protocol governs the review and production of documents in connection
with a formal investigation by the U.S. Securities and Exchange Commission,
Division of Enforcement, pursuant to a Formal Order of Investigation. The
SEC has issued document requests and/or subpoenas to [Company Name]
seeking documents related to [describe subject matter — e.g., revenue
recognition practices, insider trading, disclosure controls].

If parallel civil litigation is filed in the Southern District of New York,
this protocol shall be adapted to comply with Judge Parker's Model Joint
Electronic Discovery Submission and any applicable Individual Rules.

### 1.2 Key Definitions

| Term | Definition |
|---|---|
| **Document** | Any ESI or hard-copy material, including email, attachments, instant messages (including Bloomberg IB, Slack, and Microsoft Teams), text messages, voicemail, databases, spreadsheets, presentations, images, and metadata |
| **Custodian** | An individual identified as likely to possess relevant documents |
| **Non-Custodial Data Source** | Shared drives, databases, Slack channels, Teams channels, SharePoint sites, Bloomberg communication logs, or enterprise systems not attributable to a single custodian |
| **Document Family** | A parent document and all attachments, embedded files, or containers associated with it |
| **Duplicate** | A document with identical MD5 or SHA-1 hash value to another document in the collection |
| **Responsive** | A document that falls within the scope of the SEC's document requests or subpoena and is relevant to the subject matter of the investigation |
| **Privilege** | Attorney-client privilege, work product protection, or other applicable privilege or immunity from production |

### 1.3 Temporal Scope

- **Relevant date range**: [Start Date] through [End Date — typically date
  of subpoena or last relevant transaction]
- **Controlling date field**: Date Sent (for email and messages); Date
  Created (for non-email documents); Date Modified only where Date Created
  is unavailable
- The Company reserves the right to challenge temporal boundaries if
  subsequently discovered information warrants expansion or narrowing

### 1.4 Custodians

**Priority Custodians (Phase 1 — immediate collection and review):**

| # | Name | Title | Relevance |
|---|---|---|---|
| 1 | [Name] | CFO | Financial reporting, disclosure controls |
| 2 | [Name] | Controller | Revenue recognition, journal entries |
| 3 | [Name] | VP Finance | Quarterly close process |
| 4 | [Name] | Head of IR | Investor communications, earnings calls |
| 5 | [Name] | General Counsel | Legal oversight, SEC communications |
| 6 | [Name] | CEO | Executive communications, board materials |

**Secondary Custodians (Phase 2 — collect upon showing of need or SEC request):**

| # | Name | Title | Relevance |
|---|---|---|---|
| 7-12 | [Names] | [Titles] | [Relevance descriptions] |

Custodian additions beyond the 12 identified require written request from
the SEC Staff and a meet-and-confer regarding scope and proportionality.

### 1.5 Data Sources

**Custodial Sources:**
- Microsoft 365 email (Exchange Online) — all 12 custodians
- Bloomberg IB messaging — custodians 1-4, 6
- Slack (Enterprise Grid) — all custodians; channels: #finance,
  #earnings, #sec-response, and DMs
- Microsoft Teams — all custodians; 1:1 chats and relevant channels
- Mobile devices (text messages, WhatsApp) — custodians 1-6
- Local drives and laptops — all custodians
- Personal email accounts used for business — custodians to certify
  whether applicable

**Non-Custodial Sources:**
- SharePoint: Finance, Legal, and Investor Relations sites
- Shared network drives: F:\Finance, G:\Legal
- Financial systems: [ERP system] — targeted extracts only, by agreement
  with SEC Staff
- Board portal: [Platform name] — board materials and minutes

**Expressly Excluded** (absent specific SEC request):
- Backup tapes
- Voicemail
- Data held by third parties absent subpoena
- Structured database fields absent specific request

---

## 2. Preservation

### 2.1 Legal Hold

A litigation hold notice shall be issued to all 12 custodians and to
IT within 48 hours of receipt of the Formal Order of Investigation
(or immediately if a forthwith subpoena is received). The hold notice
shall instruct custodians to:

- Preserve all documents within the defined scope
- Suspend any personal auto-delete or cleanup practices
- Identify all devices, accounts, and platforms used for Company business
- Confirm receipt of the hold notice in writing

IT shall immediately:
- Suspend auto-delete and retention policies on all affected systems
  (Exchange Online, Slack, Teams, SharePoint)
- Enable In-Place Hold (Microsoft 365) for all custodian mailboxes
- Enable Legal Hold on Slack Enterprise Grid for identified custodians
  and channels
- Preserve Bloomberg IB logs via Bloomberg Vault or equivalent

### 2.2 Ephemeral and Auto-Delete Messaging — IMMEDIATE FLAG

**Bloomberg IB**: Confirm retention settings in Bloomberg Vault.
Bloomberg messages are typically retained, but confirm no custom
deletion policies are active.

**Slack**: Confirm workspace-level and channel-level retention policies.
If any channels have custom retention (e.g., 90-day auto-delete),
immediately disable for relevant channels and custodians. Document
any messages already deleted under prior retention policy.

**Teams**: Confirm organizational retention policies in Microsoft
Purview. Disable any chat deletion policies for identified custodians.

**WhatsApp / Signal / Personal messaging**: Immediately instruct
custodians to disable disappearing messages on any accounts used for
Company business. Assess what has already been deleted and document.

**SEC enforcement risk**: Off-channel communications are an independent
enforcement risk. The SEC has imposed significant fines on firms for
failure to preserve off-channel business communications (2021-present,
$2B+ in aggregate penalties across the industry). Off-channel messaging
issues should be escalated to supervising partner immediately.

### 2.3 Preservation Log

Maintain a preservation log documenting:
- Date hold issued and hold notice text
- Custodian acknowledgment receipts (date received per custodian)
- IT actions taken (system, action, date, responsible person)
- Any gaps identified (e.g., Slack messages deleted prior to hold)
- Quarterly hold reminder dates and re-certification responses

---

## 3. Collection

### 3.1 Collection Methodology

All electronic documents shall be collected by [qualified e-discovery
vendor] using forensically sound methods that preserve metadata.

**Pre-collection custodian interviews**: Before collecting from each
custodian, conduct a brief interview to identify:
- All email accounts (work and personal) used for Company business
- All devices (work and personal) used for business communications
- All messaging platforms used for business communications
- Any personal cloud storage containing work documents
- Any physical documents (notebooks, printouts) potentially relevant

**Self-collection is prohibited.** Custodians shall not collect their
own documents.

### 3.2 Collection Specifications by Source

| Source | Method | Vendor Tool | Notes |
|---|---|---|---|
| Exchange Online | Microsoft Graph API / Purview eDiscovery | [Vendor tool] | Include Sent, Inbox, Drafts, Archive, Deleted Items |
| Bloomberg IB | Bloomberg Vault export | Bloomberg SAPI | Export in MSG or EML format with metadata |
| Slack | Slack Discovery API / Enterprise Grid export | [Vendor tool] | Include DMs, MPDMs, and identified channels |
| Teams | Microsoft Purview / Graph API | [Vendor tool] | Include 1:1 chats, group chats, channel messages |
| Mobile (SMS/WhatsApp) | Forensic extraction (Cellebrite/GrayKey) | [Vendor tool] | With custodian consent; coordinate personal device handling |
| Laptops/local drives | Forensic image (EnCase/FTK) | [Vendor tool] | Full disk image preferred; targeted collection acceptable if justified |
| SharePoint/OneDrive | Microsoft Graph API | [Vendor tool] | Targeted by site/library |

### 3.3 Chain of Custody

A chain of custody log shall be maintained for each collection:
- Custodian name and role
- Date and time of collection
- Collecting person (name, affiliation)
- Systems, accounts, and devices collected
- Collection method and tool (with version number)
- Hash values for collected media
- Transfer and storage location
- Any anomalies, gaps, or exceptions

---

## 4. Processing

### 4.1 Processing Specifications

| Step | Specification |
|---|---|
| **De-duplication** | Global de-duplication by MD5 hash across all custodians. Retain custodian origin metadata for all de-duplicated documents. |
| **De-NISTing** | Remove system and application files using the current NIST NSRL hash list |
| **Date filtering** | Apply agreed temporal scope to Date Sent / Date Created fields |
| **Email threading** | Identify inclusive emails; flag non-inclusive threads for potential exclusion from review (by agreement with SEC Staff) |
| **Language identification** | Flag non-English documents for specialized review. Anticipated languages: [identify if known] |
| **Exception handling** | Password-protected, corrupted, and encrypted files logged separately. Provide exception report to all parties. Attempt password recovery with custodian assistance. |
| **Short message processing** | Bloomberg IB, Slack, and Teams messages processed as structured data with threading and channel/conversation context preserved |

### 4.2 Search Methodology

**Primary search method**: TAR 2.0 / Continuous Active Learning
(see Section 6)

**Supplemental keyword search**: The Company and SEC Staff shall
negotiate a set of targeted keyword search terms to supplement TAR.

- Proposed search terms shall be exchanged with hit count reports
  before full review
- Boolean operators, proximity operators, and stemming rules shall
  be specified for each term
- Either party may propose additional search terms; disputes resolved
  by meet-and-confer
- Reference: Sedona Nutshell on Negotiating E-Discovery Search Protocols

### 4.3 Processing Log

The e-discovery vendor shall produce a processing summary documenting:

| Metric | Count |
|---|---|
| Total documents ingested | [X] |
| Removed by de-duplication | [X] |
| Removed by de-NISTing | [X] |
| Removed by date filter | [X] |
| Exception files | [X] |
| **Documents remaining for review** | **~200,000** |

---

## 5. Review Workflow

### 5.1 Review Levels

**Level 1 — First-Pass Review (TAR-prioritized):**
- Conducted by: Review attorneys (contract attorneys supervised by
  case team)
- Review population: TAR-prioritized batches, highest-predicted-
  responsiveness documents first
- Determinations: Responsive / Non-Responsive / Needs Further Review
- Preliminary privilege flags
- Issue coding (mapped to SEC document request categories)
- Hot document flags — immediate escalation to case team
- Target throughput: 40-60 docs/hour (email-heavy population);
  adjusted for Bloomberg/Slack message volume

**Level 2 — Senior Review:**
- Conducted by: Senior review attorneys and case team associates
- Population: All privilege-flagged documents, all "Needs Further
  Review" documents, all hot documents
- Confirm or override Level 1 coding
- Draft privilege log entries for withheld documents
- Identify documents requiring redaction (partial privilege,
  confidentiality, personal information)

**Level 3 — Privilege Review:**
- Conducted by: Senior attorney with privilege expertise
- Final privilege determination: AC / WP / AC+WP / Not Privileged
- Special attention to:
  - Mixed-purpose communications (business + legal advice)
  - Communications involving in-house counsel in a business role
  - Communications with outside counsel copied on business emails
  - Documents created in anticipation of the investigation (work
    product) vs. ordinary course business documents
  - Crime-fraud exception risk documents — escalate to supervising
    partner immediately
- Finalize privilege log entries

**Level 4 — QC Review:**
- See Section 9

### 5.2 Coding Schema

| Field | Values | Notes |
|---|---|---|
| **Responsiveness** | Responsive / Non-Responsive / Further Review | Final determination must be binary (R or NR) |
| **Privilege** | Not Privileged / AC / WP / AC+WP / Redact | Redact = partially privileged, produce with redactions |
| **SEC Request Category** | [Map to specific request numbers: Req. 1, Req. 2, etc.] | Multi-tag permitted |
| **Issue Tags** | [Matter-specific: e.g., Revenue Recognition, Disclosure Controls, Internal Controls, Quarter-End Adjustments, Auditor Communications] | |
| **Hot Document** | Yes / No | Immediate escalation to case team |
| **Key Document** | Yes / No | Important for case narrative |
| **Confidentiality** | Confidential / Highly Confidential | Per any confidentiality agreement with SEC Staff |

### 5.3 Review Training

Before review begins, all reviewers shall receive:

**Written materials:**
- This review protocol
- Case background memo (sufficient for informed coding; does not
  reveal defense strategy or privileged analysis)
- List of all attorneys and law firms (for privilege identification):
  Company GC and legal department, outside counsel (all firms),
  auditors (if privileged communications exist)
- Key custodian list with roles and reporting relationships
- Timeline of key events (transactions, SEC contacts, public filings)
- Glossary of financial and industry terms relevant to the
  investigation
- Bloomberg IB / Slack message review guidance (short messages
  require contextual review — do not code in isolation)

**Live training session:**
- Coding schema walkthrough with examples
- Privilege identification guidance specific to this matter
- Platform-specific training (review tool batching, tagging, shortcuts)
- Escalation procedures
- Q&A

Training attendance shall be documented. Reviewers who do not attend
training shall not begin review.

### 5.4 Reviewer Communication

- **Review manager**: [Name] — single point of contact for all
  reviewer questions
- **Daily question log**: All substantive coding questions documented,
  answered, and circulated to the full review team by end of each
  review day
- **No oral-only guidance**: All coding guidance that affects how
  documents are tagged must be documented and distributed in writing
- **Weekly review team call**: Throughput, consistency, hot documents,
  protocol updates

### 5.5 Batching Strategy

| Phase | Batch Logic | Rationale |
|---|---|---|
| **Phase 1** | Priority custodians (1-6), TAR-prioritized, highest relevance scores first | Surface hot documents early; inform case strategy |
| **Phase 2** | Priority custodians (1-6), lower relevance scores | Complete priority custodian review |
| **Phase 3** | Secondary custodians (7-12), TAR-prioritized | Expand review to secondary custodians |
| **Phase 4** | Remaining low-score documents, validation sample | Complete review, validate TAR results |

Within each phase, batch by custodian to build reviewer familiarity
with each custodian's communication patterns and vocabulary.

---

## 6. Technology-Assisted Review (TAR 2.0 / Continuous Active Learning)

### 6.1 Justification

TAR 2.0 (Continuous Active Learning) is appropriate for this matter
because:
- Document volume (~200,000) exceeds what linear review can handle
  within the production schedule and budget
- The responsiveness determination is primarily a relevance judgment
  suitable for machine learning
- A subject matter expert (case team senior associate) is available
  to serve as the training reviewer
- CAL is more efficient than TAR 1.0 for heterogeneous collections
  spanning multiple data sources (email, Bloomberg, Slack, Teams)
- Reference: Rio Tinto v. Vale, 306 F.R.D. 125 (S.D.N.Y. 2015)
  (Judge Peck approved CAL protocol)

### 6.2 TAR Protocol

1. **Tool**: [Platform name and version — e.g., Relativity Active
   Learning, Everlaw Prediction, DISCO AI]
2. **Workflow**: TAR 2.0 / Continuous Active Learning — no separate
   seed set; every reviewed document trains the model continuously
3. **SME reviewer**: [Name], senior associate on the case team, shall
   serve as the primary training reviewer for the first 1,000 documents
   to establish baseline model accuracy
4. **Training methodology**: CAL — the model re-ranks the unreviewed
   population after each batch of reviewed documents, continuously
   prioritizing the most likely responsive documents for review
5. **Validation**: Statistical sampling of documents classified as
   non-responsive (see Section 6.3)
6. **Stopping criteria**: Review shall continue until either:
   (a) the validation sample confirms recall meets the target
   threshold, or (b) the richness of unreviewed documents falls
   below 1% for three consecutive batches
7. **Privilege override**: TAR does not replace human privilege review.
   All documents identified as responsive shall undergo human privilege
   review before production.

### 6.3 Validation

> The producing party shall conduct validation testing using statistical
> sampling. A random sample of documents classified as non-responsive
> shall be drawn and reviewed by a senior attorney. The target recall
> rate shall be no less than 75%, calculated at a 95% confidence level
> with a +/- 2% margin of error.

**Validation sample size**: Determined by the statistical parameters
above; anticipated sample of approximately 2,400 documents from the
non-responsive population.

**Validation reviewer**: A senior attorney not involved in first-pass
review shall conduct the validation review.

**If validation fails**: If the elusion rate exceeds the acceptable
threshold (indicating recall below 75%), additional CAL training rounds
shall be conducted and the validation rerun.

Reference: Winfield v. City of New York (S.D.N.Y. 2017) — court
ordered 300-document random sample for TAR validation

### 6.4 Transparency and Disclosure to SEC Staff

> The Company shall offer to meet and confer with SEC Staff regarding
> its use of TAR, including the tool used, the CAL methodology, the
> identity of the SME training reviewer, and the validation results.
> The Company shall provide SEC Staff with the validation metrics
> (recall, precision, elusion rate) upon completion of the TAR process.

### 6.5 Defensibility Documentation

Maintain a TAR log documenting:
- Date CAL initiated
- SME reviewer identity and qualifications
- Number of documents reviewed in each batch
- Model performance metrics at each measurement point
  (recall, precision, F1, richness)
- Validation sample results (with sample size and confidence level)
- Any model adjustments or retraining
- Final metrics at review completion
- Date review declared complete and basis for stopping

---

## 7. GenAI-Assisted Review

### 7.1 Permitted Uses (No Disclosure Required)

GenAI tools may be used for the following internal purposes without
disclosure to SEC Staff:

- Summarizing reviewed documents for case team use
- Drafting privilege log descriptions (subject to attorney review
  and approval)
- Generating reviewer training materials and coding examples
- Identifying potential coding inconsistencies during QC
- Internal case assessment and chronology building
- Preparing for SEC Staff testimony or interviews

### 7.2 Restricted Uses (Disclosure Required)

If GenAI is used for any of the following purposes, the Company shall
offer to meet and confer with SEC Staff regarding the methodology:

- Classifying documents as responsive or non-responsive
- Prioritizing documents for human review (beyond TAR ranking)
- Identifying potentially privileged documents

### 7.3 GenAI Safeguards

> AI shall augment, not replace, human judgment and decision-making.
> No document shall be produced or withheld based solely on GenAI
> classification without human attorney review. All documents
> identified as potentially privileged by any method — human, TAR,
> or GenAI — must undergo human attorney review before any privilege
> determination is final.

**Confidentiality**: Before using any GenAI tool, confirm:
- [ ] The tool's data handling complies with any confidentiality
      agreement with SEC Staff
- [ ] Documents are not transmitted to third-party servers that
      use client data for model training
- [ ] The vendor's security certifications are current (SOC 2
      Type II minimum)

**Prompt preservation**: All GenAI prompts and outputs used in the
review process shall be retained as potential work product. Establish
a retention folder for AI interaction logs.

Reference: Future Society/IEEE Model Protocol for ESI (2023); DISCO
ESI Review Protocols for GenAI (2025)

---

## 8. Privilege Log

### 8.1 Format

| Field | Description |
|---|---|
| Log # | Sequential identifier |
| Bates Begin / End | Bates range of withheld or redacted document |
| Date | Date of the document |
| Author | Name and title |
| Recipients | Names and titles (To, CC, BCC) |
| Document Type | Email, memo, instant message, presentation, etc. |
| Description | Non-revealing subject matter description sufficient to assess the privilege claim |
| Privilege Basis | AC / WP / AC+WP |
| Withheld / Redacted | W = entirely withheld; R = produced with redactions |

### 8.2 SEC-Specific Considerations

- The SEC may request a more detailed privilege log than would be
  required in civil litigation. Be prepared to provide additional
  context for privilege claims.
- Communications between in-house counsel and business personnel
  where in-house counsel was acting in a business (not legal)
  capacity are not privileged. Code these carefully.
- Documents created in anticipation of the investigation (after
  the triggering event) may be protected as work product. Documents
  created in the ordinary course of business before the investigation
  was reasonably anticipated are not work product.
- If the Company is considering cooperation credit, assess whether
  any waiver of privilege is contemplated and coordinate with
  supervising partner before producing any privileged materials.

### 8.3 Privilege Log Efficiencies

- **Email thread logging**: Log only the most inclusive email in a
  thread rather than each component message
- **Rule 502(d) order**: If parallel litigation is filed in S.D.N.Y.,
  seek a Rule 502(d) order at the initial case management conference.
  Reference: S.D.N.Y. Model Rule 502(d) Order.
- **Rolling privilege log**: Produce privilege log entries concurrent
  with each rolling production

---

## 9. Quality Control

### 9.1 QC Schedule

| Stage | QC Measure | Owner | Frequency |
|---|---|---|---|
| Pre-review | Verify processing accuracy (sample 200 processed docs against originals) | E-discovery manager | Once, before review begins |
| Review — Week 1 | Inter-reviewer consistency: same 50-doc set coded by all reviewers; compare results | Review manager | First week |
| During review | Random sample spot-check: 10% of each reviewer's daily output | Senior attorney | Daily |
| During review | Throughput monitoring: flag outlier speeds (> 80 docs/hr or < 20 docs/hr) | Review manager | Daily |
| During review | Keyword audit: search production set for attorney names, law firm names, "privileged," "confidential" — verify none produced | Privilege reviewer | Weekly |
| Post-review | Statistical validation sample of non-responsive set (see Section 6.3) | Supervising attorney | Before each production |
| Pre-production | Verify redactions remove underlying text (not just overlay) | E-discovery manager | Each production |
| Pre-production | Verify Bates numbering is sequential and complete | E-discovery manager | Each production |
| Pre-production | Confirm production format matches agreed specifications | E-discovery manager | Each production |

### 9.2 Reviewer Accuracy Thresholds

- **Target agreement rate**: 85% or higher between QC reviewer and
  original coder
- **Overturn threshold**: If any reviewer's overturn rate exceeds 20%
  in a QC sample, that reviewer shall be:
  1. Retrained on the protocol
  2. Required to re-review all documents coded since the last
     passing QC check
  3. Subject to increased QC sampling (25%) going forward
- **Removal threshold**: If overturn rate exceeds 20% after retraining,
  reviewer shall be removed from the project

### 9.3 Escalation Protocol

| From | To | Trigger |
|---|---|---|
| Reviewer | Review manager | Ambiguous responsiveness, unfamiliar document type, foreign-language document, Bloomberg/Slack context unclear |
| Review manager | Senior attorney | Privilege question, hot document, coding guidance affecting full review team, new issue category needed |
| Senior attorney | Supervising partner | Documents suggesting undisclosed issues, crime-fraud concerns, potential spoliation, off-channel communications |
| Any level | E-discovery manager | Technical issues (processing errors, missing families, broken attachments, rendering failures) |

---

## 10. Production

### 10.1 Production Format

| Specification | Agreed Standard |
|---|---|
| **Image format** | Single-page TIFF, Group IV compression, 300 DPI |
| **Native production** | Spreadsheets (.xlsx), presentations (.pptx), audio/video produced in native format with Bates-stamped placeholder slip sheet |
| **Text** | Extracted text for native files; OCR for imaged documents |
| **Metadata** | Load file (Concordance DAT) with fields: Custodian, Date Sent, Date Created, From, To, CC, BCC, Subject, File Name, File Extension, File Path, MD5 Hash, Confidentiality Designation |
| **Bates numbering** | [PREFIX]-00000001 format (8-digit sequential) |
| **Redactions** | Burned-in on TIFF; redaction reasons noted (e.g., "PRIVILEGED — AC," "PERSONAL INFORMATION") |
| **Color** | Black-and-white default; color TIFF for documents where color is material (charts, graphs, highlighted documents) |

### 10.2 Production Checklist

**Pre-Production:**
- [ ] All responsive, non-privileged documents identified
- [ ] Privilege review complete for this production tranche
- [ ] Privilege log entries prepared and reviewed by supervising attorney
- [ ] Confidentiality designations applied
- [ ] Redactions verified (text removed, not just overlaid)
- [ ] Bates numbering applied and verified (sequential, no gaps)
- [ ] Hash values generated
- [ ] QC review complete and documented
- [ ] Production format verified against specifications

**Transmittal:**
- [ ] Cover letter prepared:
  - Bates range (beginning and ending)
  - Document count
  - Custodian(s) included in this production
  - Any reservations, limitations, or scope qualifications
  - Reference to applicable confidentiality provisions
- [ ] Authentication declaration prepared (28 U.S.C. § 1746) if
      required by SEC Staff
- [ ] Production transmitted via secure FTP or as directed by SEC Staff
- [ ] Transmittal record retained

**Post-Production:**
- [ ] Production copy retained in matter file
- [ ] Bates log updated (cumulative across all productions)
- [ ] SEC Staff confirmation of receipt obtained
- [ ] Case team notified of production contents
- [ ] Updated privilege log provided to SEC Staff

### 10.3 Rolling Production Schedule

| Production | Target Date | Scope |
|---|---|---|
| Production 1 | [Date] | Priority custodians 1-3, highest-relevance TAR batch |
| Production 2 | [Date + 2 weeks] | Priority custodians 4-6 |
| Production 3 | [Date + 4 weeks] | Secondary custodians 7-9 |
| Production 4 | [Date + 6 weeks] | Secondary custodians 10-12, remaining documents |
| Final / Supplemental | [Date + 8 weeks] | Gap fills, late-collected sources, supplemental productions |

### 10.4 Clawback

If privileged documents are inadvertently produced to SEC Staff:
1. Immediately notify SEC Staff and request return or destruction
2. Document the clawback request in writing, identifying the
   document(s) by Bates number and the privilege basis
3. Assess the scope of any potential waiver
4. If parallel litigation is pending in S.D.N.Y., invoke Rule 502(d)
   order protections

---

## 11. Dispute Resolution

- Before raising any dispute regarding the scope or application of
  this protocol, the parties shall meet and confer in good faith
- All meet-and-confer communications shall be documented; phone
  calls followed by confirming email
- Either party may propose modifications to this protocol as
  circumstances change; modifications require written agreement
- Unresolved disputes shall be raised with the Court (if parallel
  litigation is pending) via letter motion or discovery conference

---

## 12. Proportionality

All decisions under this protocol shall be assessed through the lens
of proportionality under FRCP Rule 26(b)(1), considering:

1. The importance of the issues at stake in the investigation
2. The burden and expense of the proposed discovery relative to
   the issues
3. The Company's resources
4. The importance of the requested discovery in resolving the
   investigation
5. Whether the burden or expense outweighs the likely benefit

The SEC's broad investigative authority does not eliminate
proportionality as a consideration. The Company reserves the right
to raise proportionality objections to requests that impose
disproportionate burden.

Reference: Sedona Commentary on Proportionality (2017); 2015 FRCP
Amendments Advisory Committee Notes

---

## Sources

This protocol is grounded in the following publicly available frameworks:

| Source | Citation |
|---|---|
| EDRM Model | edrm.net — Review Guide, TAR Guidelines (2019) |
| Sedona Conference | Principles 3rd Ed. (2018); Search & Retrieval Commentary; Achieving Quality Commentary (2013); TAR Case Law Primer 2nd Ed. (2023); Negotiating Search Protocols Nutshell |
| S.D.N.Y. Model ESI Plan | Judge Parker's Model Joint Electronic Discovery Submission |
| S.D.N.Y. Model 502(d) Order | Judge Parker's Model Rule 502(d) Order |
| Rio Tinto v. Vale | 306 F.R.D. 125 (S.D.N.Y. 2015) — TAR 2.0/CAL protocol |
| Da Silva Moore v. Publicis | 287 F.R.D. 182 (S.D.N.Y. 2012) — first TAR approval |
| Winfield v. City of New York | No. 15-cv-5236 (S.D.N.Y. 2017) — TAR validation sampling |
| Future Society/IEEE | Model Protocol for ESI (2023) — AI validation framework |
| DISCO | ESI Review Protocols for GenAI (2025) |
| EDRM | Streamlined Privilege Log Protocol (Draft 2020) |
| FRCP | Rules 26, 34, 37(e); FRE 502(d) |

---

*This protocol is a working draft. All bracketed fields require matter-specific input. Sections should be adapted based on the SEC Staff's specific requests, any negotiated agreements, and the supervising partner's direction.*
