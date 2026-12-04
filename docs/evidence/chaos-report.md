# Laporan chaos

Metrik M6 dan M11 pada [PRD Bab 7.1](../../.claude/prds/travel-booking-engine.prd.md), FR-33, dan keputusan Q4 ([ADR-0005](../adr/0005-rekonsiliasi-dengan-supplier.md)).

> **Status: DIUKUR**, 4 Desember 2026.
>
> **10 dari 10 skenario lulus** di workflow `chaos` CI (runner GitHub `ubuntu-latest`, run [`47285361282`](https://github.com/gilbertusk/travelbookingengine/actions/runs/47285361282)). Angka di tabel berasal dari run itu.
>
> Di laptop pengembang (Windows), kesepuluhnya juga lulus, tetapi tidak dalam satu jalan. Pada jalan penuh pertama, worker vitest mati dengan kode `0xC0000409` di tengah berkas skenario 6, 8, dan 9, sebelum satu pun asersinya berjalan. Crash yang sama sudah tercatat sejak Step 20 dan belum terjelaskan. Berkas itu lalu dijalankan ulang sendiri: 3 dari 3 lulus. Lihat [bagian akhir](#yang-belum-terbukti).

## Ringkasan

| ID  | Metrik                                                        | Target | Hasil                                                                                     |
| --- | ------------------------------------------------------------- | ------ | ----------------------------------------------------------------------------------------- |
| M11 | Pemulihan setelah kegagalan di tengah alur                    | 100%   | **100%** — 32 pemesanan di 9 skenario, seluruhnya mencapai keadaan final                  |
| M6  | Pembayaran berhasil tanpa pemesanan terkonfirmasi atau refund | 0      | **0**. **2 ditinjau manusia** (skenario 2b) dan **2 ditandai rekonsiliasi** (skenario 10) |

Seperti di [bukti konkurensi](booking-concurrency.md), baris M6 tidak dibulatkan. Empat pemesanan berakhir di `NEEDS_REVIEW`: uangnya tidak hilang dan tidak terlupa, tetapi juga belum terkonfirmasi maupun dikembalikan. Itu perilaku yang disengaja: sistem tidak tahu pasti apakah supplier memegang kamarnya, jadi ia tidak mengembalikan dana secara buta.

## Cara menjalankan

```bash
pnpm build
pnpm chaos:run
```

Yang dibutuhkan hanya Docker. Setiap berkas menyalakan Postgres, Redis, Kafka, RabbitMQ, mock-supplier, dan Jaeger lewat Testcontainers, lalu menjalankan booking-, payment-, supplier-, dan pricing-service sebagai proses `node dist/index.js`. Satu jalan penuh memakan sekitar 16 menit, sebagian besar untuk skenario 8 yang sengaja menunggu lima menit.

Laporan selalu ditulis ke `tests/saga/.chaos/chaos-report.md`, juga saat ada skenario yang gagal: skenario yang gagal tampil sebagai GAGAL dengan pesan galatnya. Di CI, laporan dan trace diunggah sebagai artifact `chaos-report`.

## Yang diperiksa sesudah setiap skenario

Helper `assertInvariants` dari Step 20, langsung ke basis data booking-service, basis data payment-service, Redis, dan buku pemesanan mock-supplier:

| Pemeriksaan                                                                     | Yang dibaca                                     |
| ------------------------------------------------------------------------------- | ----------------------------------------------- |
| Seluruh pemesanan mencapai keadaan final dalam batas waktu                      | `bookings`                                      |
| Setiap pembayaran berhasil terkonfirmasi atau direfund (atau ditinjau)          | `payments`, `refunds`, `bookings`               |
| Tidak ada pemesanan bayangan di supplier                                        | buku mock-supplier vs `bookings`, satu per satu |
| Tidak ada hold yatim                                                            | Redis dan daftar hold supplier                  |
| Yang tidak dapat diselesaikan otomatis ada di `NEEDS_REVIEW`, bukan menggantung | `bookings` berstatus HELD, PAID, FAILED         |

"Waktu pulih" dihitung dari kegagalan **dicabut** sampai seluruh pemesanan final.

## Hasil

| #   | Skenario                                             | Pemesanan | Keadaan akhir               | NEEDS_REVIEW | Waktu pulih | Durasi uji |
| --- | ---------------------------------------------------- | --------- | --------------------------- | ------------ | ----------- | ---------- |
| 1   | Supplier mati setelah pembayaran, sebelum konfirmasi | 4         | REFUNDED 4                  | 0            | 109,6 dtk   | 156,1 dtk  |
| 2   | Supplier mati setelah konfirmasi, sebelum respons    | 4         | CONFIRMED 2, NEEDS_REVIEW 2 | 2            | —           | 31,7 dtk   |
| 3   | booking-service dibunuh di tengah saga               | 4         | CONFIRMED 4                 | 0            | 0,1 dtk     | 30,8 dtk   |
| 4   | RabbitMQ mati 30 detik                               | 4         | CONFIRMED 4                 | 0            | 4,0 dtk     | 36,3 dtk   |
| 5   | Kafka beku 30 detik                                  | 4         | CONFIRMED 4                 | 0            | 0,2 dtk     | 30,5 dtk   |
| 6   | Redis beku 10 detik                                  | 4         | CONFIRMED 2, EXPIRED 2      | 0            | 0,1 dtk     | 60,4 dtk   |
| 7   | PostgreSQL menolak koneksi 15 detik                  | 4         | CONFIRMED 4                 | 0            | 0,4 dtk     | 15,8 dtk   |
| 8   | Webhook terlambat 5 menit                            | 2         | EXPIRED 2 (direfund)        | 0            | 0,6 dtk     | 300,7 dtk  |
| 9   | Webhook ganda dengan urutan terbalik                 | 2         | CONFIRMED 2                 | 0            | —           | 0,5 dtk    |
| 10  | Rekonsiliasi ujung ke ujung                          | —         | 2 ditandai                  | 2            | —           | 158,5 dtk  |

### 1. Supplier mati tepat setelah pembayaran berhasil, sebelum konfirmasi

Kontainer mock-supplier dihentikan setelah niat pembayaran dibuat, selama 45 detik. Pembayaran diselesaikan selama supplier mati. Mock-supplier menyimpan hold di memori, jadi kontainer yang dinyalakan ulang kehilangannya: konfirmasi ditolak dengan pasti, dan keempat pembayaran direfund otomatis. Supplier dimatikan cukup lama untuk melewati dua jenjang coba-ulang pertama perintah konfirmasi (5 dan 30 detik). Waktu pulih yang panjang (109,6 detik) adalah waktu menunggu jenjang berikutnya setelah supplier kembali, bukan kemacetan.

### 2. Supplier mati tepat setelah konfirmasi berhasil, sebelum respons diterima

Kasus ketidakpastian yang paling sulit: pemesanan sudah tersimpan di supplier, tetapi jawabannya dibuang.

- **(a)** `lookup` berhasil. Pemesanan diadopsi lewat `findBookingByIdempotencyKey`: CONFIRMED, tepat satu pemesanan di supplier.
- **(b)** `lookup` juga gagal. Sistem tidak dapat memastikan, jadi pemesanannya dipindahkan ke `NEEDS_REVIEW`. Tidak ada satu pun perintah refund, dan pemesanan di supplier tetap satu.

Inilah yang diminta Step 28: kasus ini ditangani lewat `getBooking`, bukan dengan refund membabi buta.

### 3. booking-service dibunuh di tengah saga

Empat pemesanan dibayar serentak, lalu booking-service dibunuh dengan SIGKILL segera setelah notifikasi pembayaran terakhir diterima payment-service, dan dibiarkan mati lima detik. Pada saat itu setiap pemesanan berada di titik berbeda: peristiwa pembayaran belum dikonsumsi, perintah konfirmasi tertulis di outbox tetapi belum terbit, atau jawaban supplier menunggu di Kafka. Proses baru menuntaskan keempatnya. Waktu pulih dihitung sejak proses baru dinyalakan, termasuk startup-nya.

Trace satu pemulihan lengkap ada di [bawah](#trace-satu-pemulihan-lengkap).

### 4. RabbitMQ mati 30 detik

`rabbitmqctl stop_app` setelah niat pembayaran dibuat; pembayaran diselesaikan selama RabbitMQ mati. Seluruh pembayaran tetap tercatat PAID selama pemadaman, karena jalur peristiwa pembayaran adalah Kafka. Perintah konfirmasi tertahan di outbox booking-service karena tidak ada broker yang menerimanya, lalu terbit setelah RabbitMQ kembali.

### 5. Kafka beku 30 detik

`docker pause` kontainer Kafka selama 30 detik; pembayaran diselesaikan selama beku. Webhook menunggu produser Kafka selama beku, lalu seluruhnya terbit.

**Yang tidak diuji skenario ini:** pembekuan yang lebih lama dari jenjang coba-ulang produser. Saat merancang skenario ini ditemukan bahwa payment-service dapat kehilangan `payment.succeeded` selamanya dalam keadaan itu. Lihat [Temuan Step 28](../plan/step-28-chaos-reconciliation.md#temuan). Cacat itu **belum diperbaiki**.

### 6. Redis beku 10 detik

`docker pause` Redis lima detik sebelum dua hold kedaluwarsa, selama 10 detik: saat terburuk, karena notifikasi keyspace dan pelepasan kursi sama-sama butuh Redis. Dua pemesanan yang sudah dibayar CONFIRMED. Dua yang ditinggalkan EXPIRED, tanpa kursi yatim di Redis maupun hold yatim di supplier.

### 7. PostgreSQL menolak koneksi 15 detik

Basis data booking: `ALLOW_CONNECTIONS false` ditambah `pg_terminate_backend`, selama 15 detik. booking-service tetap hidup selama penolakan, dan tidak ada proses yang dinyalakan ulang.

### 8. Webhook terlambat 5 menit

Notifikasi settlement ditahan lima menit, jauh setelah hold 40 detiknya kedaluwarsa dan kamarnya dilepas. Kedua pemesanan EXPIRED, dan setiap pembayaran direfund otomatis (refund SUCCEEDED). Waktu pulih dihitung dari notifikasi terlambat diterima sampai refund tuntas.

### 9. Webhook ganda dengan urutan terbalik

Per pembayaran: `settlement`, `settlement` yang sama dikirim ulang, lalu `pending` yang lebih tua tiba paling akhir. Keenam notifikasi dijawab 200: yang ganda dan yang tidak berurutan diabaikan, bukan ditolak, karena penolakan membuat penyedia terus mengirim ulang. Tepat satu `PaymentRecorded` per pemesanan, dan nol refund untuk pembayaran skenario ini.

### 10. Rekonsiliasi ujung ke ujung

Dua ketidaksesuaian yang tidak terlihat saga dibuat langsung di mock-supplier: satu pemesanan CONFIRMED dibatalkan diam-diam di supplier, dan satu pemesanan REFUNDED dibuat ulang di supplier di luar saga. Operator meminta putaran rekonsiliasi lewat rute yang dipakai panel (`POST /ops/bookings/reconciliation/run` di booking-service; antarmuka panelnya sendiri tidak dijalankan dalam uji ini). Putaran itu menandai keduanya ke `NEEDS_REVIEW`, lalu selesai. Sesudahnya tidak ada satu pun refund maupun perintah supplier: rekonsiliasi hanya menandai, tidak memperbaiki.

## Trace satu pemulihan lengkap

Skenario 3, satu pemesanan, dari webhook pembayaran sampai konfirmasi di supplier, melintasi proses yang dibunuh. Trace diambil dari jalan lokal, karena artifact CI pertama tidak terunggah (lihat [bagian akhir](#yang-belum-terbukti)).

- Berkas: [`chaos/trace-pemulihan-70ee511bdfdba3612dcb7f053c99039d.json`](chaos/trace-pemulihan-70ee511bdfdba3612dcb7f053c99039d.json). 43 span, 3 service, 31,0 detik.
- Tag proses yang menyebut host, pengguna, PID, atau path lokal (`host.id`, `host.name`, `process.command*`, `process.executable.*`, `process.owner`, `process.pid`) dibuang sebelum disimpan.

![Trace pemulihan di Jaeger](chaos/jaeger-trace-pemulihan.png)

Cara membacanya:

1. **Detik 0** — payment-service menerima webhook (`POST /webhooks/midtrans`). Ia mengklaim notifikasi di `webhook_events`, mengubah pembayaran menjadi SUCCEEDED, menerbitkan `payment.succeeded`, lalu menutup klaimnya. Seluruhnya 213 ms. booking-service sudah dibunuh pada saat ini.
2. **Jeda 30,4 detik** — proses booking-service mati lima detik, lalu proses baru menyala dan bergabung ulang ke consumer group Kafka. Tidak ada span di jeda ini, dan memang tidak boleh ada: tidak ada yang memproses pemesanan itu.
3. **Detik 30,6** — proses booking-service yang BARU mengonsumsi `payment.succeeded` yang menunggu di Kafka. Dalam satu transaksi (`BEGIN` … `COMMIT`) ia mencatat pesan di `consumed_messages`, mengubah pemesanan menjadi PAID, menambah `booking_events`, memajukan `saga_states`, dan menulis perintah konfirmasi ke `outbox`.
4. **Detik 30,8** — supplier-service menerima perintah dari RabbitMQ, memanggil mock-supplier (`POST /sky/bookings`), dan mencatat permintaannya di `supplier_requests`.
5. **Detik 31,0** — booking-service mengonsumsi jawaban supplier dan, dalam satu transaksi lagi, mengonfirmasi pemesanan dan menulis peristiwanya ke `outbox`.

Setiap span di langkah 3–5 adalah anak dari `POST` webhook di langkah 1. Konteks trace bertahan melintasi kematian proses karena ia dibawa di header pesan Kafka dan RabbitMQ, bukan di memori proses.

Trace ini ditampilkan ulang di Jaeger lokal untuk tangkapan layar: berkas JSON di atas diubah ke OTLP lalu dikirim ke Jaeger dev (`pnpm infra:up`). Isi span-nya sama persis dengan berkas.

## Batasan alat uji

- **Payload webhook skenario 8 dan 9 BUKAN rekaman asli sandbox Midtrans.** Prompt Step 28 meminta rekaman notifikasi sandbox beserta tanda tangannya. Rekaman itu tidak ada di repositori, dan server key sandbox tidak tersedia. Yang dipakai: notifikasi berbentuk notifikasi Midtrans dengan tanda tangan sha512 yang dihitung dengan rumus Midtrans atas server key uji. Kegagalan disuntikkan di batas port PaymentGateway (stub Midtrans), karena sandbox Midtrans tidak dapat diperintah mengirim webhook terlambat atau terbalik (Q1). Verifikasi tanda tangan payment-service tetap berjalan, tetapi **bukan terhadap data asli penyedia**.
- **Hold 40 detik** di berkas skenario 6, 8, dan 9, bukan 15 menit produksi. Menunggu lima belas menit per skenario membuat rangkaian ini tidak dijalankan siapa pun.
- **Beban kecil**: dua sampai empat pemesanan per skenario. Rangkaian ini membuktikan kebenaran pemulihan, bukan kapasitas. Kapasitas diukur di [bukti konkurensi](booking-concurrency.md).

## Yang belum terbukti

- **Pemadaman Kafka yang lebih lama dari jenjang coba-ulang produser.** Dari pembacaan kode dan uji sekali pakai, payment-service akan kehilangan `payment.succeeded` dalam keadaan itu. Belum diperbaiki dan belum ada skenario chaos-nya.
- **Satu jalan penuh 10/10 di Windows.** Lihat status di atas: worker vitest mati dengan `0xC0000409` di berkas skenario 6, 8, dan 9, tanpa pesan galat. Di CI (Linux) tidak terjadi.
- **Artifact laporan CI run pertama kosong.** `actions/upload-artifact@v4` tidak menyertakan folder tersembunyi secara bawaan, dan `tests/saga/.chaos/` adalah folder tersembunyi. Diperbaiki dengan `include-hidden-files: true` di workflow. Angka CI di atas dibaca dari log run itu.
- **notification-service, voucher-service, dan saga pembatalan** belum masuk rangkaian chaos.
