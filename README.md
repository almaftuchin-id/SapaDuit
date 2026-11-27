# Download & Changelog
Halaman Download & Changelog bisa langsung menuju ke begian Release

- [Halaman Download](https://github.com/almaftuchin-id/SapaDuit/releases/download/1.0.0/Almaftuchin.-.SapaDuit.apk)
- [Halaman Changelog](https://github.com/almaftuchin-id/SapaDuit/releases/tag/1.0.0)

> Saat ini baru mendukung beberapa bank dan ewallet karena keterbatasan untuk uji coba yang mana saya belum menggunakan bank selain dari yang disebutkan dibawah.

> Jika kalian punya bank atau aplikasi yang mau ditambahkan kedalam daftar dukungan, silakan kirimkan screenshot notifikasi uang keluar dan uang masuk melalui halaman "Issues" pastikan Nama dan nomor rekening jika tampil di notifikasi tolong disensor ya.

# SapaDuit

SapaDuit adalah aplikasi Android yang memantau notifikasi dari aplikasi pilihan, mengenali notifikasi transaksi uang masuk dan keluar, lalu menyimpan riwayatnya di perangkat. Aplikasi juga dapat membacakan ringkasan transaksi dan, jika diaktifkan, mengirim ringkasan transaksi ke webhook HTTPS milik Anda.

> **Penting:** SapaDuit membaca notifikasi aplikasi yang Anda pilih. Pastikan Anda memahami izin yang diberikan dan hanya mengaktifkan aplikasi sumber yang Anda percaya.
> Saat ini baru mendukung beberapa bank dan ewallet karena keterbatasan untuk uji coba yang mana saya mbelum menggunakan bank selain dari yang disebutkan dibawah.

## Dukungan aplikasi:
- Bank Blu BCA
- Bank Mandiri
- Bank Seabank
- Bank Superbank
- Bank Wondr BNI
- Bank Neobank (Bank Neo Commerce)
- Bank Krom
- Bank Jago
- DANA
- OVO
- GoPay
- ShopeePay
- AstraPay
- QRIS yang diterbitkan oleh bank diatas

Kok cuman dikit bank / ewallet yang mendukung?
Karena saya gak punya app bank selain diatas jadi belum bisa uji coba, maka dari itu dukung app ini dengan cara mengirimkan screenshot notifikasi transaksi keluar ataupun masuk melalui halaman "Issue"
> Jika di notifikasi itu ada nama atau nomor rekening yang tampil, wajib di sensor

## Fitur

- Memilih aplikasi yang notifikasinya akan dipantau.
- Menampilkan riwayat uang masuk dan uang keluar serta ringkasan totalnya.
- Mengatur notifikasi dan pengumuman suara, termasuk nominal dan nama aplikasi sumber.
- Mengekspor riwayat ke CSV dan mengimpor CSV ke database lokal.
- Mengirim transaksi yang dikenali ke endpoint HTTPS melalui webhook opsional.
- Mengirim payload uji coba webhook yang ditandai `is_test: true`.
- Webhook bisa digunakan untuk verifikasi pembayaran di server toko online
- App ini bisa digunakan di warung atau toko yang menyediakan metode pembayaran transfer sebagai alat notifikasi kalau transaksi sudah masuk karena ada fitur Speakernya.

SapaDuit mengenali transaksi berdasarkan teks pada notifikasi. Promo, berita, notifikasi yang tidak cocok dengan pola transaksi, dan transaksi yang arah uangnya ambigu dapat diabaikan. Karena format notifikasi berbeda-beda antar aplikasi, deteksi tidak dijamin untuk setiap notifikasi.

## Persyaratan

### Untuk menggunakan aplikasi

- Perangkat Android 6.0 (API 23) atau lebih baru.
- Akses notifikasi untuk memantau aplikasi sumber.
- Koneksi internet hanya diperlukan untuk mengirim webhook.

## Memulai

1. Pasang dan buka SapaDuit.
2. Pada layar utama, ikuti petunjuk untuk membuka pengaturan Android dan aktifkan **akses notifikasi SapaDuit**.
3. Jika Android meminta izin notifikasi, izinkan agar pemberitahuan transaksi dari SapaDuit dapat ditampilkan.
4. Buka menu **Pilih Aplikasi**, pilih aplikasi yang notifikasinya ingin dipantau, lalu simpan.
5. Kirim notifikasi transaksi baru dari aplikasi yang dipilih. Transaksi yang berhasil dikenali akan muncul pada tab **Uang Masuk** atau **Uang Keluar**.
6. Untuk pengaturan lain, buka menu **Pengaturan**:
   - **Pengaturan Notifikasi**: pilih pemberitahuan transaksi dan perilaku volume saat ponsel senyap.
   - **Pengaturan Speaker**: atur volume, suara notifikasi, pembacaan nominal, dan nama aplikasi.
   - **Pengaturan Webhook**: atur pengiriman ke server Anda.
7. Untuk menjaga pemantauan berjalan di latar belakang, ikuti petunjuk optimasi baterai di layar utama. Pada beberapa perangkat Xiaomi/Redmi/POCO, aktifkan juga Autostart melalui pengaturan perangkat.

Layanan akses notifikasi dapat dicabut kapan saja melalui Pengaturan Android. Jika status layanan belum aktif setelah izin diberikan, gunakan tombol sambungkan ulang atau mulai ulang layanan pada aplikasi.

## Riwayat dan CSV

Riwayat transaksi yang dikenali disimpan di database lokal aplikasi. Dari menu **Ekspor/Impor Data**, Anda dapat:

- **Ekspor**: memilih lokasi penyimpanan file CSV.
- **Impor**: memilih CSV yang memiliki kolom wajib berikut:

  `Nama aplikasi`, `Paket aplikasi`, `Waktu notifikasi`, `Waktu dicatat`, `Judul`, `Isi notifikasi`, `Masih tampil`

CSV hasil ekspor SapaDuit juga menyertakan `ID notifikasi` dan kolom timestamp dalam milidetik. Kolom milidetik tersebut digunakan saat tersedia. Baris dengan ID yang sudah ada dilewati saat impor.

Menghapus riwayat di aplikasi tidak menghapus data yang sebelumnya sudah dikirim dan disimpan oleh server webhook Anda.

## Dokumentasi Webhook

### Konfigurasi

1. Buka **Pengaturan → Pengaturan Webhook**.
2. Masukkan URL endpoint yang dapat menerima **HTTPS POST**. URL harus memakai skema `https://`; HTTP biasa tidak diterima.
3. Opsional: masukkan **Secret HMAC**. Gunakan nilai yang sama di server penerima.
4. Simpan pengaturan dan aktifkan **Aktifkan webhook** untuk mengirim transaksi nyata.
5. Anda dapat mengirim permintaan uji coba dari layar yang sama. Uji coba menggunakan URL dan secret yang terisi, **meskipun webhook transaksi belum diaktifkan**.

Webhook hanya dijadwalkan untuk notifikasi dari aplikasi yang dipilih dan berhasil dikenali sebagai transaksi. Teks notifikasi asli tidak disertakan.

### Request transaksi

- Metode: `POST`
- Content-Type: `application/json; charset=utf-8`
- Header: `Accept: application/json`
- Header idempotensi: `Idempotency-Key: <event_id>`
- Timeout koneksi dan respons: 15 detik
- Redirect HTTP tidak diikuti.

Contoh body transaksi:

```json
{
  "schema_version": 1,
  "event_id": "2e0d5032-39d5-3d3f-8ddd-73a65595f40c",
  "event_type": "finance.transaction",
  "direction": "incoming",
  "amount": 125000,
  "amount_label": "Rp 125.000",
  "currency": "IDR",
  "source_app": "Nama aplikasi sumber",
  "source_package": "com.example.finance",
  "occurred_at_epoch_ms": 1730000000000,
  "captured_at_epoch_ms": 1730000001200
}
```

Keterangan:

| Field | Tipe | Keterangan |
| --- | --- | --- |
| `schema_version` | number | Versi skema payload; saat ini `1`. |
| `event_id` | string | ID event. Gunakan sebagai kunci idempotensi agar event yang sama tidak diproses dua kali. |
| `event_type` | string | Selalu `finance.transaction`. |
| `direction` | string | `incoming` untuk uang masuk atau `outgoing` untuk uang keluar. |
| `amount` | number atau `null` | Nominal dalam rupiah. Dapat `null` jika nominal tidak berhasil diparsing. |
| `amount_label` | string atau `null` | Nominal yang telah diformat untuk ditampilkan, misalnya `Rp 125.000`. |
| `currency` | string | Selalu `IDR`. |
| `source_app` | string | Nama aplikasi sumber. |
| `source_package` | string | Nama paket Android aplikasi sumber. |
| `occurred_at_epoch_ms` | number | Waktu notifikasi sumber, Unix epoch dalam milidetik. |
| `captured_at_epoch_ms` | number | Waktu SapaDuit mencatat transaksi, Unix epoch dalam milidetik. |
| `is_test` | boolean | Hanya disertakan pada payload uji coba dan bernilai `true`. Tidak ada pada event transaksi nyata. |

Timestamp menggunakan UTC epoch milliseconds; konversikan sesuai zona waktu yang dibutuhkan server Anda.

### Uji coba

Payload uji coba berformat sama dengan transaksi, tetapi:

- `event_type` tetap `finance.transaction`.
- `direction` bernilai `incoming`.
- `source_app` bernilai `SapaDuit - Uji Coba Webhook`.
- `source_package` adalah package aplikasi SapaDuit.
- `is_test` bernilai `true`.
- Nominal berasal dari nilai yang dimasukkan di layar uji coba.

Server harus memeriksa `is_test` dan tidak mencatat atau meneruskan event tersebut sebagai transaksi nyata. Balasan HTTP 2xx menandakan uji coba berhasil.

### Tanda tangan HMAC opsional

Jika secret diisi, aplikasi menambahkan header:

```text
X-Webhook-Signature: sha256=<hex-digest>
```

Nilainya adalah HMAC-SHA256 atas **byte body JSON asli** (UTF-8), menggunakan secret sebagai kunci, kemudian dikodekan sebagai hex huruf kecil. Verifikasi signature terhadap raw body sebelum mem-parsing JSON. Gunakan perbandingan waktu-konstan dan jangan menaruh secret di source code atau repository.

Contoh verifikasi ringkas dengan Node.js dan Express:

```js
import crypto from "node:crypto";
import express from "express";

const app = express();
const secret = process.env.SAPADUIT_WEBHOOK_SECRET;

if (!secret) {
  throw new Error("SAPADUIT_WEBHOOK_SECRET harus dikonfigurasi");
}

app.post(
  "/webhooks/sapaduit",
  express.raw({ type: "application/json" }),
  (req, res) => {
    const signature = req.get("X-Webhook-Signature");
    const expected =
      "sha256=" +
      crypto.createHmac("sha256", secret).update(req.body).digest("hex");
    const expectedBytes = Buffer.from(expected, "utf8");
    const receivedBytes = Buffer.from(signature ?? "", "utf8");

    if (
      expectedBytes.length !== receivedBytes.length ||
      !crypto.timingSafeEqual(expectedBytes, receivedBytes)
    ) {
      return res.sendStatus(401);
    }

    let event;
    try {
      event = JSON.parse(req.body.toString("utf8"));
    } catch {
      return res.sendStatus(400);
    }

    if (event.is_test === true) {
      return res.sendStatus(200);
    }

    // Simpan/deduplikasi event menggunakan event.event_id sebelum memprosesnya.
    return res.sendStatus(200);
  },
);

app.listen(3000);
```

Daftarkan handler raw body ini sebelum middleware JSON global lainnya agar byte body untuk verifikasi tidak berubah. Contoh ini mewajibkan secret di server; jika Anda memang tidak menggunakan secret, hapus validasi signature dengan sengaja dan pertimbangkan kontrol akses lain.

### Respons dan pengiriman ulang

- Respons HTTP **2xx** dianggap berhasil.
- Respons HTTP **5xx** dan kegagalan jaringan dicoba ulang oleh WorkManager dengan jeda exponential backoff.
- Respons selain 2xx/5xx, termasuk **4xx**, dianggap gagal dan tidak dicoba ulang oleh worker.
- Status terakhir (berhasil/gagal dan kode HTTP bila tersedia) dapat dilihat kembali di layar Pengaturan Webhook.

Gunakan `event_id` atau `Idempotency-Key` untuk deduplikasi di server, khususnya karena permintaan jaringan dapat dicoba ulang. Pastikan endpoint merespons setelah request diterima dan diproses sesuai kebutuhan server Anda.

## Privasi

- Notifikasi yang diproses dan riwayat lokal disimpan di perangkat.
- Penggunaan webhook mengirim field payload yang dijelaskan di atas ke endpoint yang Anda atur. Teks notifikasi asli tidak dikirim.
- Tanpa webhook yang diaktifkan, SapaDuit tidak mengirim payload transaksi ke endpoint webhook.
- File CSV berada di lokasi yang dipilih pengguna; jaga file tersebut dengan aman.
- Pihak yang mengelola endpoint webhook bertanggung jawab atas penyimpanan, akses, dan penghapusan data yang diterima.
