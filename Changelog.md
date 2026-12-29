# Changelog

Semua perubahan penting pada proyek ini dicatat di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.7.0] - 2026-12-29

### Added
- Fase 7 selesai: gerakan kamera bervariasi per variasi video.
- `MOTION_MAP` di `video_factory.py`: memetakan variasi → gerakan.
- Fungsi `_build_motion_filter()` mendukung 4 gerakan: `zoom_in`, `zoom_out`, `pan`, `pan_zoom` (orbit).
- Gerakan per variasi:
  - Problem-Solution → `pan_zoom` (orbit: kanan → kiri + zoom in)
  - Feature Explanation → `zoom_in`
  - Product Detail → `pan`
  - Buyer Consideration → `zoom_out`
  - Product Usage → `pan_zoom` (orbit)
- ZIP bundle (`output_bundle_mazero.zip`) dibuat ulang dengan video gerakan baru (9,76 MB).

### Changed
- `render_video()` sekarang punya parameter `motion`.
- `make_variation()` dan `make_all()` otomatis memilih gerakan sesuai `MOTION_MAP`.
- 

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
