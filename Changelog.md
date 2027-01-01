# Changelog

Semua perubahan penting pada proyek ini dicatat di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.10.0] - 2027-01-01

### Added
- Fase 10 selesai: modul AI copywriting (opsional) — `ai_copywriting.py` (OpenRouter) dan `ai_copywriting_gemini.py` (Gemini multimodal).
- Validasi klaim otomatis (`validate_claims`): banned words, struktur JSON, harga/diskon tak terverifikasi, panjang hook.
- Fallback ke rule-based bila AI gagal validasi.
- Mode copywriting manual via `copywriting.json` — direkomendasikan untuk produksi rutin (cepat, tanpa API, tanpa antrean).
- Fungsi `print_review()` untuk review manual sebelum posting.
- Soften klaim otomatis ("atasi" → "bantu ringankan").

### Changed
- Alur produksi: `copywriting.json` (manual/AI) → `video_factory.make_all` → ZIP.
- Modul video_factory tetap v4.0 (tidak diubah).
- ZIP bundle final: 18.4 MB.

### Lesson Learned
- AI gratis (OpenRouter router / Gemini free) kadang lambat / rate-limited / JSON invalid — tidak cocok untuk produksi massal.
- Copywriting manual + validasi = alur paling andal dan bisa diprediksi.
- AI tetap berguna untuk cari ide (copy-paste hasilnya ke manual).

### Removed
- File perantara multi-foto (`bg_multi_*`, `scene_*`) dihapus setelah render.
- File tes `test_multi_xfade.mp4` dihapus.

## [Unreleased]

### Added
- Dokumentasi "Cara Pakai", "Struktur File", "Cara Ganti Produk", dan "Kepatuhan" di README.
- File CHANGELOG.md ini.

## [0.5.0] - 2026-12-28

### Added
- Fase 5 selesai: modul `video_factory.py` yang menggabungkan semua variasi.
- Fungsi `make_all()` untuk generate 5 video sekaligus.
- ZIP export (`output_bundle_mazero.zip`) berisi 5 video + 2 JSON.

### Tested
- Tes generik dengan produk fiktif (TESTPRODUK) membuktikan modul tidak hardcoded ke Mazero.

## [0.4.0] - 2026-12-27

### Added
- Fase 4 selesai: generator copywriting rule-based (`copywriting.json`).
- Integrasi copywriting ke 5 variasi video (data-driven).
- Auto-wrap teks untuk hook yang panjang.
- Dedupe hashtag.

## [0.3.0] - 2026-12-26

### Added
- Fase 3 selesai: 5 prototipe variasi kreatif (Problem-Solution, Feature Explanation, Product Detail, Buyer Consideration, Product Usage).
- Perbaikan centang manual (font tidak punya simbol ✓).
- Standar kualitas video: CRF 20, preset medium, scaling lanczos.

## [0.2.0] - 2026-12-26

### Added
- Fase 2 selesai: foto produk → video MP4 15 detik, 1080×1920.
- Teknik anti-goyang (scale 2x sebelum zoompan).
- Optimasi ukuran file.

## [0.1.0] - 2026-12-25

### Added
- Fase 1 selesai: repositori GitHub, notebook Colab, `requirements.txt`.
- Tes Python, Pillow, FFmpeg berhasil.
