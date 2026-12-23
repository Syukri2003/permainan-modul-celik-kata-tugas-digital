# Permainan Modul Celik Kata Tugas Digital

Laman modul pembelajaran **Bahasa Melayu Tingkatan 2 — Celik Kata Tugas** bersama permainan mini.

- **Laman modul:** https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/
- **Permainan mini — Kata Bantu Ragam:** https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/permainan/kata-bantu-ragam.html

## Senarai permainan

| Topik | Permainan | Pautan |
|---|---|---|
| Kata Bantu — **Ragam** | Kayuhan Kapten Piko: Kata Bantu Ragam | [permainan/kata-bantu-ragam.html](permainan/kata-bantu-ragam.html) · [Main](https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/permainan/kata-bantu-ragam.html) |
| Kata Bantu — **Aspek** | Misi Merentas Masa | https://piko-misi-merentas-masa.stormysandpiper8.chatgpt.site/ (hos luar; dipaut dari halaman Aspek dalam modul) |

## Struktur fail

```
index.html                        <- laman modul (muka depan + semua topik)
permainan/
  kata-bantu-ragam.html           <- Permainan mini: Kayuhan Kapten Piko — Kata Bantu Ragam
  (letak fail game baharu di sini)
README.md
.nojekyll
```

Setiap permainan ialah **satu fail HTML berasingan** dalam folder `permainan/`.
Butang "Main permainan" pada halaman topik dalam modul akan membuka fail game itu dalam tab baharu.
Modul tidak menyimpan salinan game di dalamnya, jadi setiap game boleh dikemas kini sendiri.

## Tambah permainan baharu

1. Letak fail HTML game baharu dalam folder `permainan/` (contoh: `permainan/kata-penguat.html`).
2. Dalam `index.html`, cari fungsi `bantuGame` dan tukar `link.href` pada unit berkenaan kepada
   `permainan/kata-penguat.html` (atau URL penuh).
3. Commit dan push ke cawangan `main`; GitHub Pages akan terbit semula secara automatik.

## Kandungan modul

- 9 kad topik kata tugas (Kata Bantu, Kata Penguat, Kata Penegas, Kata Nafi, Kata Pemeri, Kata Sendi Nama, Kata Arah, Kata Bilangan, Kata Adverba)
- Kata Bantu -> **Aspek** (Nota + permainan *Misi Merentas Masa*) dan **Ragam** (Nota + permainan *Kayuhan Kapten Piko*)
- Semua poster/nota, contoh ayat dan ilustrasi terbenam dalam satu fail `index.html`
