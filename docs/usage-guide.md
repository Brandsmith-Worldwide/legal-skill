# Usage Guide

Detailed guide for using the Legal Skill with Claude Code.

## Prerequisites

- [Claude Code CLI](https://claude.ai/claude-code) installed and configured
- The `legal-agreement.skill` file from this repository

## How the Skill Works

The skill operates in **five modes**, automatically detected based on your prompt:

### Mode 1: Draft from Scratch

Claude will ask you for:
1. **Party details** — names, entity types, KYC information (Aadhaar/PAN/CIN)
2. **Agreement terms** — type, purpose, commercial terms, jurisdiction
3. **Preferences** — arbitration clause, confidentiality period, specific clauses

It then generates a complete `.docx` agreement file following Indian legal format.

**Tips for best results:**
- Provide as much detail upfront as possible — the more you give, the fewer follow-up questions
- Specify the agreement type explicitly (NDA, service agreement, employment agreement, etc.)
- Mention the city of execution and governing jurisdiction
- State whether arbitration is preferred over court litigation

### Mode 2: Format & Clean Up

Provide a rough draft (paste text or reference a file) and Claude will:
- Restructure to proper Indian legal format (Preamble → Recitals → Clauses → Execution)
- Add missing standard clauses (governing law, severability, force majeure, etc.)
- Fix formatting to A4 / Times New Roman / proper numbering
- Add proper party description blocks with KYC fields
- Output a professionally formatted `.docx`

### Mode 3: Review & Flag

Submit an existing agreement and Claude will:
- Check against the clause checklist for the specific agreement type
- Flag missing mandatory clauses
- Identify weak or ambiguous language
- Note non-compliance with Indian legal conventions
- Suggest improvements with specific clause text
- Check stamp duty and execution requirements

### Mode 4: Legal Research

Ask any question about Indian law and get:
- **Applicable statutes** with specific section references
- **Key definitions** from relevant Acts
- **Subordinate legislation** (Rules, Notifications, Circulars)
- **Landmark case law** with proper citations
- **Practical implications** in plain language
- **Compliance checklists** where relevant

**Example queries:**
```
What are the grounds for winding up a company under Companies Act 2013?
Explain Section 43A of IT Act — reasonable security practices
What are the TDS rates under Section 194J for professional services?
Can a partnership firm convert to an LLP? What's the process?
What are the penalties under DPDPA 2023 for data breaches?
```

### Mode 5: Compliance Check

Describe your entity and situation, and get:
- **Compliance matrix** with status for each applicable area
- **Detailed findings** per regulatory area
- **Gap analysis** with specific non-compliant items
- **Prioritised action items** (High / Medium / Low)
- **Compliance calendar** with filing deadlines
- **Penalty information** for non-compliance

**Example queries:**
```
I run a Private Limited company in Bangalore with 30 employees. What are my compliance obligations?
Check if this privacy policy meets DPDPA requirements
What FEMA filings are needed after receiving foreign investment?
What are the annual compliance requirements for an LLP?
```

## Party Types — What Details to Provide

### Indian Resident Individual
| Field | Format | Example |
|---|---|---|
| Full legal name | As per Aadhaar/PAN | Rajesh Kumar Sharma |
| Father's/Spouse's name | Required for Indian legal docs | S/o Mahesh Kumar Sharma |
| Age | Years | 35 years |
| Aadhaar | XXXX XXXX XXXX | 1234 5678 9012 |
| PAN | AAAAA9999A | ABCDE1234F |
| Address | Full with PIN | 42, MG Road, Bangalore, Karnataka - 560001 |

### NRI
| Field | Format |
|---|---|
| Full legal name | As per Passport |
| Passport No. | Country of issue noted |
| PAN | Via Form 49AA |
| Overseas address | Full current address |
| Indian address | For correspondence (or N/A) |

### Organisation
| Field | Format |
|---|---|
| Legal name | As per MCA/Registrar |
| Entity type | Pvt Ltd / LLP / Partnership / etc. |
| CIN/LLPIN/Reg No. | As applicable |
| PAN | Organisation PAN |
| GST No. | If registered |
| Registered address | As per MCA records |
| Authorised signatory | Name + Designation |
| Authority | Board Resolution date / LLP Agreement ref |

## Output Files

### Agreement Modes (1-3)
- Output: `.docx` file
- Paper size: A4 (210mm x 297mm)
- Font: Times New Roman throughout
- Margins: 1.25" left (binding), 1" top/right/bottom

### Research & Compliance Modes (4-5)
- Output: Structured markdown in chat
- Includes tables, checklists, and formatted references
- Can be exported or copied as needed

## Troubleshooting

**Q: The skill doesn't trigger — Claude gives a generic response**
A: Be explicit in your prompt. Use trigger words like "draft a contract", "legal agreement", "review this NDA", "legal research on [topic]", "check compliance for [entity]".

**Q: The .docx output has formatting issues**
A: Ensure the docx skill dependency (`/mnt/skills/public/docx/SKILL.md`) is available in your Claude Code environment.

**Q: Claude asks too many questions before drafting**
A: Provide all party details and agreement terms upfront in your first message. The more context you give, the fewer follow-ups needed.

**Q: I need a different jurisdiction (not India)**
A: This skill is specifically built for Indian law. For other jurisdictions, the legal formats, statutes, and conventions will differ significantly. Use this skill only for Indian law matters.
