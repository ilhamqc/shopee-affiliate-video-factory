# Changelog

Semua perubahan penting pada proyek ini dicatat di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.7.0] - 2026-12-29

## [0.8.0] - 2027-01-01

### Added
- Fase 8 selesai: teks bergerak otomatis via `drawtext` (menggantikan overlay PNG statis).
- Animasi teks berbeda per elemen: fade in (hook), slide kanan (nama produk), slide bawah + fade (CTA), fade in bertahap (baris detail).
- Timing jeda 3 detik antar teks: hook 0s, produk 3s, detail 6s, CTA 9s.
- Auto-wrap untuk teks panjang (hook & baris detail) agar tidak terpotong.
- Spacing dinamis pada Feature Explanation agar teks tidak overlap.
- Fungsi `_build_drawtext_filters()` untuk tiap variasi.
- `render_video()` diubah: menerima `bg_path` + `drawtext_filters`.

### Changed
- Modul dinaikkan ke v3.0: background bersih (`bg_*_clean.jpg`) + teks digambar FFmpeg.
- Tidak ada lagi `frame_*_cw_text.png` (overlay PNG).
- `MOTION_MAP` tetap: problem_solution/usage=pan_zoom, feature=floating, detail=rotating, buyer=zoom_out.
- ZIP bundle dibuat ulang dengan teks bergerak.

### Fixed
- Teks hook terpotong (dipecah jadi beberapa baris via `_split_lines`).
- Teks fitur overlap (spacing dinamis via return `y_next` dari `add_line`).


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
