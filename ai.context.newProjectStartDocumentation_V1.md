# AI Context Document for [PROJECT NAME]

**Last Updated:** [DATE]
**Auto-Update Instruction:** Claude Code should automatically update this document throughout conversations as new information, decisions, or project changes occur.

---

## Project Overview

**Project Name:** [PROJECT NAME]
**Project Type:** [e.g., Academic research, DIY maker project, Software tool, Embedded system, etc.]
**Intended Audience:** Public (GitHub documentation)
**Documentation Style:** [e.g., Between academic paper and DIY blog]

### Primary Objectives
1. [What problem does this project solve?]
2. [What are the key design constraints?]
3. [What deliverables does it produce?]
4. [What is the intended outcome for the end user/reader?]

### Documentation Motivation
**Purpose:** Build professional portfolio for job search and personal branding
**Target Audiences:**
- Potential employers and recruiters
- LinkedIn network and professional contacts
- Technical community (GitHub, forums)

**Quality Standards:**
- Demonstrates technical competency across relevant domains
  - [List applicable skill areas, e.g.:]
  - Research methodology
  - Mechanical/electrical/software engineering
  - Data analysis
  - Technical communication
- Showcases problem-solving approach and engineering judgment
- Professional presentation suitable for sharing on LinkedIn
- Complete enough to stand alone as a portfolio piece

### Portfolio Structure
**GitHub Strategy:** Separate repos per project + profile README as landing page
- Profile README: https://github.com/sethemond/sethemond
- Each project gets its own GitHub repo with self-contained documentation

**Per-Project Documentation: Single README.md**
- Problem statement (what were you trying to achieve?)
- Design approach (constraints, trade-offs, decisions)
- Key visuals (CAD renderings, photos, diagrams)
- Results (what worked, what you learned, what you'd change)
- Skills Demonstrated section
- Technical depth included inline as needed (no separate technical doc)

**Target Length:** ~2-3 pages equivalent
**Key Elements:** Images are critical -- CAD renderings, build photos, diagrams, results

### Project Status
- **[Phase 1]:** [Not started / In progress / Complete]
- **[Phase 2]:** [Not started / In progress / Complete]
- **Documentation:** [Not started / In progress / Final Draft]

---

## Project Structure

```
Root/
├── README.md                          # Portfolio documentation (single file)
├── .ai-context.md                     # This file - AI assistant context
├── .gitignore                         # Excludes .ai-context.md from repo
├── Images/                            # Photos, renderings, diagrams
│   └── [use_underscores_no_spaces.jpg]
├── [Source_Code_Directory]/            # Use underscores, descriptive name
├── [Design_Files_Directory]/          # CAD, schematics, etc.
└── [Additional files as needed]
```

**File/folder naming conventions:**
- Use underscores instead of spaces in all file and folder names
- Keep image names descriptive and consistent
- Group related files into clearly named subdirectories

---

## Key Technical Information

[Populate this section as the project is discussed. Include:]

### [Domain Area 1, e.g., Hardware / Mechanical / Electrical]
- Key specs, components, design parameters
- Design decisions and rationale

### [Domain Area 2, e.g., Software / Firmware / Data]
- Architecture, tools, languages
- Key algorithms or approaches

### [Domain Area 3, e.g., Testing / Results]
- Methodology
- Key findings or performance metrics

---

## Documentation Philosophy

### Writing Style Guidelines
- No emojis unless explicitly requested
- Professional tone that demonstrates maturity and expertise
- Show design iterations and decision-making process (failures are valuable)
- Be transparent about limitations and unknowns
- Portfolio-focused: highlight skills and competencies naturally within narrative
- Completeness: no "TBD" or placeholder sections in final version
- Include scientific/technical references where applicable

### Documentation Checklist
- [ ] README.md drafted with all sections populated
- [ ] All images added with descriptive names (underscores, no spaces)
- [ ] All image references and links verified
- [ ] Grammar and tone review completed
- [ ] Skills Demonstrated section reflects actual project work
- [ ] .gitignore includes .ai-context.md
- [ ] Profile README (sethemond/sethemond) updated with project link and description
- [ ] Final commit and push to GitHub

---

## Working Preferences

### Claude Code Instructions
- **Auto-update this context file** as new information emerges
- Reference files using markdown link syntax: `[file.md](path/file.md)`
- Reference line numbers: `[file.md:42](path/file.md#L42)`
- Verify cross-references and image paths exist
- Make direct edits to files (don't just suggest changes)
- Use git integration when appropriate
- No emojis without explicit request

### Profile README Update
When documentation is finalized, add an entry to the portfolio README at:
`https://github.com/sethemond/sethemond`

Format:
```markdown
### [Project Title](https://github.com/sethemond/[REPO-NAME])

[1-2 sentence problem-solution description.]
```

---

## Recent Decisions & Changes

### [DATE] - Project Initiated
- Created AI context document from template
- [Initial observations about project scope, files, status]

---

## External References

[Add relevant papers, prior art, product links, datasheets as the project develops]

---

## Notes & Observations

[Running notes -- things to remember, open questions, discoveries during documentation]
