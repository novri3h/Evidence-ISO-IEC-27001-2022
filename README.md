# Evidence-ISO-IEC-27001-2022
<img width="1919" height="1101" alt="Screenshot 2026-12-21 17 28 00" src="https://github.com/user-attachments/assets/9feaefb2-fa14-4708-9af2-97f3717cca14" />
# e-IMS — Repositori Evidence ISO/IEC 27001:2022

> Simpan dan lacak bukti SMKI: klausul 4–10 dan 93 kontrol Annex A.

🔗 **Live Demo:** https://novri3h.github.io/Evidence-ISO-IEC-27001-2022/

## 📌 Tentang Proyek

e-IMS adalah web app sebagai penyimpanan dokumen/evidence untuk keperluan
sertifikasi ISO/IEC 27001:2022. Aplikasi ini membantu tim ISMS/keamanan
informasi mencatat bukti pemenuhan (evidence) untuk setiap butir klausul
dan kontrol Annex A, sekaligus memantau tingkat kesiapan audit dari dashboard.

## 🧭 Navigasi Aplikasi

Web app terdiri dari 3 tab utama:

| Tab | Fungsi |
|---|---|
| **Dasbor** | Ringkasan metrik kesiapan audit & progres per bagian |
| **Evidence** | Kelola data evidence (tambah, edit, hapus, unggah berkas) |
| **Kontrol & klausul** | Daftar 105 butir klausul 4–10 dan kontrol Annex A |

## 📊 Dasbor

### Kartu Metrik (4 KPI)
1. **Kesiapan (%)** — persentase butir yang sudah terpenuhi (contoh: `0%` = 0 dari 105 butir terpenuhi)
2. **Total evidence** — jumlah seluruh bukti yang telah diinput
3. **Butir tanpa evidence** — jumlah butir klausul/kontrol yang belum memiliki bukti (contoh: `105`)
4. **Evidence belum disetujui** — jumlah bukti yang masih berstatus belum disetujui

### Progres per Bagian
Grafik progres (progress bar) per bagian standar, dengan total **105 butir**:

| Bagian | Jumlah Butir |
|---|---|
| Klausul 4–10 | 12 |
| A.5 Organisasional | 37 |
| A.6 Orang | 8 |
| A.7 Fisik | 14 |
| A.8 Teknologi | 34 |
| **Total Annex A** | **93** |

Setiap baris menampilkan format: `Nama Bagian — x/y (z%)`.

## ✅ Aturan Penilaian (Status Butir)

- Sebuah butir dianggap **Terpenuhi** bila memiliki **minimal satu evidence berstatus Disetujui**.
- Status evidence: (mis.) *Belum disetujui* → *Disetujui*.
- Dashboard otomatis menghitung ulang kesiapan berdasarkan evidence yang ada.

## 🚀 Cara Pakai

1. Buka tab **Evidence**, klik **Tambah evidence**.
2. Pilih **klausul atau kontrol**, isi **judul**, **unggah berkas**, lalu **atur status**.
3. Butir dianggap **Terpenuhi** bila punya minimal satu evidence berstatus **Disetujui**.
4. Gunakan tab **Dasbor** untuk memantau kesiapan audit.

## 🛠️ Tech Stack

- Vanilla HTML, CSS, JavaScript (single-page app, 1 file `index.html`)
- Penyimpanan data lokal (browser storage / localStorage)
- Di-hosting menggunakan **GitHub Pages**
- Tema UI: dark mode, layout kartu (cards) + progress bar

   [![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)

## 📁 Struktur Repo
