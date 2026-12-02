---
id: "api:merchant-activities"
type: "api"
title: "GET /api/v1/merchant/activities — Merchant Activity Listing"
status: "PROPOSED"
sources: ["file:api/merchant-validation-api.md", "file:api/merchant-redemtion.md", "file:diagram/class_diagram/domain.puml", "file:diagram/class_diagram/services.puml", "file:diagram/sequence/05-redemption.puml"]
confidence: 0.7
confidence_reason: "Ditulis dari dokumen API dan diagram lokal; rincian baru merupakan usulan, belum diuji ke server."
updated: "2026-12-02"
---

# GET /api/v1/merchant/activities — Merchant Activity Listing

[PROPOSED] Kontrak draft, belum diuji ke server. Dokumen ini menurunkan field dan perilaku dari sumber lokal yang tercantum. OpenAPI sumber yang dirujuk dokumen lama tidak tersedia pada workspace; nama operation ID, kode respons baru, dan aturan tambahan di bawah merupakan usulan kontrak ini.

## Method dan endpoint

| Item | Nilai |
|---|---|
| Method | `GET` |
| Resource | `/merchant/activities` |
| Endpoint aplikasi | `/api/v1/merchant/activities` |
| Operation ID | `listMerchantActivities` (usulan, mengikuti MerchantReportingService) |
| Authentication | Session cookie `fvh_session` |
| Role | `CASHIER`, `MERCHANT_MANAGER` |
| Path parameters | Tidak ada |
| Request body | Tidak ada |
| Idempotency-Key | Tidak diperlukan |

## Request headers

| Header | Kebutuhan | Contoh |
|---|---|---|
| `Accept` | Disarankan | `application/json` |
| `Cookie` | Wajib | `fvh_session=example-merchant-session` |

## Response headers

`Cache-Control: private, no-store` wajib pada seluruh respons (usulan). Respons JSON memakai `Content-Type: application/json`. HTTP 429 dan 503 menyertakan `Retry-After` dalam detik.

## Query parameters

Seluruh parameter opsional. Nama filter, batas, dan semantik pagination merupakan usulan baru; field Activity mengikuti diagram domain.

| Parameter | Tipe | Aturan | Contoh |
|---|---|---|---|
| `limit` | integer | Default 20, minimum 1, maksimum 100. | `20` |
| `cursor` | string | Cursor opaque dari nextCursor; tidak dikirim pada halaman pertama. | Nilai nextCursor server |
| `outletId` | string | ID opaque 1–80 karakter; harus berada dalam membership aktif staf. | `O-0101` |
| `action` | enum | `VOUCHER_VALIDATION` atau `VOUCHER_REDEMPTION`. | `VOUCHER_REDEMPTION` |
| `resultCode` | string | Salah satu kode hasil domain pada tabel di bawah. | `REDEEMED` |
| `from` | string (date-time) | RFC3339 dengan zona waktu; batas occurredAt inklusif. | `2026-12-02T00:00:00+07:00` |
| `to` | string (date-time) | RFC3339 dengan zona waktu; batas occurredAt eksklusif; wajib > from jika keduanya ada. | `2026-12-03T00:00:00+07:00` |

`from` atau `to` dapat digunakan sendiri; tanpa keduanya tidak ada filter waktu. URL-encode karakter `+` menjadi `%2B`. Query asing, parameter berulang, nilai enum asing, dan cursor yang tidak valid ditolak 400. Kombinasi action/resultCode yang masing-masing valid tetapi tidak cocok menghasilkan halaman kosong.

## Action dan resultCode

| action | resultCode yang dapat ditampilkan | resourceId |
|---|---|---|
| `VOUCHER_VALIDATION` | `VALID`, `INVALID_CODE`, `EXPIRED`, `ALREADY_REDEEMED`, `NOT_HONOURED` | ID voucher dalam scope jika boleh diungkap; selain itu null. |
| `VOUCHER_REDEMPTION` | `REDEEMED`, `ALREADY_REDEEMED`, `VOUCHER_EXPIRED`, `BELOW_MINIMUM` | ID voucher dalam scope, bukan ID Redemption. |

**Usulan normalisasi audit:** validation memakai data.reason sebagai Activity.resultCode; kode envelope HTTP `VALIDATION_COMPLETED` bukan outcome eligibility. Action enum dan pemetaan resourceId ini perlu diterapkan konsisten oleh penulis audit dan API listing. Endpoint hanya mencakup domain attempts yang telah dicatat setelah session/scope valid; tidak menjanjikan log semua HTTP request, kegagalan input/auth, atau kegagalan transaksi. Retry idempotency tidak membuat event REDEEMED baru; daftar ini tidak menambahkan REDEMPTION_REPLAYED sebagai transaksi bisnis baru.

## Example request

```http
GET /api/v1/merchant/activities?outletId=O-0101&action=VOUCHER_REDEMPTION&from=2026-12-02T00:00:00%2B07:00&to=2026-12-03T00:00:00%2B07:00&limit=20 HTTP/1.1
Host: localhost:3000
Accept: application/json
Cookie: fvh_session=example-merchant-session
```

## HTTP outcomes

| HTTP | Code | Kondisi |
|---|---|---|
| 200 | `ACTIVITIES_FOUND` | Ada aktivitas dalam scope dan filter halaman ini. |
| 200 | `ACTIVITIES_EMPTY` | Tidak ada aktivitas yang cocok; items=[], nextCursor=null. |
| 400 | `REQUEST_INVALID` | Query, rentang waktu, limit, atau cursor tidak valid/tidak cocok dengan filter. |
| 401 | `UNAUTHENTICATED` | Session tidak ada, tidak valid, atau expired. |
| 403 | `FORBIDDEN` | Role/membership tidak sesuai atau outletId di luar scope, termasuk outlet tidak dikenal. |
| 429 | `RATE_LIMITED` | Terlalu banyak request; ikuti Retry-After. |
| 500 | `SERVER_ERROR` | Kesalahan internal. |
| 503 | `TEMPORARILY_UNAVAILABLE` | Layanan sementara tidak tersedia; ikuti Retry-After. |

Tidak menggunakan 404 untuk hasil kosong. Pemeriksaan akses mendahului query aktivitas; filter tidak dapat memperluas scope.

## Example responses

### HTTP 200 — ACTIVITIES_FOUND

```json
{
  "code": "ACTIVITIES_FOUND",
  "message": "List merchant activities.",
  "data": {
    "items": [
      {
        "id": "A-9001",
        "actorId": "U-0201",
        "merchantId": "M-01",
        "outletId": "O-0101",
        "action": "VOUCHER_REDEMPTION",
        "resourceId": "V-5001",
        "resultCode": "REDEEMED",
        "requestId": "req-redeem-5001",
        "occurredAt": "2026-12-02T11:40:50+07:00"
      }
    ],
    "nextCursor": null
  },
  "requestId": "req-activities-found",
  "serverTime": "2026-12-02T12:00:00+07:00"
}
```

### HTTP 200 — ACTIVITIES_EMPTY

```json
{
  "code": "ACTIVITIES_EMPTY",
  "message": "No matching records.",
  "data": {
    "items": [],
    "nextCursor": null
  },
  "requestId": "req-activities-empty",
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

Seluruh field wajib hadir pada sukses, nullable sesuai tipe. Error menggunakan `data: null`.

| Field | Tipe | Keterangan |
|---|---|---|
| `code` | string | ACTIVITIES_FOUND / ACTIVITIES_EMPTY atau kode error. |
| `message` | string | Pesan hasil untuk pembaca. |
| `data` | ActivityPage / null | Halaman aktivitas pada sukses. |
| `data.items` | array<Activity> | Hanya aktivitas dalam scope staf yang login. |
| `data.nextCursor` | string / null | Halaman berikutnya; null jika tidak ada. |
| `requestId` | string | ID request listing saat ini. |
| `serverTime` | string (date-time) | Waktu snapshot respons, RFC3339. |
| `data.items[].id` | string | ID aktivitas unik. |
| `data.items[].actorId` | string | ID staf pelaku aktivitas. |
| `data.items[].merchantId` | string | Merchant dalam scope; event tanpa merchant tidak diekspos endpoint ini. |
| `data.items[].outletId` | string / null | Outlet aktivitas; null hanya untuk aktivitas tanpa outlet yang diizinkan scope manager. |
| `data.items[].action` | enum | VOUCHER_VALIDATION atau VOUCHER_REDEMPTION. |
| `data.items[].resourceId` | string / null | ID voucher sesuai pemetaan action; null jika tidak dikenal atau tidak boleh diungkap. |
| `data.items[].resultCode` | string | Hasil domain sesuai tabel action/resultCode. |
| `data.items[].requestId` | string | ID request asal aktivitas, berbeda dari requestId envelope listing. |
| `data.items[].occurredAt` | string (date-time) | Waktu aktivitas, RFC3339. |

## Business rules, scope, dan pagination

- **MA01** Session dan membership server menentukan merchant/outlet yang dapat dibaca. Request tidak menerima merchantId, actorId, staffId, customerId, atau role untuk memperluas scope.
- **MA02 [USULAN]** CASHIER hanya membaca aktivitasnya sendiri pada outlet membership aktifnya. MERCHANT_MANAGER membaca aktivitas semua staf pada merchant/outlet membership aktifnya. Membership outlet hanya memberi akses outlet tersebut; membership merchant tanpa outlet memberi manager akses seluruh outlet merchant itu. Hak gabungan dari beberapa membership tetap diperiksa server.
- **MA03 [USULAN]** Tanpa outletId, hasil merupakan gabungan scope aktif yang diizinkan. Dengan outletId, scope dipersempit. Outlet tidak dikenal/di luar scope → 403 generik. Staf tanpa membership aktif → 403. Event outletId=null hanya terlihat oleh manager dengan akses seluruh merchant terkait.
- **MA04** Event validasi NOT_HONOURED/INVALID_CODE tidak boleh mengungkap ID voucher lintas merchant. Jangan kirim secret code, QR, codeHash, protectedCode, session token, atau data customer. Activity hanya memakai field pada tabel respons.
- **MA05 [USULAN]** Urutan tetap occurredAt DESC, id DESC dengan pembanding ID konsisten di database. Cursor menggunakan pasangan keduanya untuk kelanjutan eksklusif sehingga timestamp sama tidak melewatkan/menggandakan item.
- **MA06 [USULAN]** Cursor opaque, tervalidasi server, terikat actor, filter efektif, limit, dan batas atas waktu halaman pertama. Client mempertahankan semua filter/limit saat melanjutkan; perubahan filter memulai ulang tanpa cursor. Cursor rusak, kedaluwarsa, atau berbeda konteks → 400 tanpa membocorkan isinya.
- **MA07 [USULAN]** Membership diperiksa lagi pada setiap halaman. Cursor tidak memberi akses lama setelah hak dicabut. Hasil selalu dipotong scope saat ini; jika semua hak hilang → 403.
- **MA08 [USULAN]** Aktivitas yang terjadi setelah batas atas waktu halaman pertama dibaca lewat refresh tanpa cursor. Pagination bukan snapshot database lintas request: event yang baru commit terlambat dapat tidak terlihat sampai refresh. Tidak ada jaminan total-count atau retensi historis tak terbatas.
- **MA09** Filter diterapkan sebelum pagination. nextCursor hanya ada jika masih ada hasil lanjutan dalam scope; halaman kosong memakai 200 ACTIVITIES_EMPTY, bukan 404.
- **MA10** REDEEMED menunjukkan transaksi redeem sukses yang committed. Domain rejection tidak berarti voucher sudah digunakan. Listing tidak menghitung omzet/pembayaran atau final discount dan tidak mengubah voucher, stok, atau Activity.
- **MA11** Activity dicatat oleh alur validasi/redeem sesuai transaksi sumber; hasil listing hanya mencakup event committed. Validasi berulang dapat memiliki beberapa event; replay idempotency tidak dihitung sebagai redeem sukses tambahan.
- **MA12** Cookie mengikuti HttpOnly, SameSite=Lax dan Secure pada HTTPS. Tidak perlu Idempotency-Key, request body, maupun trusted Origin untuk GET. Cache bersama tidak boleh menyimpan respons ini.
- **MA13** Cakupan kasir/manager dan participating outlets tetap usulan bisnis. Retensi audit, umur cursor, dan SLA keterlambatan audit belum ditetapkan; penetapan nilainya perlu diselaraskan sebelum implementasi produksi.

## Read flow

1. Periksa session, role, dan membership aktif; validasi query serta akses outlet.
2. Validasi cursor terhadap actor/filter/limit; hitung scope server saat ini.
3. Query Activity committed sesuai scope, action, resultCode, waktu, dan posisi cursor; ambil limit+1 untuk menentukan halaman berikutnya.
4. Redaksi resourceId yang tidak boleh diungkap, bentuk ActivityPage dan nextCursor, lalu kirim respons no-store.

## Acceptance checks — belum dieksekusi

- Tanpa session → 401; CUSTOMER/OPERATOR atau staf tanpa membership aktif → 403.
- Kasir hanya melihat aktivitasnya sendiri di outlet berhak; manager melihat staf dalam merchant/outlet scope miliknya.
- Tanpa outletId tetap tidak mengungkap aktivitas merchant lain; outlet asing/tidak dikenal → 403 generik.
- Event tanpa outlet hanya terlihat bagi manager dengan membership seluruh merchant terkait.
- Filter action/resultCode/from/to diterapkan sebelum limit; from inklusif dan to eksklusif dengan perbandingan waktu yang dinormalisasi.
- limit=0/101, tanggal tanpa zona, from>=to, query asing/duplikat, enum asing, atau cursor rusak → 400.
- Timestamp sama tetap berurutan berdasarkan id; cursor lanjutan tidak mengulang item pada data tetap.
- Cursor dengan actor/filter/limit berbeda → 400; pencabutan membership tidak dapat dilewati cursor lama.
- Data kosong → 200 ACTIVITIES_EMPTY dengan items=[] dan nextCursor=null; halaman terakhir memiliki nextCursor=null.
- Validasi invalid/tidak diterima tidak membocorkan resourceId lintas merchant atau token voucher.
- Satu redeem sukses dengan beberapa replay hanya menghasilkan satu event REDEEMED; domain rejection yang committed dapat ditampilkan terpisah.
- RequestId item menunjuk request asal, envelope menunjuk request listing; seluruh respons no-store dan tidak mengubah state.

## Related APIs dan sumber lokal

- [Merchant validation](merchant-validation-api.md) — `POST /api/v1/merchant/vouchers/validate`.
- [Merchant redemption](merchant-redemtion.md) — `POST /api/v1/merchant/vouchers/{voucherId}/redeem` (path kanonis).
- [Domain](../diagram/class_diagram/domain.puml) — Activity dan StaffMembership.
- [Services](../diagram/class_diagram/services.puml) — MerchantReportingService.listMerchantActivities dan ActivityPage.
- [Redemption sequence](../diagram/sequence/05-redemption.puml) — activity committed dan replay idempotency.
