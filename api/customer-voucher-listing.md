---
id: "api:customer-voucher-listing"
type: "api"
title: "GET /api/v1/me/vouchers — Customer Voucher Listing"
status: "PROPOSED"
sources: ["file:openapi.ir.json#/paths/~1api~1v1~1me~1vouchers/get", "file:design.ir.json"]
confidence: 0.8
confidence_reason: "Kontrak mengikuti OpenAPI draft dan rancangan wallet; belum diuji ke aplikasi hidup."
updated: "2026-11-25"
---

# GET /api/v1/me/vouchers — Customer Voucher Listing

[PROPOSED] [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft, belum diuji ke server.

## Method dan endpoint

| Item | Nilai |
|---|---|
| Method | `GET` |
| Resource | `/me/vouchers` |
| Endpoint aplikasi | `/api/v1/me/vouchers` |
| Operation ID | `listMyVouchers` |
| Authentication | Session cookie `fvh_session` |
| Role | `CUSTOMER` |
| Path parameters | Tidak ada |
| Request body | Tidak ada |
| Idempotency-Key | Tidak diperlukan |

## Request headers

| Header | Kebutuhan | Nilai / keterangan |
|---|---|---|
| `Accept` | Disarankan | `application/json` |
| `Cookie` | Wajib untuk autentikasi | Session `fvh_session` yang valid |

[SRC:openapi.ir.json; design.ir.json#AP02] confidence 0.8 — rancangan autentikasi.

## Query parameters

Semua opsional. [SRC:openapi.ir.json] confidence 0.8 — kontrak usulan.

| Parameter | Tipe | Aturan | Contoh |
|---|---|---|---|
| `limit` | integer | Maximum items returned. Default 20. Minimum 1. Maksimum 100. | `20` |
| `cursor` | string | Opaque continuation cursor from the previous page. | `MjAyNi0xMS0yNVQwNTowMDowMFo6Qy0xMDAx` |
| `status` | string | Effective voucher status. Nilai: `ACTIVE`, `REDEEMED`, `EXPIRED`. | `ACTIVE` |

## Example request

```http
GET /api/v1/me/vouchers?status=ACTIVE&limit=20 HTTP/1.1
Host: localhost:3000
Accept: application/json
Cookie: fvh_session=example-opaque-session
```

Tanpa filter status: `GET /api/v1/me/vouchers?limit=20`. Untuk halaman berikutnya, tambahkan query `cursor` dengan nilai nextCursor dari respons server dan URL-encode nilainya. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — penggunaan pagination draft.

## HTTP outcomes

| HTTP | Code | Kondisi |
|---|---|---|
| 200 | `VOUCHERS_FOUND` | Voucher milik customer ditemukan sesuai filter dan halaman. |
| 200 | `VOUCHERS_EMPTY` | Belum ada voucher atau tidak ada voucher yang cocok dengan filter; items kosong. |
| 400 | `REQUEST_INVALID` | Nilai status, limit, atau cursor tidak valid. |
| 401 | `UNAUTHENTICATED` | Session tidak ada, tidak valid, atau expired. |
| 403 | `FORBIDDEN` | Role tidak memiliki akses fungsi customer wallet. |
| 429 | `RATE_LIMITED` | Request terlalu banyak; ikuti Retry-After. |
| 500 | `SERVER_ERROR` | Kesalahan internal. |
| 503 | `TEMPORARILY_UNAVAILABLE` | Layanan sementara tidak tersedia; ikuti Retry-After. |

[SRC:openapi.ir.json] confidence 0.8 — subset outcome untuk operasi listing.

## Example responses

### HTTP 200 — VOUCHERS_FOUND

Voucher milik customer ditemukan sesuai filter dan halaman.

```json
{
  "code": "VOUCHERS_FOUND",
  "message": "List customer vouchers.",
  "data": {
    "items": [
      {
        "id": "V-5001",
        "campaignId": "C-1001",
        "campaignTitle": "Lunch Rush – Pizza 50%",
        "merchantName": "Pizza Palazzo",
        "status": "ACTIVE",
        "claimedAt": "2026-11-25T12:00:07+07:00",
        "expiresAt": "2026-11-25T23:59:00+07:00",
        "redeemedAt": null
      }
    ],
    "nextCursor": null
  },
  "requestId": "req-vouchers-found",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/VOUCHERS_FOUND] confidence 0.8 — contoh payload, bukan respons server hidup.

### HTTP 200 — VOUCHERS_EMPTY

Belum ada voucher atau tidak ada voucher yang cocok dengan filter; items kosong.

```json
{
  "code": "VOUCHERS_EMPTY",
  "message": "No matching records.",
  "data": {
    "items": [],
    "nextCursor": null
  },
  "requestId": "req-vouchers-empty",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/VOUCHERS_EMPTY] confidence 0.8 — contoh payload, bukan respons server hidup.

### HTTP 400 — REQUEST_INVALID

Nilai status, limit, atau cursor tidak valid.

```json
{
  "code": "REQUEST_INVALID",
  "message": "Request fields or headers are invalid.",
  "data": null,
  "requestId": "req-request-invalid",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/REQUEST_INVALID] confidence 0.8 — contoh payload, bukan respons server hidup.

### HTTP 401 — UNAUTHENTICATED

Session tidak ada, tidak valid, atau expired.

```json
{
  "code": "UNAUTHENTICATED",
  "message": "Sign in to continue.",
  "data": null,
  "requestId": "req-unauthenticated",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/UNAUTHENTICATED] confidence 0.8 — contoh payload, bukan respons server hidup.

### HTTP 403 — FORBIDDEN

Role tidak memiliki akses fungsi customer wallet.

```json
{
  "code": "FORBIDDEN",
  "message": "This action is outside your access scope.",
  "data": null,
  "requestId": "req-forbidden",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/FORBIDDEN] confidence 0.8 — contoh payload, bukan respons server hidup.

### HTTP 429 — RATE_LIMITED

Request terlalu banyak; ikuti Retry-After.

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

[SRC:openapi.ir.json#/components/examples/RATE_LIMITED] confidence 0.8 — contoh payload, bukan respons server hidup.

### HTTP 500 — SERVER_ERROR

Kesalahan internal.

```json
{
  "code": "SERVER_ERROR",
  "message": "An unexpected error occurred.",
  "data": null,
  "requestId": "req-server-error",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/SERVER_ERROR] confidence 0.8 — contoh payload, bukan respons server hidup.

### HTTP 503 — TEMPORARILY_UNAVAILABLE

Layanan sementara tidak tersedia; ikuti Retry-After.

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

[SRC:openapi.ir.json#/components/examples/TEMPORARILY_UNAVAILABLE] confidence 0.8 — contoh payload, bukan respons server hidup.

## Response fields

Field di dalam `data` berlaku untuk respons sukses. Error memakai `data: null`. [SRC:openapi.ir.json] confidence 0.8 — bentuk envelope kontrak.

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `code` | string | Ya | Kode hasil bisnis, contoh VOUCHERS_FOUND atau VOUCHERS_EMPTY. |
| `message` | string | Ya | Pesan hasil untuk pembaca; client menggunakan code untuk menentukan perilaku. |
| `data` | object / null | Ya | Object halaman pada respons sukses; null pada error. |
| `data.items` | array<Voucher> | Ya | Voucher dalam halaman ini, hanya milik customer yang login. |
| `data.nextCursor` | string / null | Ya | Cursor opaque untuk halaman selanjutnya; null jika tidak ada halaman berikutnya. |
| `requestId` | string | Ya | ID korelasi request. |
| `serverTime` | string (date-time) | Ya | Waktu snapshot server, RFC3339. |
| `data.items[].id` | string | Ya | Voucher identifier. |
| `data.items[].campaignId` | string | Ya | Campaign identifier. |
| `data.items[].campaignTitle` | string | Ya | Promotion title. |
| `data.items[].merchantName` | string | Ya | Merchant name. |
| `data.items[].status` | string | Ya | Effective entitlement state. Values: ACTIVE, REDEEMED, EXPIRED. |
| `data.items[].claimedAt` | string (date-time) | Ya | Time voucher was issued. |
| `data.items[].expiresAt` | string (date-time) | Ya | Exclusive voucher expiration. |
| `data.items[].redeemedAt` | string / null (date-time) | Ya | Successful redemption time, otherwise null. |

[SRC:openapi.ir.json#/components/schemas/Voucher; openapi.ir.json#/components/schemas/VoucherPage] confidence 0.8 — field dari schema draft.

## Voucher status

| Status | Arti | redeemedAt |
|---|---|---|
| `ACTIVE` | Belum redeemed dan waktu server < expiresAt. | `null` |
| `REDEEMED` | Redemption sukses sudah tercatat; tetap REDEEMED setelah expiresAt. | Timestamp redemption sukses. |
| `EXPIRED` | Belum redeemed dan waktu server >= expiresAt. | `null` |

[SRC:design.ir.json#ST02; openapi.ir.json#/components/schemas/Voucher] confidence 0.8 — effective state rancangan.

## Business rules dan pagination

- **VL01 [PROPOSED]** Customer wajib login dengan role CUSTOMER. Identitas customer berasal dari session server; request tidak menerima customerId untuk memilih wallet lain. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL02 [PROPOSED]** Tanpa status, daftar mencakup semua effective status yang dimiliki customer, dengan pagination. Dengan status, filter diterapkan sebelum mengambil halaman. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL03 [PROPOSED]** ACTIVE: voucher belum redeemed dan waktu server belum mencapai expiresAt. REDEEMED: telah berhasil digunakan. EXPIRED: belum redeemed dan waktu server telah mencapai/melewati expiry eksklusif. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL04 [PROPOSED]** Voucher yang sudah REDEEMED tetap REDEEMED setelah expiry; tidak dipindahkan menjadi EXPIRED. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL05 [PROPOSED]** Berakhirnya periode claim campaign tidak otomatis mengubah voucher menjadi EXPIRED. Expiry voucher dan periode claim adalah dua waktu berbeda. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL06 [PROPOSED]** limit default 20, minimum 1, maksimum 100. cursor tidak dikirim pada halaman pertama; selanjutnya gunakan nextCursor dari respons tanpa mengubah atau membentuk isinya sendiri. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL07 [PROPOSED]** Pertahankan filter dan limit saat menggunakan nextCursor. Ketika berpindah tab status, mulai lagi tanpa cursor. nextCursor null berarti tidak ada halaman berikutnya. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL08 [PROPOSED]** Daftar kosong memakai HTTP 200 VOUCHERS_EMPTY, items=[] dan nextCursor=null; tidak memakai 404. data.items berisi halaman saat ini, bukan jaminan seluruh koleksi sudah dimuat. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL09 [PROPOSED]** Respons listing tidak mengekspos secret voucher code/QR. Gunakan data.items[].id untuk GET /api/v1/me/vouchers/{voucherId}, dengan pemeriksaan kepemilikan server. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL10 [PROPOSED]** GET tidak membuat claim, tidak mengurangi stok, tidak redeem, dan tidak mengubah masa berlaku voucher. Tidak memerlukan Idempotency-Key atau request body. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL11 [PROPOSED]** Status dan serverTime adalah snapshot pada respons. Setelah kasir redeem atau waktu expiry terlewati, refresh listing/detail untuk membaca effective state terbaru. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL12 [PROPOSED]** Cookie session dilindungi HttpOnly dan SameSite=Lax, serta Secure pada HTTPS. Contoh localhost dan cookie di dokumen bukan environment/credential nyata. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL13 [PROPOSED]** Wallet merupakan data pribadi; rancangan menghindari shared/static cache. Usulan header Cache-Control: private, no-store mengikuti desain, tetapi belum dinyatakan sebagai response header pada OpenAPI ini. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL14 [PROPOSED]** Tidak ada parameter sort atau total-count yang didefinisikan pada kontrak ini. Urutan default dan detail konsistensi pagination ketika data berubah belum dirinci sebagai jaminan kontrak. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.
- **VL15 [PROPOSED]** Batas expiry eksklusif merupakan draft teknis. ⚠ Presisi 23:59 dan aturan multi-day masih belum disepakati; contoh timestamp tidak mengesahkan aturan bisnis tersebut. [SRC:openapi.ir.json; design.ir.json] confidence 0.5 — keputusan bisnis masih terbuka.
- **VL16 [PROPOSED]** Komponen error bersama di OpenAPI memuat contoh lintas operasi. Dokumen ini hanya memilih code yang relevan bagi listing voucher customer. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — perilaku rancangan, belum diuji.

## Acceptance checks — belum dieksekusi

- Session Rani hanya mengembalikan voucher milik Rani, bukan customer lain. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Tanpa session menghasilkan 401; role kasir/operator tanpa hak customer menghasilkan 403. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Filter ACTIVE/REDEEMED/EXPIRED hanya mengembalikan effective state yang cocok. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Customer tanpa voucher atau filter tanpa hasil menghasilkan 200 VOUCHERS_EMPTY. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- limit=0, limit=101, status tidak dikenal, atau cursor malformed menghasilkan 400. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Halaman lanjutan memakai cursor server dan filter sama; halaman terakhir nextCursor=null. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Voucher redeemed tetap berstatus REDEEMED setelah expiry. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Campaign selesai claim tetapi voucher belum expiry tetap ACTIVE jika belum redeemed. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Listing tidak memuat QR, secret code, password atau session token. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.

## Related APIs

- `POST /api/v1/campaigns/{campaignId}/claims` — menerbitkan voucher customer.
- `GET /api/v1/me/vouchers/{voucherId}` — membaca detail, secret code dan QR voucher milik customer.

[SRC:openapi.ir.json] confidence 0.8 — endpoint terkait dalam draft.
