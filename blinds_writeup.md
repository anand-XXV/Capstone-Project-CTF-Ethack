# Blinds (bi0sCTF) - Writeup

## Pendahuluan
Soal ini adalah soal kategori Android Reverse Engineering pada kompetisi CTF bi0sCTF 2026 yang diselenggarakan pada 5 Desember 2026 hingga 7 Desember 2026.

## Ringkasan
- **Kategori:** Android / Reverse Engineering
- **Flag:** `bi0s{ly1ng_ey3s_ly1ng_n4t1v3_plt_1n_4ndr01d}`
- **Attachment:** `blinds.apk`
- **Deskripsi:** "Clown blinds, jokers lie, fools follow." (Author: b3ytii)
- **Metode:** Offline Static Analysis
- **Status:** Accepted

## Struktur aplikasi

File `blinds.apk` memiliki beberapa komponen penting:
- `classes.dex` - bytecode aplikasi Android yang mengimplementasikan sebagian logika transformasi.
- Script Frida bawaan APK - memodifikasi perilaku logika Java.
- `libblinds.so` - native library yang menyimpan mekanisme transformasi bagian kedua flag.

Challenge ini menggabungkan logika Java, Frida hooking, dan native library untuk menyembunyikan flag.

Flag terbagi menjadi dua bagian yang diproses melalui mekanisme berbeda.

## Analisis challenge

### 1) Transformasi pada sisi Java

Bagian pertama flag diperoleh melalui analisis mekanisme transformasi pada sisi Java.

Namun, perilaku kode Java tidak dapat langsung dijadikan acuan karena terdapat script Frida bawaan APK yang memodifikasi logika tersebut.

Dengan demikian:
- Kode Java saja tidak cukup untuk memperoleh hasil yang benar.
- Perubahan perilaku akibat script Frida perlu diperhitungkan.
- Transformasi perlu direproduksi sesuai dengan perilaku setelah modifikasi.

### 2) Frida hooking

Script Frida yang terdapat pada APK berperan dalam mengubah perilaku transformasi Java.

Hal ini menjadi salah satu mekanisme obfuscation pada challenge karena hasil analisis Java tanpa memperhitungkan hooking dapat berbeda dari hasil yang diharapkan aplikasi.

Setelah perubahan tersebut diperhitungkan, bagian pertama flag berhasil diperoleh:

```text
bi0s{ly1ng_ey3s_
```

### 3) Native library

Bagian kedua flag terdapat pada mekanisme yang diimplementasikan di dalam native library:

```text
libblinds.so
```

Analisis dilanjutkan pada library tersebut untuk mereproduksi transformasi bagian kedua flag.

Hasil:

```text
ly1ng_n4t1v3_plt_1n_4ndr01d}
```

Pemisahan logika antara Java dan native library menyebabkan analisis terhadap salah satu komponen saja tidak cukup untuk mendapatkan flag lengkap.

## Eksploitasi

### Step 1 - Identifikasi struktur APK

APK dapat dianalisis secara offline tanpa perlu menjalankan aplikasi maupun menggunakan instance challenge.

Untuk melihat komponen di dalam APK:

```bash
file blinds.apk
unzip -l blinds.apk
```

Cari komponen DEX, script JavaScript, dan native library:

```bash
unzip -Z1 blinds.apk | grep -Ei '\.dex$|\.js$|\.so$|frida'
```

### Step 2 - Analisis kode Java

Analisis dilakukan terhadap logika transformasi pada sisi Java dengan memperhitungkan perubahan yang dilakukan oleh script Frida bawaan APK.

Transformasi tersebut direproduksi secara offline untuk mendapatkan bagian pertama flag.

Hasil:

```text
bi0s{ly1ng_ey3s_
```

### Step 3 - Analisis native library

Analisis dilanjutkan pada `libblinds.so` untuk mendapatkan bagian kedua flag.

Setelah mekanisme transformasi native direproduksi, diperoleh hasil:

```text
ly1ng_n4t1v3_plt_1n_4ndr01d}
```

### Step 4 - Verifikasi hasil transformasi

Kedua bagian diuji ulang dengan membandingkan hasil transformasi terhadap data pembanding yang terdapat pada APK.

Hasil verifikasi:

```text
Java + Frida : 50/50 bytes matched
Native       : 50/50 bytes matched
```

Kedua hasil transformasi memiliki kecocokan penuh terhadap masing-masing data pembanding.

### Step 5 - Gabungkan kedua bagian flag

Bagian pertama dan kedua digabungkan menggunakan Python:

```python
part1 = "bi0s{ly1ng_ey3s_"
part2 = "ly1ng_n4t1v3_plt_1n_4ndr01d}"

flag = part1 + part2
print(flag)
```

Hasil:

```text
bi0s{ly1ng_ey3s_ly1ng_n4t1v3_plt_1n_4ndr01d}
```

Flag kemudian disubmit ke platform CTF dan berhasil diterima (Accepted).

## Flag

`bi0s{ly1ng_ey3s_ly1ng_n4t1v3_plt_1n_4ndr01d}`

## Akar masalah / mitigasi

- Logika transformasi dan data pembanding tersedia di dalam APK sehingga dapat dianalisis secara offline.
- Frida hooking dapat mempersulit analisis statis, tetapi perubahan perilakunya tetap dapat ditelusuri.
- Pemisahan logika antara Java dan native library tidak sepenuhnya mencegah reverse engineering.
- Obfuscation hanya meningkatkan kompleksitas analisis, bukan menjamin kerahasiaan data.
- Pada aplikasi nyata, secret dan mekanisme validasi sensitif sebaiknya tidak disimpan sepenuhnya di sisi client.
