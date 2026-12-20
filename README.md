# Editing Video — Daftar Tools & Skills Open-Source

Daftar terkurasi tools dan skills editing video open-source. Semua gratis, tinggal clone dari GitHub.

## Isi

- [Editor video](#editor-video)
- [Potong & olah video pakai kode](#potong--olah-video-pakai-kode)
- [Subtitle & transkrip otomatis](#subtitle--transkrip-otomatis)
- [Audio](#audio)
- [Kualitas video](#kualitas-video)
- [Lainnya](#lainnya)
- [Rekomendasi mulai](#rekomendasi-mulai)

## Editor video
- **OpenCut** — editor video open-source, alternatif CapCut versi web/desktop
  https://github.com/OpenCut-app/OpenCut
- **Kdenlive** — editor video profesional gratis (Linux/Windows/Mac)
  https://github.com/KDE/kdenlive
- **Shotcut** — editor video gratis, ringan, banyak format
  https://github.com/mltframework/shotcut
- **OBS Studio** — rekam layar + live streaming
  https://github.com/obsproject/obs-studio
- **Editroom** — workflow edit video dibantu AI
  https://github.com/robbietilton/Editroom

## Potong & olah video pakai kode
- **FFmpeg** — fondasi semua editing: potong, gabung, kompres, convert, subtitle bakar, dll
  https://ffmpeg.org
- **editly** — edit video deklaratif pakai JSON/JS (template, transisi, teks)
  https://github.com/mifi/editly
- **Mediabunny** — baca/tulis/convert video langsung di browser (JavaScript)
  https://github.com/Vanilagy/mediabunny
- **PyAV** — baca/tulis video dengan Python
  https://github.com/PyAV-Org/PyAV
- **OpenCV** — olah frame video, deteksi wajah/objek
  https://github.com/opencv/opencv
- **Supervision** — anotasi & tracking objek di video
  https://github.com/roboflow/supervision
- **Norfair** — tracking objek bergerak di video
  https://github.com/tryolabs/norfair

## Subtitle & transkrip otomatis
- **Whisper (OpenAI)** — transkrip suara jadi teks/subtitle otomatis, banyak bahasa
  https://github.com/openai/whisper
- **whisper.cpp** — Whisper versi ringan, jalan di CPU
  https://github.com/ggml-org/whisper.cpp
- **stable-ts** — subtitle Whisper dengan timestamp kata-per-kata yang rapi
  https://github.com/jianfch/stable-ts
- **pysubs2** — edit file subtitle (.srt/.ass) pakai Python
  https://github.com/tkarabela/pysubs2
- **libass** — render subtitle .ass (karaoke, styling)
  https://github.com/libass/libass

## Audio
- **Demucs** — pisahkan vokal dari musik (stem separation)
  https://github.com/adefossez/demucs
- **DeepFilterNet** — bersihkan noise suara rekaman
  https://github.com/Rikorose/DeepFilterNet
- **pyannote-audio** — deteksi siapa yang bicara (diarization)
  https://github.com/pyannote/pyannote-audio

## Kualitas video
- **Real-ESRGAN** — upscale video/gambar jadi lebih tajam (AI)
  https://github.com/xinntao/Real-ESRGAN
- **RIFE** — interpolasi frame, bikin video slow-motion halus
  https://github.com/hzwer/ECCV2022-RIFE

## Lainnya
- **yt-dlp** — download video dari YouTube dll
  https://github.com/yt-dlp/yt-dlp
- **AI YouTube Shorts Generator** — bikin shorts otomatis dari video panjang
  https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator

## Rekomendasi mulai
1. Baru mulai edit: **OpenCut** atau **Shotcut**
2. Edit otomatis pakai AI/agent: **FFmpeg** + **Whisper** buat subtitle
3. Konten TikTok/Reels: **editly** buat template + **Demucs** buat pisah vokal

## Lisensi

Daftar ini berlisensi [MIT](LICENSE). Setiap tool di atas tetap memakai lisensi aslinya masing-masing — cek repo-nya sebelum dipakai untuk keperluan komersial.
