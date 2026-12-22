Siap! Supaya PRD **Sintworks** (Next.js) benar-benar pas dengan arah bisnis dan portofoliomu—termasuk kelanjutan dari diskusi sebelumnya soal desain interior, tanpa database/login, dan proteksi aset—kita mulai dulu dengan **10 pertanyaan pilihan ganda** (boleh pilih hurufnya, gabungkan, atau isi jawaban sendiri). Setelah itu, saya sertakan **draf awal PRD Sintworks** yang siap kamu isi ulang.

### 10 Pertanyaan Pilihan Ganda untuk Menyusun PRD Sintworks

*(Jawab dengan format seperti: `1. B`, `2. A`, `5. Custom: ...`)*

1. **Fokus utama Sintworks saat rilis pertama:**
* A. Portofolio & studi kasus desain interior / visualisasi 3D
* B. Landing page jasa *design & build* + kalkulator/estimasi biaya
* C. Katalog konsep ruang/denah siap pakai (mirip kurasi *marketplace*, tanpa checkout)
* D. Gabungan A & B
* E. Jawaban sendiri: ___


2. **Target audiens utama:**
* A. Klien individu (renovasi rumah, apartemen, kafe)
* B. Perekrut / studio desain & arsitektur (B2B / *hiring*)
* C. Klien korporat & pengembang
* D. Campuran semuanya
* E. Jawaban sendiri: ___


3. **Kebutuhan autentikasi & penyimpanan data:**
* A. 100% statis tanpa login & tanpa database (konten dari file JSON/MD/CMS lokal)
* B. Tanpa login user, tapi pakai *headless CMS* (Sanity/Contentful/Strapi) untuk tim
* C. Ada admin login terpisah untuk kelola proyek
* D. Jawaban sendiri: ___


4. **Strategi arsitektur Next.js & hosting:**
* A. App Router + Static Export (`output: 'export'`) di Vercel/Cloudflare Pages
* B. App Router + ISR (*Incremental Static Regeneration*)
* C. Server Rendering penuh
* D. Jawaban sendiri: ___


5. **Tingkat proteksi gambar & aset desain:**
* A. *Watermark* halus + resolusi terbatas + `next/image`
* B. Sama seperti A + *friction* UI (blok *drag*/klik-kanan ringan) & galeri privat terpisah
* C. Fokus kecepatan & SEO saja (tanpa *watermark*)
* D. Jawaban sendiri: ___


6. **Bahasa & lokalisasi:**
* A. Bahasa Indonesia saja
* B. Bilingual (Indonesia & Inggris, misal `/id` dan `/en`)
* C. Bahasa Inggris saja
* D. Jawaban sendiri: ___


7. **Alur konversi / CTA utama:**
* A. Langsung ke WhatsApp dengan pesan terformat otomatis
* B. Form konsultasi singkat (kirim ke email/webhook/CRM)
* C. Unduh *deck* / profil PDF + WhatsApp
* D. Jawaban sendiri: ___


8. **Fitur interaktif yang wajib ada di v1:**
* A. Filter kategori, gaya desain, dan slider luas area + estimasi biaya
* B. *Lightbox* / *modal* studi kasus (foto *before-after*, denah, material)
* C. Keduanya (A & B)
* D. Minimalis saja (tanpa estimator)
* E. Jawaban sendiri: ___


9. **Alur penambahan proyek di masa depan:**
* A. Tambah folder/JSON + *commit* Git (re-deploy otomatis)
* B. Upload lewat dashboard CMS tanpa *coding*
* C. *Object storage* (R2/S3) + *build* terjadwal
* D. Jawaban sendiri: ___


10. **Target metrik sukses (KPI) & jadwal rilis:**
* A. Kecepatan muat (LCP < 2,5 detik) & jumlah *lead* WA/form
* B. Kelengkapan studi kasus & respons perekrut/klien
* C. Keduanya
* D. Jawaban sendiri: ___



---

### Draf Awal PRD — Sintworks (Next.js)

#### 1. Ringkasan Produk

**Sintworks** adalah aplikasi web portofolio dan presentasi layanan desain interior berbasis **Next.js** yang menonjolkan visual editorial, studi kasus ruang, serta estimasi awal tanpa membebani pengguna dengan registrasi akun.

#### 2. Tujuan & Non-Goals

* **Tujuan:** Menampilkan kualitas desain secara meyakinkan, memudahkan penyaringan proyek, menjaga performa galeri, dan mengarahkan pengunjung ke konsultasi.
* **Non-Goals (v1):** Akun pengguna, transaksi *e-commerce* penuh, forum komunitas, dan DRM/proteksi gambar 100% mutlak di sisi klien.

#### 3. User Personas & Use Cases

* **Calon Klien:** Memfilter proyek berdasarkan luas & gaya, membaca *brief*-solusi, lalu memulai konsultasi.
* **Perekrut / Partner:** Meninjau peran, *software*, proses kerja, dan konsistensi hasil visual.
* **Pemilik/Editor Sintworks:** Menambah proyek dan aset gambar baru secara bertahap tanpa merombak kode inti.

#### 4. Ruang Lingkup Fitur (MVP / v1)

* **Halaman Utama:** *Hero slider*, ringkasan layanan, *featured projects*, alur kerja, bukti kepercayaan, CTA.
* **Katalog & Filter:** Penyaringan kategori, gaya desain, luas area, serta tampilan estimasi biaya indikatif.
* **Halaman/Modal Studi Kasus:** Metadata proyek, narasi tantangan & solusi, palet material, perbandingan proses (*before-after*/denah).
* **Kontak & Konversi:** Tombol WhatsApp terarah dan/atau formulir konsultasi ringan.

#### 5. Arsitektur Teknis (Next.js)

* **Konten:** *Content-driven* (JSON/MDX atau *headless CMS* opsional) tanpa database relasional wajib di v1.
* **Media:** Optimasi ukuran, format modern (WebP/AVIF), pengiriman via CDN, dan pemisahan file mentah/CAD di luar repo publik.
* **Keamanan Aset:** *Watermark* konsisten, pembatasan resolusi publik, dan kebijakan akses terpisah untuk dokumen privat.

#### 6. Persyaratan Non-Fungsional & Metrik

* **Performa:** *Lazy loading* galeri, transisi halus, responsif di *mobile* dan *desktop*.
* **SEO & Metadata:** OpenGraph per proyek, struktur heading jelas, *sitemap*.
* **KPI:** *Bounce rate* katalog, klik detail proyek, dan konversi chat/formulir konsultasi.

#### 7. Risiko & Mitigasi

* **Penyalinan gambar:** Mitigasi lewat *watermark*, resolusi terkontrol, dan *file* mentah privat.
* **Bengkaknya ukuran repo saat proyek bertambah:** Pindahkan aset besar ke CDN/*object storage*.

---

Silakan balas dengan jawaban 10 pertanyaan di atas (boleh pakai catatan bebasmu), nanti draf PRD ini langsung saya finalisasi lengkap dengan struktur folder Next.js dan skema data proyeknya.

ini balasannya:
10 Pertanyaan Pilihan Ganda untuk Menyusun PRD Sintworks
1. D
2. D
3. b , pakai supabase
4. D kamu tentuin sendiri
5.A
6. A
7.A
8. E sama sepert yang kamu berikan kode html sebelumnya (saya memakai dan migrasi ke framework )
9. B (apakah ada yang bertentangan dengan jawaban ini)
10.c

ini update nya :
### Catatan Penting: Apakah Jawaban #9 Bertentangan dengan #3 & Keinginan Awalmu?

**Ya, ada ketegangan / potensi konflik yang perlu kamu sadari sejak awal**, meskipun bisa diselesaikan dengan arsitektur yang tepat:

1. **#9 (B — upload lewat dashboard CMS tanpa coding) vs #3 (B — pakai Supabase) vs diskusi awal (tanpa login/sign up):**
* Untuk punya **dashboard upload proyek/gambar tanpa coding**, secara praktis **tetap butuh autentikasi admin** (minimal 1 akun pengelola/editor), karena kalau tidak ada login, siapa pun di internet bisa mengunggah atau menghapus proyek Sintworks.
* **Supabase** memang bisa dipakai untuk ini (Database PostgreSQL untuk metadata proyek + Storage untuk gambar + Auth khusus admin), **tapi** ini berarti kamu **punya database dan auth di sisi admin**—hanya *pengunjung publik* yang tidak perlu login/sign up.


2. **#9 (upload gambar langsung ke dashboard) vs #5 (A — watermark halus + resolusi terbatas):**
* Kalau upload dilakukan langsung dari dashboard tanpa *pipeline* otomatis (Edge Function/worker saat upload atau *transform* saat render), *watermark* bisa terlewat kalau editor lupa. Solusinya: terapkan *watermark* via *server/edge image transform* atau proses *pre-upload* terstandar.


3. **#4 (D — strategi Next.js):**
* Karena ada dashboard CMS berbasis **Supabase**, **Static Export murni (`output: 'export'`)** kurang cocok untuk rute admin/proteksi. Pilihan terbaiknya adalah **Next.js App Router dengan SSR / ISR (Incremental Static Regeneration)** di Vercel: halaman publik tetap super cepat dan di-*cache* (ISR/CDN), sementara halaman `/admin` memakai proteksi sesi Supabase Auth.



---

# Product Requirements Document (PRD) — Sintworks (v1.0)

| Atribut | Detail |
| --- | --- |
| **Produk** | Sintworks — Web Portofolio, Estimator & Layanan Desain Interior |
| **Framework** | Next.js (App Router) + Tailwind CSS |
| **Bahasa Utama** | Bahasa Indonesia |
| **Backend / CMS** | Supabase (PostgreSQL + Storage + Admin Auth) |
| **Status** | Final Draft v1.0 (Migrasi dari prototype HTML) |

---

## 1. Ringkasan Produk & Tujuan

**Sintworks** adalah aplikasi web berbasis **Next.js** hasil migrasi dari prototipe HTML sebelumnya, yang memadukan portofolio editorial desain interior, kalkulator/filter estimasi biaya, dan alur konversi konsultasi. Target audiens mencakup **klien individu**, **perekrut/studio**, serta **klien korporat & pengembang**, tanpa mewajibkan pengunjung melakukan *login* atau *sign up*.

## 2. Keputusan Arsitektur (Jawaban #4)

* **Next.js App Router + ISR / Dynamic Admin:**
* Halaman publik (`/`, `/projects`, alur studi kasus) menggunakan **ISR / caching CDN** agar cepat dan ramah SEO.
* Rute manajemen (`/admin`) diproteksi **Supabase Auth** (khusus internal/editor, bukan akun publik).


* **Pemisahan Aset:** File mentah (CAD, SketchUp, Blender, *raw render* resolusi tinggi) **tidak** masuk ke Supabase Storage publik; hanya aset siap tayang yang diunggah.

## 3. Scope Fitur (Migrasi dari HTML ke Next.js — Jawaban #8)

1. **Hero Slider (3 Slide):** Transisi halus, *eyebrow*, *headline*, *sub-headline*, *counter*, dan CTA utama.
2. **Filter Cerdas & Estimasi Biaya:** Penyaringan berdasarkan **Kategori**, **Gaya Desain**, dan **Slider Luas Area (m²)** dengan pembaruan *real-time* serta tampilan estimasi biaya indikatif.
3. **Modal / Halaman Detail Studi Kasus:** Metadata (lokasi, luas, tahun, estimasi), narasi *Brief/Tantangan* & *Solusi Desain*, serta CTA diskusi konsep serupa.
4. **6 Tahap Proses Kerja (`#process`):** Konsultasi, Survey Lokasi, Konsep & Desain 3D, Presentasi & Revisi, RAB & Penawaran, Produksi & Serah Terima.
5. **Keunggulan Studio (`#why-us`):** Konsultasi awal, *workshop* sendiri, transparansi biaya, garansi pekerjaan.
6. **Alur Konversi (Jawaban #7):**
* Tombol **Konsultasi Gratis** & *floating* **WhatsApp** dengan *pre-filled message* terformat (nama, lokasi/luas, proyek rujukan).
* Modal formulir konsultasi singkat (opsional kirim ke webhook/WA).



## 4. Alur Konten & Admin CMS (Jawaban #3 & #9)

* **Pengunjung Publik:** Akses penuh tanpa *login*; baca portofolio, filter proyek, buka studi kasus, klik WhatsApp.
* **Editor / Pemilik Sintworks (`/admin`):**
* *Login* email/password via **Supabase Auth** (wajib untuk mencegah akses tulis publik).
* CRUD proyek (judul, kategori, gaya, luas, estimasi, lokasi, tahun, *brief*, solusi, urutan *featured*).
* Upload gambar ke **Supabase Storage** (`projects` bucket) dan kelola *order* galeri.
* Setelah simpan/publish, picu **On-Demand Revalidation** (`/api/revalidate`) agar halaman publik terbarui tanpa *rebuild* manual penuh.



## 5. Proteksi Aset & Keamanan (Jawaban #5)

* **Watermark halus & konsisten** pada gambar publik (diterapkan sebelum upload atau via *image transformation* sebelum dipublikasikan).
* **Pembatasan resolusi** untuk *thumbnail* dan *hero* (menghindari distribusi *file* master).
* **Konfigurasi `next/image`** dengan domain/bucket yang dikontrol ketat.
* **Friction dasar UI** (opsional: `draggable={false}` / pencegahan klik-kanan ringan pada galeri) dengan pemahaman bahwa ini bukan DRM mutlak.

## 6. Non-Goals (v1)

* Registrasi/akun *customer* publik & *checkout* pembayaran *online*.
* Penyimpanan *file* CAD/3D mentah di web.
* Multi-bahasa (fokus Bahasa Indonesia di v1).

## 7. Metrik Sukses / KPI (Jawaban #10)

* **Teknis:** *Largest Contentful Paint* (LCP) < 2,5 detik pada halaman utama & galeri, responsif di *mobile* dan *desktop*.
* **Bisnis & Kredibilitas:** Jumlah klik/konversi ke WhatsApp & formulir konsultasi, kelengkapan studi kasus per proyek, serta respons perekrut/klien.

## 8. Skema Data Minimal (Supabase)

* **`projects`:** `id`, `slug`, `title`, `category`, `style`, `area_m2`, `price_label`, `location`, `year`, `hero_image_url`, `brief`, `solution`, `is_featured`, `published_at`, `created_at`.
* **`project_images` (opsional):** `id`, `project_id`, `image_url`, `caption`, `sort_order`.
* **RLS (*Row Level Security*):** `SELECT` publik hanya untuk baris `published_at IS NOT NULL`; `INSERT/UPDATE/DELETE` hanya untuk *role*/user admin terautentikasi.

---

Kalau kamu setuju dengan kompromi **Auth khusus admin di `/admin`** (sementara pengunjung tetap tanpa *login*), langkah berikutnya bisa langsung ke **struktur folder Next.js + SQL skema Supabase + setup `/api/revalidate`**.