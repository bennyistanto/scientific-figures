# Berkontribusi

Terima kasih atas bantuan Anda. Koreksi, bab baru, dan terjemahan sangat diterima, dalam bahasa Indonesia
atau bahasa Inggris. English: [CONTRIBUTING.md](CONTRIBUTING.md).

Untuk perbaikan kecil (salah ketik, tautan rusak), sunting file langsung di GitHub dan buka pull request.
Untuk perubahan yang lebih besar, buka issue terlebih dahulu agar pekerjaan yang sama tidak dikerjakan dua kali.

## Persiapan

```bash
git clone https://github.com/osgeoid/scientific-figures.git
cd scientific-figures
conda env create -f environment.yml
conda activate scientific-figures
python tools/site.py preview
```

Anda juga memerlukan [Quarto](https://quarto.org/docs/get-started/) 1.11 atau lebih baru di PATH. `preview`
membuka situs di peramban dan memuatnya ulang setiap kali Anda menyimpan file.

## Menulis atau mengubah sebuah bab

- Bab-bab adalah notebook yang sudah dijalankan, di `en/` dan `id/`. Sunting notebook-nya langsung; bab baru dapat
  dimulai dengan `python tools/new_chapter.py NN nama "Judul" --lang id` (tanpa `--lang id` untuk bahasa Inggris),
  yang menambahkannya ke `tutorial.yml`, tempat Anda menulis ringkasannya.
- Ikuti susunan bab-bab yang ada (Bab 4 adalah bab lengkap yang pertama): front matter dengan `glance`, tujuan
  pembelajaran, "Sebelum menjalankan", bagian bernomor, "Lihat dulu sebelum lanjut" setelah sebuah gambar, alasan
  gambar itu, titik periksa di akhir, pemecahan masalah, dan bagian berikutnya.
- **Pakai judul yang lugas.** Judul tutorial, bab, bagian, dan gambar menyebutkan topik atau metodenya: "Peta
  korelasi dan banyak uji", bukan metafora atau permainan kata. Nama file mengikuti judulnya.
- **Ukur atau kutip.** Setiap angka dan fakta berasal dari keluaran sel di bab yang sama atau dari baris
  `ledger.md`, dirujuk dalam teks sebagai "ledger L1". Baris CITED adalah sumber yang sudah Anda baca, dengan
  halamannya; baris yang masih bertanda VERIFY tidak boleh dijadikan dasar. Tambahkan barisnya dulu, baru kalimatnya.
- Sebelum melakukan commit notebook, mulai ulang kernel dan jalankan semua sel, agar keluaran yang tersimpan lengkap
  dan berurutan, dan titik periksa di akhir lulus.

## Setiap gambar menyertakan alasannya

Inilah aturan yang menjadi dasar tutorial ini (Bab 1 sampai 3).

1. Gambar dengan `figures/figkit` pada ukuran akhirnya (`fk.new_figure`), dengan gaya baku
   (`figures/paper.mplstyle`), lalu simpan dengan `fk.save_figure(fig, "<id-gambar>")`. Fungsi itu menulis
   `figures/out/<id-gambar>.pdf`, `.png`, dan sebuah file audit; `figures/out/` tidak di-commit.
2. Tulis `figures/rationale/<id-gambar>.yml`: pesannya, keterangan gambarnya, setiap keputusan desain beserta
   prinsip di baliknya (`figures/principles.yml`), alternatif yang ditolak, peta warnanya, dan baris ledger di balik
   datanya. Salin file alasan dari gambar yang mirip sebagai awal.
3. Jalankan `python figures/check_figure.py <id-gambar>`. Skrip ini mengukur file yang tersimpan terhadap jurnal dan
   file alasannya, dan setiap uji harus lulus. Tampilkan alasannya di bawah gambar dengan
   `fk.show_reasons("<id-gambar>", lang="id")`.
4. Beri gambar teks alternatif: baris `#| fig-alt: "..."` di awal sel yang menggambarnya, yang menyatakan apa yang
   akan dilihat pembaca.
5. Bila gambar memakai warna untuk menyatakan sesuatu, tambahkan warna itu ke `figures/sets/meanings.yml` dengan
   rumusan yang sudah dipakai untuk makna itu, lalu periksa bahwa sebuah warna tetap memegang satu makna di seluruh
   tutorial (Bab 22).

Prinsip baru memerlukan sumber lebih dulu: tambahkan baris ledger-nya, baca sumbernya, baru tambahkan prinsipnya ke
`figures/principles.yml`.

## Data

Jaga agar data tetap kecil: file di `data/` dipotong sesuai keperluan bab-bab, sekitar 13 MB seluruhnya, masing-masing
di samping skrip `make_*.py` yang membuatnya. Catat sumber dan ketentuan setiap dataset di `ledger.md`, dan simpan
pemberitahuan yang diminta lisensinya di `data/`. Jangan pernah menyalin atribut global file netCDF lokal ke file baru:
atribut itu dapat memuat data pribadi.

## Mengoreksi atau melengkapi terjemahan

Bab berbahasa Indonesia di `id/` dibangun otomatis, jadi jangan menyuntingnya langsung. Teksnya ada di
`i18n/id/chNN.yml`, di samping teks bahasa Inggrisnya di `i18n/en/chNN.yml`; istilah yang disepakati dan aturan penulisan
angka ada di [`i18n/glossary.md`](i18n/glossary.md).

1. Ubah teks bahasa Indonesia di `i18n/id/chNN.yml`.
2. `python tools/i18n.py build NN` menulis bab `id/NN-nama.ipynb`. Bila Anda mengubah baris kode yang diterjemahkan
   (komentar atau teks alternatif gambar), jalankan bab itu lagi dengan `python tools/i18n.py run NN`.
3. `python tools/translations.py` menampilkan setiap bab dan status terjemahannya: current (mutakhir), stale (usang),
   unstamped (belum di-stamp), atau missing (belum ada).

Bila teks bahasa Inggris sebuah bab berubah, build berhenti dan menyebutkan entri yang perlu diterjemahkan ulang;
langkah-langkahnya ada di [`i18n/README.md`](i18n/README.md).

Bab baru dimulai dengan `python tools/translations.py start id/NN-nama`, yang menyalin bab bahasa Inggrisnya, lalu
diterjemahkan di tempat dan di-stamp dengan `python tools/translations.py stamp id/NN-nama`; setelah itu pindahkan ke
`i18n/` dengan `python tools/i18n.py export NN`. Tambahkan judul dan ringkasan bahasa Indonesianya ke `tutorial.yml`.

## Sebelum membuka pull request

```bash
python figures/check_figure.py --all
python tools/site.py render
```

Perintah pertama memeriksa setiap gambar yang punya file alasan (jalankan bab-babnya dulu, agar `figures/out/` berisi
gambar-gambarnya). Perintah kedua menyiapkan halaman yang dibuat otomatis, memeriksa ukuran notebook, merender situs,
dan memeriksanya. Hasil akhirnya harus `check_site: ok`. Pemeriksaan situs berjalan di GitHub untuk setiap pull
request.

## File yang tidak perlu Anda sunting

`tools/prepare.py` menulis file-file berikut sebelum setiap render, dan file-file itu tidak di-commit:
`_nav.yml`, `_translation-status.json`, `en/_chapters.md`, `id/_chapters.md`, `en/untranslated/`,
`id/untranslated/`, `en/sources.qmd`, `id/sources.qmd`, `en/principles.qmd`, `id/principles.qmd`. Sunting
`tutorial.yml`, `ledger.md`, dan `figures/principles.yml` saja.
