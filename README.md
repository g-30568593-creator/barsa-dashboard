<img width="2560" height="1440" alt="photo_2026-12-14_18-41-31" src="https://github.com/user-attachments/assets/92726bc9-8a93-449d-9d87-3d0cb667606b" />
<img width="2560" height="1440" alt="photo_2026-12-14_18-40-11" src="https://github.com/user-attachments/assets/d457128e-9d44-49a9-a5e4-c56127353f6f" />
<img width="2560" height="1440" alt="photo_2026-12-14_18-41-18" src="https://github.com/user-attachments/assets/8e2076b3-d50d-4b66-be10-dc08c65487fa" />
<img width="2339" height="2046" alt="LOGO SK-Bandar-Seri-Alam-1 (1)" src="https://github.com/user-attachments/assets/ef0dbaac-a053-428d-9643-92f81774bb03" />
# Portal Kokurikulum SK Bandar Seri Alam (BARSA)
HTML + CSS + JavaScript biasa (tiada proses *build*). Semua data dalam `js/data.js` ialah **data contoh**, bukan statistik rasmi.

## Struktur
```
index.html          halaman tunggal, 12 bahagian menu
css/style.css       sistem reka bentuk (maroon #641C32, emas #D4AF62, biru #315B85)
js/data.js          CONFIG + lapisan data (BarsaAPI) + data contoh
js/app.js           menu, carta, takwim, galeri, lightbox, jadual OPR
assets/img/         hero.jpg, aktiviti-1..5.jpg
assets/img/galeri/  foto-01.jpg … foto-16.jpg
netlify.toml
```
## Jalankan
Buka `index.html`, atau `npx serve .` / `python3 -m http.server`.

## Deploy ke Netlify
1. Netlify → *Add new site* → *Deploy manually* → seret folder projek ini (atau sambung repo GitHub; *publish directory* = `.`, tiada build command).

## Tukar gambar
Letak foto sebenar dengan **nama fail sama** (JPG, ~1600px lebar, <400 KB):
`assets/img/hero.jpg`, `aktiviti-1..5.jpg`, `galeri/foto-01..16.jpg`.
Jika fail tiada, blok jenama berwarna dipaparkan (tiada imej rosak). Untuk menambah foto galeri, edit senarai `gallery` dalam `js/data.js` (kategori, tahun, tajuk, keterangan). Gunakan foto murid dengan kebenaran penjaga.

## Sambungan Google (belum aktif)
`BarsaAPI.get(resource, fallback)` sudah sedia. Apabila `API_BASE` diisi, ia memanggil `?resource=...`; jika kosong atau gagal, data contoh digunakan. Pemetaan:
`murid`→01, `guru`→02, `unit`→03, `keahlian`→04, `kehadiran`→05, `takwim`→06, `pencapaian`→07, `aktiviti`→08, `opr`→09, `jawatan`→10.
1. Buat Apps Script *web app* (terikat pada spreadsheet induk) dengan `doGet(e)` yang memulangkan JSON **ringkasan agregat sahaja** (bukan data murid individu). ID spreadsheet kekal dalam skrip Apps Script, bukan di frontend.
2. Letak URL `/exec` dalam `BARSA_CONFIG.API_BASE`. 26 fail kehadiran: rumuskan melalui `IMPORTRANGE` ke tab 05 KEHADIRAN.
3. **OPR**: Google Form (pautan PDF Drive) → tab 09 REKOD OPR. Lajur **Status Penghantaran** dan **Status Semakan** mesti berasingan. Isi `OPR_FORM_URL`. Templat Canva kekal tidak diubah.
4. **Looker Studio**: isi `LOOKER_EMBED_URL`; profil murid individu kekal di Looker dengan akses guru.

## Keselamatan
Tapak ini statik: tiada log masuk. Jangan letak data sulit, kunci API atau ID spreadsheet peribadi dalam fail frontend. Akses terhad guru perlu dikuatkuasakan di Google (kongsi Drive/Looker kepada akaun tertentu) atau Netlify Identity/*password protection*, bukan melalui JavaScript.
