# Getting Started

This quickstart shows the **format** of a resource-list request. It does not contact a functioning CloudBridge service.

## Prerequisites

- Terminal with `curl`
- A fictional CloudBridge API key for the example
- Familiarity with JSON

## 1. Set a placeholder key

Windows PowerShell:

```powershell
$env:CLOUDBRIDGE_API_KEY="demo-key"
```

macOS/Linux:

```bash
export CLOUDBRIDGE_API_KEY="demo-key"
```

## 2. Inspect the example request

```bash
curl -H "Authorization: Bearer demo-key" \
  https://api.example.com/v1/resources
```

**Do not expect a CloudBridge response.** The example domain is reserved for documentation.

## 3. Understand the illustrative response

```json
{
  "resources": [
    {"id": "res_001", "name": "demo-resource", "status": "active"}
  ]
}
```

## Next steps

Read [Authentication](authentication.md) and [API Reference](api-reference.md).
