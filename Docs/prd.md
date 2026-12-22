# Product Requirements Document (PRD) — Sintworks

| Atribut | Detail |
| :--- | :--- |
| **Nama Produk** | **Sintworks** — Web Portofolio, Estimator & Layanan Desain Interior |
| **Versi Dokumen** | v1.0 (Final) |
| **Framework** | Next.js (App Router) + Tailwind CSS |
| **Backend / CMS** | Supabase (PostgreSQL + Storage + Admin Auth) |
| **Hosting Target** | Vercel (ISR + On-Demand Revalidation) |
| **Bahasa Utama** | Bahasa Indonesia |
| **Status** | Siap Implementasi (Migrasi dari prototipe HTML) |

---

## Daftar Isi
1. [Ringkasan Produk & Tujuan](#1-ringkasan-produk--tujuan)
2. [Target Audiens & Persona](#2-target-audiens--persona)
3. [Keputusan Arsitektur](#3-keputusan-arsitektur)
4. [Ruang Lingkup Fitur (v1.0)](#4-ruang-lingkup-fitur-v10)
5. [Alur Konten & Admin CMS](#5-alur-konten--admin-cms)
6. [Proteksi Aset & Keamanan](#6-proteksi-aset--keamanan)
7. [Skema Data & RLS (Supabase)](#7-skema-data--rls-supabase)
8. [Non-Goals (v1.0)](#8-non-goals-v10)
9. [Metrik Sukses & KPI](#9-metrik-sukses--kpi)
10. [Risiko & Mitigasi](#10-risiko--mitigasi)

---

## 1. Ringkasan Produk & Tujuan

**Sintworks** adalah aplikasi web portofolio dan presentasi layanan *design & build* desain interior berbasis **Next.js** (migrasi dari prototipe HTML). Aplikasi ini menggabungkan tampilan visual editorial, studi kasus ruang, filter cerdas dengan estimasi biaya indikatif, serta alur konversi langsung ke konsultasi **tanpa mewajibkan pengunjung melakukan login atau registrasi akun**.

### Tujuan Utama
- Menampilkan kualitas desain interior dan visualisasi 3D secara meyakinkan.
- Memudahkan pengunjung memfilter proyek berdasarkan kategori, gaya desain, dan luas area serta melihat estimasi biaya indikatif.
- Mengarahkan pengunjung yang berminat langsung ke konsultasi WhatsApp terformat atau formulir konsultasi ringan.
- Memungkinkan pemilik/editor menambah atau memperbarui proyek melalui dashboard CMS tanpa *coding*.

---

## 2. Target Audiens & Persona

| Persona | Kebutuhan Utama | Alur di Sintworks |
| :--- | :--- | :--- |
| **Klien Individu** (renovasi rumah, apartemen, kafe) | Melihat referensi gaya, estimasi biaya berdasarkan luas (m²), dan menghubungi studio dengan cepat. | Filter katalog → buka studi kasus → klik tombol WhatsApp terformat. |
| **Perekrut / Partner Studio** (B2B / *hiring*) | Meninjau kualitas visual, narasi *brief* vs solusi, proses kerja, dan kredibilitas studio. | Jelajah *featured projects* → baca studi kasus & 6 tahap proses kerja. |
| **Klien Korporat & Pengembang** | Menilai kapabilitas *design & build*, skala proyek, transparansi biaya, dan garansi. | Tinjau portofolio komersial → bagian keunggulan studio → konsultasi. |
| **Admin / Editor Sintworks** | Mengunggah proyek baru dan mengelola galeri tanpa mengubah kode atau *deploy* manual. | Login di `/admin` → CRUD proyek & upload gambar → publikasi (*auto-revalidate*). |

---

## 3. Keputusan Arsitektur

1. **Next.js App Router + ISR (Incremental Static Regeneration):**
   - Halaman publik (`/`, `/projects`, dan detail studi kasus) menggunakan **ISR / CDN caching** agar waktu muat cepat dan ramah SEO.
   - Rute internal (`/admin`) menggunakan rendering dinamis yang diproteksi **Supabase Auth** (khusus admin/editor; pengunjung publik tetap bebas akses tanpa login).
   - *Static export* murni (`output: 'export'`) tidak dipilih karena kebutuhan autentikasi admin dan dashboard CMS dinamis.
2. **Pemisahan Aset Mentah & Publik:**
   - File mentah berukuran besar (CAD, SketchUp, Blender, *raw render* resolusi tinggi) **tidak** disimpan di repository Git maupun Supabase Storage publik.
   - Hanya aset siap tayang (resolusi terkontrol, format WebP/AVIF) yang diunggah ke Supabase Storage.
3. **Sinkronisasi Konten (*On-Demand Revalidation*):**
   - Setiap perubahan proyek yang dipublikasikan dari `/admin` memicu endpoint `/api/revalidate` agar halaman publik langsung terbarui tanpa *rebuild* penuh.

---

## 4. Ruang Lingkup Fitur (v1.0)

Mengacu pada migrasi dari prototipe HTML ke Next.js:

1. **Hero Slider (3 Slide)**
   - Transisi halus, *eyebrow text*, *headline*, *sub-headline*, indikator *counter* slide, dan tombol CTA utama.
2. **Filter Cerdas & Estimator Biaya**
   - Penyaringan proyek berdasarkan **Kategori**, **Gaya Desain**, dan **Slider Luas Area (m²)**.
   - Pembaruan hasil secara *real-time* beserta tampilan estimasi biaya indikatif.
3. **Modal / Halaman Detail Studi Kasus**
   - Metadata proyek: lokasi, luas area (m²), tahun, dan estimasi biaya.
   - Narasi **Brief / Tantangan** dan **Solusi Desain**.
   - Galeri visual proyek serta tombol CTA untuk mendiskusikan konsep serupa.
4. **6 Tahap Proses Kerja (`#process`)**
   - Konsultasi → Survey Lokasi → Konsep & Desain 3D → Presentasi & Revisi → RAB & Penawaran → Produksi & Serah Terima.
5. **Keunggulan Studio (`#why-us`)**
   - Konsultasi awal gratis, *workshop* produksi sendiri, transparansi biaya, dan garansi pekerjaan.
6. **Alur Konversi & Kontak**
   - Tombol **Konsultasi Gratis** dan tombol *floating* **WhatsApp** dengan *pre-filled message* terformat (mencantumkan nama, lokasi/luas, atau proyek rujukan).
   - Modal formulir konsultasi singkat (opsional meneruskan data ke WhatsApp/webhook).

---

## 5. Alur Konten & Admin CMS

### Pengunjung Publik
- Akses penuh tanpa login/registrasi: melihat halaman utama, memfilter portofolio, membuka studi kasus, dan mengirim pesan konsultasi.

### Editor / Pemilik Sintworks (`/admin`)
- **Autentikasi:** Login email/password menggunakan **Supabase Auth**.
- **Manajemen Proyek (CRUD):** Tambah, edit, hapus, dan atur status publikasi proyek (`slug`, judul, kategori, gaya, luas, estimasi, lokasi, tahun, *brief*, solusi, flag *featured*).
- **Manajemen Galeri:** Upload gambar ke bucket Supabase Storage (`projects`) dan atur urutan tampilan (*sort order*).
- **Publikasi:** Menyimpan perubahan otomatis memicu `/api/revalidate` untuk memperbarui cache ISR halaman publik.

---

## 6. Proteksi Aset & Keamanan

1. **Watermark Halus & Konsisten:** Gambar publik diberi *watermark* sebelum dipublikasikan (baik *pre-upload* terstandar maupun melalui *image transformation pipeline*).
2. **Pembatasan Resolusi:** Gambar *thumbnail* dan *hero* disajikan dalam resolusi web optimal (mencegah distribusi *file* master resolusi penuh).
3. **Kontrol `next/image`:** Konfigurasi `remotePatterns` dibatasi ketat hanya untuk domain/bucket Supabase proyek.
4. **UI Friction Ringan:** Menonaktifkan *drag* gambar (`draggable={false}`) dan menu konteks klik-kanan dasar pada galeri (dengan kesadaran bahwa proteksi sisi klien bukan DRM mutlak).
5. **Row Level Security (RLS):** Kebijakan database dan Storage memastikan hanya admin terautentikasi yang memiliki izin tulis (`INSERT`, `UPDATE`, `DELETE`).

---

## 7. Skema Data & RLS (Supabase)

### Tabel `projects`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `uuid` (PK) | Identifier unik proyek |
| `slug` | `text` (Unique) | URL slug studi kasus |
| `title` | `text` | Judul proyek |
| `category` | `text` | Kategori ruang (mis. Residensial, Komersial) |
| `style` | `text` | Gaya desain (mis. Minimalis, Kontemporer) |
| `area_m2` | `integer` | Luas area dalam m² |
| `price_label` | `text` | Label estimasi biaya indikatif |
| `location` | `text` | Lokasi proyek |
| `year` | `integer` | Tahun pengerjaan |
| `hero_image_url` | `text` | URL gambar utama dari Storage |
| `brief` | `text` | Ringkasan kebutuhan & tantangan klien |
| `solution` | `text` | Pendekatan & solusi desain |
| `is_featured` | `boolean` | Penanda tampil di halaman utama |
| `published_at` | `timestamptz` | Waktu publikasi (`NULL` = draft) |
| `created_at` | `timestamptz` | Timestamp pembuatan baris |

### Tabel `project_images` (Opsional / Galeri Tambahan)
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `uuid` (PK) | Identifier gambar |
| `project_id` | `uuid` (FK) | Referensi ke `projects.id` |
| `image_url` | `text` | URL gambar dari Supabase Storage |
| `caption` | `text` | Keterangan gambar |
| `sort_order` | `integer` | Urutan tampil di galeri |

### Kebijakan RLS (Row Level Security)
- **Publik (`anon`):** Hanya diperbolehkan `SELECT` pada baris dengan `published_at IS NOT NULL`.
- **Admin (`authenticated`):** Diperbolehkan `SELECT`, `INSERT`, `UPDATE`, `DELETE` sesuai role/email admin yang diizinkan.

---

## 8. Non-Goals (v1.0)

- Sistem akun atau login untuk pengunjung/klien publik.
- Fitur keranjang belanja, *checkout*, atau pembayaran *online*.
- Penyimpanan atau distribusi *file* mentah CAD/3D (`.skp`, `.dwg`, `.blend`) di aplikasi web.
- Dukungan multi-bahasa / lokalisasi (v1 fokus pada Bahasa Indonesia).

---

## 9. Metrik Sukses & KPI

| Kategori | Target / Indikator |
| :--- | :--- |
| **Performa Teknis** | *Largest Contentful Paint* (LCP) < 2,5 detik pada halaman utama & galeri; tampilan responsif di *mobile* dan *desktop*. |
| **Konversi Bisnis** | Jumlah klik tombol WhatsApp terformat dan pengiriman formulir konsultasi. |
| **Kredibilitas Portofolio** | Kelengkapan data studi kasus per proyek (*brief*, solusi, metadata) dan respons positif dari klien maupun perekrut. |

---

## 10. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
| :--- | :--- | :--- |
| **Penyalinan aset gambar desain** | Aset portofolio disalahgunakan pihak lain. | Terapkan *watermark* halus, batasi resolusi publik, simpan *file* master di luar repo/Storage publik, dan tambahkan *friction* UI ringan. |
| **Lupa memberi *watermark* saat upload via CMS** | Gambar polos terpublikasi ke web. | Standarisasi SOP *pre-upload* atau terapkan *transform/watermark* otomatis sebelum publikasi. |
| **Ukuran repository membengkak** | *Build* dan *clone* lambat. | Simpan seluruh gambar proyek di Supabase Storage/CDN, bukan di folder `public/` Git. |
| **Konten publik tidak langsung berubah setelah edit** | Pengunjung melihat data lama. | Implementasikan *On-Demand Revalidation* (`/api/revalidate`) setiap kali admin menyimpan atau mempublikasikan proyek. |
