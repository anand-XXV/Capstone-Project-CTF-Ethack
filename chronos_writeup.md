# Chronos (bi0sCTF) - Writeup

## Pendahuluan
Soal ini adalah soal kategori Android Reverse Engineering pada kompetisi CTF bi0sCTF 2026 yang diselenggarakan pada 5 Desember 2026 hingga 7 Desember 2026.

## Ringkasan
- **Kategori:** Android / Reverse Engineering
- **Flag:** `bi0s{CL0V3R_t1m3_st0ps_4_n0_0n3}`
- **Attachment:** `chronos.apk`
- **Tools:** Python 3, unzip, strings, xxd, SQLCipher

## Struktur aplikasi

File `chronos.apk` memiliki beberapa komponen penting:
- `classes.dex` - bytecode aplikasi Android.
- `assets/chaquopy/app.imy` - arsip yang menyimpan source code Python.
- `chronos_engine.py` - logika validasi rune dan recovery material.
- `libchronos.so` - native library untuk derivasi material dan eksekusi virtual machine.
- `assets/grimoire.db` - database terenkripsi menggunakan SQLCipher.
- `assets/grimoire.enc` - file terenkripsi yang menyimpan material untuk membuka database.

Aplikasi menggunakan Chaquopy untuk mengintegrasikan Python dengan Android serta native library untuk menjalankan mekanisme proteksi tambahan.

## Analisis challenge

### 1) Python source code di dalam APK

Pengecekan struktur APK dilakukan menggunakan:

```bash
file chronos.apk
unzip -l chronos.apk | head -40
```

Ditemukan beberapa file yang berkaitan dengan Chaquopy dan dua file mencurigakan:

```text
assets/chaquopy/bootstrap.imy
assets/chaquopy/stdlib-common.imy
assets/grimoire.db
assets/grimoire.enc
```

Setelah ditelusuri lebih lanjut, terdapat file `assets/chaquopy/app.imy` yang merupakan arsip ZIP berisi `chronos_engine.py`.

- Source code Python tersedia secara langsung.
- Tidak diperlukan dekompilasi Python bytecode.
- Logika validasi rune dapat dianalisis dari source code tersebut.

### 2) Validasi rune

Pada `chronos_engine.py`, terdapat mekanisme validasi terhadap enam byte rune secara berurutan.

Rune yang berhasil memenuhi kondisi validasi:

```text
e2 73 b2 eb 91 5c
```

Keenam byte tersebut digunakan oleh fungsi `recover()` untuk menghasilkan tiga nilai hexadecimal yang diperlukan pada tahap native.

### 3) Native library dan AES encryption

Aplikasi memiliki native library bernama `libchronos.so` yang mengimplementasikan fungsi `deriveMaterial`.

Fungsi tersebut berperan dalam pembentukan material kriptografi yang digunakan untuk memperoleh kunci AES.

Kunci AES kemudian digunakan untuk mendekripsi `grimoire.enc` dan mendapatkan password database.

### 4) Database SQLCipher

Percobaan membuka `grimoire.db` menggunakan SQLite biasa menghasilkan error:

```text
sqlite3.DatabaseError: file is not a database
```

Pengecekan header menggunakan `xxd`:

```text
00000000: 0237 a174 4e09 4942 ab07 b90a 03c8 c273
00000010: e921 5201 92af cd45 66ff 724c 1052 bc6d
00000020: 7f9c 6b01 0fd3 1a3b 3db9 e22a 4409 dec5
00000030: d739 6fb8 14d4 b620 ae96 3c73 4282 aab5
```

Header tersebut tidak memiliki signature SQLite standar (`SQLite format 3`).

Database ternyata menggunakan SQLCipher sehingga diperlukan password untuk membaca isinya.

### 5) Native virtual machine

Database menyimpan dua komponen penting:
- `scrolls` - bytecode yang dijalankan oleh virtual machine.
- `relics` - data pendukung eksekusi virtual machine.

Kedua komponen tersebut digunakan oleh virtual machine pada native library untuk menghasilkan flag.

## Eksploitasi

### Step 1 - Ekstrak file dari APK

Cari file yang relevan dengan challenge:

```bash
unzip -Z1 chronos.apk | \
grep -E 'chaquopy/.*(app|\.pyc|\.imy)|grimoire|libchronos'
```

Ekstrak file Python dan database:

```bash
unzip -p chronos.apk assets/chaquopy/app.imy > app.imy
unzip -p chronos.apk assets/grimoire.db > grimoire.db
unzip -p chronos.apk assets/grimoire.enc > grimoire.enc
```

### Step 2 - Ekstrak source code Python

```bash
file app.imy
unzip -l app.imy
```

Hasil:

```text
Archive: app.imy
  Length      Name
---------     -----------------
     1558     chronos_engine.py
---------     -----------------
     1558     1 file
```

Ekstrak dan baca source code:

```bash
unzip app.imy
cat chronos_engine.py
```

### Step 3 - Recover enam rune

Setelah menganalisis kondisi validasi pada `chronos_engine.py`, diperoleh enam byte rune yang valid:

```python
runes = bytes.fromhex("e273b2eb915c")
```

Rune tersebut diproses menggunakan fungsi `recover()`.

Hasil:

```text
6ea94e4b:125ff02c36735109d5d1bf46735e78b1:e2d864e7
```

Ketiga nilai tersebut digunakan sebagai material untuk proses selanjutnya.

### Step 4 - Derivasi kunci AES

Analisis dilanjutkan pada `libchronos.so` dengan memanfaatkan fungsi `deriveMaterial`.

Alur proses:

```text
Valid runes
    |
    v
recover()
    |
    v
deriveMaterial()
    |
    v
AES key
```

Material yang dihasilkan digunakan untuk mendapatkan kunci AES dan mendekripsi `grimoire.enc`.

Hasil dekripsi digunakan sebagai password untuk membuka database SQLCipher.

### Step 5 - Buka database terenkripsi

Setelah password diperoleh, database `grimoire.db` dibuka menggunakan SQLCipher.

Dari database tersebut, diambil bytecode dan data yang diperlukan oleh native virtual machine:

```text
scrolls
relics
```

### Step 6 - Eksekusi native virtual machine

Bytecode `scrolls` dan data `relics` digunakan untuk menjalankan virtual machine pada `libchronos.so`.

Seluruh proses kemudian diotomatisasi menggunakan solver Python.

```bash
sudo apt install python3-cryptography
python3 chronos_solver.py chronos.apk
```

Solver melakukan:
- Recovery enam byte rune.
- Pemanggilan fungsi native `deriveMaterial`.
- Derivasi kunci AES dan dekripsi `grimoire.enc`.
- Pembukaan database SQLCipher.
- Eksekusi native virtual machine.

Hasil:

```text
bi0s{CL0V3R_t1m3_st0ps_4_n0_0n3}
```

## Flag

`bi0s{CL0V3R_t1m3_st0ps_4_n0_0n3}`

## Akar masalah / mitigasi

- Source code Python dapat diekstrak langsung dari APK sehingga mekanisme validasi rune dapat dianalisis.
- Material kriptografi dapat dipulihkan dengan mereproduksi logika Python dan native library.
- Enkripsi database tidak efektif menyembunyikan informasi apabila mekanisme untuk memperoleh password tersedia di sisi client.
- Native library dan custom virtual machine hanya mempersulit proses reverse engineering, bukan mencegahnya sepenuhnya.
- Pada aplikasi nyata, secret dan proses validasi sensitif sebaiknya disimpan dan dijalankan di sisi server, bukan sepenuhnya di dalam APK.
