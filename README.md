# remotion-lyric-code

Motion design skill untuk **Antigravity IDE / AI Coding Agents** guna membuat video lirik koding vertikal (`9:16`, `1080×1920`, `60 fps`) di **Remotion** secara otomatis — cukup kirimkan **file musik** dan **judul lagu**.

## Fitur Utama
- **Audio-First Lyric & Beat Sync**: Menganalisis durasi, *beat drop*, dan timestamp vokal langsung dari file audio sebelum menulis kode.
- **Adaptif Sesuai Mood Lagu**:
  - *Sedih / Orkestra*: Ketikan mengalir halus (*smooth flow*), palet *Midnight Obsidian*, penutup emosional.
  - *Phonk / EDM / Drop*: Ketikan *beat-chopped bursts*, *zoom micro-punch* di setiap ketukan bass, *3D tilt snap*.
- **4 Lapisan Visual Ultra-Macro**:
  1. Kamera 3D *follow-cam* mengikuti kursor
  2. Pantulan cermin baris aktif (`scaleY(-1)` + gradient mask)
  3. Cahaya kursor adaptif sesuai warna token + kotak *highlight* & *IntelliSense*
  4. *Layered Depth-of-Field (DOF)* blur bertingkat
- **Encoding Anti-Pecah TikTok**: `PNG` -> `yuv420p`, `bt709`, `16M` bitrate, `-g 60`, `-tune animation`, bebas *film grain*.

## Cara Pakai
1. Salin folder `skills/remotion-lyric-code` ke direktori `.agents/skills/` di proyek Remotion kamu.
2. Kirim file audio ke folder `public/audio/` atau beri tahu lokasinya ke agen, lalu tulis prompt singkat:
   > *"Buatkan video lirik koding dari lagu ini, judulnya [Judul Lagu]."*
3. pilihkan arketipe, palet, dan mikro-interaksi yang paling pas sama mood lagunya.
4. Pakai arketipe Git Diff, palet Arctic Monochrome + Single Accent, metafora try/catch, dan aktifkan Rack Focus + Ghost Autocomplete.
5. dengan gaya Warm Paper Editorial dan outro Macro-to-Poem Pull-Out.
