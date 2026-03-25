# Examples

Real-world prompts and what to expect from each mode of the Legal Skill.

---

## 1. Drafting an NDA

### Prompt
```
Draft a mutual NDA between:

First Party: ABC Technologies Pvt Ltd, CIN U72200KA2020PTC123456,
registered at 101 Tech Park, Whitefield, Bangalore 560066, PAN AABCA1234B,
GST 29AABCA1234B1Z5, represented by Priya Nair, Director,
authorised by Board Resolution dated 15-Jan-2026.

Second Party: Vikram Joshi, S/o Ramesh Joshi, aged 32,
residing at 15 Shanti Nagar, Pune 411001, Aadhaar 9876 5432 1098, PAN BCDEJ5678K.

Purpose: Exploring a potential technology licensing deal.
Duration: 2 years. Jurisdiction: Courts at Bangalore.
Arbitration: Yes, sole arbitrator, seat Bangalore.
Place of execution: Bangalore. Date: 25th March 2026.
```

### What You Get
- A complete `.docx` NDA with:
  - Full party description blocks (company format + individual format)
  - WHEREAS recitals explaining the licensing exploration
  - Definition of Confidential Information with standard exclusions
  - Mutual obligations for both parties
  - 2-year confidentiality period
  - Return/destruction of materials clause
  - Arbitration clause (Arbitration and Conciliation Act, 1996)
  - Governing law (Courts at Bangalore, Karnataka)
  - Stamp duty note
  - Execution block with witness provisions

---

## 2. Formatting a Rough Draft

### Prompt
```
Clean up this rough agreement into proper Indian legal format:

Agreement between Ravi (owner, has a shop in Delhi) and Meena (supplier from Mumbai).
Ravi will buy 500 units of handmade candles monthly at Rs 50 each.
Payment within 30 days of delivery. Contract for 1 year starting April 2026.
If quality is bad Ravi can reject. Delivery at Ravi's shop.
Both parties from Delhi and Mumbai respectively.
```

### What You Get
- A properly structured `.docx` Supply Agreement with:
  - Claude will ask for missing KYC details (Aadhaar, PAN, full addresses)
  - Professional party description blocks
  - Scope of supply clause with quantity and pricing
  - Payment terms (Net 30, ₹25,000/- per month)
  - Quality standards and rejection procedure
  - Delivery terms (at Buyer's premises)
  - 1-year term with commencement date
  - All standard boilerplate clauses added
  - GST and TDS notes

---

## 3. Reviewing an Existing Contract

### Prompt
```
Review this employment agreement for a software developer joining our
Bangalore startup. Flag anything missing or weak:

[paste existing agreement text]
```

### What You Get
A detailed review flagging items like:
- Missing statutory benefits (PF, ESIC, Gratuity references)
- Non-compete clause that may be unenforceable post-employment (Section 27, Indian Contract Act)
- Missing Shops & Establishments Act reference for Karnataka
- Absent or weak IP assignment clause
- No mention of probation period or confirmation process
- Missing background verification consent
- Suggested clause text for each gap

---

## 4. Legal Research

### Prompt
```
What are the legal requirements for a foreign company to set up
a wholly-owned subsidiary in India? Cover FDI rules, incorporation
process, and ongoing compliance.
```

### What You Get
```markdown
# Legal Research: Foreign Company — WOS Setup in India

## Applicable Law
- Companies Act, 2013 (Sections 2(42), 379-393)
- FEMA, 1999 (Section 6)
- FDI Policy (DPIIT Consolidated FDI Policy, 2020)
- Companies (Registration of Foreign Companies) Rules, 2014

## Analysis
[Detailed analysis covering:]
- Automatic route vs. Government approval route
- Sector-specific FDI caps and conditions
- Incorporation process (name reservation, MOA/AOA, CIN issuance)
- RBI reporting (FC-GPR within 30 days of allotment)
- Pricing guidelines (DCF valuation for unlisted companies)

## Key Compliance Post-Incorporation
- [ ] File FC-GPR with RBI (within 30 days)
- [ ] File Annual Return on FLA with RBI (by July 15 annually)
- [ ] Downstream investment compliance (if applicable)
- [ ] Transfer pricing documentation (Section 92D)
- [ ] Annual MCA filings (AOC-4, MGT-7)

## Caveats & Disclaimer
[Standard disclaimer]
```

---

## 5. Compliance Check

### Prompt
```
I run a 2-year-old Private Limited SaaS company in Bangalore with 45 employees,
annual revenue ~₹5 crore, and we recently started collecting user data including
email, phone, and payment info. We have 3 foreign angel investors.
Check our compliance status.
```

### What You Get
```markdown
# Compliance Check Report

## Summary
| Area | Status | Risk Level |
|---|---|---|
| MCA Filings | Needs verification | Medium |
| Income Tax | Needs verification | Medium |
| GST | Likely applicable (>₹20L threshold) | High |
| Labour (PF/ESIC) | Mandatory (45 employees) | High |
| DPDPA / Data Privacy | Action needed (collecting personal data) | High |
| FEMA / FDI | Reporting required (foreign investors) | High |
| POSH Act | Mandatory (>10 employees) | Medium |
| Startup Benefits | DPIIT registration recommended | Low |

## Detailed Findings
[Per-area analysis with specific action items]

## Priority Actions
1. [HIGH] Verify FC-GPR filed with RBI for foreign investment
2. [HIGH] DPDPA compliance — implement consent mechanism, privacy policy
3. [HIGH] PF & ESIC registration and monthly contributions
4. [MEDIUM] Constitute Internal Complaints Committee (POSH Act)
5. [MEDIUM] Professional Tax registration in Karnataka
...

## Compliance Calendar
| Date | Filing | Authority | Form |
|---|---|---|---|
| 30 Apr | TDS Return (Q4) | IT Dept | 26Q |
| 30 Apr | GST Annual Return | GST Portal | GSTR-9 |
| 15 Jul | FLA Return | RBI | Online |
| 30 Sep | AOC-4 | MCA | MCA Portal |
| 28 Nov | MGT-7A | MCA | MCA Portal |
```

---

## Tips for Best Results

1. **Be specific** — the more details you provide upfront, the better the output
2. **Mention party types** — tell Claude if parties are individuals, companies, LLPs, NRIs, etc.
3. **State your jurisdiction** — different Indian states have different stamp duty, labour laws, and registrations
4. **Specify the mode** — use keywords like "draft", "format", "review", "research", or "compliance check"
5. **Provide KYC upfront** — for drafting mode, providing all party details in the first message avoids multiple rounds of questions
