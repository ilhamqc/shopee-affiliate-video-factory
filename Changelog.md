# Changelog

Semua perubahan penting pada proyek ini dicatat di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.9.0] - 2027-01-01

### Added
- Fase 9 selesai: multi-foto + transisi crossfade.
- Field `photos` di `product_data.json` (daftar foto, misal `["1.jpg", "2.jpg", "3.jpg"]`).
- `SCENE_MOTIONS`: gerakan kamera berbeda per scene per variasi.
- `render_scene()` dan `render_multi_photo()` di `video_factory.py`.
- Crossfade 0.5 detik antar scene via filter `xfade`.
- Teks bergerak (drawtext) diterapkan setelah xfade — tetap diam saat transisi.
- Backward compatibility: jika `photos` kosong/1 foto, fallback ke single-photo.

### Changed
- Modul dinaikkan ke v4.0.
- Struktur scene per variasi (3 foto × ~5.5 detik + 2 crossfade = 15 detik).
- ZIP bundle dibuat ulang dengan video multi-foto (18.68 MB).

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
