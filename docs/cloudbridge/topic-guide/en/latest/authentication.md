# Authentication

**Simulated design:** CloudBridge uses bearer API keys. This is a fictional product contract, not an actual service.

## Required header

| Header | Example | Purpose |
|---|---|---|
| `Authorization` | `Bearer demo-key` | Identifies the caller |
| `Accept` | `application/json` | Requests JSON |

```http
GET /v1/resources HTTP/1.1
Host: api.example.com
Authorization: Bearer demo-key
Accept: application/json
```

## Security practices

- Never commit real credentials.
- Use secret managers or environment variables.
- Revoke and rotate compromised keys.

## Failure response (illustrative)

```json
{"error": {"code": "UNAUTHORIZED", "message": "API key missing or invalid"}}
```

See [Troubleshooting](troubleshooting.md).
