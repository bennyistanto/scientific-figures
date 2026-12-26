# Glossary of the Bahasa Indonesia edition

Taken from the Indonesian chapters, then corrected by the first review (2026-12-26), so that a reviewer keeps one word
per idea.

## Conventions

- Numbers in the text and in alt text follow EYD: decimal comma, thousands dot (0,19; 4,5:1; 2,5 mm; 4.570 profil;
  130.000). Years keep no dot (1981-2025, sejak 2014), and neither do versions, document and figure numbers, DOIs and
  names (Niño 3.4, versi 2.0, CC BY 4.0, Quarto 1.11). Code, code comments and cell outputs stay as Python prints
  them, so a number in the text may read 0,84 where the output above it shows 0.84.
- Times in prose: a dot between hours and minutes (17.00 sampai 17.00 UTC).
- The reader is *Anda*.
- Chapter = Bab, Part = Bagian, ledger Lnn stays as it is ("ledger", a space, the row ID).
- Chapter titles: `Bab N: ` + `title.id` of the chapter in `tutorial.yml`, in the front matter and the heading.
- Section names: Tujuan pembelajaran, Sebelum menjalankan, Lihat dulu sebelum lanjut, Titik periksa, Pemecahan
  masalah (Gejala, Penyebab, Perbaikan), Berikutnya.
- Box openings the site turns into boxes: **Tujuan pembelajaran.**, **Sebelum menjalankan**, **Lihat dulu sebelum
  lanjut.** The reasons box under a figure opens with **Mengapa gambar ini.**, written by `fk.show_reasons`.
- Compass directions in prose: LU/LS for latitude, BT/BB for longitude, after the number with a space (7,8 LS,
  110,4 BT).
- Figures: the labels on a figure, its panel letters and the reasons shown under it stay in English, so both editions
  share one set of figures. `fk.show_reasons("<id>", lang="id")` translates only the opening of that box.
- Code, variable names, function names, file names and journal names stay as they are. Comments and docstrings are
  translated.
- Dataset and provider names stay in English (CHIRPS, AgERA5, IMERG, OISST, GloFAS, ETOPO1, Argo, USGS).

## Terms

| English | Indonesian | Note |
|---|---|---|
| file | file | not *berkas* |
| environment (conda) | lingkungan | `environment.yml` stays as a file name |
| house (style, profile, minimum, width) | baku: gaya baku, profil baku, batas minimum baku, lebar baku | not *rumah* |
| caption | keterangan gambar | |
| colour map | peta warna | |
| colour bar | batang warna | the alt text of Chapter 19 says *bilah warna* |
| sequential, diverging | sekuensial, divergen | |
| colour-vision deficiency, colour-blind | defisiensi penglihatan warna, buta warna | |
| panel label | label panel | |
| font size | ukuran huruf | |
| axis | sumbu | |
| legend | legenda | |
| scale bar | skala batang | |
| unit (of measure) | satuan | *unit* stays for a catchment unit (Chapter 16) |
| mask | mask | not *masker* |
| keep (a value, a cell) | mempertahankan | *menyimpan* is to save |
| by hand | secara manual | not *dengan tangan* |
| overlap | tumpang tindih | without a hyphen (KBBI) |
| half-hourly | setengah-jaman | |
| Indian Ocean Dipole | Dipol Samudra Hindia | |
| cloud (a synced folder) | cloud | |
| rainfall | curah hujan | |
| anomaly | anomali | |
| equator | khatulistiwa | not *ekuator* |
| error | galat | |
| p-value | nilai p | |
| false discovery rate | tingkat penemuan palsu (FDR) | |
| vertical exaggeration | eksagerasi vertikal | |
| class | kelas | |
| journal | jurnal | |
| reasons (of a figure) | alasan gambar | |

## Words that translate the English too literally

From the first review: these English verbs are not translated word for word. Choose by meaning.

| English | Not | Instead, by meaning |
|---|---|---|
| carries (a reason, a label, a meaning) | membawa | menyertakan, memuat, mencantumkan, menyampaikan, memiliki |
| runs (an axis, a range, a colour scale, a record) | berjalan | membentang, berkisar, bergerak, berubah, mengarah, tersusun, mencakup |
| agree, disagree (datasets, specifications) | sepakat, tidak sepakat | sesuai, sejalan, bersesuaian; berbeda, tidak seragam |
| the cost (of a choice) | harga | konsekuensi |
| the remedy | obat | solusi |
| pass (a check) | meloloskan | lolos |
