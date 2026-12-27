# Airport 18 Years — Mehran Karimi Nasseri (stickman 2D di dunia 3D, three.js)

1080x1920, 30 fps, 2130 frame = 71,0 detik (selesai 8 frame setelah kata terakhir). 33 shot, 7 set.

## Jalankan
- GitHub Actions: workflow `render-bandara`. Urutannya: `check.mjs` (gerbang standar) -> 30 pekerjaan x 71 frame -> digabung. Hasil: artifact `bandara-mp4`.
- Lokal: `npm install`, `export CHROME=/usr/bin/google-chrome`, `node render.mjs frames 0-2129`, `bash gabung.sh`.
- Pratinjau: `python3 -m http.server` dari folder `web/`, atau `node buat-satu-file.mjs` lalu klik dua kali `bandara-satu-file.html`.
- Still: `VW=540 node render.mjs uji 8,345,600,705,1165,2100`. `CEPAT=1` untuk draf, `RESUME=1` melanjutkan render terputus.

## Gerbang standar
`node check.mjs` memeriksa 41 butir checklist (potongan keras, whip pan, ekor penutup, shot berdiri sejajar, efek tanpa penyebab di gambar, kaki meluncur, wajah terpotong, subtitle menimpa wajah, sebelas teknik render, kenyaringan, dst.) dan keluar dengan kode 1 bila satu saja gagal. `buat-suara.mjs` juga menolak hasil di luar batas.

## Sebelas teknik render
| Teknik | Letak |
|---|---|
| Procedural Noise, Bump Mapping, Roughness Map | `kilap.js` -> `tambal()`: terazo, beton, kulit bangku, keramik, logam |
| Subsurface Scattering | `kilap.js`: tirai, kain, plastik, kulit bangku (tembus cahaya semu) |
| Planar Reflection | `kilap.js` -> `buatCermin()`: lantai terminal, rumah sakit, studio, aspal basah (setengah resolusi) |
| Fresnel Rim | `kilap.js`: semua bahan, warnanya per suasana (`rim`) |
| Ambient Occlusion, Emissive Bloom, ACES Tone Mapping | `pasca.js` |
| Directional Shadow | `langit.js` |
| Distance Fog | `main.js`, jaraknya per shot (`kabutDekat`, `kabutJauh`) |

Tokoh 2D tidak ikut diberi kilap, supaya tetap datar dan menonjol. Kekuatan pantulan per shot: `cermin: 0..1` di `D`.

## Suara
- `campuran.wav` = narator + musik + efek, dipakai `gabung.sh`. `bandara-suara.mp3` = salinan ringannya, hanya untuk didengarkan. `musik.wav` dan `sfx.wav` = lapisan terpisah. `suara.wav` = narator asli.
- `node buat-suara.mjs` membuat ulang semuanya; volume musik dan efek ada di baris `MUSIK` dan `EFEK`.
- Waktu efek hanya ada di `web/peristiwa.js`, dipakai bersama oleh gambar, suara, dan pemeriksaan. Ubah di sana, lalu jalankan `buat-suara.mjs`, `buat-subtitle.mjs`, `check.mjs`.

## Isi `web/`
| Berkas | Isi |
|---|---|
| animasi.js | 33 shot: kamera, transisi masuk, pose, ekspresi, suasana |
| kamera.js | interpolasi kamera dan aturan sambungan (whip, larut, tembus, potong) |
| peristiwa.js | daftar waktu kejadian dan efek suara |
| terminal.js | lokasi utama: aula Terminal 1, bangku merah, papan keberangkatan, tabung eskalator, paspor, ban bagasi, barang yang menumpuk |
| tempat.js | kamar mandi staf, rumah sakit, shelter Paris, studio film, muka terminal saat hujan |
| dunia.js | apron di luar kaca, dan bandara dari udara |
| properti.js | buku harian, tiket, surat izin, koper, klaper, nampan, tandu, spanduk |
| kilap.js | teknik permukaan dan pantulan |
| tangan.js, karakter.js | tangan makro dan tokoh 2D: Nasseri (1988, Sir Alfred, 2022), petugas, pekerja, penumpang, hero |
| pasca.js | AO, bloom, ACES, fokus, lintasan transisi |
| main, langit, bahan, bangunan, tekstur, efek, util | dasar yang sama seperti video sebelumnya |

## Pustaka & aset
three.js r160 (disertakan), font Anton, dan dua foto tekstur lama. Tidak ada pustaka, model, atau sampel suara baru.

## Catatan isi
Nasseri tokoh nyata yang sudah wafat. Wafatnya tidak digambarkan. Terali NO EXIT, tiket bercap REFUSED, dan duduk kembali di bangku merah pada 2022 adalah dramatisasi: menurut laporan berita ia wafat di Terminal 2F, bukan di bangku Terminal 1. Judul film dan merek nyata tidak ditampilkan.
