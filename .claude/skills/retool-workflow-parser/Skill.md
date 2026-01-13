---
name: retool-workflow-parser
description: Parse Retool workflow JSON exports. Use when reading Retool files, understanding Transit format, or extracting workflow structure from Retool exports.
---

# Retool Workflow Parser

Parse and understand Retool workflow export files (JSON format with Transit encoding).

## When to Use This Skill

Trigger when user:
- Has a Retool workflow export file (`.json`)
- Asks to understand a Retool workflow structure
- Needs to extract information from Retool exports
- Mentions "Retool", "retool workflow", or "retool export"

## Retool Export Format

Retool uses **Transit JSON** format (Clojure's serialization). Key markers:

| Marker | Meaning |
|--------|---------|
| `~#iR` | Record type |
| `~#iOM` | Ordered map |
| `~#iM` | Map |
| `~#iL` | List |
| `~m` + number | Timestamp (milliseconds) |

## Top-Level Structure

```json
{
  "name": "Workflow Name",
  "description": null,
  "organizationId": 12345,
  "isEnabled": false,
  "crontab": null,
  "timezone": "America/Los_Angeles",
  "blockData": [...],      // Workflow blocks (nodes)
  "templateData": "...",   // Transit-encoded plugin configs
  "triggerWebhooks": [...],// Webhook configurations
  "customLibraries": [...] // Python/JS libraries
}
```

## Block Data Structure

Each block in `blockData` represents a workflow step:

```json
{
  "top": -512,                    // Y position
  "left": 1376,                   // X position
  "uuid": "0fa50d96-...",         // Unique ID
  "pluginId": "startTrigger",     // Block name/reference
  "blockType": "webhook",         // Block category
  "editorType": "JavascriptQuery",// Editor/query type
  "resourceName": "webhook",      // Resource identifier
  "incomingOnSuccessEdges": []    // Connections from other blocks
}
```

## Block Types

| blockType | Description |
|-----------|-------------|
| `webhook` | Trigger block (entry point) |
| `code` | Python or JavaScript code block |
| `default` | API calls (REST, S3, DB, etc.) |

## Editor Types

| editorType | Description |
|------------|-------------|
| `JavascriptQuery` | JavaScript code |
| `PythonQuery` | Python code |
| `RESTQuery` | REST API call |
| `S3Query` | AWS S3 operation |
| `GraphQLQuery` | GraphQL query |
| `SQLQuery` | SQL database query |

## Extracting Block Logic

The actual code/query logic is in `templateData` (Transit-encoded). Parse by:

1. Finding the `plugins` section in decoded `templateData`
2. Locating plugin by `id` matching `pluginId` from `blockData`
3. Reading the `template` > `query` field for code/SQL

### Example: Extract Python Code

In `templateData`, find:
```
"generateZip" -> "template" -> "query" -> "import io\nimport zipfile..."
```

## Variable Syntax in Retool

Retool uses double-brace expressions:

| Pattern | Description |
|---------|-------------|
| `{{ blockName.data }}` | Access block output data |
| `{{ blockName.data.fieldName }}` | Access specific field |
| `{{ startTrigger.data.application_ids }}` | Webhook input data |
| `retoolContext.configVars.VAR_NAME` | Environment variables |

## Webhook Trigger Schema

```json
{
  "triggerWebhooks": [{
    "name": "startTrigger",
    "uuid": "startTrigger",
    "exampleInputJSON": "{\n  \"field\": \"value\"\n}",
    "headers": "{}",
    "inputSchema": {"properties": []}
  }]
}
```

## Parsing Instructions

1. **Read the JSON file** to get top-level structure
2. **Parse `blockData`** to understand workflow flow:
   - Follow `incomingOnSuccessEdges` to trace connections
   - Map `pluginId` to block purposes
3. **Identify block types** using `blockType` and `editorType`
4. **Extract trigger schema** from `triggerWebhooks`
5. **Note custom libraries** from `customLibraries`

## Example Analysis Output

```
Workflow: "Generate Zip file for Loan Sales"
Timezone: America/Los_Angeles
Enabled: false

Blocks (5):
1. startTrigger (webhook) - Entry point
   Input: { application_ids: string[], loan_name: string }

2. getFilesToDownloadSQL (RESTQuery)
   → Triggered by: startTrigger

3. generateZip (PythonQuery)
   → Triggered by: getFilesToDownloadSQL

4. s3SaveZip (S3Query)
   → Triggered by: generateZip

5. sendSlackforDownload (RESTQuery)
   → Triggered by: s3SaveZip

Libraries: requests (Python), lodash, moment-timezone (JS)
```

## Best Practices

- Always check `isEnabled` to know if workflow is active
- Parse `crontab` for scheduled workflows
- Check `customLibraries` for dependencies needed in migration
- Note `timezone` for time-sensitive operations
