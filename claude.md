# Quantum n8n Project Guidelines

## MCP Usage Rules

### Gemini MCP (`mcp__gemini__*`)
- **NEVER specify a model** - Gemini knows the best model for each task
- Use for conceptual questions, brainstorming, and synthesis
- Good for: architecture decisions, complex reasoning, code review
- Example: `mcp__gemini__ask-gemini` with just `prompt` parameter

### Codex MCP (`mcp__gpt__codex`)
- **NEVER specify a model** - Codex selects the optimal model automatically
- Use for code generation, refactoring, and implementation tasks
- Example: `mcp__gpt__codex` with just `prompt` and optionally `cwd`

### n8n MCP (`mcp__n8n-mcp__*`)
**ALWAYS use n8n MCP tools FIRST for n8n-related tasks before asking Gemini or Codex.**

#### Tool Selection Priority
1. **Finding nodes**: `search_nodes` with `includeExamples: true`
2. **Node configuration**: `get_node` with `detail: "standard"` and `includeExamples: true`
3. **Templates/patterns**: `search_templates` or `get_template`
4. **Creating workflows**: `n8n_create_workflow`
5. **Validation**: `n8n_validate_workflow` or `validate_workflow`
6. **Documentation**: `tools_documentation`

#### Why n8n MCP First?
- Provides **authoritative, current** information about n8n nodes
- Returns exact parameter schemas and real-world examples
- Gemini/Codex knowledge may be outdated or incomplete

#### Workflow Development Pattern
```
1. search_nodes → Find relevant node types
2. get_node → Get configuration details for each node
3. search_templates → Find similar workflow patterns (optional)
4. n8n_create_workflow → Create the workflow
5. n8n_validate_workflow → Validate configuration
6. n8n_autofix_workflow → Auto-fix common issues if needed
```

## n8n Best Practices

### Code Nodes
- **Prefer JavaScript over Python** - Python in n8n can be problematic
- Use `mode: "runOnceForEachItem"` when processing items individually
- Use `mode: "runOnceForAllItems"` when aggregating data

### Expressions
- n8n expressions: `={{ $json.field }}` or `={{ $('Node Name').first().json.field }}`
- Reference webhook body: `$json.body.fieldName`
- Reference binary data: `$binary.data.fileName`

### Node Configuration
- Always use latest `typeVersion` (check with `get_node`)
- Use resource locator format for dynamic fields:
  ```json
  {
    "__rl": true,
    "mode": "expression",
    "value": "={{ $json.dynamicValue }}"
  }
  ```

### Validation
- Always validate workflows before activating
- Fix errors first, warnings are best-practice suggestions
- Use `profile: "ai-friendly"` for comprehensive validation

## Workflow Migration Patterns

### Retool to n8n
See skill: `retool-to-n8n-migration`

Key mappings:
| Retool | n8n |
|--------|-----|
| Webhook trigger | `n8n-nodes-base.webhook` |
| PythonQuery | `n8n-nodes-base.code` (JavaScript) |
| RESTQuery | `n8n-nodes-base.httpRequest` |
| S3Query | `n8n-nodes-base.awsS3` |
| `{{ block.data.x }}` | `{{ $('Node').first().json.x }}` |

## Project Structure

```
quantum_n8n/
├── claude.md                    # This file
├── .claude/
│   └── skills/
│       ├── create-new-claude-skill/
│       ├── retool-workflow-parser/
│       └── retool-to-n8n-migration/
└── *.json                       # Workflow exports
```

## Skills Available

- `create-new-claude-skill` - Create new Claude Code skills
- `retool-workflow-parser` - Parse and understand Retool workflow exports
- `retool-to-n8n-migration` - Migrate Retool workflows to n8n
