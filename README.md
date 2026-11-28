# Capa's Space — Personal Website

Website personal Shafa Ikbar Aqillah (Capa), mahasiswa Sistem Informasi Universitas Tanjungpura angkatan 2026.

## Teknologi
- HTML
- CSS
- JavaScript
- GitHub Pages untuk hosting

## Struktur folder
```text
personal-website-capa/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    ├── profile.jpg
    ├── memories/
    │   ├── memory-1.jpg
    │   ├── memory-2.jpg
    │   ├── memory-3.jpg
    │   └── memory-4.jpg
    └── ospek/
        └── ospek-cover.jpg
```

## Cara mengganti foto dan isi
1. Siapkan foto sendiri dalam format JPG/PNG.
2. Letakkan foto di folder dan gunakan nama file sesuai struktur di atas.
3. Untuk foto profil, gunakan nama `profile.jpg`.
4. Edit teks pendidikan dalam `index.html`: ganti nama sekolah dan tahun yang masih berada dalam tanda `[ ]`.
5. Edit tiga catatan ospek agar sesuai pengalaman yang benar-benar dialami.
6. Jika nama file foto berbeda, sesuaikan nilai `src` pada tag `<img>` di `index.html`.

## Menjalankan di komputer
Buka folder project di Visual Studio Code. Klik kanan `index.html`, lalu pilih **Open with Live Server** (jika ekstensi Live Server sudah terpasang). Bisa juga membuka `index.html` langsung di browser.

## Upload ke GitHub dan hosting dengan GitHub Pages
1. Login atau buat akun di https://github.com/.
2. Klik **New repository**.
3. Isi nama repository, misalnya `personal-website-capa`.
4. Pilih **Public**, lalu klik **Create repository**.
5. Upload seluruh isi folder project (bukan folder luarnya saja) melalui **Add file → Upload files**, atau gunakan GitHub Desktop/Git.
6. Pastikan `index.html` berada di root repository.
7. Buka **Settings → Pages**.
8. Pada **Build and deployment**, pilih **Deploy from a branch**.
9. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
10. Tunggu beberapa menit. URL website akan muncul di bagian GitHub Pages, biasanya:
   `https://USERNAME.github.io/personal-website-capa/`

## Catatan
- Repository harus disetel **Public** sesuai kebutuhan tugas.
- Jangan mengunggah data pribadi yang sensitif, seperti alamat rumah, nomor identitas, atau nomor telepon pribadi.
- Setelah mengubah file di GitHub, GitHub Pages akan memperbarui website secara otomatis setelah proses deployment selesai.
