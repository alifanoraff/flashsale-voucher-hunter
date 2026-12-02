---
id: "api:customer-voucher-detail"
type: "api"
title: "GET /api/v1/me/vouchers/{voucherId} — Customer Voucher Detail"
status: "PROPOSED"
sources: ["file:api/customer-voucher-listing.md", "file:diagram/class_diagram/services.puml", "file:diagram/class_diagram/domain.puml", "file:api/merchant-validation-api.md"]
confidence: 0.7
confidence_reason: "Ditulis dari dokumen API dan diagram lokal; rincian baru merupakan usulan, belum diuji ke server."
updated: "2026-12-02"
---

# GET /api/v1/me/vouchers/{voucherId} — Customer Voucher Detail

[PROPOSED] Kontrak draft, belum diuji ke server. Dokumen ini menurunkan field dan perilaku dari sumber lokal yang tercantum. OpenAPI sumber yang dirujuk dokumen lama tidak tersedia pada workspace; nama operation ID, kode respons baru, dan aturan tambahan di bawah merupakan usulan kontrak ini.

## Method dan endpoint

| Item | Nilai |
|---|---|
| Method | `GET` |
| Resource | `/me/vouchers/{voucherId}` |
| Endpoint aplikasi | `/api/v1/me/vouchers/{voucherId}` |
| Operation ID | `getVoucherPresentation` (usulan, mengikuti WalletService) |
| Authentication | Session cookie `fvh_session` |
| Role | `CUSTOMER` |
| Query parameters | Tidak ada |
| Request body | Tidak ada |
| Idempotency-Key | Tidak diperlukan |

## Path parameter

| Parameter | Tipe | Wajib | Aturan | Contoh |
|---|---|---|---|---|
| `voucherId` | string | Ya | ID opaque, panjang 1–80 karakter; bukan kode rahasia voucher. | `V-5001` |

## Request headers

| Header | Kebutuhan | Contoh |
|---|---|---|
| `Accept` | Disarankan | `application/json` |
| `Cookie` | Wajib | `fvh_session=example-customer-session` |

## Response headers

`Cache-Control: private, no-store` wajib pada seluruh respons endpoint ini (usulan). Respons JSON memakai `Content-Type: application/json`. HTTP 429 dan 503 menyertakan `Retry-After` dalam detik.

## Example request

```http
GET /api/v1/me/vouchers/V-5001 HTTP/1.1
Host: localhost:3000
Accept: application/json
Cookie: fvh_session=example-customer-session
```

## HTTP outcomes

| HTTP | Code | Kondisi |
|---|---|---|
| 200 | `VOUCHER_FOUND` | Voucher milik customer ditemukan, termasuk status REDEEMED atau EXPIRED. |
| 400 | `REQUEST_INVALID` | Format atau panjang voucherId tidak valid; query yang tidak dikenal ditolak. |
| 401 | `UNAUTHENTICATED` | Session tidak ada, tidak valid, atau expired. |
| 403 | `FORBIDDEN` | Role bukan CUSTOMER. |
| 404 | `RESOURCE_NOT_FOUND` | Voucher tidak ditemukan atau bukan milik customer yang login; respons dibuat sama. |
| 429 | `RATE_LIMITED` | Terlalu banyak request; ikuti Retry-After. |
| 500 | `SERVER_ERROR` | Kesalahan internal, termasuk kegagalan mengambil protected code. |
| 503 | `TEMPORARILY_UNAVAILABLE` | Layanan sementara tidak tersedia; ikuti Retry-After. |

## Example responses

### HTTP 200 — VOUCHER_FOUND

```json
{
  "code": "VOUCHER_FOUND",
  "message": "Get customer voucher detail.",
  "data": {
    "id": "V-5001",
    "campaignId": "C-1001",
    "campaignTitle": "Lunch Rush – Pizza 50%",
    "merchantName": "Pizza Palazzo",
    "status": "ACTIVE",
    "claimedAt": "2026-12-02T11:00:07+07:00",
    "expiresAt": "2026-12-02T23:59:00+07:00",
    "redeemedAt": null,
    "code": "PZ-LR50-8F3K-2Q9X",
    "qrValue": "PZ-LR50-8F3K-2Q9X",
    "minTransactionIdr": 100000,
    "participatingOutletIds": [
      "O-0101"
    ]
  },
  "requestId": "req-voucher-found",
  "serverTime": "2026-12-02T12:00:00+07:00"
}
```

### HTTP 400 — REQUEST_INVALID

```json
{
  "code": "REQUEST_INVALID",
  "message": "Request fields or headers are invalid.",
  "data": null,
  "requestId": "req-request-invalid",
  "serverTime": "2026-12-02T12:00:00+07:00"
}
```

### HTTP 401 — UNAUTHENTICATED

```json
{
  "code": "UNAUTHENTICATED",
  "message": "Sign in to continue.",
  "data": null,
  "requestId": "req-unauthenticated",
  "serverTime": "2026-12-02T12:00:00+07:00"
}
```

### HTTP 403 — FORBIDDEN

```json
{
  "code": "FORBIDDEN",
  "message": "This action is outside your access scope.",
  "data": null,
  "requestId": "req-forbidden",
  "serverTime": "2026-12-02T12:00:00+07:00"
}
```

### HTTP 404 — RESOURCE_NOT_FOUND

```json
{
  "code": "RESOURCE_NOT_FOUND",
  "message": "Resource not found.",
  "data": null,
  "requestId": "req-resource-not-found",
  "serverTime": "2026-12-02T12:00:00+07:00"
}
```

### HTTP 429 — RATE_LIMITED

Response header: `Retry-After: 2`.

```json
{
  "code": "RATE_LIMITED",
  "message": "Too many requests; retry after the indicated delay.",
  "data": null,
  "requestId": "req-rate-limited",
  "serverTime": "2026-12-02T12:00:00+07:00"
}
```

### HTTP 500 — SERVER_ERROR

```json
{
  "code": "SERVER_ERROR",
  "message": "An unexpected error occurred.",
  "data": null,
  "requestId": "req-server-error",
  "serverTime": "2026-12-02T12:00:00+07:00"
}
```

### HTTP 503 — TEMPORARILY_UNAVAILABLE

Response header: `Retry-After: 2`.

```json
{
  "code": "TEMPORARILY_UNAVAILABLE",
  "message": "The service is temporarily unavailable.",
  "data": null,
  "requestId": "req-temporarily-unavailable",
  "serverTime": "2026-12-02T12:00:00+07:00"
}
```

## Response fields

Seluruh field berikut wajib hadir pada sukses. Error memakai `data: null` dan envelope yang sama. `VoucherPresentation` mewarisi field `Voucher` sesuai diagram services.

| Field | Tipe | Keterangan |
|---|---|---|
| `code` | string | Kode hasil envelope; berbeda dari `data.code`. |
| `message` | string | Pesan untuk pembaca; client menggunakan code untuk menentukan perilaku. |
| `data` | VoucherPresentation / null | Detail pada sukses; null pada error. |
| `requestId` | string | ID korelasi request. |
| `serverTime` | string (date-time) | Waktu snapshot server, RFC3339 dengan zona waktu. |
| `data.id` | string | ID voucher. |
| `data.campaignId` | string | ID campaign penerbit. |
| `data.campaignTitle` | string | Judul promo. |
| `data.merchantName` | string | Nama merchant. |
| `data.status` | enum | ACTIVE, REDEEMED, EXPIRED. |
| `data.claimedAt` | string (date-time) | Waktu penerbitan voucher. |
| `data.expiresAt` | string (date-time) | Batas berlaku eksklusif. |
| `data.redeemedAt` | string (date-time) / null | Waktu redeem sukses; null jika belum digunakan. |
| `data.code` | string | Kode rahasia readable untuk input manual, 8–256 karakter. |
| `data.qrValue` | string | Payload teks yang dienkode client menjadi QR; bukan URL gambar. |
| `data.minTransactionIdr` | integer | Minimum transaksi, rupiah utuh, 0–1000000000000. |
| `data.participatingOutletIds` | array<string> | ID outlet yang menerima voucher sesuai scope campaign. |

## Business rules dan keamanan

- **VD01** Identitas customer berasal dari session. Lookup wajib dibatasi `voucherId` dan pemilik di server sebelum kode dibuka; tidak menerima customerId dari client.
- **VD02** Voucher customer lain dan voucher tidak dikenal sama-sama menghasilkan 404 dengan pesan generik. Role salah menghasilkan 403 sebelum lookup.
- **VD03** ACTIVE berarti belum redeemed dan waktu server < expiresAt. EXPIRED berarti belum redeemed dan waktu server >= expiresAt. Voucher redeemed tetap REDEEMED setelah expiry.
- **VD04** Berakhirnya periode claim campaign tidak otomatis membuat voucher EXPIRED. Status dihitung memakai masa berlaku voucher dan waktu server.
- **VD05 [USULAN]** Field code dan qrValue tetap dikembalikan kepada pemilik untuk ketiga status agar bentuk VoucherPresentation konsisten. UI hanya menampilkan QR/kode untuk penggunaan ketika ACTIVE; server merchant tetap memeriksa eligibility ulang.
- **VD06 [USULAN]** qrValue sama persis dengan code pada kontrak ini, dapat langsung dikirim sebagai code ke API validate, panjang 8–256 karakter. Client tidak mengubah kapitalisasi/spasi token. Format QR bertanda tangan atau URL membutuhkan revisi kontrak.
- **VD07** Ambil kode dari protectedCode melalui jalur server yang berwenang; jangan kirim codeHash, protectedCode, password, cookie, atau kunci enkripsi. Jangan mencatat code/qrValue ke log, analytics, atau URL.
- **VD08** GET tidak claim, redeem, memperpanjang expiry, atau mengurangi stok. Snapshot ACTIVE tidak mereservasi voucher; validasi dan redeem dapat menolak setelahnya.
- **VD09 [USULAN]** Parameter query yang tidak dikenal ditolak 400. Tidak ada request body maupun kebutuhan trusted Origin untuk GET ini; cookie mengikuti HttpOnly, SameSite=Lax, dan Secure pada HTTPS.
- **VD10** Participating outlets dan presisi expiry tetap mengikuti proposal bisnis pada dokumen existing; contoh waktu dan outlet bukan persetujuan aturan bisnis final.

## Read flow

1. Validasi session dan role CUSTOMER.
2. Validasi path dan query; lookup voucher dalam scope pemilik.
3. Hitung effective status pada snapshot waktu server, baca campaign/outlet yang berhak ditampilkan, dan buka protected code.
4. Bentuk VoucherPresentation dan kirim dengan no-store. Bila kode gagal dibuka, kembalikan 500 tanpa payload detail parsial.

## Acceptance checks — belum dieksekusi

- Pemilik mendapat seluruh field VoucherPresentation; code dan qrValue dapat dipakai sebagai input validate.
- Customer lain dan ID yang tidak ditemukan mendapat 404 dengan bentuk/pesan generik yang sama tanpa secret.
- Tanpa session → 401; role merchant/operator → 403; ID >80 karakter atau query asing → 400.
- ACTIVE, EXPIRED, dan REDEEMED mengikuti waktu server; REDEEMED tetap bertahan setelah expiresAt.
- Tepat pada expiresAt, voucher yang belum redeemed menjadi EXPIRED; campaign selesai claim tidak mengubah aturan ini.
- Ketiga status dapat dibaca pemilik; UI tidak menawarkan penggunaan untuk REDEEMED/EXPIRED.
- Seluruh respons memuat Cache-Control private, no-store; kode tidak muncul di log atau URL.
- Request berulang tidak mengubah voucher/stok; kegagalan dekripsi → 500 tanpa secret atau data parsial.

## Related APIs dan sumber lokal

- [Customer voucher listing](customer-voucher-listing.md) — `GET /api/v1/me/vouchers`.
- [Voucher claiming](voucher-claims.md) — `POST /api/v1/campaigns/{campaignId}/claims`.
- [Merchant validation](merchant-validation-api.md) — `POST /api/v1/merchant/vouchers/validate`.
- [Service DTO](../diagram/class_diagram/services.puml) — VoucherPresentation dan pewarisan Voucher.
- [Domain](../diagram/class_diagram/domain.puml) — kepemilikan, protectedCode, dan effective status.
