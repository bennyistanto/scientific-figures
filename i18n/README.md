# Translation files

The Bahasa Indonesia edition of every chapter as plain text, for review. One file per chapter:

- `id/chNN.yml`: the translation. **Edit this one.**
- `en/chNN.yml`: the English it translates, generated, never edited. Entry `n` here is entry `n` there, so the two
  files can be opened side by side and read block by block.

Every chapter of this tutorial is a notebook. A block is a text cell (`n` is its place in the notebook; `n` = 0 is the
front matter). The code cells are not in these files, apart from the lines under `code`: each English line, then the
Indonesian line that replaces it. These are the comments, docstrings, the `#| fig-alt:` alternative text of each
figure, and `fk.show_reasons(..., lang="id")`, which opens the reasons box under a figure with **Mengapa gambar ini.**
(the rest of that box stays in English).

## Reviewing

1. Open `en/chNN.yml` and `id/chNN.yml` next to each other.
2. Change the Indonesian under `id:`. Keep the indentation of the block.
3. Keep `ledger Lnn` as it is (the site turns it into a link), and keep code in backticks, variable names, file
   names and function names as they are.
4. Keep the bold openings **Tujuan pembelajaran.**, **Sebelum menjalankan** and **Lihat dulu sebelum lanjut.**: the
   site turns them into boxes.
5. In the `code` lines, change only the part after the colon, the Indonesian line, and keep the code at its start
   exactly as it is. Keep the text inside `fig-alt: "..."` true to the figure. The labels on the figures stay in
   English (both editions share one set of figures); numbers in alt text follow the Indonesian format all the same.
6. Rebuild the chapter, then look at the site:

```
python tools/i18n.py build NN
python tools/site.py render
```

A change to a text block needs nothing more. A change to a `code` line changes the code of that cell, so build leaves
its output empty: run the chapter again with `python tools/i18n.py run NN` before rendering.

Numbers in the text and in alt text use a decimal comma and a thousands dot (0,19; 2,5 mm; 4.570 profil), while code,
code comments and cell outputs stay as Python prints them (0.19). Years, versions and names keep their form (1981-2025,
Niño 3.4, CC BY 4.0).
Agreed terms and conventions: [glossary.md](glossary.md).

## When the English changes

Each entry stores `en`, a short hash of the English block it translates. `python tools/i18n.py build NN` stops and names
the entries whose English has changed: compare them in `en/chNN.yml` (refreshed by `python tools/i18n.py en NN`),
translate again, and copy the new hash from `en/chNN.yml` into `id/chNN.yml`. If an English code line listed under
`code` has changed, build stops and names it: put the new English line in its place and translate it again.

`python tools/i18n.py check` builds every chapter in memory and reports whether it matches the files in `id/`.
