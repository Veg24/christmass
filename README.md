# Suki Frames (The Crimson Edition)

Aplikasi web photobooth bertema Natal "The Crimson" yang berjalan sepenuhnya di browser. Semua foto diproses secara lokal di perangkat pengguna tanpa pernah diunggah ke server.

## Fitur Utama
- Desain ulang layar utama bertema **The Crimson** dengan latar kepingan salju merah-emas yang responsif penuh di layar mobile maupun desktop.
- Efek salju halus di sisi kiri dan kanan di luar area photobox.
- Musik latar Natal dengan tombol kontrol on/off.
- Pilihan bahasa Indonesia (`ID`) dan Inggris (`EN`).
- 8 sesi pose otomatis yang menghasilkan 2 strip foto atau kartu Story 9:16 siap simpan & bagikan.
- Pilihan 5 bingkai, 3 filter foto, 4 warna latar Story 9:16 (Merah, Biru, Hijau Pinus, Emas), 4 hiasan (Bintang, Salju, Kilau, Hati), teks caption kustom, dan tanggal otomatis.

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
