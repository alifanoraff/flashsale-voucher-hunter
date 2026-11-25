---
id: "api:merchant-redemption"
type: "api"
title: "POST /api/v1/merchant/vouchers/{voucherId}/redeem — Merchant Redemption"
status: "PROPOSED"
sources: ["user:2026-11-25", "file:openapi.ir.json#/paths/~1api~1v1~1merchant~1vouchers~1{voucherId}~1redeem/post", "file:design.ir.json"]
confidence: 0.8
confidence_reason: "Endpoint mengikuti permintaan pengguna; payload dan aturan berasal dari kontrak draft, belum diuji ke server."
updated: "2026-11-25"
---

# POST /api/v1/merchant/vouchers/{voucherId}/redeem — Merchant Redemption

[PROPOSED] [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft, belum diuji ke server.

## Method dan endpoint

| Item | Nilai |
|---|---|
| Method | `POST` |
| Resource | `/merchant/vouchers/{id}/redeem` |
| Endpoint aplikasi | `/api/v1/merchant/vouchers/{voucherId}/redeem` |
| Operation ID | `redeemVoucher` |
| Authentication | Session cookie `fvh_session` |
| Role | `CASHIER`, `MERCHANT_MANAGER` |
| Body | JSON wajib |
| Query parameters | Tidak ada |
| Idempotency-Key | Wajib |

`{id}` memakai nama `{voucherId}` pada OpenAPI. Route `/redeem` mengikuti permintaan pengguna dan menggantikan `/redemptions` pada draft, tanpa membuat alias kedua. [SRC:user:2026-11-25; openapi.ir.json] confidence 1.0 — penamaan diminta eksplisit.

## Path parameter

| Parameter | Tipe | Wajib | Aturan | Contoh |
|---|---|---|---|---|
| `voucherId` | string | Ya | ID voucher opaque, 1–80 karakter; bukan readable code | `V-5001` |

## Request headers

| Header | Kebutuhan | Contoh |
|---|---|---|
| `Accept` | Disarankan | `application/json` |
| `Content-Type` | Wajib | `application/json` |
| `Cookie` | Wajib untuk autentikasi | `fvh_session=example-merchant-session` |
| `Origin` | Wajib lolos trusted Origin | `http://localhost:3000` |
| `Idempotency-Key` | Wajib; 16–128 karakter | `rdm-dewi-v5001-20261125-01` |

[SRC:openapi.ir.json; design.ir.json#AP02-AP04] confidence 0.8 — rancangan akses dan retry.

## Request body

| Field | Tipe | Wajib | Aturan |
|---|---|---|---|
| `outletId` | string | Ya | Outlet redeem; server memeriksa membership dan participating outlets |
| `billAmountIdr` | integer | Ya | Integer rupiah, 0–1000000000000; memenuhi minimum campaign |

Field tambahan ditolak (`additionalProperties: false`). Dasar nominal sebelum diskon/pajak/service masih usulan belum disetujui. [SRC:openapi.ir.json; design.ir.json#BR03] confidence 0.5 — schema draft mengikuti aturan bisnis yang terbuka.

## Example request

```http
POST /api/v1/merchant/vouchers/V-5001/redeem HTTP/1.1
Host: localhost:3000
Accept: application/json
Content-Type: application/json
Origin: http://localhost:3000
Cookie: fvh_session=example-merchant-session
Idempotency-Key: rdm-dewi-v5001-20261125-01

{
  "outletId": "O-0101",
  "billAmountIdr": 128000
}
```

Cookie dan Host adalah ilustrasi; bukan credential atau server nyata.

## HTTP outcomes

| HTTP | Code | Kondisi |
|---|---|---|
| 201 | `REDEEMED` | Redemption baru berhasil dicatat; voucher berubah menjadi REDEEMED. |
| 200 | `REDEMPTION_REPLAYED` | Intent yang sama sudah sukses; data redemption sebelumnya dikembalikan tanpa penggunaan tambahan. |
| 400 | `REQUEST_INVALID` | Path, body atau Idempotency-Key tidak valid/hilang. |
| 401 | `UNAUTHENTICATED` | Session hilang, tidak valid atau expired. |
| 403 | `FORBIDDEN` | Role/scope merchant/outlet tidak sesuai atau trusted Origin gagal. |
| 404 | `RESOURCE_NOT_FOUND` | Voucher/resource tidak ditemukan atau tidak dapat diekspos dalam scope akses. |
| 409 | `ALREADY_REDEEMED` | Voucher sudah digunakan; request baru tidak dapat membuat redemption lagi. |
| 409 | `VOUCHER_EXPIRED` | Voucher mencapai atau melewati expiry saat eligibility diperiksa ulang. |
| 409 | `IDEMPOTENCY_CONFLICT` | Key sama dipakai untuk voucher/path atau payload berbeda. |
| 409 | `REQUEST_IN_PROGRESS` | Intent dengan key sama masih diproses; retry memakai key yang sama. |
| 422 | `BELOW_MINIMUM` | Tagihan belum memenuhi minimum campaign. |
| 429 | `RATE_LIMITED` | Request terlalu banyak; ikuti Retry-After. |
| 500 | `SERVER_ERROR` | Kesalahan internal; jangan menganggap redemption gagal atau berhasil tanpa rekonsiliasi. |
| 503 | `TEMPORARILY_UNAVAILABLE` | Layanan sementara tidak tersedia; retry key sama setelah Retry-After. |

[SRC:openapi.ir.json; design.ir.json] confidence 0.8 — outcome draft untuk redeem.

## Example responses

### HTTP 201 — REDEEMED

Redemption baru berhasil dicatat; voucher berubah menjadi REDEEMED.

```json
{
  "code": "REDEEMED",
  "message": "Redeem a voucher.",
  "data": {
    "id": "R-7001",
    "voucherId": "V-5001",
    "outletId": "O-0101",
    "staffId": "U-3001",
    "billAmountIdr": 128000,
    "redeemedAt": "2026-11-25T12:41:03+07:00"
  },
  "requestId": "req-redeemed",
  "serverTime": "2026-11-25T12:41:03+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/REDEEMED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 200 — REDEMPTION_REPLAYED

Intent yang sama sudah sukses; data redemption sebelumnya dikembalikan tanpa penggunaan tambahan.

```json
{
  "code": "REDEMPTION_REPLAYED",
  "message": "Redeem a voucher.",
  "data": {
    "id": "R-7001",
    "voucherId": "V-5001",
    "outletId": "O-0101",
    "staffId": "U-3001",
    "billAmountIdr": 128000,
    "redeemedAt": "2026-11-25T12:41:03+07:00"
  },
  "requestId": "req-redemption-replayed",
  "serverTime": "2026-11-25T12:41:03+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/REDEMPTION_REPLAYED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 400 — REQUEST_INVALID

Path, body atau Idempotency-Key tidak valid/hilang.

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

Session hilang, tidak valid atau expired.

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

Role/scope merchant/outlet tidak sesuai atau trusted Origin gagal.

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

Voucher/resource tidak ditemukan atau tidak dapat diekspos dalam scope akses.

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

### HTTP 409 — ALREADY_REDEEMED

Voucher sudah digunakan; request baru tidak dapat membuat redemption lagi.

```json
{
  "code": "ALREADY_REDEEMED",
  "message": "Voucher has already been redeemed.",
  "data": null,
  "requestId": "req-already-redeemed",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/ALREADY_REDEEMED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 409 — VOUCHER_EXPIRED

Voucher mencapai atau melewati expiry saat eligibility diperiksa ulang.

```json
{
  "code": "VOUCHER_EXPIRED",
  "message": "Voucher has expired.",
  "data": null,
  "requestId": "req-voucher-expired",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/VOUCHER_EXPIRED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 409 — IDEMPOTENCY_CONFLICT

Key sama dipakai untuk voucher/path atau payload berbeda.

```json
{
  "code": "IDEMPOTENCY_CONFLICT",
  "message": "Key was used with a different request.",
  "data": null,
  "requestId": "req-idempotency-conflict",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/IDEMPOTENCY_CONFLICT] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 409 — REQUEST_IN_PROGRESS

Intent dengan key sama masih diproses; retry memakai key yang sama.

```json
{
  "code": "REQUEST_IN_PROGRESS",
  "message": "Request is still being processed; retry with the same key.",
  "data": null,
  "requestId": "req-request-in-progress",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/REQUEST_IN_PROGRESS] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 422 — BELOW_MINIMUM

Tagihan belum memenuhi minimum campaign.

```json
{
  "code": "BELOW_MINIMUM",
  "message": "Bill amount is below the campaign minimum.",
  "data": null,
  "requestId": "req-below-minimum",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/BELOW_MINIMUM] confidence 0.8 — payload ilustratif, bukan respons live.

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

[SRC:openapi.ir.json#/components/examples/RATE_LIMITED] confidence 0.8 — payload ilustratif, bukan respons live.

### HTTP 500 — SERVER_ERROR

Kesalahan internal; jangan menganggap redemption gagal atau berhasil tanpa rekonsiliasi.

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

Layanan sementara tidak tersedia; retry key sama setelah Retry-After.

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

Field `data.*` berlaku pada respons sukses; respons error memakai `data: null`. [SRC:openapi.ir.json] confidence 0.8 — bentuk envelope draft.

| Field | Tipe | Keterangan |
|---|---|---|
| `code` | string | REDEEMED untuk hasil baru, REDEMPTION_REPLAYED untuk retry sukses; kode error untuk penolakan. |
| `message` | string | Pesan hasil yang dapat dibaca manusia. |
| `data` | Redemption / null | Object redemption pada sukses; null pada error. |
| `requestId` | string | ID korelasi request/audit. |
| `serverTime` | string (date-time) | Timestamp snapshot respons, RFC3339. |
| `data.id` | string | Redemption identifier. |
| `data.voucherId` | string | Redeemed voucher. |
| `data.outletId` | string | Redeeming outlet. |
| `data.staffId` | string | Authenticated redeeming staff. |
| `data.billAmountIdr` | integer | Whole Indonesian rupiah before discounts, tax and service charges. |
| `data.redeemedAt` | string (date-time) | Commit-time redemption timestamp. |

[SRC:openapi.ir.json#/components/schemas/Redemption] confidence 0.8 — schema respons draft.

## Business rules, concurrency dan idempotency

- **MR01 [PROPOSED]** Customer tidak dapat redeem sendiri. Hanya CASHIER atau MERCHANT_MANAGER dengan membership merchant/outlet yang sesuai boleh melakukan konfirmasi. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR02 [PROPOSED]** voucherId adalah ID voucher, bukan readable code atau ID redemption. Biasanya ID diperoleh dari data.voucher.id pada hasil POST /api/v1/merchant/vouchers/validate. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR03 [PROPOSED]** Validasi sebelumnya adalah langkah UX, bukan reservasi atau jaminan redeem. Kontrak tidak membawa validationId; server harus memeriksa ulang seluruh syarat tanpa mempercayai hasil validasi client. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR04 [PROPOSED]** Body hanya outletId dan billAmountIdr. staffId, merchantId dan role ditentukan dari session/membership, bukan payload client. Field tambahan ditolak. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR05 [PROPOSED]** billAmountIdr wajib integer rupiah, minimum 0 dan maksimum 1000000000000 sesuai schema MoneyIdr. Negatif/pecahan/tipe string ditolak 400. Nilai valid secara schema tetapi di bawah minimum transaksi ditolak 422 BELOW_MINIMUM. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR06 [PROPOSED]** ⚠ Dasar nominal sebelum diskon, pajak dan service serta input manual kasir adalah usulan belum disetujui. Contoh 128000 mengikuti cabang desain tersebut, bukan persetujuan aturan bisnis. [SRC:openapi.ir.json; design.ir.json] confidence 0.5 — aturan bisnis belum final.
- **MR07 [PROPOSED]** Lock voucher FOR UPDATE, ambil waktu database setelah lock, kemudian cek ACTIVE, expiry, merchant, outlet dan minimum transaksi. Saat now >= expiresAt, voucher ditolak sesuai aturan expiry eksklusif draft. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR08 [PROPOSED]** Campaign yang sudah melewati periode claim tidak otomatis menolak voucher terbit. Selama voucher belum expiry dan syarat lain valid, redemption masih dapat dilakukan. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR09 [PROPOSED]** Dalam satu transaksi: buat satu Redemption sukses, ubah voucher menjadi REDEEMED, simpan activity dan hasil idempotency. Commit sebelum mengirim respons sukses. Kegagalan transaksi menggagalkan seluruh perubahan tersebut. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR10 [PROPOSED]** UNIQUE Redemption(voucherId) dan row lock memastikan paling banyak satu sukses ketika dua terminal redeem bersamaan. Request lain dengan intent baru menerima ALREADY_REDEEMED. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR11 [PROPOSED]** Idempotency-Key wajib 16–128 karakter. Scope adalah actor + operation + key, dengan fingerprint path dan body kanonis. Retry intent yang sama harus menggunakan voucher, nominal, outlet dan key yang sama. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR12 [PROPOSED]** Replay sukses menghasilkan HTTP 200 REDEMPTION_REPLAYED dan data redemption yang sama. Autentikasi dan scope tetap diperiksa. Key sama dengan body/path berbeda menghasilkan IDEMPOTENCY_CONFLICT. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR13 [PROPOSED]** REQUEST_IN_PROGRESS berarti intent lain dengan key sama belum selesai. Setelah timeout/5xx, retry key sama untuk memastikan hasil, bukan membuat key baru yang dapat mengubah intent. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR14 [PROPOSED]** Retensi hasil idempotency draft adalah 24 jam. Penolakan domain final dapat disimpan untuk key yang sama; 5xx bukan hasil final. Bila kasir memperbaiki nominal setelah hasil BELOW_MINIMUM yang sudah final, gunakan key baru untuk intent baru. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR15 [PROPOSED]** Redeem tidak mengubah issuedCount atau mengembalikan voucher ke alokasi campaign; voucher sudah diterbitkan saat claim. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR16 [PROPOSED]** Penolakan expired, already redeemed atau below minimum tidak membuat Redemption sukses dan tidak menghabiskan voucher ACTIVE yang masih eligible. Attempt tetap dapat dicatat dalam Activity. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR17 [PROPOSED]** Cancel di UI sebelum Confirm tidak memanggil redeem dan tidak mengubah voucher. Draft tidak menyediakan pembatalan/reversal setelah redemption berhasil. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR18 [PROPOSED]** API ini memvalidasi entitlement dan mencatat tagihan; tidak menerima pembayaran, tidak menghitung payable/final discount, tidak memanggil payment gateway dan tidak menyelesaikan transaksi POS. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR19 [PROPOSED]** Cookie memakai HttpOnly, SameSite=Lax dan Secure pada HTTPS. JSON mutation memerlukan trusted Origin. Jangan menulis full voucher token, password atau session ke activity log. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.
- **MR20 [PROPOSED]** ⚠ Participating outlets, pembatasan kasir/outlet dan presisi expiry masih proposal bisnis. Rancangan ini memakai scope outlet dan expiry eksklusif sampai baseline disepakati. [SRC:openapi.ir.json; design.ir.json] confidence 0.5 — aturan bisnis belum final.
- **MR21 [PROPOSED]** Sesuai permintaan pengguna, path kanonis menjadi /api/v1/merchant/vouchers/{voucherId}/redeem. Nama /redemptions pada draft sebelumnya diganti; tidak menyatakan kedua route aktif sebagai alias. [SRC:user:2026-11-25] confidence 1 — keputusan penamaan pengguna.
- **MR22 [PROPOSED]** Komponen error bersama OpenAPI berisi contoh lintas operasi. Dokumen ini hanya memakai code relevan untuk redeem; SOLD_OUT/CLAIM_LIMIT_REACHED bukan alasan menolak voucher yang sudah terbit. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan belum diuji.

## Transaction flow

1. Periksa session, role, Origin, path, body dan Idempotency-Key. [SRC:design.ir.json#RD02-RD04] confidence 0.8 — alur rancangan.
2. Mulai transaksi; reserve intent sesuai actor/operation/key dan bandingkan fingerprint. [SRC:design.ir.json#RD02-RD04] confidence 0.8 — alur rancangan.
3. Jika hasil sudah ada, replay data tersimpan; jika konflik atau in progress, jangan membuat redemption baru. [SRC:design.ir.json#RD02-RD04] confidence 0.8 — alur rancangan.
4. Periksa membership, lock voucher FOR UPDATE dan ambil waktu database setelah lock. [SRC:design.ir.json#RD02-RD04] confidence 0.8 — alur rancangan.
5. Periksa ulang state, expiry, merchant, outlet dan minimum tagihan. [SRC:design.ir.json#RD02-RD04] confidence 0.8 — alur rancangan.
6. Jika ditolak, catat attempt/domain outcome tanpa Redemption sukses; commit hasil penolakan. [SRC:design.ir.json#RD02-RD04] confidence 0.8 — alur rancangan.
7. Jika eligible, insert Redemption dengan unique voucherId, update state voucher, serta simpan activity dan hasil intent. [SRC:design.ir.json#RD02-RD04] confidence 0.8 — alur rancangan.
8. Commit seluruh perubahan sebelum mengirim 201 REDEEMED. Jika DB gagal, rollback. [SRC:design.ir.json#RD02-RD04] confidence 0.8 — alur rancangan.

## Acceptance checks — belum dieksekusi

- Voucher ACTIVE, outlet/merchant sesuai, belum expiry dan bill Rp128.000 >= minimum Rp100.000 → 201 REDEEMED. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Bill Rp99.999 dengan minimum Rp100.000 → 422 BELOW_MINIMUM; bill tepat Rp100.000 memenuhi minimum. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Dua terminal mengonfirmasi voucher sama dengan key berbeda → paling banyak satu sukses; yang lain ALREADY_REDEEMED. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Retry voucher/body/key sama setelah sukses → 200 REDEMPTION_REPLAYED, data.id sama, hanya satu redemption. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Key sama tetapi bill/outlet/voucher berbeda → 409 IDEMPOTENCY_CONFLICT. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Validasi semula valid tetapi voucher expired/dipakai terminal lain sebelum Confirm → redeem ditolak setelah pemeriksaan ulang. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Klaim campaign tutup 12:15, expiry 23:59, redeem 12:41 dengan syarat lain valid → dapat sukses. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Session customer atau outlet di luar scope tidak dapat redeem. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Kegagalan database di tengah transaksi tidak boleh menyisakan state REDEEMED tanpa Redemption sukses atau sebaliknya. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.
- Stok issued/remaining campaign tidak berubah karena redeem. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kriteria implementasi.

## Related APIs

- `POST /api/v1/merchant/vouchers/validate` — lookup QR/readable code dan eligibility snapshot.
- `GET /api/v1/merchant/activities` — riwayat redeem/attempts sesuai scope.
- `GET /api/v1/me/vouchers` — status voucher terbaru bagi customer pemilik.

[SRC:openapi.ir.json] confidence 0.8 — endpoint terkait dalam draft.
