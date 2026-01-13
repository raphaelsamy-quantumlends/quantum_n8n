---
name: retool-to-n8n-migration
description: Migrate Retool workflows to n8n. Use when porting, converting, or recreating Retool workflows in n8n with proper node mappings.
---

# Retool to n8n Migration

Comprehensive guide for migrating Retool workflows to n8n.

## When to Use This Skill

Trigger when user:
- Wants to migrate/port a Retool workflow to n8n
- Asks to convert Retool to n8n
- Needs to recreate Retool functionality in n8n
- Has a Retool export and wants an n8n equivalent

## Pre-Migration Checklist

1. **Parse the Retool export** using `retool-workflow-parser` skill
2. **Identify all blocks** and their types
3. **Map each block** to n8n equivalent
4. **Note credentials** needed (API keys, OAuth, etc.)
5. **Check custom libraries** for JavaScript alternatives

## Block Type Mappings

### Triggers

| Retool | n8n Node | Notes |
|--------|----------|-------|
| Webhook trigger | `n8n-nodes-base.webhook` | Use POST method |
| Schedule trigger | `n8n-nodes-base.scheduleTrigger` | Convert crontab |

### Code Blocks

| Retool | n8n Node | Notes |
|--------|----------|-------|
| PythonQuery | `n8n-nodes-base.code` | **Convert to JavaScript** |
| JavascriptQuery | `n8n-nodes-base.code` | Direct port possible |

**IMPORTANT**: Prefer JavaScript in n8n. Python support is limited and problematic.

### API Integrations

| Retool | n8n Node | Notes |
|--------|----------|-------|
| RESTQuery | `n8n-nodes-base.httpRequest` | Map headers/body |
| GraphQLQuery | `n8n-nodes-base.graphql` | |
| S3Query | `n8n-nodes-base.awsS3` | |
| Slack API | `n8n-nodes-base.slack` | Use OAuth2 |

### Data Operations

| Retool | n8n Node | Notes |
|--------|----------|-------|
| SQL Query | `n8n-nodes-base.postgres` / `mysql` | Database-specific |
| Loop | Auto-loops | n8n auto-iterates |
| Filter | `n8n-nodes-base.filter` | |
| Transform | `n8n-nodes-base.set` | |

## Expression Syntax Conversion

### Variable References

| Retool | n8n |
|--------|-----|
| `{{ blockName.data }}` | `{{ $('Node Name').first().json }}` |
| `{{ blockName.data.field }}` | `{{ $('Node Name').first().json.field }}` |
| `{{ startTrigger.data.x }}` | `{{ $json.body.x }}` (from webhook) |
| `retoolContext.configVars.X` | Environment variable or credential |

### Array Operations

| Retool | n8n |
|--------|-----|
| `{{ arr.join(',') }}` | `{{ $json.arr.join(',') }}` |
| `{{ arr.map(x => x.id) }}` | Use Code node or `{{ $json.arr.map(x => x.id) }}` |
| `{{ arr.filter(...) }}` | Filter node or Code node |

### Conditional Logic

| Retool | n8n |
|--------|-----|
| `{{ condition ? a : b }}` | `{{ $json.condition ? 'a' : 'b' }}` |
| If block | `n8n-nodes-base.if` node |

## Migration Process

### Step 1: Analyze Retool Workflow

```
1. Read the Retool JSON export
2. List all blocks and their connections
3. Identify the data flow
4. Note all external services used
```

### Step 2: Search n8n Nodes

**ALWAYS use n8n MCP tools first:**

```javascript
// Find equivalent nodes
mcp__n8n-mcp__search_nodes({ query: "webhook", includeExamples: true })
mcp__n8n-mcp__search_nodes({ query: "s3 upload", includeExamples: true })

// Get node configuration
mcp__n8n-mcp__get_node({ nodeType: "nodes-base.webhook", detail: "standard" })
```

### Step 3: Design n8n Workflow

Map the flow:
```
Retool Block → n8n Node
─────────────────────────
startTrigger → Webhook Trigger
queryData    → HTTP Request
processData  → Code (JavaScript)
saveResult   → AWS S3
notify       → Slack
```

### Step 4: Create Workflow

Use `n8n_create_workflow` with:
- Proper node `typeVersion` (check with `get_node`)
- Correct connection format
- Expression syntax with `=` prefix

### Step 5: Validate

```javascript
mcp__n8n-mcp__n8n_validate_workflow({ id: "workflowId" })
```

Fix any errors before activating.

## Python to JavaScript Conversion

### Common Patterns

**File Operations:**
```python
# Retool Python
import io
memory_file = io.BytesIO()
memory_file.write(data)
```

```javascript
// n8n JavaScript - use binary data
// n8n handles binary automatically between nodes
// Use HTTP Request with responseFormat: "file"
```

**HTTP Requests:**
```python
# Retool Python
import requests
response = requests.get(url, headers=headers)
```

```javascript
// n8n - use HTTP Request node instead
// Or in Code node:
const response = await this.helpers.httpRequest({
  method: 'GET',
  url: url,
  headers: headers
});
```

**Zip Creation:**
```python
# Retool Python
import zipfile
with zipfile.ZipFile(memory_zip, "w") as zf:
    zf.writestr(path, content)
```

```javascript
// n8n - use Compression node
// Set file paths via Code node:
$binary.data.fileName = `folder/${filename}`;
return $input.item;
```

### Libraries Mapping

| Retool Python | n8n Alternative |
|---------------|-----------------|
| `requests` | HTTP Request node |
| `io.BytesIO` | Binary data handling |
| `zipfile` | Compression node |
| `json` | Built-in JSON support |
| `datetime` | Luxon (`$now`, `DateTime`) |

| Retool JS | n8n Alternative |
|-----------|-----------------|
| `lodash` | Built-in or Code node |
| `moment` | Luxon (built-in) |
| `uuid` | `{{ $uuid }}` |

## Handling Loops

**Retool**: Explicit loops in Python/JS code

**n8n**: Auto-iteration
- If a node outputs N items, the next node runs N times automatically
- Use aggregation nodes (Compression, Merge) to collect results

Example flow:
```
HTTP Request (get list) → HTTP Request (download each) → Compression (zip all)
        ↓                         ↓ (runs N times)              ↓
    [N items]                  [N files]                   [1 zip]
```

## Credential Mapping

| Retool | n8n Credential Type |
|--------|---------------------|
| API Key in configVars | Header Auth or API Key |
| OAuth Resource | OAuth2 API |
| Database Connection | Postgres/MySQL Credentials |
| AWS Resource | AWS IAM Credentials |

## Common Pitfalls

1. **Python in n8n is problematic** - Always convert to JavaScript
2. **Expression prefix** - n8n expressions need `=` prefix: `={{ $json.x }}`
3. **Node references** - Use exact node names: `$('Node Name').first().json`
4. **Binary vs JSON** - Files are in `$binary`, data in `$json`
5. **Auto-iteration** - Don't manually loop; let n8n auto-iterate

## Example Migration

### Retool Workflow
```
startTrigger (webhook)
    ↓
getFilesSQL (REST POST to query API)
    ↓
generateZip (Python: loop, download, zip)
    ↓
s3SaveZip (S3 upload)
    ↓
slackNotify (Slack message)
```

### n8n Equivalent
```
Webhook Trigger (POST)
    ↓
HTTP Request (POST query)
    ↓
HTTP Request (GET files) ← auto-loops for each file
    ↓
Code (set file paths) ← JavaScript
    ↓
Compression (create zip) ← aggregates all files
    ↓
AWS S3 (upload)
    ↓
Slack (post message)
```

## Post-Migration

1. **Configure credentials** in n8n UI
2. **Test with sample data** before activating
3. **Monitor first executions** for errors
4. **Update webhook URLs** in calling systems
