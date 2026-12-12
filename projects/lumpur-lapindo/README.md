# Proyek dokumenter Lumpur Lapindo

Sumber HTML Three.js untuk render video vertikal 9:16 berdurasi 120 detik melalui GitHub Actions.

## Berkas yang diperlukan

- `index.html`: animasi Three.js, harus mengekspos `window.__seek(t)` dan `window.__ready = true` agar renderer dapat mengendalikan setiap frame.
- `subtitles_id.srt`: transkrip subtitle.
- `assets/VO.wav`: audio voice-over.

## Render MP4

1. Pastikan ketiga berkas di atas ada di folder ini.
2. Buka tab **Actions** pada repositori.
3. Pilih **Render Lumpur Lapindo MP4**.
4. Tekan **Run workflow**.
5. Setelah selesai, unduh artifact bernama `lumpur-lapindo-1080x1920-mp4`.

Output: 1080×1920, 30 FPS, 120 detik, H.264 + AAC.

Render memakai Chromium headless dan FFmpeg di runner GitHub, bukan merekam layar HP. Render 3.600 frame dapat memerlukan waktu cukup lama.
