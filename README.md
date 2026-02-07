# AI Workflows

Reusable templates and context files for AI-assisted project documentation.

---

## ai.context.newProjectStartDocumentation_V1.md

A template context file designed for use with Claude Code (or similar AI assistants) when starting documentation on a new engineering project. Drop it into a project folder as `.ai-context.md`, fill in the bracketed placeholders, and the AI assistant picks up your preferences, portfolio structure, and documentation standards from the start.

### What it provides:
- **Project scaffolding** -- objectives, status tracking, file structure conventions
- **Portfolio standards** -- consistent README format across projects (problem, design, visuals, results, skills)
- **Writing guidelines** -- tone, style, and a completion checklist
- **Working instructions** -- auto-update behavior, file referencing conventions, git workflow reminders
- **Profile README integration** -- reminder and format for updating the GitHub profile landing page

### Usage
1. Copy the template into your new project folder
2. Rename to `.ai-context.md`
3. Fill in `[bracketed placeholders]` with project-specific details
4. Add `.ai-context.md` to `.gitignore`
5. Start a Claude Code session -- it will use the context to guide documentation work
