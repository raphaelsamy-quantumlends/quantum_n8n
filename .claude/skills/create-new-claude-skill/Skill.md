---
name: create-new-claude-skill
description: Create Agent Skills for Claude Code following official Anthropic patterns. Use when creating skills, extending capabilities, or packaging workflows.
version: 2.0.0
---

# Create New Claude Skill

This skill helps you create well-structured Agent Skills that extend Claude's capabilities in Claude Code.

## When to Use This Skill

Trigger when user:
- Wants to create a new Claude skill
- Asks to extend Claude's capabilities
- Needs to package team workflows or expertise
- Mentions creating custom commands or capabilities
- Wants to share expertise across their team

## Core Concepts

**Agent Skills** are model-invoked capabilities that Claude autonomously decides to use based on:
- The user's request
- The skill's description field
- Context of the conversation

Unlike slash commands (user-invoked), skills are discovered and activated automatically by Claude.

## Skill Structure

### Basic Structure (Single File)
```
skill-name/
└── Skill.md
```

### Advanced Structure (Multi-File)
```
skill-name/
├── Skill.md (required)
├── reference.md (optional documentation)
├── examples.md (optional examples)
├── scripts/
│   └── helper.py (optional utilities)
└── templates/
    └── template.txt (optional templates)
```

## Creating a New Skill

### Step 1: Determine Skill Scope

Ask the user these questions if not clear:
1. **What capability should this skill provide?** (Be specific)
2. **When should Claude use this skill?** (What triggers it?)
3. **Is this for personal use or team sharing?**
   - Personal: Store in `~/.claude/skills/`
   - Team: Store in `.claude/skills/` (project directory)
4. **Does it need supporting files?** (scripts, templates, reference docs)
5. **Should it restrict tool access?** (read-only, specific operations only)

### Step 2: Create Skill Directory

**For personal skills:**
```bash
mkdir -p ~/.claude/skills/skill-name
```

**For project skills (team sharing):**
```bash
mkdir -p .claude/skills/skill-name
```

### Step 3: Write Skill.md

Create the Skill.md file with this structure:

```yaml
---
name: skill-name
description: Brief description of what this skill does and when to use it. Include trigger keywords and specific use cases.
---

# Skill Display Name

Brief overview of the skill's purpose.

## When to Use This Skill

Clear triggers for when Claude should activate this skill:
- User mentions [specific keywords]
- User wants to [specific action]
- User needs help with [specific task]

## Instructions

Step-by-step guidance for Claude:

1. First, do X
2. Then, do Y
3. Finally, do Z

## Examples

### Example 1: [Scenario]
```
User request: "..."
Claude action: ...
```

### Example 2: [Scenario]
```
User request: "..."
Claude action: ...
```

## Best Practices

- Important consideration 1
- Important consideration 2
- Edge cases to watch for

## Limitations

- Known limitation 1
- Known limitation 2
```

## Field Requirements

### name (required)
- Must use lowercase letters, numbers, and hyphens only
- Maximum 64 characters
- Should match the directory name
- Examples: `pdf-processing`, `git-commit-helper`, `code-reviewer`

### description (required)
- **Maximum 200 characters** (per official Anthropic documentation)
- **CRITICAL**: This determines when Claude uses your skill
- Must be concise and include:
  - What the skill does
  - When to use it
  - Key trigger words/phrases

**Good description (under 200 chars):**
```yaml
description: Apply Acme Corp brand guidelines to presentations and documents, including official colors, fonts, and logo usage.
```

**Bad description:**
```yaml
description: Helps with files
```

**Too long (over 200 chars):**
```yaml
description: This skill provides comprehensive capabilities for analyzing Excel spreadsheets including creating pivot tables, generating various types of charts, and performing advanced data analysis tasks...
```

### allowed-tools (optional)
Restrict which tools Claude can use when this skill is active:

```yaml
---
name: safe-file-reader
description: Read files without making changes. Use when you need read-only file access.
allowed-tools: Read, Grep, Glob
---
```

**Use cases for allowed-tools:**
- Read-only skills (Read, Grep, Glob only)
- Analysis-only skills (no file writing)
- Security-sensitive workflows
- Limited-scope operations

If not specified, Claude uses normal tool permission flow.

## Progressive Disclosure

Keep Skill.md concise. Move detailed content to separate files:

```markdown
# Quick Start
Basic instructions here...

For advanced usage, see [reference.md](reference.md).
For more examples, see [examples.md](examples.md).

Run the helper script:
```bash
python scripts/helper.py input.txt
```
```

Claude loads these files only when needed, managing context efficiently.

## Best Practices

### 1. Keep Skills Focused
One skill = one capability

**Good (focused):**
- `pdf-form-filling` - Fill PDF forms
- `excel-data-analysis` - Analyze Excel data
- `git-commit-messages` - Generate commit messages

**Bad (too broad):**
- `document-processing` - Too vague, split into specific skills
- `data-tools` - Split by data type or operation

### 2. Write Discoverable Descriptions

Include specific trigger terms users would mention:

```yaml
# ✅ Specific and discoverable
description: Extract text from PDF files, fill PDF forms, merge PDF documents. Use when working with PDF files, forms, or when user mentions PDFs, document extraction, or form filling.

# ❌ Too generic
description: Document utilities
```

### 3. Provide Clear Examples

Show concrete usage scenarios:

```markdown
## Examples

### Example 1: Basic Usage
User: "Extract text from report.pdf"
Claude:
1. Uses pdfplumber to open file
2. Extracts text from all pages
3. Returns formatted text

### Example 2: With Options
User: "Extract only tables from report.pdf"
Claude:
1. Uses pdfplumber with table extraction
2. Formats as markdown tables
3. Preserves structure
```

### 4. Handle Dependencies

If your skill requires packages, mention them in the description:

```yaml
---
name: pdf-processing
description: Extract text from PDFs using pdfplumber. Use when working with PDF files. Requires pdfplumber package.
---

# PDF Processing

## Requirements
```bash
pip install pdfplumber
```

## Usage
...
```

### 5. Test Your Skill

After creation, test by asking questions that match your description:

```
# If description mentions "PDF files"
"Can you help me extract text from this PDF?"

# If description mentions "commit messages"
"Generate a commit message for my changes"
```

Claude should autonomously use your skill without explicit invocation.

## Common Patterns

### Pattern 1: Read-Only Analysis Skill
```yaml
---
name: code-quality-analyzer
description: Analyze code for quality issues, best practices, and potential bugs. Use when reviewing code or checking code quality. Read-only access.
allowed-tools: Read, Grep, Glob
---
```

### Pattern 2: Script-Based Automation
```yaml
---
name: database-migration-helper
description: Generate database migrations following project conventions. Use when creating migrations or updating database schema.
---

# Database Migration Helper

## Instructions
1. Read current migration files
2. Run: `python scripts/generate_migration.py`
3. Review generated migration
4. Apply with user confirmation

See [REFERENCE.md](REFERENCE.md) for detailed migration patterns.
```

### Pattern 3: Multi-Step Workflow
```yaml
---
name: pr-review-workflow
description: Review pull requests following team standards. Use when reviewing PRs, checking code changes, or validating implementations.
---

# PR Review Workflow

## Review Steps
1. Fetch PR diff: `gh pr diff [number]`
2. Check test coverage
3. Review for security issues
4. Verify documentation updates
5. Generate review comments

See [REVIEW_CHECKLIST.md](REVIEW_CHECKLIST.md) for detailed criteria.
```

## Troubleshooting

### Claude Doesn't Use the Skill

**Check description specificity:**
- Does it include trigger keywords?
- Does it explain when to use it?
- Is it specific enough to distinguish from other skills?

**Check file location:**
```bash
# Personal skills
ls ~/.claude/skills/*/Skill.md

# Project skills
ls .claude/skills/*/Skill.md
```

**Check YAML validity:**
```bash
cat .claude/skills/my-skill/Skill.md | head -n 10
```

Ensure:
- Opening `---` on line 1
- Closing `---` before content
- Valid YAML syntax (no tabs, correct indentation)

### Skill Conflicts

If multiple similar skills exist, make descriptions more distinct:

```yaml
# ✅ Distinct
# Skill 1
description: Analyze sales data in Excel files and CRM exports. Use for sales reports, revenue tracking.

# Skill 2
description: Analyze log files and system metrics. Use for performance monitoring, debugging.

# ❌ Too similar
# Skill 1
description: For data analysis

# Skill 2
description: For analyzing data
```

## Sharing Skills

### With Your Team (via git)
1. Create skill in `.claude/skills/`
2. Commit and push:
   ```bash
   git add .claude/skills/
   git commit -m "Add [skill-name] skill"
   git push
   ```
3. Team members get it on `git pull`

### Via Plugin (Recommended for Distribution)
See Claude Code plugin documentation for packaging skills as plugins.

## Quick Reference

### Checklist for New Skills

- [ ] Clear, focused purpose (one capability)
- [ ] Specific, discoverable description with trigger keywords
- [ ] Valid YAML frontmatter
- [ ] Step-by-step instructions for Claude
- [ ] Concrete examples
- [ ] Located in correct directory (personal vs project)
- [ ] Dependencies documented (if any)
- [ ] Tested with relevant user queries
- [ ] Tool restrictions set if needed (allowed-tools)
- [ ] Supporting files organized (if multi-file)

### File Path Templates

```bash
# Personal skill
~/.claude/skills/skill-name/Skill.md

# Project skill (team)
.claude/skills/skill-name/Skill.md

# With supporting files
.claude/skills/skill-name/
├── Skill.md
├── REFERENCE.md
├── scripts/
│   └── helper.py
└── templates/
    └── template.txt
```

## After Creating a Skill

1. **Restart Claude Code** if already running (changes take effect on restart)
2. **Test the skill** with relevant queries
3. **Refine description** if Claude doesn't discover it correctly (keep under 200 chars!)
4. **Share with team** by committing to git (project skills)
5. **Document changes** with version history in Skill.md content

## Resources

- [Agent Skills Documentation](https://docs.claude.com/en/docs/agents-and-tools/agent-skills)
- [Best Practices Guide](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices)
- [Agent Skills Overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
