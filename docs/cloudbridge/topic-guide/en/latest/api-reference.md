# API Reference

**API version:** Illustrative `v1`. No real API is hosted at the example hostname.

## List resources

`GET /v1/resources`

**Authentication:** Bearer API key (see [Authentication](authentication.md)).

| Parameter | Location | Required | Description |
|---|---|---|---|
| `Authorization` | Header | Yes | `Bearer <API_KEY>` |
| `limit` | Query | No | Example maximum results to request |

Example request:

```http
GET /v1/resources?limit=10 HTTP/1.1
Host: api.example.com
Authorization: Bearer demo-key
```

Example response (`200`, illustrative):

```json
{"resources": [{"id": "res_001", "name": "demo-resource", "status": "active"}]}
```

## Create a resource

`POST /v1/resources`

Example JSON request body:

```json
{"name": "demo-resource"}
```

Example response (`201`, illustrative):

```json
{"id": "res_002", "name": "demo-resource", "status": "creating"}
```

## Error model

| HTTP status | Example code | Meaning |
|---|---|---|
| 400 | `BAD_REQUEST` | Invalid request |
| 401 | `UNAUTHORIZED` | Missing or invalid key |
| 404 | `NOT_FOUND` | Resource does not exist |
| 429 | `RATE_LIMITED` | Request rate exceeded |

These values are demo design assumptions requiring stakeholder approval for a real product.
