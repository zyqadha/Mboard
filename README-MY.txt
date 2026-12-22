# Morrow PWA — GitHub Pages

Pakej ini sudah mengandungi dashboard Morrow yang dimuat naik, butang Install, web app manifest, service worker dan ikon pemasangan.

## Cara deploy
1. Extract ZIP ini.
2. Upload **semua kandungan** folder ini ke folder utama repository GitHub Pages (root yang sama tempat `index.html` berada).
3. Replace `index.html` lama dengan fail `index.html` dalam pakej ini.
4. Pastikan `manifest.json`, `service-worker.js` dan folder `icons/` berada sebaris dengan `index.html`.
5. Commit/push dan tunggu GitHub Pages selesai deploy.
6. Buka URL GitHub Pages menggunakan HTTPS. Refresh sekali jika perlu.
7. Tekan butang **Install** pada header. Jika browser tidak memaparkan prompt, gunakan menu browser > Install Morrow / Install page as app.

## Nota penting
- Jangan buka fail melalui `file://` jika mahu memasang PWA. PWA memerlukan HTTPS; GitHub Pages menyediakannya.
- Laluan fail menggunakan `./`, jadi ia sesuai untuk GitHub Pages project sites seperti `https://username.github.io/repository/`.
- Service worker cache app shell untuk kegunaan offline selepas lawatan pertama dan pemasangan cache berjaya.
- Data pembelajaran masih disimpan dalam localStorage pada peranti/browser yang digunakan. PWA tidak menyegerakkan data antara peranti.
- Pada iPhone/iPad, gunakan Share > Add to Home Screen jika tiada prompt pemasangan automatik.
