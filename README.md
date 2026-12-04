# Mario Jump

Game lompat Mario sederhana berbasis HTML, CSS, dan JavaScript. Kumpulkan koin dan hindari balok serta pipa.

Karakter game menggunakan gambar PNG transparan `mariotur.png`, yang dibuat dari gambar sumber `mariotur.jpeg`. Koin menggunakan gambar `greentea-picture.jpg`. Efek suara lompatan menggunakan `mario-jump-sound.mp3`, sedangkan efek kematian menggunakan `super-mario-death-sound-sound-effect.mp3` selama maksimal 4 detik.

## Menjalankan di komputer

1. Ekstrak folder proyek.
2. Buka `index.html` menggunakan browser.
3. Tidak memerlukan instalasi dependency atau server lokal.

## Deploy otomatis ke GitHub Pages

1. Buat repository baru di GitHub.
2. Upload seluruh isi folder proyek ke repository tersebut, termasuk folder `.github`.
3. Pastikan nama branch utama adalah `main`.
4. Buka **Settings → Pages**.
5. Pada bagian **Build and deployment → Source**, pilih **GitHub Actions**.
6. Buka tab **Actions**. Workflow `Deploy Web Game to GitHub Pages` akan berjalan setelah file di-push ke branch `main`.
7. Setelah workflow berhasil, buka alamat website yang ditampilkan pada job deployment atau **Settings → Pages**.

Setiap perubahan yang di-push ke branch `main` akan memicu deployment ulang secara otomatis.

## Struktur proyek

```text
number-guessing-game/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── index.html
├── mariotur.jpeg
├── mariotur.png
├── greentea-picture.jpg
├── mario-jump-sound.mp3
├── super-mario-death-sound-sound-effect.mp3
└── README.md
```
