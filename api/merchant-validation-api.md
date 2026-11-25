---
id: "api:merchant-validation"
type: "api"
title: "POST /api/v1/merchant/vouchers/validate — Merchant Validation"
status: "PROPOSED"
sources: ["file:openapi.ir.json#/paths/~1api~1v1~1merchant~1vouchers~1validate/post", "file:design.ir.json"]
confidence: 0.8
confidence_reason: "Kontrak mengikuti OpenAPI draft; belum diuji ke server atau scanner nyata."
updated: "2026-11-25"
---

# POST /api/v1/merchant/vouchers/validate — Merchant Validation

[PROPOSED] [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — draft, belum diuji ke server.

## Method dan endpoint

| Item | Nilai |
|---|---|
| Method | `POST` |
| Resource | `/merchant/vouchers/validate` |
| Endpoint aplikasi | `/api/v1/merchant/vouchers/validate` |
| Operation ID | `validateVoucher` |
| Authentication | Session cookie `fvh_session` |
| Role | `CASHIER`, `MERCHANT_MANAGER` |
| Path / query parameters | Tidak ada |
| Body | JSON wajib |
| Idempotency-Key | Tidak didefinisikan untuk validate |

## Request headers

| Header | Kebutuhan | Contoh |
|---|---|---|
| `Accept` | Disarankan | `application/json` |
| `Content-Type` | Wajib untuk JSON body | `application/json` |
| `Cookie` | Wajib untuk autentikasi | `fvh_session=example-merchant-session` |
| `Origin` | Wajib lolos trusted Origin | `http://localhost:3000` |

[SRC:openapi.ir.json; design.ir.json#AP02-AP03] confidence 0.8 — rancangan akses merchant.

## Request body

| Field | Tipe | Wajib | Aturan |
|---|---|---|---|
| `code` | string | Ya | Hasil QR scan atau kode manual, panjang 8–256 karakter |
| `outletId` | string | Ya | Outlet tempat validasi; akses membership diperiksa server |

Field tambahan ditolak (`additionalProperties: false`). [SRC:openapi.ir.json#/components/schemas/ValidationInput] confidence 0.8 — schema draft.

## Example request

```http
POST /api/v1/merchant/vouchers/validate HTTP/1.1
Host: localhost:3000
Accept: application/json
Content-Type: application/json
Origin: http://localhost:3000
Cookie: fvh_session=example-merchant-session

{
  "code": "PZ-LR50-8F3K-2Q9X",
  "outletId": "O-0101"
}
```

## HTTP outcomes

| HTTP | Code / reason | Kondisi |
|---|---|---|
| 200 | `VALIDATION_COMPLETED` / `VALID` | Voucher eligible pada saat validasi; kasir dapat melanjutkan ke input tagihan dan konfirmasi redeem. |
| 200 | `VALIDATION_COMPLETED` / `INVALID_CODE` | Kode voucher tidak dikenal. |
| 200 | `VALIDATION_COMPLETED` / `EXPIRED` | Voucher belum redeemed tetapi masa berlakunya telah berakhir. |
| 200 | `VALIDATION_COMPLETED` / `ALREADY_REDEEMED` | Voucher sudah berhasil digunakan. |
| 200 | `VALIDATION_COMPLETED` / `NOT_HONOURED` | Voucher bukan untuk merchant atau outlet dalam konteks validasi. |
| 400 | `REQUEST_INVALID` | Body, tipe input atau panjang code tidak valid; field tambahan tidak diperbolehkan. |
| 401 | `UNAUTHENTICATED` | Session tidak ada, tidak valid, atau expired. |
| 403 | `FORBIDDEN` | Role bukan staf merchant yang diizinkan, outlet di luar scope staf, atau trusted Origin gagal. |
| 404 | `RESOURCE_NOT_FOUND` | Resource konteks tidak ditemukan; rincian kasus belum didefinisikan dalam operasi draft. Bukan hasil lookup kode voucher yang tidak dikenal. |
| 429 | `RATE_LIMITED` | Terlalu banyak percobaan validasi; ikuti Retry-After. |
| 500 | `SERVER_ERROR` | Kesalahan internal; hasil validasi tidak tersedia. |
| 503 | `TEMPORARILY_UNAVAILABLE` | Layanan sementara tidak tersedia; ikuti Retry-After. |

[SRC:openapi.ir.json; design.ir.json] confidence 0.8 — outcome kontrak; pemicu spesifik 404 masih perlu dirinci.

## Example responses

### HTTP 200 — VALID

Voucher eligible pada saat validasi; kasir dapat melanjutkan ke input tagihan dan konfirmasi redeem.

```json
{
  "code": "VALIDATION_COMPLETED",
  "message": "Validate a voucher.",
  "data": {
    "eligible": true,
    "reason": "VALID",
    "voucher": {
      "id": "V-5001",
      "campaignId": "C-1001",
      "campaignTitle": "Lunch Rush – Pizza 50%",
      "merchantName": "Pizza Palazzo",
      "status": "ACTIVE",
      "claimedAt": "2026-11-25T12:00:07+07:00",
      "expiresAt": "2026-11-25T23:59:00+07:00",
      "redeemedAt": null
    },
    "minTransactionIdr": 100000,
    "validatedAt": "2026-11-25T12:40:50+07:00"
  },
  "requestId": "req-validation-completed",
  "serverTime": "2026-11-25T12:40:50+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/VALIDATION_COMPLETED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 200 — INVALID_CODE

Kode voucher tidak dikenal.

```json
{
  "code": "VALIDATION_COMPLETED",
  "message": "Validate a voucher.",
  "data": {
    "eligible": false,
    "reason": "INVALID_CODE",
    "voucher": null,
    "minTransactionIdr": null,
    "validatedAt": "2026-11-25T12:40:50+07:00"
  },
  "requestId": "req-validation-completed",
  "serverTime": "2026-11-25T12:40:50+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/ValidationINVALID_CODE] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 200 — EXPIRED

Voucher belum redeemed tetapi masa berlakunya telah berakhir.

```json
{
  "code": "VALIDATION_COMPLETED",
  "message": "Validate a voucher.",
  "data": {
    "eligible": false,
    "reason": "EXPIRED",
    "voucher": null,
    "minTransactionIdr": null,
    "validatedAt": "2026-11-25T12:40:50+07:00"
  },
  "requestId": "req-validation-completed",
  "serverTime": "2026-11-25T12:40:50+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/ValidationEXPIRED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 200 — ALREADY_REDEEMED

Voucher sudah berhasil digunakan.

```json
{
  "code": "VALIDATION_COMPLETED",
  "message": "Validate a voucher.",
  "data": {
    "eligible": false,
    "reason": "ALREADY_REDEEMED",
    "voucher": null,
    "minTransactionIdr": null,
    "validatedAt": "2026-11-25T12:40:50+07:00"
  },
  "requestId": "req-validation-completed",
  "serverTime": "2026-11-25T12:40:50+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/ValidationALREADY_REDEEMED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 200 — NOT_HONOURED

Voucher bukan untuk merchant atau outlet dalam konteks validasi.

```json
{
  "code": "VALIDATION_COMPLETED",
  "message": "Validate a voucher.",
  "data": {
    "eligible": false,
    "reason": "NOT_HONOURED",
    "voucher": null,
    "minTransactionIdr": null,
    "validatedAt": "2026-11-25T12:40:50+07:00"
  },
  "requestId": "req-validation-completed",
  "serverTime": "2026-11-25T12:40:50+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/ValidationNOT_HONOURED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 400 — REQUEST_INVALID

Body, tipe input atau panjang code tidak valid; field tambahan tidak diperbolehkan.

```json
{
  "code": "REQUEST_INVALID",
  "message": "Request fields or headers are invalid.",
  "data": null,
  "requestId": "req-request-invalid",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/REQUEST_INVALID] confidence 0.8 — payload ilustratif, bukan respons live.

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

[SRC:openapi.ir.json#/components/examples/UNAUTHENTICATED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 403 — FORBIDDEN

Role bukan staf merchant yang diizinkan, outlet di luar scope staf, atau trusted Origin gagal.

```json
{
  "code": "FORBIDDEN",
  "message": "This action is outside your access scope.",
  "data": null,
  "requestId": "req-forbidden",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/FORBIDDEN] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 404 — RESOURCE_NOT_FOUND

Resource konteks tidak ditemukan; rincian kasus belum didefinisikan dalam operasi draft. Bukan hasil lookup kode voucher yang tidak dikenal.

```json
{
  "code": "RESOURCE_NOT_FOUND",
  "message": "Resource not found.",
  "data": null,
  "requestId": "req-resource-not-found",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/RESOURCE_NOT_FOUND] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 429 — RATE_LIMITED

Terlalu banyak percobaan validasi; ikuti Retry-After.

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

[SRC:openapi.ir.json#/components/examples/RATE_LIMITED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 500 — SERVER_ERROR

Kesalahan internal; hasil validasi tidak tersedia.

```json
{
  "code": "SERVER_ERROR",
  "message": "An unexpected error occurred.",
  "data": null,
  "requestId": "req-server-error",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/SERVER_ERROR] confidence 0.8 — payload ilustratif, bukan respons live.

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

[SRC:openapi.ir.json#/components/examples/TEMPORARILY_UNAVAILABLE] confidence 0.8 — payload ilustratif, bukan respons live.

## Response fields

Pada error HTTP 4xx/5xx, `data` adalah null. Field `data.voucher.*` hanya tersedia ketika object voucher dikembalikan. [SRC:openapi.ir.json] confidence 0.8 — bentuk envelope.

| Field | Tipe | Keterangan |
|---|---|---|
| `code` | string | VALIDATION_COMPLETED ketika pemeriksaan domain selesai, termasuk hasil tidak eligible; error transport/input memakai kode error terkait. |
| `message` | string | Pesan hasil; client memakai data.eligible dan data.reason untuk outcome validasi. |
| `data` | object / null | Object hasil validasi pada HTTP 200; null pada error. |
| `data.eligible` | boolean | true hanya bila voucher eligible pada waktu pemeriksaan. |
| `data.reason` | string | VALID, INVALID_CODE, EXPIRED, ALREADY_REDEEMED, atau NOT_HONOURED. |
| `data.voucher` | Voucher / null | Detail voucher sesuai scope; semua contoh penolakan menggunakan null. |
| `data.minTransactionIdr` | integer / null | Minimum transaksi dalam integer rupiah; null jika tidak ditampilkan pada hasil penolakan. |
| `data.validatedAt` | string (date-time) | Waktu evaluasi eligibility dari server. |
| `requestId` | string | ID korelasi request dan audit. |
| `serverTime` | string (date-time) | Waktu snapshot respons; tidak lebih awal dari validatedAt. |
| `data.voucher.id` | string | Voucher identifier. Hanya ada bila data.voucher bukan null. |
| `data.voucher.campaignId` | string | Campaign identifier. Hanya ada bila data.voucher bukan null. |
| `data.voucher.campaignTitle` | string | Promotion title. Hanya ada bila data.voucher bukan null. |
| `data.voucher.merchantName` | string | Merchant name. Hanya ada bila data.voucher bukan null. |
| `data.voucher.status` | string | Effective entitlement state. Hanya ada bila data.voucher bukan null. |
| `data.voucher.claimedAt` | string | Time voucher was issued. Hanya ada bila data.voucher bukan null. |
| `data.voucher.expiresAt` | string | Exclusive voucher expiration. Hanya ada bila data.voucher bukan null. |
| `data.voucher.redeemedAt` | string / null | Successful redemption time, otherwise null. Hanya ada bila data.voucher bukan null. |

[SRC:openapi.ir.json#/components/schemas/ValidationResult; openapi.ir.json#/components/schemas/Voucher] confidence 0.8 — schema respons draft.

## Business rules dan keamanan

- **MV01 [PROPOSED]** Role yang diizinkan: CASHIER dan MERCHANT_MANAGER. Identitas staf/merchant berasal dari session dan membership server, bukan staffId/merchantId yang dikirim client. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV02 [PROPOSED]** Autentikasi dan akses outlet diperiksa sebelum lookup/menampilkan voucher. outletId dari request harus berada dalam membership yang diizinkan; outlet di luar scope ditolak 403. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV03 [PROPOSED]** code berisi hasil scan QR atau readable code manual. Schema meminta string panjang 8–256 karakter; outletId wajib string. Body tidak mengizinkan field tambahan. Aturan normalisasi case/spasi belum ditetapkan di kontrak; jangan mengubah token diam-diam. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV04 [PROPOSED]** HTTP 200 VALIDATION_COMPLETED berarti pemeriksaan selesai, bukan otomatis voucher bisa dipakai. Frontend wajib memeriksa data.eligible dan data.reason. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV05 [PROPOSED]** Voucher tidak dikenal memakai HTTP 200, eligible=false dan reason=INVALID_CODE. Voucher dari merchant/outlet yang tidak menerima menggunakan NOT_HONOURED, dengan voucher=null dan minTransactionIdr=null agar data customer tidak bocor lintas merchant. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV06 [PROPOSED]** Hasil valid berarti voucher ACTIVE, belum mencapai expiry dan diterima pada konteks merchant/outlet. Pemeriksaan minimum tagihan belum dilakukan: request validate tidak membawa billAmountIdr. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV07 [PROPOSED]** Validate tidak mengurangi stok, tidak mengubah state voucher, tidak membuat Redemption sukses, serta tidak mereservasi atau mengunci entitlement untuk kasir. Validation attempt tetap dicatat sebagai aktivitas. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV08 [PROPOSED]** Setelah hasil eligible=true, kasir memasukkan nominal dan mengonfirmasi lewat POST /api/v1/merchant/vouchers/{voucherId}/redemptions. Endpoint redeem wajib memeriksa ulang semua syarat saat transaksi commit. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV09 [PROPOSED]** Voucher dapat expired atau diredeem terminal lain setelah validasi. Hasil validate tidak menjamin redeem berikutnya berhasil. Cancel di UI setelah validasi tidak memakai voucher. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV10 [PROPOSED]** Campaign yang periode klaimnya telah berakhir masih dapat memiliki voucher valid. Eligibility redemption memakai masa berlaku voucher, bukan sekadar campaign live. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV11 [PROPOSED]** Tidak ada Idempotency-Key pada kontrak validate. Request berulang tidak menghabiskan voucher, tetapi dapat menghasilkan activity validation tambahan; jangan menganggap audit-nya tanpa duplikasi. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV12 [PROPOSED]** Input hanya code dan outletId; tidak menerima customerId, staffId, role atau billAmountIdr. Hasil yang ditampilkan kasir tidak memerlukan secret code atau QR dikembalikan lagi. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV13 [PROPOSED]** Cookie session mengikuti HttpOnly, SameSite=Lax dan Secure pada HTTPS. Mutation JSON memerlukan Content-Type application/json dan trusted Origin. Cookie/host localhost pada contoh adalah ilustrasi, bukan credential atau server nyata. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV14 [PROPOSED]** Validation lookup harus diberi rate limit dan audit tanpa full voucher token, password atau session. Jangan menggunakan cache eligibility lama sebagai dasar konfirmasi redeem. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan, belum diuji.
- **MV15 [PROPOSED]** ⚠ Aturan participating outlets dan presisi expiry masih proposal belum disetujui. Contoh payload menggambarkan cabang desain ini; tidak mengesahkan aturan bisnis tersebut. [SRC:openapi.ir.json; design.ir.json] confidence 0.5 — aturan/kontrak belum final.
- **MV16 [PROPOSED]** HTTP 404 ada di respons umum OpenAPI tetapi pemicu spesifik validate belum dirinci. Tetapkan resource konteks yang menggunakan 404 sebelum implementasi; jangan mengganti INVALID_CODE menjadi 404 tanpa memperbarui kontrak. [SRC:openapi.ir.json; design.ir.json] confidence 0.5 — aturan/kontrak belum final.

## Validation flow

1. Periksa session staf, role, trusted Origin, JSON DTO dan akses outlet. [SRC:design.ir.json#RD01; openapi.ir.json] confidence 0.8 — alur rancangan.
2. Lookup hash code dan baca voucher dalam scope merchant/outlet, effective state dan expiry memakai waktu server. [SRC:design.ir.json#RD01; openapi.ir.json] confidence 0.8 — alur rancangan.
3. Tentukan eligible/reason; hapus detail voucher/minimum transaksi dari hasil yang tidak boleh terungkap. [SRC:design.ir.json#RD01; openapi.ir.json] confidence 0.8 — alur rancangan.
4. Catat validation attempt dan outcome sesuai actor/outlet/requestId. [SRC:design.ir.json#RD01; openapi.ir.json] confidence 0.8 — alur rancangan.
5. Kembalikan HTTP 200 VALIDATION_COMPLETED untuk hasil domain; jangan mengubah state voucher. [SRC:design.ir.json#RD01; openapi.ir.json] confidence 0.8 — alur rancangan.

## Acceptance checks — belum dieksekusi

- Kode valid, merchant/outlet sesuai, voucher ACTIVE dan belum expired → 200, eligible=true, reason=VALID. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Kode berformat benar tetapi tidak dikenal → 200, eligible=false, reason=INVALID_CODE. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Voucher expired → 200, eligible=false, reason=EXPIRED. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Voucher sudah redeemed → 200, eligible=false, reason=ALREADY_REDEEMED. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Kode merchant lain → NOT_HONOURED tanpa detail voucher/customer. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- outletId di luar membership staf → 403 sebelum data voucher terungkap. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Session customer atau session hilang → 403 atau 401 tanpa perubahan voucher. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Input code terlalu pendek atau tambahan billAmountIdr → 400 REQUEST_INVALID. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Validasi berulang/Cancel tidak membuat Redemption sukses atau mengubah state voucher. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Validasi sukses lalu expiry/redeem terminal lain tidak membuat confirm redeem berikutnya otomatis berhasil. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.

## Related APIs

- `POST /api/v1/merchant/vouchers/{voucherId}/redemptions` — konfirmasi penggunaan voucher setelah input tagihan.
- `GET /api/v1/merchant/activities` — lihat validasi, redeem dan attempts sesuai scope.

[SRC:openapi.ir.json] confidence 0.8 — endpoint terkait dalam draft.
