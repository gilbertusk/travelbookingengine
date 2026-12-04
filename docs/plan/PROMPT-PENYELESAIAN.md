# Prompt penyelesaian proyek untuk Claude Code lokal

Berkas ini adalah prompt untuk sesi Claude Code yang berjalan **di komputer pemilik proyek**, yang punya Docker. Isinya: seluruh pekerjaan yang tersisa, dalam urutan pengerjaan, dengan aturan kerja yang sudah disepakati sejak Step 01.

Cara memakainya: buka Claude Code di folder hasil clone repositori ini, lalu tempelkan:

> Baca `docs/plan/PROMPT-PENYELESAIAN.md` di branch `claude/dreamy-clarke-b66hb0` dan kerjakan dari Bagian 0, satu step pada satu waktu.

---

## Bagian 0 — Persiapan

1. Prasyarat:
   - Node 24 (lihat `.nvmrc`); `corepack enable` untuk pnpm 11.2.2.
   - Docker Desktop **menyala**.
   - `gh` CLI sudah login ke GitHub dengan akun yang punya akses tulis ke `gilbertusk/travelbookingengine`. Periksa dengan `gh auth status`.
2. Ambil kode:
   ```bash
   git fetch origin
   git checkout claude/dreamy-clarke-b66hb0
   git pull
   pnpm install
   pnpm build
   ```
3. Baca sebelum menyentuh kode apa pun:
   - `.claude/prds/travel-booking-engine.prd.md`
   - `docs/plan/README.md` dan `docs/plan/CONVENTIONS.md`
   - `docs/plan/step-28-chaos-reconciliation.md`, `step-29-adr-readme.md`, `step-30-cicd-deploy.md`
   - `docs/adr/` (ADR-0001 sampai ADR-0005)
   - Bagian **Temuan** di `docs/plan/step-27-analytics-ops.md`, sebagai contoh gaya dokumen step yang diharapkan.

## Aturan kerja (wajib, sama seperti Step 01–28)

**Alur per step dan Git**

- **Satu step pada satu waktu.** Jangan menggabungkan beberapa step atau beberapa perbaikan dalam satu PR.
- **Setiap step yang selesai langsung di-push ke GitHub**, dengan alur ini:
  1. Buat branch baru dari `main` terbaru, misalnya `step-29-adr-readme` atau `fix/payment-outbox`. Pengecualian: Bagian 1 melanjutkan branch `claude/dreamy-clarke-b66hb0` yang sudah punya PR #14.
  2. Push commit WIP ke branch itu setiap kali satu bagian berarti selesai — jangan menumpuk pekerjaan yang belum di-push.
  3. Setelah verifikasi lokal lulus, buka PR (`gh pr create`), tunggu seluruh check CI hijau (`gh pr checks --watch`), lalu merge (`gh pr merge --merge`).
  4. Laporkan ke pengguna dengan singkat: apa yang selesai, buktinya, apa yang BELUM, dan tautan PR. **Lalu berhenti dan tunggu konfirmasi sebelum step berikutnya** (kesepakatan "satu step, lalu lapor").
- Pesan commit memakai Conventional Commits, dalam bahasa Inggris. Jangan mencantumkan nama model AI di commit, PR, atau kode.
- Jangan pernah force-push ke `main`, dan jangan merge PR yang CI-nya merah.

**Kode dan dokumen**

- Komentar dan dokumen dalam **bahasa Indonesia**. Jelaskan **mengapa**, termasuk alternatif yang ditolak.
- Kredensial hanya dari env, divalidasi Zod di `config.ts`. `process.env` dilarang di tempat lain di bawah `src/` (kecuali `telemetry.ts`). Tidak ada rahasia di repo.
- Pelanggaran `verify:money` tidak pernah ditangani dengan menambah pengecualian. Perbaiki penamaannya.

**Uji dan pembuktian**

- **Setiap penjaga dibuktikan dengan suntikan pelanggaran:** rusak kodenya, lihat uji gagal, pulihkan, periksa `git diff` bersih. Catat tabel suntikan di dokumen step.
- Cakupan: service 85%, domain 95%, jalur kompensasi 100%. **Jangan pernah menurunkan ambang.** Cabang yang tidak tersentuh dipertanyakan dulu; perbaiki desainnya sebelum menambah uji.
- Jalankan uji dengan `--sequence.shuffle`. Tidak ada `as never` atau `as unknown` di uji.
- Uji integrasi **gagal keras** bila env hilang, tidak pernah dilewati.

**Kejujuran dokumen**

- Kotak centang jujur: `[x]` terbukti, `[~]` sebagian (sebutkan sebabnya), `[ ]` belum. Tulis "terbukti terhadap X; BELUM terhadap Y".
- Setiap dokumen step punya bagian **Temuan**: keputusan, alternatif yang ditolak, cacat yang ditemukan, dan kesalahan sendiri.
- README menyebutkan verifikasi yang TIDAK dijalankan.

**Verifikasi lokal sebelum setiap PR**

```bash
pnpm build && pnpm typecheck && pnpm lint && pnpm test -- --sequence.shuffle
pnpm verify:boundaries && pnpm verify:tokens && pnpm verify:contrast && pnpm verify:money && pnpm verify:catalog
pnpm format:check
```

`next build` menulis ulang `apps/*/next-env.d.ts`. Pulihkan dengan `git checkout` sebelum `format:check`; jangan di-commit.

---

## Bagian 1 — Selesaikan Step 28 (PR #14, branch `claude/dreamy-clarke-b66hb0`)

### Yang sudah ada di PR #14

- **Penyapu pemesanan yang ditinggalkan.** DRAFT/PRICE_CHECKED yang tidak disentuh sehari dibatalkan dengan alasan `abandoned`; notification-service melewatinya. Kode: `apps/booking-service/src/application/sweep-abandoned.ts`.
- **Rekonsiliasi (FR-33):**
  - Perintah domain `flagMismatch`.
  - `application/reconcile.ts`, `reconcile-schedule.ts`, `composition/reconciliation.ts`.
  - Tabel `reconciliation_runs` dan `reconciliation_findings`.
  - Rute `/ops/bookings/reconciliation`.
  - Halaman panel `apps/ops` → `/rekonsiliasi`.
  - Rute `POST /internal/suppliers/lookup` di supplier-service.
  - Keputusan Q4 tercatat sebagai ADR-0005.
- **Rangkaian chaos** di `tests/saga/chaos/`, dijalankan dengan `pnpm chaos:run`; workflow `.github/workflows/chaos.yml`.

### Hasil CI chaos terakhir: 8 dari 10 lulus

Kedua kegagalan ada di **alat uji**, bukan di sistem. Pada keduanya, `assertInvariants` sudah lulus sebelum baris yang gagal.

1. **Skenario 3 (booking-service dimatikan)** — `captureTrace` di `tests/saga/chaos/support.ts` melempar "log booking-service tidak menyebut trace". Log proses yang dinyalakan ulang tidak memuat baris yang menyebut `bookingId` bersama `traceId`.
   - Perbaikan: cari baris log ber-`bookingId` dan ber-`traceId` di **keempat** service (`system.booking`, `system.payment`, `system.supplierService`, `system.pricing`), dan ambil yang terakhir.
   - Bila tetap tidak ada, cari lewat API Jaeger `GET /api/traces?service=booking-service&lookback=1h&limit=50`, lalu pilih trace yang span-nya menyebut pemesanan itu.
2. **Skenario 9 (webhook ganda dan terbalik)** — `expect(system.midtrans.refunds).toHaveLength(0)` gagal dengan 2. Daftar refund di stub Midtrans dipakai bersama seluruh berkas `expiry.chaos.test.ts`, dan dua refund itu milik skenario 8.
   - Perbaikan: saring `system.midtrans.refunds` menurut `orderId` pembayaran skenario ini, atau bandingkan panjangnya sebelum dan sesudah skenario.
3. **Laporan** — di `tests/saga/scripts/chaos-run.mjs`, skenario 8 tampil tanpa angka ("—") karena pencocokan judul peka huruf besar-kecil ("8. penyedia…" vs "Penyedia…"). Cocokkan tanpa membedakan huruf besar-kecil, atau cocokkan lewat `id` skenario.

Angka dari CI (run `44697836505`) untuk skenario yang lulus. "Pulih" dihitung dari kegagalan dicabut sampai seluruh pemesanan final:

| Skenario                            | Hasil                  | Pulih                               |
| ----------------------------------- | ---------------------- | ----------------------------------- |
| RabbitMQ mati 30 detik              | 4/4 CONFIRMED          | 3,6 dtk                             |
| Kafka beku 30 detik                 | 4/4 CONFIRMED          | 0,3 dtk                             |
| PostgreSQL menolak koneksi 15 detik | 4/4 CONFIRMED          | 0,2 dtk                             |
| Redis beku 10 detik                 | 2 CONFIRMED, 2 EXPIRED | 0,1 dtk                             |
| Webhook terlambat 5 menit           | lulus                  | angka belum terbaca (lihat butir 3) |
| Supplier mati setelah bayar         | lulus                  | 156 dtk total uji                   |
| Supplier mati setelah konfirmasi    | lulus                  | 31,7 dtk total uji                  |
| Rekonsiliasi ujung ke ujung         | lulus                  | 158,5 dtk total uji                 |

### Yang harus dikerjakan

1. Perbaiki ketiga butir di atas. Jalankan `pnpm chaos:run` **secara lokal** sampai 10/10, lalu push dan pastikan workflow `chaos` dan `integration` hijau di CI.
2. Tulis `docs/evidence/chaos-report.md`:
   - Seluruh skenario, hasil, waktu pulih, dan jumlah yang berakhir di NEEDS_REVIEW.
   - **Trace Jaeger satu pemulihan lengkap**: berkas JSON dari `tests/saga/.chaos/` dan tangkapan layar UI Jaeger, dengan gaya yang sama seperti `docs/evidence/booking-concurrency.md`. Buang tag proses yang menyebut host, pengguna, PID, atau path lokal.
   - Catatan jujur untuk skenario 8 dan 9: payload webhook **bukan** rekaman asli sandbox Midtrans. Tanda tangannya dihitung dengan rumus Midtrans atas server key uji; rekaman asli dan server key sandbox tidak tersedia.
3. Perbarui `docs/plan/step-28-chaos-reconciliation.md` dengan Definisi Selesai yang jujur, bagian **Bukti**, **tabel suntikan**, dan **Temuan**. Data suntikan yang sudah dijalankan:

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

   Bukti lain yang sudah ada:
   - **Uji unit:** 3.324 uji di 18 paket lulus dengan urutan acak.
   - **Cakupan:** booking-service baris 98,4% / cabang 98,2%; ops baris 94,3% / cabang 87,4%.
   - **Integrasi:** rekonsiliasi lulus terhadap Postgres 16 sungguhan (46 uji, bersama uji repository); job `integration` CI hijau.

   Temuan yang wajib dicatat:
   - **A4:** celah `cancel` pada HELD (lihat tabel di atas).
   - **R4:** penjaga ganda membuat uji unit buta. Hanya uji integrasi yang menangkapnya.
   - **Kedua kegagalan chaos pertama** ada di alat uji (skenario 3 dan 9).
   - **Cacat payment-service** yang ditemukan saat merancang skenario Kafka (lihat Bagian 2.1). Dibuktikan dengan uji sekali pakai terhadap palsuan memori; belum diperbaiki di Step 28.
   - **Bentrok port:** Grafana dan panel operator sama-sama di port 3001.
   - **Penjadwal rekonsiliasi** mengirim putaran slotnya pada detak pertama, semenit setelah menyala. Uji rekonsiliasi dibuat tahan terhadapnya.
   - **Ketiadaan rekaman Midtrans** untuk skenario 8 dan 9.

4. Commit terakhir: `test: add chaos scenarios and reconciliation job`. Merge PR #14 setelah CI hijau, lapor, berhenti.

---

## Bagian 2 — Perbaikan cacat (satu PR per butir, berurutan)

### 2.1 payment-service kehilangan `payment.succeeded` — **kritis**

Di `apps/payment-service/src/application/handle-notification.ts`, `commit()` menyimpan status SUCCEEDED lebih dulu, lalu `publish()` ke Kafka, lalu menutup klaim webhook. Bila publish gagal (Kafka mati lebih lama dari batas coba-ulang produser), klaim tidak pernah ditutup. Setiap kiriman ulang Midtrans dijawab 409 `in_progress` selamanya, dan peristiwanya tidak pernah terbit. Akibatnya: pengguna membayar, pemesanan kedaluwarsa, dan uangnya tidak direfund. Ini melanggar M6.

Perbaikan yang diusulkan:

- Outbox transaksional seperti booking-service Step 19: status pembayaran dan baris outbox ditulis dalam satu transaksi, lalu penerbit outbox terpisah mengirimnya.
- Berlaku untuk `payment.succeeded`, `payment.failed`, `payment.refunded`, dan `payment.refund_failed`.
- Pertimbangkan apakah klaim webhook kini boleh ditutup di transaksi yang sama.

Buktikan dengan:

- Uji unit yang **gagal sebelum perbaikan**: publish dilempar sekali, notifikasi dikirim ulang, peristiwa tetap terbit.
- Uji integrasi terhadap Postgres sungguhan.
- Skenario chaos baru: Kafka dibekukan lebih lama dari jenjang coba-ulang produser, lalu M6 tetap terpenuhi.

### 2.2 Bentrok port Grafana dan panel operator

`GRAFANA_PORT=3001` di `infra/.env.example`, sementara `apps/ops` berjalan di port 3001. Pindahkan Grafana ke port lain, misalnya 3002, lalu perbarui seluruh rujukannya: README, dokumen infra, dan `infra/prometheus.yml` bila ada.

### 2.3 Ketentuan tawaran tidak diverifikasi

Lihat Temuan Step 23 dan Step 25. Harga diverifikasi ke supplier, tetapi ketentuan tawaran (nama kamar, sarapan) tidak. Pengguna yang memanggil API langsung dapat menulis ketentuan palsu di vouchernya sendiri. Verifikasi atau turunkan ketentuan dari jawaban supplier saat price check, seperti yang sudah dilakukan untuk kebijakan pembatalan.

### 2.4 Rute `/internal` tanpa perlindungan

Rute ini hanya terlindungi karena gateway tidak merutekannya. Usulkan **satu** pendekatan, misalnya rahasia bersama antar-service lewat header yang divalidasi di middleware shared-kernel dan diambil dari env. Tulis alasan dan alternatif yang ditolak, lalu **tanya pengguna sebelum mengerjakan**: pilihan ini menyentuh semua service.

---

## Bagian 3 — Perapian tampilan `apps/web` (satu PR)

Referensi pengguna: beranda bergaya hero bergambar layar penuh, navigasi transparan di atas gambar, judul besar, dan kartu pencarian satu baris yang menumpang di tepi bawah hero.

**Batasan:** jangan menyalin ilustrasi, logo, atau gaya visual situs lain. Tata letaknya boleh ditiru, gambarnya harus milik sendiri.

1. Buka `docs/design/hero-options.html` di browser. Berkas itu berisi tiga opsi ilustrasi SVG buatan sendiri: A pegunungan, B pantai, C kota senja. **Tanyakan opsi mana yang dipilih pengguna**, atau opsi D (foto bebas lisensi dari Unsplash/Pexels yang dipilih pengguna), sebelum mulai.
2. Pindahkan ilustrasi yang dipilih menjadi komponen di `apps/web` (SVG statis atau komponen React). Pertahankan lapisan gradasi gelap supaya teks putih lulus `verify:contrast`. Pakai token dari `packages/ui`; `verify:tokens` harus tetap lulus.
3. Ubah `SearchBar` menjadi varian kartu di atas hero. Di ponsel, kolomnya ditumpuk vertikal.
4. Perapian lain:
   - Sembunyikan "Sistem desain" dari navigasi untuk pengunjung; cukup di lingkungan pengembangan.
   - Footer lengkap: bantuan, kontak, kebijakan.
   - Saran kota populer di halaman `/cari` sebelum pengguna mencari.
   - Gambar samping di halaman masuk dan daftar.
5. Bukti: tangkapan layar laptop dan ponsel (terang dan gelap), uji komponen, dan seluruh perintah verifikasi.

---

## Bagian 4 — Step 29: ADR dan README bukti

Ikuti `docs/plan/step-29-adr-readme.md`. Tambahan yang sudah disepakati:

- **ADR:**
  - Setiap keputusan Q1–Q7 diangkat menjadi ADR.
  - ADR-0004 (Q3) dan ADR-0005 (Q4) sudah ada; Q1, Q2, Q5, Q6, dan Q7 belum.
  - Tambahkan ADR untuk kafkajs yang tidak lagi dirawat (lihat Temuan Step 19).
- **README utama:**
  - Bagian "Menjalankan" masih bertuliskan "menyusul". Tulis langkah lengkap dari clone bersih sampai `http://localhost:3000` bisa dibuka: `.env` setiap service, migrasi, seed, build, dan dev.
  - **Uji langkah itu sendiri pada folder clone baru.** Pertimbangkan satu skrip `pnpm setup:local`.
- **Rapikan dokumen lama:**
  - Kotak centang Step 01–07 masih banyak yang kosong. Periksa satu per satu: buktikan atau tandai jujur.
  - Kotak centang Step 18.
  - Klaim CI yang basi di Step 20.
- **Pengguna awam:** README juga menjelaskan cara melihat website tanpa Docker (hanya `apps/web`) beserta batasannya.

---

## Bagian 5 — Step 30: CI/CD dan deployment

Ikuti `docs/plan/step-30-cicd-deploy.md` dan keputusan Q7 (demo di tingkat gratis, ditambah video sebagai cadangan).

- **Tanyakan dulu ke pengguna:** platform hosting yang dipakai, dan akun serta kredensial apa yang sudah ia punya. Kredensial **hanya** dimasukkan sebagai secret platform atau secret GitHub Actions oleh pengguna sendiri. Jangan pernah di-commit atau ditulis di chat.
- Hasil akhir yang harus ada: alamat publik untuk website dan panel operator, akun uji di README, panel kendali mock-supplier dapat dipakai untuk demo, dan video 2 menit tertaut di README.
- Periksa seluruh butir PRD Bab 16 dan perbarui statusnya dengan jujur.

---

## Bagian 6 — Utang yang tersisa (tanyakan prioritasnya ke pengguna)

**Pengujian:**

- Uji ujung ke ujung Playwright terhadap seluruh layanan yang berjalan.
- notification-service, voucher-service, dan saga pembatalan belum masuk `tests/saga`.
- Uji beban dengan lebih dari satu instance booking-service.

**Pemantauan:**

- Metrik langkah saga belum diekspor (panel Grafana kosong).
- Belum ada aturan peringatan Prometheus/Alertmanager.

**Keandalan:**

- Latensi hold p95 5–8 detik saat seribu hold tiba bersamaan.
- Refund yang ditolak `not_refundable` baru masuk peninjauan setelah 15 menit.
- PDF yatim di MinIO; belum ada aturan lifecycle.
- Surel duplikat bila proses mati setelah SMTP menerima surel; surel hilang bila notification-service mati lebih dari 48 jam.

**Domain:**

- "Hari ini" memakai tanggal UTC, bukan tanggal setempat properti.
- Kebijakan no-show belum dimodelkan.
- Rekonsiliasi belum dapat mendeteksi pemesanan di supplier yang tidak menyebut pemesanan kita sama sekali.
