# Bank Soal Gugus NILUJI

Paket soal yang diterbitkan pembuat soal kecamatan untuk sekolah pengguna [NILUJI](https://github.com/narr07/niluji).

Sekolah menarik soal dari aplikasi lewat **Pengaturan › Tarik Soal Online**: pilih gugus, kelas, mata pelajaran, dan jenis ujian.

## Struktur

```
katalog.json                      daftar kecamatan, gugus, dan paket yang terbit
<kecamatan>/<gugus>/kelas_<n>/<mapel>/<jenis>/
  soal.md                         soal dalam format Markdown NILUJI
  gambar/                         gambar soal dan opsi
```

Paket di folder `semua-gugus` berlaku untuk seluruh gugus di kecamatan itu.

## Catatan

- Isi repositori ini diperbarui otomatis oleh fitur **Publikasikan Bank Soal Gugus** di NILUJI. Jangan mengubah `katalog.json` secara manual.
- Repositori ini publik, termasuk kunci jawaban.
