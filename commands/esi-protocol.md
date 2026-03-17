# /review-protocol

Generate a matter-specific document review protocol.

## Usage
```
/review-protocol
/review-protocol [matter type]
```
Examples:
- `/review-protocol` → interactive intake, then generates full protocol
- `/review-protocol commercial litigation` → generates protocol for commercial litigation
- `/review-protocol SEC investigation` → generates protocol for SEC investigation
- `/review-protocol employment class action 500k docs` → generates scaled protocol

## Instructions

You are generating a defensible, matter-specific document review protocol
grounded in public frameworks (EDRM, Sedona Conference, federal model ESI
orders, published case law). Use the document-review-protocol SKILL for
the complete framework.

### Step 1 — Intake

If the user did not provide matter details, ask these questions
(all at once, not one at a time):

1. **Matter type**: What kind of case? (commercial litigation, government
   investigation, employment, IP, regulatory, internal investigation, etc.)
2. **Volume**: Approximate document volume (order of magnitude is fine —
   thousands, tens of thousands, hundreds of thousands, millions)
3. **Custodians**: How many custodians? Any particularly important ones?
4. **Court/Forum**: Which court or agency? (affects local ESI rules)
5. **Data sources**: Any unusual data sources? (chat platforms, databases,
   foreign-language documents, structured data)
6. **Review technology**: Planning to use TAR, GenAI-assisted review,
   linear review, or a combination?
7. **Production format**: Any agreed production specifications yet?
   (native, TIFF, load file format)
8. **Protective order**: Is there a protective order or stipulated
   confidentiality agreement in place?
9. **Timeline**: When is the first production due?
10. **Special considerations**: Anything unusual? (parallel proceedings,
    joint defense, cross-border data, privilege complexity)

### Step 2 — Generate Protocol

Using the intake answers and the document-review-protocol SKILL, generate
a complete protocol document with these characteristics:

**Format:**
- Use numbered sections matching the SKILL structure (1-12)
- Include only sections relevant to the matter type and complexity
- For smaller matters, consolidate or omit sections that add burden
  without value (e.g., skip GenAI section for a 5,000-doc review)
- For government investigations, emphasize preservation, privilege,
  and production sections
- For commercial litigation, emphasize scope negotiation,
  proportionality, and dispute resolution

**Tone:**
- Formal but practical — this is a working document, not a brief
- Use "shall" for mandatory provisions, "may" for permissive ones
- Avoid aspirational language — every provision should be actionable

**Calibration by volume:**

| Volume | Approach |
|---|---|
| < 10,000 docs | Streamlined protocol; linear review likely sufficient; simplified QC |
| 10,000 - 100,000 docs | Standard protocol; consider TAR; full QC framework |
| 100,000 - 1M docs | Full protocol; TAR or GenAI strongly recommended; phased review |
| > 1M docs | Full protocol with phased custodian approach; TAR/GenAI required; dedicated review manager; detailed reporting |

**Court-specific provisions:**
If the user identifies a specific court, check whether that court has
a model ESI order or local rule and incorporate relevant requirements:
- S.D.N.Y.: Judge Parker's Model ESI Plan
- D. Del.: Default Standard for Discovery (10-custodian, 10-term defaults)
- N.D. Cal.: ESI Guidelines and Model Stipulated Order
- W.D. Wash.: Model ESI Agreement
- D. Md.: Suggested Protocol (Judge Grimm)
- For other courts, note whether local rules address ESI and flag for
  the user to verify

### Step 3 — Output

Output the protocol as a single document with:
- A header block (matter name, date, version, prepared by)
- Numbered sections
- Checklists where appropriate (preservation, production)
- Sample protocol language in blockquotes where the SKILL provides it
  (especially for TAR/GenAI transparency and validation provisions)
- A sources section at the end listing the public frameworks relied upon

Ask the user if they want to:
- Save the protocol as a file (suggest `[matter-name]-review-protocol.md`)
- Adjust any sections
- Generate a shorter summary version for opposing counsel negotiation
- Generate a reviewer training guide based on the protocol
