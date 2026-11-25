---
id: "api:campaign-detail"
type: "api"
title: "GET /api/v1/campaigns/{campaignId} — Campaign Detail"
status: "PROPOSED"
sources: ["file:openapi.ir.json#/paths/~1api~1v1~1campaigns~1{campaignId}/get", "file:design.ir.json"]
confidence: 0.8
confidence_reason: "Ditulis dari kontrak OpenAPI draft; belum ada panggilan ke aplikasi hidup."
updated: "2026-11-25"
---

# GET /api/v1/campaigns/{campaignId} — Campaign Detail

[PROPOSED] [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft, belum diuji terhadap server.

## Method dan endpoint

| Item | Nilai |
|---|---|
| Method | `GET` |
| Resource | `/campaigns/{id}` |
| Endpoint aplikasi | `/api/v1/campaigns/{campaignId}` |
| Operation ID | `getCampaign` |
| Authentication | Publik, tanpa Authorization/session wajib |
| Header | `Accept: application/json` |
| Request body | Tidak ada |
| Query parameters | Tidak ada yang didefinisikan |

`{id}` pada kebutuhan ini memakai nama `{campaignId}` pada OpenAPI. [SRC:openapi.ir.json] confidence 0.8 — pemetaan nama kontrak draft.

## Path parameter

| Parameter | Tipe | Wajib | Aturan | Contoh |
|---|---|---|---|---|
| `campaignId` | string | Ya | ID opaque, panjang 1–80 karakter | `C-1001` |

[SRC:openapi.ir.json#/components/parameters/CampaignId; openapi.ir.json#/components/schemas/Id] confidence 0.8 — batas input dari kontrak.

## Example request

```http
GET /api/v1/campaigns/C-1001 HTTP/1.1
Host: localhost:3000
Accept: application/json
```

## Example responses

### HTTP 200 — CAMPAIGN_FOUND

```json
{
  "code": "CAMPAIGN_FOUND",
  "message": "Read a promotion.",
  "data": {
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
  },
  "requestId": "req-campaign-found",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/CAMPAIGN_FOUND] confidence 0.8 — payload contoh, bukan hasil pemanggilan server.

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

[SRC:openapi.ir.json#/components/examples/REQUEST_INVALID] confidence 0.8 — payload contoh, bukan hasil pemanggilan server.

### HTTP 404 — RESOURCE_NOT_FOUND

```json
{
  "code": "RESOURCE_NOT_FOUND",
  "message": "Resource not found.",
  "data": null,
  "requestId": "req-resource-not-found",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/RESOURCE_NOT_FOUND] confidence 0.8 — payload contoh, bukan hasil pemanggilan server.

### HTTP 429 — RATE_LIMITED

Response header: `Retry-After: 2`.

```json
{
  "code": "RATE_LIMITED",
  "message": "Too many requests; retry after the indicated delay.",
  "data": null,
  "requestId": "req-rate-limited",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/RATE_LIMITED] confidence 0.8 — payload contoh, bukan hasil pemanggilan server.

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

[SRC:openapi.ir.json#/components/examples/SERVER_ERROR] confidence 0.8 — payload contoh, bukan hasil pemanggilan server.

### HTTP 503 — TEMPORARILY_UNAVAILABLE

Response header: `Retry-After: 2`.

```json
{
  "code": "TEMPORARILY_UNAVAILABLE",
  "message": "The service is temporarily unavailable.",
  "data": null,
  "requestId": "req-temporarily-unavailable",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/TEMPORARILY_UNAVAILABLE] confidence 0.8 — payload contoh, bukan hasil pemanggilan server.

## Response fields

Envelope selalu memuat `code`, `message`, `data`, `requestId`, dan `serverTime`. Respons sukses berisi object campaign pada `data`; respons error memakai `data: null`. [SRC:openapi.ir.json#/components/schemas/Envelope] confidence 0.8 — bentuk envelope dari kontrak.

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `data.id` | string | Ya | Campaign identifier. |
| `data.merchantId` | string | Ya | Owning merchant. |
| `data.merchantName` | string | Ya | Merchant display name. |
| `data.category` | string | Ya | Merchant category. |
| `data.title` | string | Ya | Campaign title. |
| `data.benefit` | object | Ya | Benefit campaign. |
| `data.minTransactionIdr` | integer | Ya | Whole Indonesian rupiah before discounts, tax and service charges. |
| `data.allocation` | integer | Ya | Maximum vouchers issued. |
| `data.issuedCount` | integer | Ya | Vouchers already issued, including redeemed and expired. |
| `data.remaining` | integer | Ya | Allocation minus issued count. |
| `data.startsAt` | string | Ya | Inclusive claim start. |
| `data.endsAt` | string | Ya | Exclusive claim end. |
| `data.expiresAt` | string | Ya | Exclusive voucher expiration. |
| `data.state` | string | Ya | Computed campaign state at response time. Nilai: `DRAFT`, `UPCOMING`, `LIVE`, `SOLD_OUT`, `ENDED`. |
| `data.claimLimitPerCustomer` | integer \| null | Ya | Lifetime per-customer issuance limit; null means no campaign-level limit. |
| `data.participatingOutletIds` | array | Ya | Daftar outlet yang menerima campaign. |
| `data.terms` | array | Ya | Daftar outlet yang menerima campaign. |
| `data.version` | integer | Ya | Optimistic concurrency version. |
| `data.benefit.kind` | string | Ya | Benefit calculation family. Nilai: `PERCENTAGE`, `FIXED_AMOUNT`, `BUY_ONE_GET_ONE`. |
| `data.benefit.label` | string | Ya | Human-readable benefit. |
| `data.benefit.value` | integer \| null | Ya | Percentage or fixed rupiah value; null for buy-one-get-one. |
| `data.benefit.conditions` | string | Ya | Eligible products and benefit conditions. |

[SRC:openapi.ir.json#/components/schemas/Campaign; openapi.ir.json#/components/schemas/Benefit] confidence 0.8 — field sesuai schema draft.

## Business rules dan catatan

- Hanya campaign published yang dapat diakses melalui endpoint publik ini. Campaign DRAFT atau ID tidak ditemukan mengembalikan HTTP 404 RESOURCE_NOT_FOUND. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- Campaign published tetap dapat dibaca saat UPCOMING, LIVE, SOLD_OUT atau ENDED. Keadaan tidak live tidak otomatis menjadi 404. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- GET hanya membaca detail; tidak menerbitkan voucher, tidak mereservasi stok, dan tidak memerlukan login. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- data berisi satu object campaign, bukan items atau pagination. Tidak ada query parameter yang didefinisikan untuk operasi ini. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- remaining = allocation - issuedCount. issuedCount mencakup voucher yang sudah redeemed atau expired. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- remaining dan state merupakan snapshot pada waktu respons; keputusan claim harus diperiksa ulang oleh server pada endpoint claim. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- serverTime digunakan frontend sebagai acuan countdown. Timestamp memakai RFC3339 dengan offset; contoh +07:00 adalah WIB. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- Periode startsAt–endsAt mengatur waktu claim; expiresAt mengatur masa berlaku voucher. Campaign berakhir tidak otomatis meng-expire voucher yang sudah diterbitkan. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- participatingOutletIds berisi ID outlet, bukan detail outlet lengkap. Informasi merchant/outlet tersedia melalui GET /api/v1/merchants/{merchantId}. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- Nilai claimLimitPerCustomer=1, aturan outlet dan presisi expiry dalam contoh tetap usulan belum disetujui. Contoh payload tidak mengesahkan aturan bisnis tersebut. [SRC:openapi.ir.json; design.ir.json] confidence 0.5 — menunggu keputusan bisnis.
- Parameter {id} pada permintaan pengguna dipetakan menjadi {campaignId} sesuai nama pada OpenAPI; keduanya menunjuk resource campaign yang sama. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- Host localhost:3000 merupakan contoh environment, bukan klaim bahwa server sedang berjalan. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.
- Header Retry-After pada HTTP 429/503 berisi jumlah detik sebelum retry, contoh 2. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku kontrak draft.

## HTTP outcomes

| HTTP | Code |
|---|---|
| 200 | `CAMPAIGN_FOUND` |
| 400 | `REQUEST_INVALID` |
| 404 | `RESOURCE_NOT_FOUND` |
| 429 | `RATE_LIMITED` |
| 500 | `SERVER_ERROR` |
| 503 | `TEMPORARILY_UNAVAILABLE` |

[SRC:openapi.ir.json#/paths/~1api~1v1~1campaigns~1{campaignId}/get] confidence 0.8 — daftar respons dari kontrak.
