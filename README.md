# ESI Protocol Generator

AI skill that generates defensible, matter-specific ESI discovery protocols for litigation and investigations.

Built entirely from public sources — no client-confidential material. Designed for use with [Claude Code](https://claude.com/claude-code) and compatible AI coding assistants.

## What It Does

`/esi-protocol` generates a complete ESI discovery protocol tailored to your matter type, document volume, court, and review technology. The protocol covers:

1. **Scope and Definitions** — custodians, data sources, temporal boundaries
2. **Preservation** — legal holds, ephemeral messaging, cloud/SaaS data
3. **Collection** — forensic methodology, chain of custody
4. **Processing** — de-duplication, de-NISTing, email threading, search terms
5. **Review Workflow** — review levels, coding schema, training, batching
6. **Technology-Assisted Review (TAR)** — TAR 1.0 vs. 2.0/CAL, validation metrics, defensibility
7. **GenAI-Assisted Review** — disclosure obligations, sample protocol language, risk considerations
8. **Privilege Log** — format, efficiencies, categorical logging
9. **Quality Control** — reviewer accuracy, sampling, escalation
10. **Production** — format specifications, checklists, rolling productions, clawback
11. **Dispute Resolution** — meet-and-confer, protocol modification
12. **Proportionality** — FRCP Rule 26(b)(1) factors

## Public Sources

This skill synthesizes the following publicly available frameworks:

- [EDRM Model](https://edrm.net/resources/frameworks-and-standards/edrm-model/) (Review Guide, [TAR Guidelines 2019](https://edrm.net/wp-content/uploads/2019/02/TAR-Guidelines-Final.pdf))
- [Sedona Conference](https://www.thesedonaconference.org/publications): Principles 3rd Ed., Search & Retrieval Commentary, Achieving Quality Commentary, TAR Case Law Primer 2nd Ed., Negotiating Search Protocols
- Federal model ESI orders: [N.D. Cal.](https://cand.uscourts.gov/rules-forms-fees/northern-district-guidelines/e-discovery-esi-guidelines-model-stipulated-orders/), [S.D.N.Y.](https://nysd.uscourts.gov/model-esi-plan-and-proposed-order), [D. Del.](https://www.ded.uscourts.gov/default-standard-discovery), [W.D. Wash.](https://www.wawd.uscourts.gov/sites/wawd/files/ModelESIAgreement.pdf), [D. Md.](https://www.mdd.uscourts.gov/sites/mdd/files/ESIProtocol.pdf), [DOJ/JETWG](https://www.uscourts.gov/sites/default/files/finalesiprotocolbookmarked.pdf)
- Court-approved TAR protocols: [Rio Tinto v. Vale](https://law.justia.com/cases/federal/district-courts/new-york/nysdce/1:2014cv03042/426347/301/) (S.D.N.Y. 2015), [Da Silva Moore v. Publicis](https://law.justia.com/cases/federal/district-courts/new-york/nysdce/1:2011cv01279/375665/96/) (S.D.N.Y. 2012)
- [Future Society/IEEE Model Protocol for ESI](https://thefuturesociety.org/model-protocol-for-electronically-stored-information-esi/) (2023) — AI validation framework
- [DISCO: ESI Review Protocols for GenAI](https://csdisco.com/blog/esi-review-protocols-genai) (2025)
- [DEED Review Protocol Template v1.0](https://digital-evidence.ca/model-precedents/) (Canada)
- [EDRM Privilege Log Protocol](https://edrm.net/wp-content/uploads/2020/11/EDRM_Privilege-Log-Protocol_Draft-as-of-11_30_20.pdf) (Draft 2020)

## Installation

### Claude Code (personal skill)
```bash
cp skills/esi-protocol/SKILL.md ~/.claude/skills/esi-protocol.md
```

### As a plugin skill
```bash
cp -r skills/esi-protocol/ /path/to/your-plugin/skills/
cp commands/esi-protocol.md /path/to/your-plugin/commands/
```

## Usage

```
/esi-protocol
/esi-protocol commercial litigation
/esi-protocol SEC investigation
/esi-protocol employment class action 500k docs
```

## Who This Is For

- eDiscovery attorneys and managers drafting ESI protocols
- Litigation associates tasked with the first draft of an ESI protocol for a meet-and-confer
- In-house legal teams negotiating ESI protocols with outside counsel
- Legal operations professionals standardizing discovery workflows
- Anyone who has stared at a blank page wondering what sections an ESI protocol needs

## Contributing

If you have suggestions for additional public-source frameworks to incorporate, or if a court publishes a new model ESI order, open an issue or PR.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) — use it, adapt it, share it. Attribution required. No commercial use. Derivatives must use the same license.

## Author

Built by [Veronica L.](https://www.linkedin.com/in/veronicalegalengineer/) — Legal Engineer, eDiscovery & Investigations, AmLaw 100.
