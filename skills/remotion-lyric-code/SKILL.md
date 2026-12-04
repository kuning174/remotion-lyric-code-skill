---
name: remotion-lyric-code
description: Motion design skill for creating 9:16 ultra-macro 3D VS Code lyric-coding videos in Remotion synced to any song. Use when the user provides a music file and song title and wants an aesthetic code-typing video with mirror line reflection, token-adaptive cursor glow, layered depth-of-field, IntelliSense popups, and beat-synced camera motion.
---

# Remotion Lyric-Code Motion Design Skill

Gunakan skill ini setiap kali pengguna mengirim **file musik + judul lagu** dan meminta dibuatkan **video lirik koding** bergaya sinematik *ultra-macro* 3D (`1080×1920`, `60 fps`).

---

## 1. Alur Kerja Wajib (Dari Audio ke Video)

1. **Inspeksi Audio & Sinkronisasi Lirik (Jangan Menebak)**:
   - Ukur durasi tepat dengan `ffprobe` dan analisis kurva RMS/peak per `0.1s` menggunakan `ffmpeg` + Node untuk menemukan titik *beat drop*, tempo BPM, dan akhir lagu.
   - Untuk akurasi timestamp per kata/frasa: gunakan *word-level alignment* (`whisper` / `whisperx` / `stable-ts`, atau `.lrc`/`.srt` dari pengguna jika tersedia), lalu verifikasi dengan memotong/mendengarkan segmen audio (`5–10` detik per klip) bila tool audio tersedia.
   - Sisakan *tail* `0.8–1.5` detik di akhir komposisi untuk *reverb decay* dan *fade-out* halus (hitung `durationInFrames` dari total durasi akhir).
2. **Tentukan Gaya Anti-Monoton (Pilih dari Style Matrix di Bagian 3)**:
   - Jika pengguna tidak menyebut gaya spesifik, **pilih kombinasi yang paling cocok dengan emosi/genre lagu** (jangan selalu memakai preset yang sama): **1 Arketipe Editor + 1 Palet Warna + 1 Metafora Sintaks + minimal 2 Mikro-Interaksi**.
   - Sesuaikan kecepatan ketik: *smooth flow* untuk lagu pelan/orkestra/ballad; *beat-chopped bursts*, *kick-synced zoom micro-punch*, dan *tilt snap* untuk Phonk/EDM/Montagem.
   - Hindari *terminal outro* untuk lagu emosional/ballad kecuali diminta; gunakan *unreachable code* atau *bokeh fade*.
3. **Tulis Lirik Langsung Sebagai Sintaks TypeScript**:
   - Hindari teks teknis/kode acak yang tidak nyambung dengan lagu. Ubah **lirik asli lagu** menjadi sintaks ekspresif sesuai metafora yang dipilih.
   - **Batas panjang baris `9:16`**: Jaga panjang tiap baris **maksimal ~28–36 karakter** agar tetap terbaca utuh saat zoom *ultra-macro*. Pecah kalimat panjang menjadi *method chaining* multi-baris ber-indentasi atau argumen bertingkat.
   - Sesuaikan nama file, tab, dan breadcrumb dengan identitas pengguna jika ada (misal `src > User > TS judul_lagu.ts`).

---

## 2. Empat Lapisan Visual Utama & Guardrail Remotion (Wajib)

1. **Kamera Ultra-Macro 3D Follow-Cam (`60 fps`, Pure & Stateless)**:
   - Zoom `2.6x – 3.4x` pada `1080×1920` dengan `perspective: 1450px`, `rotateX/Y/Z` halus mengikuti kursor menggunakan *causal exponential smoothing* (`lookback` lebih panjang saat lagu pelan, lebih cepat saat *drop*).
   - **Wajib pure/stateless terhadap `useCurrentFrame()`**: Hitung rata-rata berbobot eksponensial dari jendela mundur deterministik `[frame - lookback .. frame]`. Dilarang memakai variabel state mutabel antar-frame agar kamera tidak loncat saat render paralel Remotion.
   - Tetap berada di skala *ultra-macro* hingga akhir (kecuali memakai interaksi *Macro-to-Poem Pull-Out* di 2 detik terakhir).
2. **Active-Line Glass Bar & Mirror Reflection**:
   - Baris aktif diberi bingkai kaca tipis (`borderTop` / `borderBottom` halus) dan **pantulan cermin terbalik** tepat di bawahnya (`transform: scaleY(-1)`, `opacity: 0.34`, `filter: blur(0.75px)`, `maskImage: linear-gradient(to top, rgba(0,0,0,0.95) 0%, transparent 80%)`).
   - *(Jika memakai palet terang seperti Warm Paper, ubah refleksi & vignette menjadi bayangan/gradien terang yang natural, bukan hitam pekat).*
3. **Token-Adaptive Caret Glow, Highlight Box, & Safe Zone**:
   - Warna kursor `|` dan pendar *radial bloom* berubah otomatis mengikuti warna token yang sedang diketik (`keyword`, `function`, `string`, `variable`).
   - Gunakan kotak *highlight* tipis pada kata kunci atau tanda kurung penutup di momen klimaks, serta *ErrorLens-style pill* atau popup *IntelliSense* di titik jeda vokal (pastikan popup tidak menutupi refleksi cermin baris aktif).
   - **Safe Zone Sosmed**: Pertahankan baris aktif, refleksi, dan popup di zona tengah aman (**35%–68% tinggi layar**, jauh dari tepi kanan dan 20% bawah) agar tidak tertutup UI TikTok/Reels/Shorts.
4. **Layered Depth-of-Field (DOF), Ketajaman Font, & Performa DOM**:
   - Baris aktif `blur(0px)` tajam, sedangkan baris di atas/bawahnya mengalami blur bertingkat (`1.2px – 3.5px`) dan redup sesuai jarak dari baris aktif.
   - **DOM Windowing**: Render hanya jendela ±5–6 baris di sekitar baris aktif agar `filter: blur()` tetap cepat di `60 fps`.
   - **Font Loading & Ketajaman Zoom**: Muat font monospace (`JetBrains Mono` / `Fira Code` dengan *ligature* aktif) secara eksplisit via `@remotion/google-fonts` atau `@font-face` lokal + `delayRender` agar tidak fallback ke font sistem. Gunakan `fontSize` dasar yang cukup besar (hindari meng-upscale font `12–14px` hingga `3.4x` jika menyebabkan glyph tampak *soft*).

---

## 3. Style Matrix Anti-Monoton (Preset & Variasi Gaya)

Pilih **1 dari tiap kategori** (atau ikuti pilihan pengguna) agar setiap video memiliki identitas visual unik:

### A. Arketipe Editor (Pilih 1)
- **VS Code Ultra-Macro** *(Klasik/Serbaguna)*: Tab + breadcrumb + glass bar + IntelliSense popup + ErrorLens pill.
- **Git Diff / Merge Conflict** *(Putus/Penyesalan/Perubahan)*: Baris lama tampil sebagai `- removed` (merah pudar, coret tipis) lalu digantikan `+ added` (hijau/cyan menyala) atau blok konflik `<<<<<<< before` / `>>>>>>> after`.
- **Debugger Breakpoint Stepper** *(Phonk/EDM/Beat Tegas)*: Titik merah *breakpoint* di *gutter* nomor baris + sorot baris kuning debugger (`Step Over`) melompat di tiap ketukan kick/snare.
- **Vim / Retro Terminal** *(Rap/Lo-Fi/Indie)*: Kursor blok tebal `█`, indikator status `-- INSERT --` / `-- NORMAL --`, nomor baris relatif, ditutup perintah `:q!` di outro.
- **Inline Git Blame** *(Nostalgia/Kenangan)*: Anotasi waktu redup di ujung kanan baris aktif (misal `// 2 years ago • still unresolved`).

### B. Palet Warna Terkurasi (Pilih 1)
- **Midnight Obsidian** *(Sedih/Orkestra/Ballad)*: Latar `#030407`/`#06080E`, biru es, lavender, rose `#FB7185`.
- **Nocturnal Neon** *(Phonk/EDM/Bass Drop)*: Latar `#020305`, cyan, ungu neon, crimson.
- **Arctic Monochrome + Single Accent** *(Sinematik/Dramatis/Dingin)*: Latar `#04060A`, 90% kode perak/putih/biru baja (`#E2E8F0`, `#94A3B8`), hanya 1–2 kata klimaks menyala merah `#EF4444` atau emas `#FBBF24`.
- **Sakura Dusk** *(Romantis/City Pop/R&B)*: Latar `#07040C`, pink sakura `#F472B6`, peach hangat `#FDBA74`, lavender `#C4B5FD`.
- **Phosphor Amber CRT** *(Lawas/Akustik Melankolis)*: Latar `#050402`, gradasi amber `#FFB000` & krem `#FDE68A` dengan bloom monitor klasik.
- **Warm Paper Editorial** *(Pagi/Cerah/Indie Pop)*: Latar krem terang `#F5F1E8`, tinta `#1E293B` + aksen terakota/biru *Catppuccin Latte*, bayangan kaca lembut.

### C. Metafora Logika Sintaks (Pilih sesuai cerita lirik)
- **Menunggu / Rindu**: `async / await / Promise` (`await anotherLife.meetMe(again);`)
- **Gagal Move On**: `try / catch / finally` (`try { letGo(); } catch { stillLove(you); }`)
- **Overthinking / Obsesi**: `while / recursion` (`while (midnight) replay(yourVoice);`)
- **Bimbang / Pilihan**: `switch / case` (`switch (heart) { case "stay": break; }`)
- **Pengakuan / Jujur**: `interface / const object` (`const truth = { stillMissed: true };`)
- **Perpisahan / Berubah**: `Git Diff (- / +)` (`- promise("forever")` -> `+ silence()`)

### D. Mikro-Interaksi & Kamera Dinamis (Pilih minimal 2)
- **Ghost Autocomplete (`Tab`)**: Sisa frasa muncul sebagai *ghost text* abu-abu transparan lebih dulu, lalu menyala terang tepat di ketukan vokal.
- **Select & Overwrite / Backspace**: Untuk lirik ragu/menyangkal, kursor mengetik kata, memblok (*selection highlight*), lalu menimpanya di ketukan berikut.
- **Code Folding (`{ ... }` Expand)**: Blok yang terlipat otomatis terbuka saat masuk *chorus/drop*.
- **Rack Focus (Ganti Fokus Lensa)**: Kamera diam pada 2 baris berdekatan, fokus blur berpindah halus dari baris atas (`0px` -> `3px`) ke baris bawah (`3px` -> `0px`).
- **Chorus Camera Swing**: Sudut `rotateY` berayun elegan dari kiri (verse) ke kanan (chorus/drop).
- **Macro-to-Poem Pull-Out**: Di 2 detik terakhir outro, kamera mundur mulus ke zoom `1x` menampakkan blok puisi kode utuh.

---

## 4. Standar Encoding Anti-Pecah (`remotion.config.ts`) & Verifikasi

Untuk menjaga latar gelap, pendar cahaya, audio, dan teks monospace tetap tajam di Windows Player maupun kompresi TikTok/Reels:
- `Config.setVideoImageFormat("png")`
- `Config.setPixelFormat("yuv420p")`
- `Config.setColorSpace("bt709")`
- `Config.setX264Preset("slow")`
- `Config.setVideoBitrate("16M")`, `Config.setEncodingMaxRate("24M")`, `Config.setEncodingBufferSize("32M")`
- `Config.setAudioBitrate("256k")` (atau `"320k"`)
- `overrideFfmpegCommand` (`pre-stitcher`): sisipkan sebagai *output options* tepat sebelum path file output:
  `-g 60 -keyint_min 60 -sc_threshold 0 -tune animation -aq-mode 3 -profile:v high -level 4.2`
  *(Catatan: `-aq-mode 3` menjaga gradasi pendar cahaya di latar gelap tetap mulus tanpa banding).*
- **Jangan** memakai `FilmGrainOverlay` agar bitrate tidak terbuang ke noise acak.
- **Verifikasi Wajib**: Selalu render *still frame* verifikasi di momen kunci (intro, drop, IntelliSense, ErrorLens pill, akhir) untuk memastikan font termuat, posisi berada di *safe zone*, dan tidak ada teks terpotong; lalu cek minimal 1 frame hasil decode MP4 final untuk memastikan warna tetap akurat dan tidak *washed-out*.
