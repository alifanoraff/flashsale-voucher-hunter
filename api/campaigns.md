# GET /campaigns — API contract

[PROPOSED] [SRC:openapi.ir.json#/paths/~1api~1v1~1campaigns/get; design.ir.json] confidence 0.8 — kontrak draft, belum diuji ke server.

## Method dan endpoint

| Item | Nilai |
|---|---|
| Method | `GET` |
| Resource | `/campaigns` |
| URL aplikasi | `/api/v1/campaigns` |
| Authentication | Public |
| Header | `Accept: application/json` |
| Request body | Tidak ada |

## Query parameters

Semua opsional. [SRC:openapi.ir.json] confidence 0.8 — kontrak usulan.

| Parameter | Tipe | Aturan / contoh |
|---|---|
| `limit` | integer | Maximum items returned. Default 20. Maximum 100. Example: `20`. |
| `cursor` | string | Opaque continuation cursor from the previous page. Example: `MjAyNi0xMS0yNVQwNTowMDowMFo6Qy0xMDAx`. |
| `q` | string | Search merchant or campaign name. Example: `pizza`. |
| `category` | string | Merchant category. Values: `FOOD_BEVERAGE`, `RETAIL`, `LIFESTYLE`. Example: `FOOD_BEVERAGE`. |
| `merchantId` | string | Merchant filter. Example: `M-01`. |
| `location` | string | Participating outlet area. Example: `Jakarta Selatan`. |
| `availability` | string | Computed availability filter. Values: `UPCOMING`, `LIVE`, `SOLD_OUT`, `ENDED`. Example: `LIVE`. |
| `sort` | string | Stable ordering with identifier tie-breaker. Values: `endingSoon`, `startingSoon`, `newest`. Example: `endingSoon`. |

## Example request

```http
GET /api/v1/campaigns?q=pizza&category=FOOD_BEVERAGE&availability=LIVE&sort=endingSoon&limit=20 HTTP/1.1
Host: localhost:3000
Accept: application/json
```

Host adalah contoh environment lokal; bukan klaim server sedang berjalan.

## Response examples

### HTTP 200 — CAMPAIGNS_FOUND

```json
{
  "code": "CAMPAIGNS_FOUND",
  "message": "List promotions.",
  "data": {
    "items": [
      {
        "id": "C-1001",
        "merchantId": "M-01",
        "merchantName": "Pizza Palazzo",
        "category": "FOOD_BEVERAGE",
        "title": "Lunch Rush – Pizza 50%",
        "benefit": {
          "kind": "PERCENTAGE",
          "label": "50% off",
          "value": 50,
          "conditions": "Dine-in pizza orders only."
        },
        "minTransactionIdr": 100000,
        "allocation": 100,
        "issuedCount": 37,
        "remaining": 63,
        "startsAt": "2026-11-25T12:00:00+07:00",
        "endsAt": "2026-11-25T12:15:00+07:00",
        "expiresAt": "2026-11-25T23:59:00+07:00",
        "state": "LIVE",
        "claimLimitPerCustomer": 1,
        "participatingOutletIds": [
          "O-0101"
        ],
        "terms": [
          "Valid for dine-in pizza at participating outlets.",
          "Show voucher before payment."
        ],
        "version": 1
      }
    ],
    "nextCursor": null
  },
  "requestId": "req-campaigns-found",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

### HTTP 200 — CAMPAIGNS_EMPTY

```json
{
  "code": "CAMPAIGNS_EMPTY",
  "message": "No matching records.",
  "data": {
    "items": [],
    "nextCursor": null
  },
  "requestId": "req-campaigns-empty",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

### HTTP 400 — REQUEST_INVALID

```json
{
  "code": "REQUEST_INVALID",
  "message": "Request fields or headers are invalid.",
  "data": null,
  "requestId": "req-request-invalid",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

### HTTP 429 — RATE_LIMITED

```json
{
  "code": "RATE_LIMITED",
  "message": "Too many requests; retry after the indicated delay.",
  "data": null,
  "requestId": "req-rate-limited",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

### HTTP 500 — SERVER_ERROR

```json
{
  "code": "SERVER_ERROR",
  "message": "An unexpected error occurred.",
  "data": null,
  "requestId": "req-server-error",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

### HTTP 503 — TEMPORARILY_UNAVAILABLE

```json
{
  "code": "TEMPORARILY_UNAVAILABLE",
  "message": "The service is temporarily unavailable.",
  "data": null,
  "requestId": "req-temporarily-unavailable",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

## Business and pagination rules

- Only published campaigns are returned; DRAFT is never exposed. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft.
- Filters apply before pagination; matching filters are combined. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft.
- State, remaining and serverTime are response snapshots; stock is not reserved by GET. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft.
- remaining = allocation - issuedCount; redeemed/expired vouchers remain issued. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft.
- All query parameters are optional. limit defaults to 20, maximum 100. sort has no default specified in this draft. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft.
- No matching results use HTTP 200, CAMPAIGNS_EMPTY, items=[], nextCursor=null. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft.
- Reuse nextCursor with the same filters and sort; null means no next page. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft.
- claimLimitPerCustomer=1, participating outlets, bill basis and precise expiry remain unapproved proposals; example values are not business approval. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft.

## HTTP outcomes

| HTTP | Business code |
|---|---|
| 200 | CAMPAIGNS_FOUND or CAMPAIGNS_EMPTY |
| 400 | REQUEST_INVALID |
| 429 | RATE_LIMITED; Retry-After header in seconds |
| 500 | SERVER_ERROR |
| 503 | TEMPORARILY_UNAVAILABLE; Retry-After header in seconds |
