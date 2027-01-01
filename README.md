# Shopee Affiliate Video Factory

**Status:** ✅ Versi 6.0 — Fase 1–11 selesai. Video multi-foto dengan transisi, gerakan kamera bervariasi, teks bergerak, copywriting manual, dan voiceover otomatis (Edge TTS Ardi).
**Video output:** 5 variasi kreatif per produk (Problem-Solution, Feature Explanation, Product Detail, Buyer Consideration, Product Usage), format MP4 1080×1920, durasi 15 detik.

**Cara mulai cepat:** lihat bagian [Cara Pakai](#cara-pakai) di bawah.
Browser-first, open-source tool to convert authorized product photos into original vertical promotional videos.

## Tujuan
Aplikasi berbasis browser (Google Colab) yang mengubah foto produk (dengan hak penggunaan sah) menjadi video promosi vertikal orisinal, lengkap dengan hook, caption, CTA, dan hashtag.

## Tech Stack
- Python
- FFmpeg
- Pillow
- Google Colab
- GitHub

## Roadmap
- [x] Phase 1: GitHub & Colab setup
- [x] Phase 2: Foto produk → video MP4
- [x] Phase 3: Variasi kreatif
- [x] Phase 4: Caption & hashtag generator
- [x] Phase 5: Batch processing & ZIP export
- [x] Phase 6: Test, optimize & document

## Catatan
- Budget target: Rp0
- Dikembangkan dari Android browser
- Patuh pada kebijakan Shopee Affiliate & Shopee Video

---

## Cara Pakai

### 1. Buka Notebook di Google Colab
- Upload foto produk ke Google Drive, folder `shopee_factory/` (misal `1.jpg`).
- Buat notebook Colab baru, atau buka notebook yang sudah ada di repo ini.

### 2. Mount Google Drive
Jalankan sel ini setiap kali memulai sesi baru di Colab:

```python
from google.colab import drive
drive.mount('/content/drive')
