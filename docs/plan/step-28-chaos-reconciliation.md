# Step 28 — Chaos test dan rekonsiliasi

**Fase 5** · Milestone 6 · Estimasi 8 jam · Prasyarat: Step 27 · Q4 sudah dijawab: rekonsiliasi masuk MVP

## Tujuan

Membuktikan M11: sistem pulih dari kegagalan yang terjadi di titik paling buruk. Dan menyediakan jaring pengaman terakhir berupa rekonsiliasi dengan supplier.

## Prompt

```
Bangun rangkaian uji chaos dan pekerjaan rekonsiliasi.

Baca terlebih dahulu PRD M6, M11, FR-33, dan keputusan Q4.

=== Uji chaos ===

1. Skenario
   Setiap skenario menjalankan beban pemesanan normal, lalu menyuntikkan
   satu kegagalan pada waktu yang paling merugikan:

   - Supplier mati tepat setelah pembayaran berhasil, sebelum konfirmasi
   - Supplier mati tepat setelah konfirmasi berhasil, sebelum respons diterima.
     Ini kasus ketidakpastian yang paling sulit
   - booking-service dimatikan di tengah saga
   - RabbitMQ dimatikan selama 30 detik lalu dihidupkan
   - Kafka dimatikan selama 30 detik lalu dihidupkan
   - Redis dimatikan selama 10 detik lalu dihidupkan
   - PostgreSQL menolak koneksi sementara
   - Penyedia pembayaran mengirim webhook terlambat 5 menit
   - Penyedia pembayaran mengirim webhook ganda dengan urutan terbalik

   Catatan penting untuk dua skenario pembayaran terakhir:
   Keputusan Q1 memakai sandbox Midtrans, dan sandbox tidak dapat diperintah
   mengirim webhook gagal, terlambat, atau terbalik sesuai kehendak. Karena itu
   kedua skenario ini menyuntikkan kegagalan di batas port PaymentGateway,
   bukan di penyedia. Payload yang dipakai adalah rekaman notifikasi Midtrans
   sungguhan dari sandbox, termasuk tanda tangannya, sehingga verifikasi tanda
   tangan tetap diuji dengan data asli. Catat pendekatan ini di laporan chaos —
   menjelaskan batasan alat uji lebih jujur daripada diam-diam melewatkannya.

2. Yang diverifikasi setelah setiap skenario
   Gunakan helper assertInvariants dari Step 20:
   - Seluruh pemesanan mencapai keadaan final dalam waktu terbatas
   - Tidak ada pembayaran berhasil tanpa konfirmasi atau refund
   - Tidak ada pemesanan bayangan di sisi supplier
   - Tidak ada hold yatim
   - Pemesanan yang tidak dapat diselesaikan otomatis berada di NEEDS_REVIEW,
     bukan menggantung di keadaan lain

3. Otomasi
   - Skrip pnpm chaos:run yang menjalankan seluruh skenario berurutan
   - Setiap skenario mengembalikan sistem ke keadaan bersih sesudahnya
   - Hasil disimpan sebagai laporan

=== Rekonsiliasi (FR-33) ===

4. Pekerjaan berkala
   Keputusan Q4: rekonsiliasi TERMASUK MVP. Ini bukan bagian opsional.
   - Consumer RabbitMQ untuk perintah reconciliation.run, dipicu penjadwal
   - Membandingkan pemesanan di sistem dengan catatan supplier lewat getBooking
   - Ketidaksesuaian yang dicari:
     pemesanan CONFIRMED di sistem tapi tidak ada di supplier
     pemesanan ada di supplier tapi tidak CONFIRMED di sistem
     nilai atau tanggal berbeda
   - Setiap ketidaksesuaian dicatat dan pemesanannya dipindahkan ke
     NEEDS_REVIEW, tidak diperbaiki otomatis. Perbaikan otomatis terhadap
     data finansial tanpa pengawasan lebih berbahaya daripada masalah aslinya
   - Laporan rekonsiliasi dapat dilihat di panel operator

5. Bukti
   - Buat docs/evidence/chaos-report.md berisi seluruh skenario, hasilnya,
     waktu pemulihan, dan berapa banyak yang berakhir di NEEDS_REVIEW
   - Sertakan trace Jaeger dari satu pemulihan lengkap

Commit: test: add chaos scenarios and reconciliation job
```

## Definisi Selesai

- [x] Seluruh sembilan skenario chaos ada dan dapat dijalankan dengan satu perintah: `pnpm chaos:run`, ditambah skenario kesepuluh (rekonsiliasi ujung ke ujung). Laporan selalu ditulis, juga saat ada yang gagal.
- [x] M11 tercapai: seluruh pemesanan mencapai keadaan final pada setiap skenario. `allFinal` menunggu setiap pemesanan, lalu `assertInvariants` Step 20 memeriksanya. Terbukti terhadap Postgres, Redis, Kafka, RabbitMQ, dan mock-supplier sungguhan (Testcontainers), lokal dan di CI. BELUM terhadap Midtrans sungguhan: notifikasi datang dari stub (lihat Temuan).
- [x] Tidak ada pemesanan bayangan di sisi supplier pada skenario mana pun. Diperiksa `assertInvariants` dengan mencocokkan buku mock-supplier dengan `bookings` satu per satu.
- [x] Rekonsiliasi mendeteksi ketidaksesuaian dan memindahkan ke `NEEDS_REVIEW`. Terbukti di unit (`reconcile.test.ts`), integrasi Postgres 16, dan skenario chaos 10 terhadap mock-supplier sungguhan.
- [x] Rekonsiliasi tidak memperbaiki data finansial secara otomatis. Yang dilakukannya hanya `flagMismatch` (perintah domain yang memindahkan ke `NEEDS_REVIEW`) dan mencatat temuan. Penjaga R7 dan R8 membuktikan ia tidak menyentuh pemesanan yang sudah ditinjau dan tidak mengabari pelanggan.
- [x] `docs/evidence/chaos-report.md` berisi hasil lengkap dan trace pemulihan.
- [x] Keputusan Q4 tercatat: [ADR-0005](../adr/0005-rekonsiliasi-dengan-supplier.md).
- [x] Commit terbuat

## Bukti

Hasil per skenario, waktu pulih, dan trace ada di [laporan chaos](../evidence/chaos-report.md).

| Perintah                                                                | Hasil                                                                                                                                                                                                                                                                                                                                   |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pnpm build` · `pnpm typecheck` · `pnpm lint`                           | lulus                                                                                                                                                                                                                                                                                                                                   |
| `pnpm test -- --sequence.shuffle`                                       | lulus di seluruh paket, urutan acak. Pada jalan penuh terakhir (4 Desember, Windows) dua berkas `apps/web` gagal mendapat worker vitest saat build citra Docker berjalan bersamaan, dan cakupan fungsinya turun ke 78,28%; `@tbe/web` dijalankan ulang sendiri: 427/427, fungsi 87,11%. booking-service dijalankan sendiri: 1.055/1.055 |
| Cakupan                                                                 | booking-service baris 98,96% / cabang 98,56% (4 Desember). ops baris 94,3% / cabang 87,4%. Ambang tidak diturunkan                                                                                                                                                                                                                      |
| Integrasi booking-service (Postgres 16 sungguhan)                       | 46 uji lulus: rekonsiliasi bersama uji repository. Job `integration` CI hijau                                                                                                                                                                                                                                                           |
| `pnpm chaos:run` lokal                                                  | **10/10, dalam dua jalan** (Windows). Jalan penuh: 7 lulus; worker vitest mati `0xC0000409` di berkas skenario 6, 8, 9 sebelum asersinya berjalan. Berkas itu dijalankan ulang sendiri: 3/3. Skenario 3 dijalankan ulang sekali lagi untuk trace lengkap: lulus                                                                         |
| Workflow `chaos` di CI                                                  | **10/10** lulus, run [`47285361282`](https://github.com/gilbertusk/travelbookingengine/actions/runs/47285361282), 16 menit 24 detik. Angka laporan chaos berasal dari run ini                                                                                                                                                           |
| `pnpm verify:boundaries/tokens/contrast/money/catalog` · `format:check` | lulus                                                                                                                                                                                                                                                                                                                                   |

### Injeksi pelanggaran

Setiap penjaga dirusak dengan sengaja, uji terkait harus GAGAL, lalu berkas dipulihkan dan `git diff` dipastikan bersih. A = penyapu pemesanan yang ditinggalkan, R = rekonsiliasi.

| #   | Suntikan                                                          | Hasil                                                                                                                                                                       |
| --- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A1  | Batas `updatedAt` dihapus dari kueri `findAbandoned`              | 1 uji gagal                                                                                                                                                                 |
| A2  | Hanya DRAFT, tanpa PRICE_CHECKED                                  | 2 gagal                                                                                                                                                                     |
| A3  | `superseded` dihitung sebagai `abandoned`                         | 1 gagal                                                                                                                                                                     |
| A4  | Versi pertama: transisi yang ditolak domain dilewati (`continue`) | **0 gagal — lolos**. Menemukan celah: domain mengizinkan `cancel` pada HELD. Diperbaiki dengan penjaga eksplisit `preHold`; suntikan ulang (penjaga diganti cast) → 1 gagal |
| A5  | notification-service tidak melewati `abandoned`                   | 1 gagal                                                                                                                                                                     |
| A6  | Urutan `updatedAt` dibalik (desc)                                 | 1 gagal                                                                                                                                                                     |
| R1  | Perbandingan nilai dihapus dari `compare`                         | 3 gagal                                                                                                                                                                     |
| R2  | Setiap 404 dianggap "tidak ada di supplier"                       | 2 gagal                                                                                                                                                                     |
| R3  | `unverified` ikut ditandai NEEDS_REVIEW                           | 1 gagal                                                                                                                                                                     |
| R4  | Saringan `paymentId: { not: null }` dihapus dari kueri kandidat   | **unit 0 (lolos)**, integrasi Postgres 1 gagal                                                                                                                              |
| R5  | Masa tenggang dihapus (`until = now`)                             | 1 gagal                                                                                                                                                                     |
| R6  | Putaran yang selesai dianggap `resumed`                           | 1 gagal                                                                                                                                                                     |
| R7  | `flagMismatch` dipasang pada NEEDS_REVIEW                         | 3 gagal                                                                                                                                                                     |
| R8  | notification-service mengabarkan temuan rekonsiliasi              | 1 gagal                                                                                                                                                                     |
| R9  | Kode `SUPPLIER_BOOKING_NOT_FOUND` diganti `NOT_FOUND`             | 1 gagal                                                                                                                                                                     |
| R10 | Penjaga konfigurasi batas ack RabbitMQ dihapus                    | 1 gagal                                                                                                                                                                     |
| R11 | Slot dicatat terkirim sebelum pengiriman berhasil                 | 1 gagal                                                                                                                                                                     |
| R12 | Urutan pemasangan router rekonsiliasi dibalik                     | 2 gagal                                                                                                                                                                     |
| R13 | Saringan supplier pada perintah dihapus                           | 1 gagal                                                                                                                                                                     |

Perbaikan alat uji chaos di akhir step (pencarian trace, saringan refund skenario 9, pencocokan judul laporan) **tidak disuntik**. Yang dibuktikan hanya arah sebaliknya: sebelum perbaikan, CI gagal pada skenario 3 dan 9 dengan sistem yang sama, dan sesudahnya lulus. Pemeriksaan refund skenario 9 yang baru (tabel `refunds` payment-service kosong) belum pernah dilihat gagal.

## Temuan

### Keputusan dan alternatif yang ditolak

- **Rekonsiliasi hanya menandai, tidak memperbaiki** (ADR-0005). Ketidaksesuaian dicatat di `reconciliation_findings` dan pemesanannya dipindahkan ke `NEEDS_REVIEW` lewat `flagMismatch`. Ditolak: refund atau pembatalan otomatis. Perbaikan otomatis atas data finansial tanpa pengawasan lebih berbahaya daripada ketidaksesuaian itu sendiri.
- **`unverified` tidak ditandai.** Bila supplier tidak dapat ditanya (timeout, 5xx), pemesanan dicatat belum terverifikasi, bukan dipindahkan ke tinjauan. Ditolak: menganggap diam sebagai "tidak ada di supplier" — satu supplier yang lambat akan membanjiri antrean tinjauan dengan pemesanan yang sehat.
- **Kegagalan webhook disuntikkan di batas port PaymentGateway** (stub Midtrans), bukan di penyedia. Sandbox Midtrans tidak dapat diperintah mengirim notifikasi terlambat atau terbalik (Q1).

### Cacat yang ditemukan

- **A4 — `cancel` pada HELD diizinkan domain.** Versi pertama penyapu melewati (`continue`) transisi yang ditolak domain, dan mengandalkan domain menolak HELD. Suntikan A4 lolos tanpa satu pun uji gagal: domain ternyata mengizinkan `cancel` pada HELD, jadi penyapu akan membatalkan pemesanan yang kamarnya sedang ditahan dan pembayarannya mungkin sedang berjalan. Diperbaiki dengan penjaga eksplisit `preHold` di penyapu. Suntikan ulang (penjaga diganti cast) → 1 gagal.
- **Cacat payment-service: `payment.succeeded` dapat hilang selamanya.** Ditemukan saat merancang skenario Kafka. `commit()` di `handle-notification.ts` menyimpan SUCCEEDED, lalu menerbitkan ke Kafka, lalu menutup klaim webhook. Bila penerbitan gagal (Kafka mati lebih lama dari jenjang coba-ulang produser), klaim tidak pernah ditutup. Setiap kiriman ulang Midtrans dijawab 409 `in_progress` selamanya, dan peristiwanya tidak pernah terbit: pengguna membayar, pemesanan kedaluwarsa, uangnya tidak direfund. Itu pelanggaran M6. Dibuktikan dengan uji sekali pakai terhadap palsuan memori. **BELUM diperbaiki di Step 28.** Skenario Kafka 30 detik tetap lulus; pembekuan yang lebih lama dari jenjang coba-ulang produser belum diuji. Perbaikannya (outbox transaksional) adalah PR tersendiri sesudah step ini.
- **Bentrok port.** Grafana (`GRAFANA_PORT=3001` di `infra/.env.example`) dan panel operator (`apps/ops`, `next dev --port 3001`) memakai port yang sama. Belum diperbaiki di step ini.
- **Penjadwal rekonsiliasi mengirim putaran slotnya pada detak pertama**, semenit setelah service menyala — bukan menunggu slot berikutnya. Uji chaos rekonsiliasi dibuat tahan terhadapnya: interval seminggu dan masa tenggang satu detik, lalu putaran diminta lewat rute operator yang dipakai panel.

### Kesalahan saya sendiri

- **R4 — penjaga ganda membuat uji unit buta.** Saringan `paymentId: { not: null }` ada di kueri kandidat dan diulang di use case. Menghapus yang di kueri tidak menggagalkan satu pun uji unit, karena palsuan repository tidak menjalankan kueri Prisma. Hanya uji integrasi Postgres yang menangkapnya.
- **Kedua kegagalan chaos pertama di CI (run `44697836505`, 8/10) ada di alat uji, bukan di sistem.** Pada keduanya `assertInvariants` sudah lulus sebelum baris yang gagal.
  - Skenario 3: `captureTrace` hanya membaca log booking-service. Setelah restart, `system.booking` adalah proses baru yang tidak menulis baris ber-`bookingId` dan ber-`traceId`. Kini log keempat service dibaca, lalu API pencarian Jaeger sebagai cadangan.
  - Skenario 9: `system.midtrans.refunds` dipakai bersama seluruh berkas, dan dua refund itu milik skenario 8. Kini disaring menurut pembayaran skenario itu, ditambah pemeriksaan tabel `refunds` payment-service.
  - Laporan: skenario 8 tampil tanpa angka karena pencocokan judul peka huruf besar-kecil. Kini tidak.
- **Trace pemulihan pertama yang lolos ternyata bukan pemulihan.** Setelah skenario 3 lulus, berkas trace-nya hanya berisi 11 span webhook payment-service (191 ms). `captureTrace` mengunduh begitu ada span pertama, sementara span proses booking-service yang baru tiba belakangan (ekspor berkelompok lima detik). Kini ia menunggu sampai trace memuat booking-service dan jumlah span tidak berubah selama satu jendela ekspor. Jalan berikutnya: 43 span, tiga service, 31 detik.
- **Artifact laporan chaos di CI tidak pernah terunggah.** `tests/saga/.chaos/` adalah folder tersembunyi, dan `actions/upload-artifact@v4` melewatinya secara bawaan (`include-hidden-files: false`); log CI hanya memberi peringatan. Workflow kini menyetel `include-hidden-files: true` untuk laporan dan log.
- **Uji yang terhenti tampil kosong di laporan.** Saat worker vitest mati, uji di berkasnya tercatat `pending` tanpa pesan galat, dan laporan menampilkan baris gagal kosong. Kini laporan menyebut bahwa uji itu tidak selesai karena worker berhenti.

### Belum terjelaskan

- **Worker vitest mati dengan `0xC0000409` di Windows** saat menjalankan berkas skenario 6, 8, dan 9 dalam jalan penuh. Tanpa pesan galat. Kode yang sama sudah tercatat sejak Step 20 dan belum pernah terjadi di CI (Linux). Jalan ulang berkas itu sendiri lulus 3/3.

### Batasan alat uji

- **Payload webhook skenario 8 dan 9 BUKAN rekaman asli sandbox Midtrans.** Prompt meminta rekaman sandbox beserta tanda tangannya. Rekaman itu tidak ada di repositori, dan server key sandbox tidak tersedia. Yang dipakai: notifikasi berbentuk notifikasi Midtrans dengan tanda tangan sha512 yang dihitung dengan rumus Midtrans atas server key uji. Verifikasi tanda tangan payment-service tetap berjalan, tetapi bukan terhadap data asli penyedia.
- **Hold 40 detik di berkas kedaluwarsa**, bukan 15 menit produksi. Menunggu lima belas menit per skenario membuat rangkaian ini tidak dijalankan siapa pun.

### Utang

- Perbaikan cacat payment-service di atas (kritis, M6).
- Rekonsiliasi belum dapat mendeteksi pemesanan di supplier yang sama sekali tidak menyebut pemesanan kita: ia berangkat dari pemesanan kita, bukan dari buku supplier.
- Skenario chaos belum mencakup notification-service, voucher-service, dan saga pembatalan.

## Catatan

Skenario "supplier mati tepat setelah konfirmasi berhasil, sebelum respons diterima" adalah kasus terburuk di seluruh domain ini: pemesanan sudah ada, tetapi sistem tidak tahu. Kalau sistemmu menanganinya dengan benar lewat `getBooking` dan bukan dengan refund membabi buta, kamu sudah memecahkan masalah yang membuat banyak sistem produksi sungguhan kehilangan uang.
