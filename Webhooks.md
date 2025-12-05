# Webhooks

D1 Manager supports webhook notifications for key database events. Configure webhooks to send HTTP POST requests to external services like Slack, Discord, or custom monitoring endpoints.

## Overview

Webhooks allow you to:
- Receive real-time notifications when database operations occur
- Integrate with external monitoring and alerting systems
- Trigger automated workflows based on database events
- Track failures and issues proactively

## Supported Events

### Database Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `database_create` | Database created | database_id, database_name, user_email |
| `database_delete` | Database deleted | database_id, database_name, user_email |
| `database_export` | Export completed | database_id, database_name, size_bytes, user_email |
| `database_import` | Import completed | database_id, database_name, num_queries, user_email |
| `database_rename` | Database renamed | database_id, old_name, new_name, user_email |
| `database_optimize` | Database optimized | database_id, database_name, user_email |

### Table Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `table_create` | Table created | database_id, table_name, user_email |
| `table_delete` | Table deleted | database_id, table_name, user_email |
| `table_rename` | Table renamed | database_id, old_name, new_name, user_email |
| `table_clone` | Table cloned | database_id, source_table, target_table, user_email |
| `table_export` | Table exported | database_id, table_name, format, user_email |

### Column Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `column_add` | Column added | database_id, table_name, column_name, user_email |
| `column_rename` | Column renamed | database_id, table_name, old_name, new_name, user_email |
| `column_modify` | Column modified | database_id, table_name, column_name, user_email |
| `column_delete` | Column deleted | database_id, table_name, column_name, user_email |

### Foreign Key Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `foreign_key_add` | FK constraint added | database_id, table_name, constraint_name, user_email |
| `foreign_key_modify` | FK constraint modified | database_id, table_name, constraint_name, user_email |
| `foreign_key_delete` | FK constraint deleted | database_id, table_name, constraint_name, user_email |

### FTS5 Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `fts5_create` | FTS5 table created | database_id, table_name, user_email |
| `fts5_create_from_table` | FTS5 created from existing table | database_id, source_table, fts_table, user_email |
| `fts5_delete` | FTS5 table deleted | database_id, table_name, user_email |
| `fts5_rebuild` | FTS5 index rebuilt | database_id, table_name, user_email |
| `fts5_optimize` | FTS5 index optimized | database_id, table_name, user_email |

### Job Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `job_failed` | Any tracked job fails | job_id, job_type, error, database_id, user_email |
| `batch_complete` | Bulk operation done | job_type, total, success, failed, user_email |

### Other Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `row_delete` | Rows deleted | database_id, table_name, row_count, user_email |
| `index_create` | Index created | database_id, table_name, index_name, user_email |
| `constraint_fix` | Constraint issue fixed | database_id, table_name, user_email |
| `undo_restore` | Undo restore performed | database_id, undo_id, user_email |

### Error Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `error_critical` | Critical error occurred | code, message, context |
| `error_warning` | Warning logged | code, message, context |
| `error_info` | Info logged | code, message, context |

## Configuration

### Using the UI

1. Navigate to the **Webhooks** tab in D1 Manager
2. Click **Add Webhook**
3. Fill in the configuration:
   - **Name**: A descriptive name for the webhook
   - **URL**: The endpoint that will receive webhook POST requests
   - **Secret** (optional): A shared secret for HMAC signature verification
   - **Events**: Select which events should trigger this webhook
   - **Enabled**: Toggle to enable/disable the webhook

### Testing Webhooks

Before going live, use the **Test** button to send a test payload to your endpoint. The test result will show:
- Whether the request succeeded
- The HTTP status code
- Any error message

## Payload Format

All webhook payloads follow this structure:

```json
{
  "event": "database_create",
  "timestamp": "2025-12-01T12:00:00.000Z",
  "data": {
    "database_id": "abc-123",
    "database_name": "my-database",
    "user_email": "user@example.com"
  }
}
```

### Headers

| Header | Description |
|--------|-------------|
| `Content-Type` | `application/json` |
| `User-Agent` | `D1-Manager-Webhook/1.0` |
| `X-Webhook-Event` | The event type (e.g., `database_create`) |
| `X-Webhook-Signature` | HMAC-SHA256 signature (if secret is configured) |

## Security

### HMAC Signature Verification

If you configure a secret for your webhook, D1 Manager will include an `X-Webhook-Signature` header with each request. This allows you to verify that the request genuinely came from D1 Manager.

**Signature format:** `sha256=<hex-encoded-hmac>`

**Example verification (Node.js):**

```javascript
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secret) {
  const expectedSig = 'sha256=' + crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');
  
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSig)
  );
}

// In your webhook handler:
const isValid = verifyWebhookSignature(
  req.rawBody,
  req.headers['x-webhook-signature'],
  'your-webhook-secret'
);
```

## API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/webhooks` | GET | List all webhooks |
| `/api/webhooks` | POST | Create a new webhook |
| `/api/webhooks/:id` | GET | Get a single webhook |
| `/api/webhooks/:id` | PUT | Update a webhook |
| `/api/webhooks/:id` | DELETE | Delete a webhook |
| `/api/webhooks/:id/test` | POST | Send a test webhook |

### Create Webhook

**Request:**
```json
POST /api/webhooks
{
  "name": "Slack Notifications",
  "url": "https://hooks.slack.com/services/xxx/yyy/zzz",
  "secret": "my-secret",
  "events": ["database_create", "job_failed"],
  "enabled": true
}
```

**Response:**
```json
{
  "webhook": {
    "id": "whk_abc123",
    "name": "Slack Notifications",
    "url": "https://hooks.slack.com/services/xxx/yyy/zzz",
    "secret": "my-secret",
    "events": "[\"database_create\",\"job_failed\"]",
    "enabled": 1,
    "created_at": "2025-12-01T12:00:00Z",
    "updated_at": "2025-12-01T12:00:00Z"
  }
}
```

## Integration Examples

### Slack

Use a Slack Incoming Webhook URL:

```
https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXX
```

Note: Slack expects a specific format. You may need a middleware to transform D1 Manager's payload to Slack's format.

### Discord

Use a Discord Webhook URL:

```
https://discord.com/api/webhooks/XXXXX/YYYYY
```

Similar to Slack, Discord has its own payload format that may require transformation.

### Custom Services

Any HTTP endpoint that accepts POST requests can receive webhooks. Ensure your endpoint:
- Responds with a 2xx status code on success
- Processes requests within a reasonable timeout
- Handles potential retries gracefully

## Troubleshooting

### Webhook not firing

1. Check that the webhook is **Enabled**
2. Verify the event type is selected
3. Use the **Test** button to check connectivity
4. Check your endpoint's logs for incoming requests

### Signature verification failing

1. Ensure you're using the raw request body (not parsed JSON)
2. Verify the secret matches exactly
3. Check for encoding issues with special characters

### Timeout errors

Webhook requests have a timeout. If your endpoint takes too long to respond:
- Return a 2xx status quickly, then process asynchronously
- Optimize your endpoint's response time
- Consider using a queue for heavy processing

## Schema

Webhooks are stored in the `webhooks` table in the metadata database:

```sql
CREATE TABLE IF NOT EXISTS webhooks (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  url TEXT NOT NULL,
  secret TEXT,
  events TEXT NOT NULL, -- JSON array of event types
  enabled INTEGER DEFAULT 1,
  created_at TEXT DEFAULT (datetime('now')),
  updated_at TEXT DEFAULT (datetime('now'))
);
```

---

**See also:**
- [[Observability]] - OpenTelemetry integration for traces and logs
- [[Job History]] - Track all database operations
- [[API Reference]] - Complete API documentation

