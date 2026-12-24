# Permainan Aplikasi Kata Tugas Digital

Laman modul pembelajaran **Bahasa Melayu Tingkatan 2 — Aplikasi Kata Tugas Digital** bersama permainan mini.

- **Laman modul:** https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/
- **Permainan mini:** lihat senarai di bawah — setiap topik satu permainan dengan konsep berbeza.

## Senarai permainan

Setiap topik ada **permainan dengan konsep berbeza** (satu konsep = satu topik; jangan ulang mekanik).

| Topik | Permainan (konsep) | Fail | Main |
|---|---|---|---|
| Kata Bantu — **Ragam** | Kayuhan Kapten Piko (basikal 2D: kayuh, lompat halangan, checkpoint soalan) | [permainan/kata-bantu-ragam.html](permainan/kata-bantu-ragam.html) | [Main](https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/permainan/kata-bantu-ragam.html) |
| Kata Bantu — **Aspek** | Misi Merentas Masa (hos luar) | — | https://piko-misi-merentas-masa.stormysandpiper8.chatgpt.site/ |
| Kata Penguat | Misi Penguat: Kolam Lili (katak Piko melompat ke daun lili jawapan) | [permainan/kata-penguat-kolam-lili.html](permainan/kata-penguat-kolam-lili.html) | [Main](https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/permainan/kata-penguat-kolam-lili.html) |
| Kata Penegas | Misi Penegas: Stack It! (4 jubin jawapan → menara gula-gula) | [permainan/kata-penegas-stackit.html](permainan/kata-penegas-stackit.html) | [Main](https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/permainan/kata-penegas-stackit.html) |
| Kata Nafi — **Bukan** | Kapal Kargo Nafi (tarik & lepas kad ayat ke kapal BUKAN/TIDAK, 3 soalan) | [permainan/kata-nafi-kapal-kargo.html](permainan/kata-nafi-kapal-kargo.html) | [Main](https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/permainan/kata-nafi-kapal-kargo.html) |
| Kata Nafi — **Tidak** | Telegram Nafi (isi tempat kosong — taip bukan/tidak, 3 soalan) | [permainan/kata-nafi-telegram.html](permainan/kata-nafi-telegram.html) | [Main](https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/permainan/kata-nafi-telegram.html) |
| Kata Nafi | Dacing Nafi (permainan asal — seret kad ke dulang TEPAT/SALAH, 3 soalan) | [permainan/kata-nafi-bukan-dacing.html](permainan/kata-nafi-bukan-dacing.html) | [Main](https://syukri2003.github.io/permainan-modul-celik-kata-tugas-digital/permainan/kata-nafi-bukan-dacing.html) |
| Kata Pemeri | *belum ada* | — | — |
| Kata Sendi Nama | *belum ada* | — | — |
| Kata Arah | *belum ada* | — | — |
| Kata Bilangan | *belum ada* | — | — |
| Kata Adverba | *belum ada* | — | — |
| Kata Penekan / Pembenda | *belum ada* | — | — |

## Struktur fail

```
index.html                        <- laman modul (muka depan + semua topik)
permainan/
  kata-bantu-ragam.html           <- Kayuhan Kapten Piko (Kata Bantu Ragam)
  kata-penguat-kolam-lili.html    <- Kolam Lili (Kata Penguat)
  kata-penegas-stackit.html       <- Stack It! (Kata Penegas)
  kata-nafi-bukan-dacing.html     <- Dacing Nafi (Kata Nafi — Bukan)
  kata-nafi-tidak-pancing.html    <- Pancing Nafi (Kata Nafi — Tidak)
  (letak fail game baharu di sini — satu topik, satu konsep)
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
