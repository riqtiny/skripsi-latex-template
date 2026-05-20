# Template Skripsi Universitas Gunadarma (LaTeX)

Repository ini berisi dokumen sumber LaTeX untuk Skripsi/Tugas Akhir dengan judul:  
**"Implementasi *Convolutional Neural Network* untuk Pengenalan Wajah Mahasiswa dalam Sistem Presensi Otomatis"**

Format penulisan dalam dokumen ini telah diaudit dan disesuaikan agar sepenuhnya mematuhi **Buku Pedoman Skripsi Informatika Universitas Gunadarma 2025**, termasuk margin (4-3-4-3), spasi 1.5, penggunaan ukuran font, struktur bab ($\ge 3$ paragraf per subbab), peletakan nomor halaman, logo universitas berdiameter tepat 6 cm, serta sistem sitasi Harvard (BibLaTeX/Biber).

---

## 🛠️ Tools yang Digunakan

Proyek skripsi ini dikembangkan dan direkomendasikan untuk dikelola menggunakan peralatan berikut:
1. **TeXstudio**: Sebagai *Integrated Development Environment* (IDE) utama untuk menulis dan mengompilasi kode LaTeX.
2. **pdfLaTeX**: Sebagai *compiler* utama untuk menghasilkan dokumen output berformat PDF.
3. **Biber**: Sebagai *backend engine* untuk memproses bibliografi (daftar pustaka) berbasis BibLaTeX (Harvard Style). **Penting:** Proyek ini menggunakan `biblatex`, sehingga *compiler* BibTeX biasa tidak akan berfungsi dan akan menghasilkan daftar pustaka kosong.

---

## 📋 Persyaratan Sistem (Requirements)

Sebelum melakukan kompilasi, pastikan sistem Anda telah memiliki:
* Distribusi LaTeX yang lengkap (**TeX Live** untuk Linux/Windows atau **MiKTeX** untuk Windows).
* Paket bibliografi **Biber**.
* Editor LaTeX **TeXstudio**.
* Paket-paket LaTeX utama (termasuk di dalam instalasi LaTeX penuh): `geometry`, `setspace`, `fancyhdr`, `graphicx`, `caption`, `subcaption`, `booktabs`, `longtable`, `tabularx`, `multirow`, `hyperref`, `bookmark`, `tocloft`, `titlesec`, `biblatex`, `listings`, `microtype`, dan `amsmath`.

---

## 💻 Panduan Instalasi Lingkungan Kerja (Setup Guide)

### 1. Linux (Debian-based: Ubuntu, Linux Mint, Pop!_OS)
Jalankan perintah berikut di terminal untuk memasang paket LaTeX lengkap, editor TeXstudio, dan engine Biber:
```bash
sudo apt update
sudo apt install texlive-full texstudio biber -y
```

### 2. Linux (Fedora-based)
Jalankan perintah berikut di terminal:
```bash
sudo dnf install texlive-scheme-full texstudio biber -y
```

### 3. Linux (Arch Linux & Turunannya)
Jalankan perintah berikut di terminal:
```bash
sudo pacman -Syu texlive-basic texlive-latexextra texlive-bibtexextra texlive-fontsextra texstudio biber
```

### 4. Windows
1. **Unduh & Pasang MiKTeX**:
   * Kunjungi [miktex.org/download](https://miktex.org/download) dan unduh installer Windows.
   * Jalankan instalasi. Pada opsi *Automatic Package Installation*, pilih **"Always install missing packages on the fly"** agar MiKTeX mengunduh paket secara otomatis saat dibutuhkan.
2. **Unduh & Pasang TeXstudio**:
   * Kunjungi [texstudio.org](https://www.texstudio.org/) dan unduh installer Windows.
   * Lakukan instalasi seperti biasa.

---

## ⚙️ Konfigurasi Penting di TeXstudio

Agar Daftar Pustaka (Bibliography) dapat terkompilasi dengan benar menggunakan `biblatex` dan `biber`, Anda **WAJIB** mengubah pengaturan *Default Bibliography Tool* di TeXstudio:

1. Buka aplikasi **TeXstudio**.
2. Masuk ke menu **Options** (atau **Preferences**) -> **Configure TeXstudio**.
3. Di panel sebelah kiri, pilih tab **Build**.
4. Cari baris **Default Bibliography Tool** (di bagian *Default Tools*).
5. Ubah nilainya dari **BibTeX** menjadi **Biber**.
6. Klik **OK** untuk menyimpan perubahan.

---

## 🚀 Cara Mengompilasi Dokumen

### Opsi A: Menggunakan TeXstudio (Direkomendasikan)
1. Buka file `main.tex` di TeXstudio.
2. Tekan tombol **F5** (atau klik ikon dua panah hijau di toolbar) untuk melakukan **Build & View**.
3. TeXstudio secara otomatis akan menjalankan rantai kompilasi (`pdflatex` -> `biber` -> `pdflatex` -> `pdflatex`) dan menampilkan PDF di panel kanan.

### Opsi B: Menggunakan Command Line (Terminal / Command Prompt)
Jika Anda ingin mengompilasi secara manual lewat terminal, masuk ke direktori proyek dan jalankan urutan perintah berikut:
```bash
# 1. Kompilasi awal untuk membaca sitasi dan membuat berkas bantu (aux)
pdflatex -interaction=nonstopmode main.tex

# 2. Proses berkas bibliografi menggunakan Biber
biber main

# 3. Masukkan hasil sitasi ke dalam dokumen
pdflatex -interaction=nonstopmode main.tex

# 4. Finalisasi dokumen untuk merapikan referensi silang dan Daftar Isi
pdflatex -interaction=nonstopmode main.tex
```

---

## 📂 Struktur Direktori Proyek

```text
skripsi_rc1/
├── main.tex                    # Berkas utama proyek skripsi
├── indonesian.lbx              # Berkas lokalisasi Bahasa Indonesia untuk BibLaTeX
├── config/
│   └── setup.tex               # Konfigurasi package, margin, font, spasi, & format bab
├── frontmatter/
│   ├── halaman_judul.tex       # Halaman Judul / Cover (Logo 6 cm & spasi presisi)
│   ├── pernyataan_orisinalitas.tex
│   ├── lembar_pengesahan.tex
│   ├── abstrak.tex             # Abstrak Bahasa Indonesia
│   ├── abstract.tex            # Abstract Bahasa Inggris
│   ├── kata_pengantar.tex
│   └── daftar_gambar_tabel.tex # TOC, List of Figures, List of Tables, & Lampiran
├── chapters/
│   ├── bab1_pendahuluan.tex    # Bab 1 (Latar Belakang, Rumusan, dll)
│   ├── bab2_tinjauan_pustaka.tex # Bab 2 (Tinjauan Pustaka & Penelitian Terdahulu)
│   ├── bab3_metode_penelitian.tex # Bab 3 (Metode Penelitian, Alur, & Implementasi)
│   ├── bab4_hasil_pembahasan.tex # Bab 4 (Hasil Analisis, Grafik, & Pengujian)
│   └── bab5_penutup.tex        # Bab 5 (Kesimpulan & Saran)
├── references/
│   └── pustaka.bib             # Database referensi skripsi (Harvard Style)
├── backmatter/
│   ├── daftar_pustaka.tex      # Penampang Daftar Pustaka dengan nocite
│   └── lampiran.tex            # Kode program dan lampiran pendukung skripsi
└── images/
    └── logo_gunadarma.jpg      # Berkas gambar Logo Universitas Gunadarma
```
