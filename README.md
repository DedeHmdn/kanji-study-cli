# kanji.js — Kanji Study CLI

CLI belajar kanji interaktif dari data aplikasi **Kanji Study (PORO)**.
Satu file, tanpa dependensi npm, dan langsung jalan begitu di-clone.

## Clone & jalankan

```bash
git clone https://github.com/DedeHmdn/kanji-study-cli.git
cd kanji-study-cli
node kanji.js
```

Butuh **Node.js 16+**. Tidak perlu `npm install`, database, atau file data tambahan:
seluruh data sudah tertanam di `kanji.js` (±1,7 MB).

## Sumber data

Data diekstrak dari `kanji.xapk`:

- Paket: `com.porolingo.kanji`
- Aplikasi: **Kanji Study (PORO)** `10.3.1.26120701`, version code `154`
- Basis: Flutter. Aset berupa lima database SQLite di dalam ZIP terenkripsi
  ZipCrypto: `kanji_main`, `kanji_kanji`, `kanji_jlpt`, `kanji_relation`,
  `kanji_text` (kata sandi ZIP: `duongtest`).
- Ekstraksi: ZIP didekripsi, tabel dibaca dengan SQLite, lalu diringkas menjadi
  JSON, dikompresi gzip, dan ditempel sebagai base64 di `kanji.js`.

| Data | Jumlah |
| --- | --- |
| Kanji | 1.895 |
| Kosakata | 15.235 |
| Soal JLPT | 1.897 |
| Pelajaran | 131 |
| Radikal | 214 |
| Topik Sakumi | 54 |
| Contoh kalimat | 1.017 |

Kanji per level: N5 137, N4 188, N3 232, N2 485, N1 853.
Soal per level: N5 319, N4 351, N3 457, N2 402, N1 368.

### Audio

Audio memakai endpoint statis aplikasi:

```text
http://173.199.127.90:3000/api/v1/mobile/static/get/?token=<TOKEN>&name=<VOCAB_ID>.mp3
```

Token diambil dari `libapp.so`. Audio diindeks per **ID kosakata** (1–15235),
bukan ID kanji. URL dibentuk secara lokal; server hanya diakses saat audio diputar.

## Fitur

- Menu interaktif: cari kanji, jelajah level JLPT, kuis, ujian, kamus kosakata,
  radikal, topik Sakumi, kanji acak, dan statistik.
- Kuis 5 tipe: kanji → arti, arti → kanji, kanji → bacaan, kosakata → arti,
  dan campuran.
- Ujian JLPT N5–N1: mode latihan atau simulasi, 10/20/30/semua soal,
  ambang 60%, dan pembahasan jawaban salah.
- Detail kanji: radikal, pelajaran, contoh kalimat, furigana lengkap,
  daftar kosakata, dan audio terkait.
- Audio: cetak URL atau putar lewat `ffplay`/`mpv`/`cvlc`/`afplay` bila tersedia.
- Pencarian Indonesia/Inggris/Jepang, `--lang en`, `--seed`, `--no-color`.

## Perintah

```bash
node kanji.js
node kanji.js --search "air"
node kanji.js --kanji 水
node kanji.js --vocab "makan"
node kanji.js --vocab-id 10163
node kanji.js --audio 1162
node kanji.js --audio 1162 --play
node kanji.js --exam N5 10 --simulasi
node kanji.js --quiz N4 10 --type 2
node kanji.js --random N3
node kanji.js --lesson 189
node kanji.js --radical 水
node kanji.js --topik 1
node kanji.js --stats
node kanji.js --help
```

## Catatan

- Soal JLPT di database sumber hanya punya terjemahan Inggris; soal tetap
  ditampilkan dalam bahasa Jepang + terjemahan Inggris.
- Judul topik Sakumi memakai label Vietnam dari aplikasi sumber.
- Data SVG stroke order (`kanji.path`) tidak disertakan.
- Audio membutuhkan internet; fitur lain berjalan offline.
- Data milik aplikasi sumber; repo ini adalah alat belajar untuk penggunaan pribadi.
