---
id: "api:voucher-claiming"
type: "api"
title: "POST /api/v1/campaigns/{campaignId}/claims — Voucher Claiming"
status: "PROPOSED"
sources: ["file:openapi.ir.json#/paths/~1api~1v1~1campaigns~1{campaignId}~1claims/post", "file:design.ir.json"]
confidence: 0.8
confidence_reason: "Kontrak diturunkan dari OpenAPI dan rancangan transaksi; belum diuji pada server."
updated: "2026-11-25"
---

# POST /api/v1/campaigns/{campaignId}/claims — Voucher Claiming

[PROPOSED] [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — kontrak draft, belum diuji ke server.

## Method dan endpoint

| Item | Nilai |
|---|---|
| Method | `POST` |
| Resource | `/campaigns/{id}/claims` |
| Endpoint aplikasi | `/api/v1/campaigns/{campaignId}/claims` |
| Operation ID | `claimVoucher` |
| Authentication | Session cookie `fvh_session` |
| Role | `CUSTOMER` |
| Request body | Tidak ada |
| Query parameters | Tidak ada |

`{id}` pada kebutuhan menggunakan nama `{campaignId}` pada OpenAPI. [SRC:openapi.ir.json] confidence 0.8 — pemetaan kontrak draft.

## Path parameter

| Parameter | Tipe | Wajib | Aturan | Contoh |
|---|---|---|---|---|
| `campaignId` | string | Ya | ID opaque, panjang 1–80 karakter | `C-1001` |

## Request headers

| Header | Kebutuhan | Keterangan |
|---|---|---|
| `Accept` | Disarankan | `application/json` |
| `Cookie` | Wajib untuk autentikasi | Session `fvh_session` yang valid |
| `Idempotency-Key` | Wajib | 16–128 karakter; reuse untuk retry intent yang sama |
| `Origin` | Wajib lolos pemeriksaan trusted Origin | Contoh lokal: `http://localhost:3000` |

[SRC:openapi.ir.json#/components/parameters/IdempotencyKey; design.ir.json#AP02-AP04] confidence 0.8 — rancangan autentikasi dan mutation protection.

## Example request

```http
POST /api/v1/campaigns/C-1001/claims HTTP/1.1
Host: localhost:3000
Accept: application/json
Origin: http://localhost:3000
Cookie: fvh_session=example-opaque-session
Idempotency-Key: clm-rani-c1001-20261125-01
Content-Length: 0
```

Tidak mengirim JSON body. Cookie pada contoh bukan credential nyata. Host lokal tidak berarti server sedang berjalan. [SRC:design.ir.json] confidence 0.8 — contoh request draft.

## HTTP outcomes

| HTTP | Code | Kondisi |
|---|---|---|
| 201 | `CLAIM_CREATED` | Voucher baru berhasil diterbitkan; kuota berkurang satu. |
| 200 | `CLAIM_REPLAYED` | Retry intent yang sudah sukses; mengembalikan data voucher yang sama tanpa mengurangi kuota lagi. |
| 400 | `REQUEST_INVALID` | Path atau Idempotency-Key tidak valid/hilang. |
| 401 | `UNAUTHENTICATED` | Session tidak ada, expired, atau tidak valid. |
| 403 | `FORBIDDEN` | Role bukan CUSTOMER atau request melanggar pemeriksaan akses/Origin. |
| 404 | `RESOURCE_NOT_FOUND` | Campaign tidak ditemukan atau tidak dapat diakses melalui fungsi publik. |
| 409 | `CAMPAIGN_NOT_LIVE` | Campaign belum dibuka, sudah ditutup, atau tidak dapat diklaim. |
| 409 | `SOLD_OUT` | Seluruh alokasi campaign sudah diterbitkan. |
| 409 | `CLAIM_LIMIT_REACHED` | Batas penerbitan per customer yang dikonfigurasi pada campaign telah tercapai. |
| 409 | `IDEMPOTENCY_CONFLICT` | Key yang sama dipakai untuk path atau payload berbeda. |
| 409 | `REQUEST_IN_PROGRESS` | Request dengan key sama masih diproses; retry memakai key yang sama. |
| 429 | `RATE_LIMITED` | Request terlalu banyak; ikuti Retry-After. |
| 500 | `SERVER_ERROR` | Kesalahan internal; hasil claim tidak boleh ditebak dari pesan error saja. |
| 503 | `TEMPORARILY_UNAVAILABLE` | Layanan sementara tidak tersedia; ikuti Retry-After dan pertahankan key untuk intent yang sama. |

[SRC:openapi.ir.json; design.ir.json] confidence 0.8 — subset outcome untuk operasi claim.

## Example responses

### HTTP 201 — CLAIM_CREATED

Voucher baru berhasil diterbitkan; kuota berkurang satu.

```json
{
  "code": "CLAIM_CREATED",
  "message": "Claim a voucher.",
  "data": {
    "id": "V-5001",
    "campaignId": "C-1001",
    "campaignTitle": "Lunch Rush – Pizza 50%",
    "merchantName": "Pizza Palazzo",
    "status": "ACTIVE",
    "claimedAt": "2026-11-25T12:00:07+07:00",
    "expiresAt": "2026-11-25T23:59:00+07:00",
    "redeemedAt": null
  },
  "requestId": "req-claim-created",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/CLAIM_CREATED] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 200 — CLAIM_REPLAYED

Retry intent yang sudah sukses; mengembalikan data voucher yang sama tanpa mengurangi kuota lagi.

```json
{
  "code": "CLAIM_REPLAYED",
  "message": "Claim a voucher.",
  "data": {
    "id": "V-5001",
    "campaignId": "C-1001",
    "campaignTitle": "Lunch Rush – Pizza 50%",
    "merchantName": "Pizza Palazzo",
    "status": "ACTIVE",
    "claimedAt": "2026-11-25T12:00:07+07:00",
    "expiresAt": "2026-11-25T23:59:00+07:00",
    "redeemedAt": null
  },
  "requestId": "req-claim-replayed",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/CLAIM_REPLAYED] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 400 — REQUEST_INVALID

Path atau Idempotency-Key tidak valid/hilang.

```json
{
  "code": "REQUEST_INVALID",
  "message": "Request fields or headers are invalid.",
  "data": null,
  "requestId": "req-request-invalid",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/REQUEST_INVALID] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 401 — UNAUTHENTICATED

Session tidak ada, expired, atau tidak valid.

```json
{
  "code": "UNAUTHENTICATED",
  "message": "Sign in to continue.",
  "data": null,
  "requestId": "req-unauthenticated",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/UNAUTHENTICATED] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 403 — FORBIDDEN

Role bukan CUSTOMER atau request melanggar pemeriksaan akses/Origin.

```json
{
  "code": "FORBIDDEN",
  "message": "This action is outside your access scope.",
  "data": null,
  "requestId": "req-forbidden",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/FORBIDDEN] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 404 — RESOURCE_NOT_FOUND

Campaign tidak ditemukan atau tidak dapat diakses melalui fungsi publik.

```json
{
  "code": "RESOURCE_NOT_FOUND",
  "message": "Resource not found.",
  "data": null,
  "requestId": "req-resource-not-found",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/RESOURCE_NOT_FOUND] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 409 — CAMPAIGN_NOT_LIVE

Campaign belum dibuka, sudah ditutup, atau tidak dapat diklaim.

```json
{
  "code": "CAMPAIGN_NOT_LIVE",
  "message": "Campaign is not open for claims.",
  "data": null,
  "requestId": "req-campaign-not-live",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/CAMPAIGN_NOT_LIVE] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 409 — SOLD_OUT

Seluruh alokasi campaign sudah diterbitkan.

```json
{
  "code": "SOLD_OUT",
  "message": "All vouchers have been issued.",
  "data": null,
  "requestId": "req-sold-out",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/SOLD_OUT] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 409 — CLAIM_LIMIT_REACHED

Batas penerbitan per customer yang dikonfigurasi pada campaign telah tercapai.

```json
{
  "code": "CLAIM_LIMIT_REACHED",
  "message": "Customer issuance limit reached.",
  "data": null,
  "requestId": "req-claim-limit-reached",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/CLAIM_LIMIT_REACHED] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 409 — IDEMPOTENCY_CONFLICT

Key yang sama dipakai untuk path atau payload berbeda.

```json
{
  "code": "IDEMPOTENCY_CONFLICT",
  "message": "Key was used with a different request.",
  "data": null,
  "requestId": "req-idempotency-conflict",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/IDEMPOTENCY_CONFLICT] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 409 — REQUEST_IN_PROGRESS

Request dengan key sama masih diproses; retry memakai key yang sama.

```json
{
  "code": "REQUEST_IN_PROGRESS",
  "message": "Request is still being processed; retry with the same key.",
  "data": null,
  "requestId": "req-request-in-progress",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/REQUEST_IN_PROGRESS] confidence 0.8 — payload ilustratif, bukan respons server hidup.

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

[SRC:openapi.ir.json#/components/examples/RATE_LIMITED] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 500 — SERVER_ERROR

Kesalahan internal; hasil claim tidak boleh ditebak dari pesan error saja.

```json
{
  "code": "SERVER_ERROR",
  "message": "An unexpected error occurred.",
  "data": null,
  "requestId": "req-server-error",
  "serverTime": "2026-11-25T12:02:12+07:00"
}
```

[SRC:openapi.ir.json#/components/examples/SERVER_ERROR] confidence 0.8 — payload ilustratif, bukan respons server hidup.

### HTTP 503 — TEMPORARILY_UNAVAILABLE

Layanan sementara tidak tersedia; ikuti Retry-After dan pertahankan key untuk intent yang sama.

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

[SRC:openapi.ir.json#/components/examples/TEMPORARILY_UNAVAILABLE] confidence 0.8 — payload ilustratif, bukan respons server hidup.

## Response fields

Envelope: `code`, `message`, `data`, `requestId`, `serverTime`. Sukses memiliki object voucher pada `data`; error memiliki `data: null`. [SRC:openapi.ir.json#/components/schemas/Envelope] confidence 0.8 — bentuk envelope kontrak.

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `data.id` | string | Ya | Voucher identifier. |
| `data.campaignId` | string | Ya | Campaign identifier. |
| `data.campaignTitle` | string | Ya | Promotion title. |
| `data.merchantName` | string | Ya | Merchant name. |
| `data.status` | string | Ya | Effective entitlement state. Nilai: `ACTIVE`, `REDEEMED`, `EXPIRED`. |
| `data.claimedAt` | string | Ya | Time voucher was issued. |
| `data.expiresAt` | string | Ya | Exclusive voucher expiration. |
| `data.redeemedAt` | string / null | Ya | Successful redemption time, otherwise null. |

[SRC:openapi.ir.json#/components/schemas/Voucher] confidence 0.8 — field mengikuti schema draft.

## Business rules dan idempotency

- **CL01 [PROPOSED]** Customer wajib terdaftar dan login dengan role CUSTOMER. customerId berasal dari session server; jangan mengirim customerId atau role pada request claim. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL02 [PROPOSED]** Campaign harus published, berada dalam periode claim, belum melewati expiry dan masih memiliki alokasi. Server memutuskan eligibility menggunakan waktu database setelah lock, bukan countdown/jam browser. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL03 [PROPOSED]** Satu request claim yang sukses membuat satu voucher unik milik customer. Increment issuedCount, pembuatan voucher, log sukses dan penyimpanan hasil idempotency berada dalam satu transaksi. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL04 [PROPOSED]** Jika penerbitan voucher gagal atau database transaction rollback, tidak boleh ada pengurangan stok yang tertinggal. Claim bersamaan tidak boleh membuat issuedCount melampaui allocation. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL05 [PROPOSED]** remaining = allocation - issuedCount. Redeem atau expiry voucher tidak mengembalikan alokasi dalam draft desain ini. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL06 [PROPOSED]** claimLimitPerCustomer mengikuti konfigurasi campaign. ⚠ Usulan nilai 1 voucher/customer/campaign belum disetujui; Idempotency-Key bukan pengganti aturan batas bisnis ini. [SRC:openapi.ir.json; design.ir.json] confidence 0.5 — aturan bisnis belum disepakati.
- **CL07 [PROPOSED]** Hasil claim baru memakai status ACTIVE. Berakhirnya periode claim tidak otomatis meng-expire voucher yang sudah terbit. Batas waktu eksklusif dan expiry presisi masih proposal yang perlu disepakati. [SRC:openapi.ir.json; design.ir.json] confidence 0.5 — aturan bisnis belum disepakati.
- **CL08 [PROPOSED]** Respons claim tidak berisi secret code/QR. Gunakan id voucher dari data.id untuk GET /api/v1/me/vouchers/{voucherId}; endpoint tersebut hanya boleh diakses pemilik. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL09 [PROPOSED]** Request tidak memiliki body dan tidak memiliki query parameter. Accept: application/json untuk respons. Content-Type: application/json hanya diperlukan untuk operasi yang mempunyai JSON body. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL10 [PROPOSED]** Trusted Origin diperiksa untuk mutation berbasis cookie. Cookie harus dilindungi HttpOnly, SameSite=Lax, dan Secure pada HTTPS. HTTP localhost pada contoh hanya environment ilustratif. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL11 [PROPOSED]** Idempotency-Key wajib, panjang 16–128 karakter, dibuat client per intent. Scope server adalah actor + operation + key; fingerprint mencakup path dan body kanonis. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL12 [PROPOSED]** Double tap, network timeout atau retry untuk intent yang sama wajib menggunakan key yang sama. Replay hasil sukses menggunakan HTTP 200 CLAIM_REPLAYED, data voucher snapshot yang sama, tanpa penerbitan/kuota tambahan. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL13 [PROPOSED]** Key sama dengan campaign/path berbeda menghasilkan 409 IDEMPOTENCY_CONFLICT. Jika intent sebelumnya masih berjalan, hasil bounded wait dapat berupa 409 REQUEST_IN_PROGRESS; jangan mengganti key untuk melewati proses tersebut. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL14 [PROPOSED]** Retensi idempotency draft adalah 24 jam. Key baru hanya untuk intent baru. Batas satu voucher/customer/campaign tetap belum disetujui; tanpa batas bisnis, request dengan key baru dapat menerbitkan voucher tambahan jika masih eligible. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL15 [PROPOSED]** Replay mengembalikan snapshot data penerbitan, bukan status voucher terbaru. Voucher mungkin sudah redeemed/expired saat retry; baca GET /api/v1/me/vouchers atau detail voucher untuk state terkini. Session dan scope tetap diperiksa saat replay. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL16 [PROPOSED]** Penolakan domain yang final dapat disimpan sebagai hasil intent yang sama; retry key yang sama mengembalikan penolakan tersimpan. Error 5xx bukan hasil idempotency final. Setelah timeout/5xx, retry key yang sama untuk menyelesaikan hasil yang belum pasti. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL17 [PROPOSED]** 403/401 tidak boleh membuat claim. Tidak ada pembayaran, validasi kasir atau redemption di endpoint ini. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.
- **CL18 [PROPOSED]** Kode error di dokumen ini dipilih untuk operasi claim. Komponen error bersama pada OpenAPI dapat memiliki contoh untuk operasi lain; contoh login/redeem/publish tersebut tidak dianggap outcome claim. [SRC:openapi.ir.json; design.ir.json] confidence 0.8 — rancangan kontrak dan transaksi, belum diuji.

## Transaction flow

1. Autentikasi session, role dan trusted Origin; validasi campaignId dan Idempotency-Key. [SRC:design.ir.json#CL01-CL05] confidence 0.8 — alur rancangan.
2. Mulai transaksi dan reserve key sesuai scope actor/operation; bandingkan fingerprint. [SRC:design.ir.json#CL01-CL05] confidence 0.8 — alur rancangan.
3. Jika hasil intent sudah ada, kembalikan replay; jika konflik, kembalikan penolakan tanpa menerbitkan voucher. [SRC:design.ir.json#CL01-CL05] confidence 0.8 — alur rancangan.
4. Untuk intent baru, lock campaign FOR UPDATE, ambil waktu database setelah lock, lalu periksa periode, expiry, stok dan batas customer yang terkonfigurasi. [SRC:design.ir.json#CL01-CL05] confidence 0.8 — alur rancangan.
5. Jika domain rule gagal, simpan attempt serta hasil penolakan; tidak mengubah issuedCount atau membuat voucher. [SRC:design.ir.json#CL01-CL05] confidence 0.8 — alur rancangan.
6. Jika eligible, conditional increment issuedCount dan insert voucher unik, activity sukses serta hasil idempotency dalam transaksi yang sama. [SRC:design.ir.json#CL01-CL05] confidence 0.8 — alur rancangan.
7. Commit lebih dahulu; setelah itu kirim HTTP 201 CLAIM_CREATED. Kegagalan database menyebabkan rollback. [SRC:design.ir.json#CL01-CL05] confidence 0.8 — alur rancangan.

## Acceptance checks — belum dieksekusi

- Campaign live dengan stok cukup: satu request → satu voucher dan issuedCount naik satu. [SRC:design.ir.json; openapi.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Stok terakhir diperebutkan request customer eligible bersamaan: paling banyak satu voucher terbit. [SRC:design.ir.json; openapi.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Key yang sama dikirim dua kali: respons retry menunjuk voucher yang sama, stok hanya turun sekali. [SRC:design.ir.json; openapi.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Key sama dengan campaign berbeda: IDEMPOTENCY_CONFLICT; campaign kedua tidak kehilangan stok. [SRC:design.ir.json; openapi.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Campaign upcoming/ended atau stok habis: ditolak tanpa penerbitan voucher. [SRC:design.ir.json; openapi.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Customer belum login atau role merchant: ditolak tanpa perubahan stok. [SRC:design.ir.json; openapi.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Transaksi gagal setelah increment namun sebelum voucher tersimpan: semua perubahan rollback. [SRC:design.ir.json; openapi.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.
- Batas customer sesuai konfigurasi yang disepakati; nilai maksimum 1 belum menjadi baseline yang disetujui. [SRC:design.ir.json; openapi.ir.json] confidence 0.8 — kriteria turunan untuk implementasi.

## Related APIs

- `GET /api/v1/campaigns/{campaignId}` — baca detail, syarat dan stok snapshot.
- `GET /api/v1/me/vouchers` — daftar voucher milik customer.
- `GET /api/v1/me/vouchers/{voucherId}` — detail voucher, secret code dan QR untuk pemilik.

[SRC:openapi.ir.json] confidence 0.8 — endpoint terkait dalam kontrak draft.
