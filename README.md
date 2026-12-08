# Sukii Photobooth (Christmas Edition)

Aplikasi web photobooth bertema malam Natal yang berjalan sepenuhnya di browser. Semua foto diproses secara lokal di perangkat pengguna tanpa pernah diunggah ke server.

## Fitur Utama
- Tema malam Natal bersalju dengan wallpaper tetap dan efek salju halus di sisi kiri & kanan photobox.
- Musik latar Natal dengan tombol kontrol on/off.
- Pilihan bahasa Indonesia (`ID`) dan Inggris (`EN`).
- 8 sesi pose otomatis yang menghasilkan 2 strip foto atau kartu Story 9:16 siap simpan & bagikan.
- Pilihan bingkai, filter foto (Hitam Putih, Sepia, Pudar), teks caption kustom, stiker bintang, dan tanggal otomatis.

## Struktur Folder
```text
.
├── index.html
├── README.md
└── assets/
    ├── audio/
    │   └── christmas-bgm.mp3
    ├── css/
    │   └── styles.css
    ├── images/
    │   └── christmas-wallpaper.jpg
    └── js/
        └── photobooth.js
```

## Cara Menjalankan Lokal
Jalankan server lokal (dibutuhkan agar browser mengizinkan akses kamera):

```bash
python -m http.server 8000
```

Buka di browser:
- Mode kamera: `http://localhost:8000/`
- Mode demo (tanpa kamera): `http://localhost:8000/?demo`
