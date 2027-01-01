# Changelog

Semua perubahan penting pada proyek ini dicatat di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.11.0] - 2027-01-01

### Added
- Fase 11 selesai: voiceover otomatis via Edge TTS (Ardi Neural, tweaked: pitch +5Hz, volume -10%).
- Modul `voiceover_factory.py`:
  - `get_voiceover_spec()` — 4 titik narasi per variasi (0s, 3s, 6s, 9s)
  - `generate_voiceover_segments()` — auto-rate (+8% → +15% → +25% → +35%) sampai durasi muat
  - `attach_voiceover()` — gabung audio ke video via adelay + amix
  - `attach_all_voiceovers()` — terapkan ke semua 5 video
- Retry + backoff untuk mengatasi error `ConnectionClosedBeforeAudio` dari Edge TTS.
- Delay 1.5s antar segmen untuk menghindari rate limit.
- Shorten hooks[2] ("MAZERO 280 gram") dan hooks[3] ("Jamu terdaftar POM") agar muat di 2.8s tanpa rate tinggi.
- Semua segmen akhirnya @ +8% (natural, tidak tergesa-gesa).

### Changed
- Video final: `video_*_cw_vo.mp4` (5 file dengan voiceover).
- ZIP bundle final: 18.78 MB (5 video voiceover + 2 JSON).
- File perantara (bg_multi, scene, seg audio, test) dihapus setelah render.

### Lesson Learned
- Edge TTS bisa rate-limit/putus koneksi — perlu retry + delay.
- Teks hook untuk narasi harus pendek (~35 char) agar narasi natural di rate rendah.
- Prinsip: tidak semua teks layar harus dinarasikan — hanya yang muat di slot waktunya.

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
