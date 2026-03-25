# Contributing to Legal Skill

Thank you for your interest in improving the Legal Skill. This guide covers how to contribute.

## How the Skill is Structured

```
legal-skill/
├── legal-agreement.skill    # ZIP archive containing the skill definition
│   └── legal-agreement/
│       └── SKILL.md          # Core skill prompt and instructions
├── README.md                 # Project overview and quick-start
├── docs/
│   ├── usage-guide.md        # Detailed usage instructions
│   ├── examples.md           # Example prompts and expected outputs
│   └── CONTRIBUTING.md       # This file
└── .claude/
    └── settings.local.json   # Local Claude Code settings
```

The core skill logic lives in `SKILL.md` inside the `.skill` ZIP archive. To edit it:

```bash
# Extract
unzip legal-agreement.skill -d extracted/

# Edit
# Make your changes to extracted/legal-agreement/SKILL.md

# Repackage
cd extracted && zip -r ../legal-agreement.skill legal-agreement/
```

## What You Can Contribute

### Add New Agreement Types
The skill currently covers NDAs, service contracts, employment agreements, loan agreements, and more. To add a new type:

1. Add a new checklist section under **STEP 5: Clause Checklist** in `SKILL.md`
2. Include all mandatory and optional clauses specific to that agreement type
3. Reference the applicable Indian statute(s)
4. Add a usage example in `docs/examples.md`

### Expand Legal Research Coverage
To add coverage for a new legal domain:

1. Add the domain to the **Key Statutes** table in Mode B of `SKILL.md`
2. Include primary and secondary statutes
3. Add example research queries in `docs/examples.md`

### Add Compliance Frameworks
To add compliance checks for a new regulation or sector:

1. Add a new subsection under **STEP 2: Compliance Framework** in Mode C of `SKILL.md`
2. Include specific checklist items with statute references
3. Note filing deadlines and penalties
4. Add an example compliance check in `docs/examples.md`

### Fix Legal Inaccuracies
If you spot an incorrect statute reference, outdated section number, or wrong legal convention:

1. Open an issue describing the inaccuracy with the correct information
2. Reference the authoritative source (bare Act, gazette notification, or Supreme Court judgment)
3. Submit a PR with the fix

### Improve Formatting Templates
To improve the docx output formatting:

1. Modify the formatting rules in **STEP 4** of `SKILL.md`
2. Ensure changes follow Indian legal document conventions
3. Test with the docx skill to verify output

## Guidelines

### Legal Accuracy
- Always reference the specific statute, section, and year
- Use the latest amendments — check for recent Finance Acts, notification amendments
- Distinguish between Central and State laws where applicable
- Note if a provision has been superseded or repealed

### Indian Legal Conventions
- Use "shall" for obligations, "may" for permissions
- Use "Clause" for internal cross-references (not "Section")
- Amounts in figures AND words with ₹ symbol
- Dates written in full (e.g., "25th day of March, 2026")
- Full statute name + year on first mention

### Code Quality
- Keep the SKILL.md well-structured with clear step numbering
- Use markdown tables for reference data
- Use code blocks for templates and examples
- Maintain consistent formatting throughout

## Submitting Changes

1. Fork this repository
2. Create a feature branch (`git checkout -b add-rent-agreement-type`)
3. Make your changes
4. Test the skill with Claude Code to verify it works correctly
5. Submit a pull request with:
   - Description of what was added/changed
   - Legal basis (statute reference) for any new legal content
   - Example prompt demonstrating the change

## Reporting Issues

Open a GitHub issue for:
- Legal inaccuracies (incorrect statute references, outdated provisions)
- Missing agreement types that should be supported
- Formatting issues in docx output
- Compliance gaps (missing regulatory areas)
- Documentation improvements

Include:
- What is incorrect or missing
- The correct information with authoritative source
- Steps to reproduce (for formatting/output issues)

## Disclaimer

Contributors should note that this skill generates output for informational purposes only. All legal content should be as accurate as possible but is not a substitute for professional legal advice. When in doubt about a legal provision, err on the side of recommending professional consultation.
