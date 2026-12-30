# mengarahkan-agen-bnn-dss
Pendukung Keputusan Multi-Agen Berbasis Basis Data untuk Intelijen Legal, Kepatuhan Prosedur, dan Asesmen Rehabilitasi Narkotika.
# Mengarahkan Agen (Agent Orchestration) — BNN DSS

**Sistem Pendukung Keputusan Multi-Agen Berbasis Basis Data untuk Intelijen Legal, Kepatuhan Prosedur, dan Asesmen Rehabilitasi Narkotika**

* **Pencipta / Penulis:** Jeffri Alfian Ardiansyah
* **Tahun:** 2026
* **Dasar Kerangka Hukum:** UU No. 35 Tahun 2009 tentang Narkotika (*Decision-Support System*)

## Deskripsi Singkat
Proyek ini mendokumentasikan arsitektur perangkat lunak dan skema basis data untuk mengorkestrasi **4 agen kecerdasan buatan** secara berurutan di bawah kendali seorang *Lead Director* (manusia berwenang):

1. **AG-BNN-01 (`Intel Analyst Agent`)** — Mengolah laporan resmi menjadi *Brief Intelijen* dan memisahkan fakta dari indikasi.
2. **AG-BNN-02 (`Legal & Compliance Agent`)** — Mengevaluasi kelengkapan izin/surat perintah serta menandai `[PROSEDUR BELUM LENGKAP]` bila syarat belum terpenuhi.
3. **AG-BNN-03 (`Tactical & Risk Planner`)** — Menyusun rencana pengamanan minim risiko, protokol *Chain of Custody*, dan alur serah terima menuju TAT.
4. **AG-BNN-04 (`Rehab & Reporting Agent`)** — Menyusun rekomendasi rehabilitasi medis/psikososial tanpa stigma dan mengintegrasikan Laporan Terpadu.

> **Catatan Kepatuhan:** Sistem ini secara tegas bukan merupakan alat penyadapan ilegal, melainkan purwarupa pendukung keputusan (*decision-support system*) berbasis data laporan resmi.

## Struktur Berkas
- `index.html` — Antarmuka web interaktif *single-file* (menjalankan pipeline 4 agen & ekspor log JSON).
- `schema.sql` — Skema basis data relasional (4 tabel inti + *seed data* agen).
- `agents_config.json` — Konfigurasi metadata, *workflow*, batasan, dan format keluaran 4 agen.
- `Makalah_Publikasi_Mengarahkan_Agen_2026.pdf` — Naskah makalah teknis (format IMRaD).

## Sitasi
> Ardiansyah, J. A. (2026). *Mengarahkan Agen (Agent Orchestration): Sistem Pendukung Keputusan Multi-Agen Berbasis Basis Data untuk Intelijen Legal, Kepatuhan Prosedur, dan Asesmen Rehabilitasi Narkotika*. Malang, Indonesia.
