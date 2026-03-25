# Legal Skill for Claude Code

A comprehensive Claude Code skill for Indian legal work — draft contracts, research law, and check compliance, all from your terminal.

## What It Does

This skill adds five powerful legal capabilities to Claude Code, all tailored to **Indian law**:

| Mode | Description | Output |
|---|---|---|
| **Draft from Scratch** | Provide parties, purpose, and terms — get a complete legal agreement | `.docx` file |
| **Format & Clean Up** | Paste a rough or messy draft — get it restructured to Indian legal standards | `.docx` file |
| **Review & Flag** | Submit an existing draft — get missing/weak clauses identified and annotated | `.docx` file |
| **Legal Research** | Ask about any Indian law topic — get structured analysis with statute and case law references | Markdown |
| **Compliance Check** | Describe your business or submit a document — get a regulatory compliance audit | Markdown |

## Supported Agreement Types

- Non-Disclosure Agreements (NDAs) / Confidentiality Agreements
- Service & Consulting Contracts
- Employment Agreements
- Freelance / Independent Contractor Agreements
- Vendor / Supply Agreements
- Partnership Agreements
- Licensing Agreements
- Loan Agreements
- Any other agreement governed by the Indian Contract Act, 1872

## Supported Party Types

- Indian Resident Individuals (Aadhaar + PAN)
- Non-Resident Indians / NRIs (Passport + PAN + FEMA compliance)
- Private Limited & Public Limited Companies (CIN + PAN + GST)
- LLPs, Partnership Firms, Proprietorships, Trusts, Societies, HUFs

## Legal Research Coverage

Research across all major Indian legal domains:

- Contract Law — Indian Contract Act, Specific Relief Act, Sale of Goods Act
- Corporate Law — Companies Act, SEBI Act, Competition Act
- Labour & Employment — New Labour Codes, Shops & Establishments Acts
- Taxation — Income-tax Act, GST Acts, Finance Acts
- Data Privacy — DPDPA 2023, IT Act 2000, SPDI Rules
- Intellectual Property — Patents, Copyright, Trademarks, Designs
- Property Law — Transfer of Property Act, Registration Act, RERA
- Banking & Finance — RBI Act, FEMA, NI Act, SARFAESI, IBC
- Consumer Protection — Consumer Protection Act, 2019
- Environmental Law — EPA, Air Act, Water Act, NGT Act
- Arbitration — Arbitration and Conciliation Act, 1996

## Compliance Check Areas

- Corporate & entity filings (MCA, ROC)
- Tax compliance (Income Tax, GST, TDS/TCS)
- Labour & employment (PF, ESIC, POSH, minimum wages)
- Data privacy (DPDPA, IT Act, SPDI Rules)
- FEMA & cross-border (FDI, ODI, ECB, LRS)
- Sector-specific (Startups, E-commerce, Fintech/NBFC, Healthcare, Real Estate)

## Installation

### Option 1: Install from `.skill` file

```bash
# Clone this repository
git clone https://github.com/Brandsmith-Worldwide/legal-skill.git

# The .skill file is ready to use with Claude Code
# Place it in your project or reference it in your Claude Code configuration
```

### Option 2: Use the SKILL.md directly

The skill definition lives inside `legal-agreement.skill` (a ZIP archive containing `legal-agreement/SKILL.md`). You can extract and inspect it:

```bash
unzip legal-agreement.skill -d extracted/
cat extracted/legal-agreement/SKILL.md
```

## Usage Examples

### Draft a Contract

```
> Draft an NDA between my company ABC Pvt Ltd and a freelance consultant
> Create a service agreement for web development work, jurisdiction Bangalore
> Write an employment agreement for a senior developer joining our LLP
```

### Format an Existing Draft

```
> Clean up this rough agreement I drafted [paste text]
> Format this contract to proper Indian legal standards [attach file]
```

### Review a Contract

```
> Review this NDA for missing clauses
> Check if this employment agreement covers all statutory requirements
> Flag any weak or missing provisions in this service contract
```

### Legal Research

```
> What does Section 27 of the Indian Contract Act say about non-compete?
> Explain the DPDPA 2023 obligations for a SaaS startup
> What are the FDI rules for e-commerce marketplace model?
> Is a non-stamped agreement valid in court?
```

### Compliance Check

```
> Check if my Private Limited company is compliant with all MCA filings
> What labour law compliances does a 50-employee IT company in Karnataka need?
> Is our privacy policy DPDPA compliant?
> What are the FEMA compliances for receiving foreign investment?
```

## Document Output Standards

All agreement documents follow Indian legal formatting:

- **Paper**: ISO A4 with 1.25" binding margin
- **Font**: Times New Roman throughout
- **Format**: Proper Indian legal structure (Preamble, Recitals, NOW THEREFORE, numbered clauses, Schedules, Execution Block)
- **KYC**: Full party identification blocks with Aadhaar/PAN/CIN/Passport as applicable
- **Amounts**: Always in figures AND words (e.g., "₹50,000/- (Rupees Fifty Thousand Only)")
- **Dates**: Written out fully (e.g., "this 25th day of March, 2026")
- **Boilerplate**: Governing law, arbitration, force majeure, severability, stamp duty note, and more

## Disclaimer

This skill generates output for **informational and reference purposes only**. It does not constitute legal advice. Laws, regulations, and their interpretations are subject to change. Always consult a qualified legal practitioner, Chartered Accountant, or Company Secretary before relying on or acting upon any information provided by this skill.

## Contributing

See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) for guidelines on contributing to this skill.

## License

MIT
