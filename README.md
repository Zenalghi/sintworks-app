<div align="center">

# Sintworks

**Web Portofolio Editorial, Estimator Biaya & Layanan *Design & Build* Desain Interior**

[![Next.js](https://img.shields.io/badge/Next.js-App%20Router-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20Storage-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel%20ISR-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
[![Language](https://img.shields.io/badge/Bahasa-Indonesia-red?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Status-PRD%20v1.0%20Ready-blue?style=for-the-badge)](./Docs/prd.md)

</div>

---

## Ringkasan

**Sintworks** adalah aplikasi web portofolio dan presentasi layanan desain interior berbasis **Next.js (App Router)** yang dirancang untuk menampilkan studi kasus ruang secara editorial, memfilter proyek dengan estimasi biaya indikatif, dan mengarahkan calon klien langsung ke konsultasi WhatsApp—**tanpa mewajibkan pengunjung membuat akun atau login**.

Pengelolaan konten dan unggah proyek dilakukan melalui dashboard internal `/admin` yang diproteksi **Supabase Auth**, didukung **Supabase PostgreSQL**, **Supabase Storage**, serta **On-Demand Revalidation** agar halaman publik tetap cepat dengan *caching* ISR.

> Dokumentasi kebutuhan lengkap tersedia di [`Docs/prd.md`](./Docs/prd.md).

---

## Fitur Utama

- **Hero Slider Editorial (3 Slide):** Presentasi visual utama dengan *headline*, *eyebrow*, indikator *counter*, dan CTA terarah.
- **Filter Cerdas & Estimator Biaya:** Penyaringan proyek secara *real-time* berdasarkan **Kategori**, **Gaya Desain**, dan **Slider Luas Area (m²)** beserta estimasi biaya indikatif.
- **Detail Studi Kasus:** Menampilkan metadata proyek (lokasi, luas, tahun, estimasi), narasi *Brief / Tantangan*, *Solusi Desain*, dan galeri visual.
- **6 Tahap Proses Kerja & Keunggulan Studio:** Penjelasan alur *design & build* (Konsultasi hingga Serah Terima), *workshop* mandiri, transparansi biaya, dan garansi pekerjaan.
- **Alur Konversi Langsung:** Tombol konsultasi & *floating* **WhatsApp** dengan pesan terformat otomatis serta modal formulir konsultasi ringan.
- **Admin CMS (`/admin`):** Manajemen CRUD proyek dan unggah gambar ke Supabase Storage tanpa *coding*, terhubung dengan `/api/revalidate`.
- **Proteksi Aset Visual:** *Watermark* halus konsisten, pembatasan resolusi publik, kontrol `next/image`, serta pemisahan *file* mentah (CAD/3D) di luar repository publik.

---

## Tech Stack & Arsitektur

| Lapisan | Teknologi | Peran |
| :--- | :--- | :--- |
| **Frontend** | Next.js (App Router), Tailwind CSS | UI editorial responsif, ISR untuk halaman publik, SSR/dinamis untuk `/admin` |
| **Database** | Supabase PostgreSQL + RLS | Penyimpanan metadata proyek (`projects`) & galeri (`project_images`) |
| **Storage** | Supabase Storage | Hosting gambar publik siap tayang (bucket `projects`) |
| **Autentikasi** | Supabase Auth | Proteksi akses tulis khusus admin/editor di `/admin` |
| **Caching** | Next.js ISR + `/api/revalidate` | Pembaruan konten publik instan setelah edit di CMS |
| **Hosting** | Vercel | Deployment, Edge CDN, dan optimasi gambar |

---

## Skema Database (Supabase)

### `projects`
Menyimpan data utama proyek portofolio:
- `id`, `slug`, `title`, `category`, `style`, `area_m2`, `price_label`, `location`, `year`
- `hero_image_url`, `brief`, `solution`, `is_featured`, `published_at`, `created_at`

### `project_images` *(Opsional)*
Menyimpan galeri gambar tambahan per proyek:
- `id`, `project_id`, `image_url`, `caption`, `sort_order`

### Row Level Security (RLS)
- **Publik (`anon`):** Hanya `SELECT` untuk proyek dengan `published_at IS NOT NULL`.
- **Admin (`authenticated`):** Akses penuh (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) untuk akun pengelola terautentikasi.

---

## Memulai Pengembangan (Getting Started)

### 1. Prasyarat
- Node.js 18+ / 20+
- Akun & proyek [Supabase](https://supabase.com/)
- Akun [Vercel](https://vercel.com/) (untuk deployment)

### 2. Konfigurasi Environment Variables
Buat file `.env.local` pada root proyek Next.js dan isi variabel berikut:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key
REVALIDATION_SECRET=your-random-secret-token
NEXT_PUBLIC_WHATSAPP_NUMBER=628xxxxxxxxxx
```

### 3. Instalasi & Jalankan Lokal
```bash
# Install dependencies
npm install

# Jalankan server development
npm run dev
```
Buka `http://localhost:3000` di browser untuk melihat aplikasi.

---

## Target KPI (v1.0)

- **LCP (Largest Contentful Paint):** < 2,5 detik pada halaman utama dan galeri.
- **Responsivitas:** Optimal di perangkat *mobile* maupun *desktop*.
- **Konversi:** Meningkatkan klik konsultasi WhatsApp terformat dan pengiriman formulir.

---

## Non-Goals (v1.0)

- Login / registrasi untuk pengunjung publik.
- Transaksi *e-commerce* / *checkout* pembayaran *online*.
- Penyimpanan *file* mentah CAD/SketchUp/Blender di web.
- Multi-bahasa (v1 fokus pada **Bahasa Indonesia**).

---

## Dokumentasi Terkait

- [`Docs/prd.md`](./Docs/prd.md) — Product Requirements Document (PRD v1.0) lengkap.
- [`tools.md`](./tools.md) — Referensi lokal *skills* dan *MCP servers* Antigravity.
