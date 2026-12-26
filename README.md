# Modul 4 - Modul dan Package Python

Project ini berisi contoh dan latihan Python dari Modul Praktikum 4. Materi utamanya adalah cara menggunakan modul yang sudah tersedia, membuat modul sendiri, mengelompokkan modul ke dalam package, dan menggunakan library tambahan.

README ini ditujukan untuk pemula. Cobalah menjalankan satu file terlebih dahulu, lalu ubah kodenya dan amati hasilnya.

## Persiapan

1. Pasang Python 3 di komputer.
2. Buka folder project ini di Visual Studio Code.
3. Buka terminal di Visual Studio Code melalui menu **Terminal > New Terminal**.
4. Untuk menjalankan file, ketik:

   ```text
   python nama_file.py
   ```

   Contoh:

   ```text
   python ImportModul_math.py
   ```

   Di Windows, jika perintah `python` tidak dikenali, coba gunakan `py`:

   ```text
   py ImportModul_math.py
   ```

Beberapa program latihan akan meminta masukan melalui terminal. Masukkan nilai sesuai petunjuk yang ditampilkan.

## Materi dalam project

### Modul bawaan Python

Modul adalah kumpulan kode yang bisa digunakan kembali. Modul `math` menyediakan fungsi matematika, sedangkan `datetime` membantu mengolah tanggal dan waktu.

- `ImportModul_math.py` — contoh penggunaan `math.sqrt`.
- `ImportModul_BuiltIn.py` — contoh sederhana menghitung akar kuadrat.
- `PaketModulBawaan.py` — contoh penggunaan `math` dan `datetime`.
- `LatihanImportMath.py` — latihan akar kuadrat, sinus, dan faktorial.
- `LatihanImportDateTime.py` — latihan melihat tanggal sekarang dan menghitung selisih hari.

Modul `math` dan `datetime` sudah disertakan bersama Python, jadi tidak perlu dipasang dengan `pip`.

### Modul buatan sendiri

File Python dapat digunakan sebagai modul. `matematika.py` berisi fungsi tambah, kurang, kali, dan bagi. File `main.py` mengimpor fungsi-fungsi tersebut untuk membuat program kalkulator.

- `matematika.py` — fungsi-fungsi operasi hitung.
- `main.py` — kalkulator yang meminta pilihan operasi dan angka dari pengguna.
- `AliasingModul.py` — contoh memberi nama singkat pada modul dengan `as`.

### Package

Package adalah folder untuk mengelompokkan modul yang berhubungan. Folder `my_package` berisi `modul1.py`, sementara `main_package.py` menunjukkan cara mengimpor dan menggunakan fungsi dari package tersebut.

### Library tambahan

Beberapa contoh menggunakan library `requests` untuk mengirim permintaan ke website:

- `InstalPaketPIP.py`
- `TestRequest.py`

Jika Python menampilkan pesan bahwa `requests` belum terpasang, pasang melalui terminal:

```text
py -m pip install requests
```

File `InstalPaketPIP.py` menggunakan `requests`; file tersebut tidak memasang paket secara otomatis. Program yang mengakses website juga memerlukan koneksi internet.

## Urutan belajar yang disarankan

1. Jalankan `ImportModul_math.py` untuk melihat contoh `import`.
2. Pelajari `LatihanImportMath.py` dan `LatihanImportDateTime.py`.
3. Baca `matematika.py`, lalu jalankan `main.py` untuk melihat cara memakai modul buatan sendiri.
4. Baca `my_package/modul1.py`, lalu jalankan `main_package.py` untuk mencoba package.
5. Setelah memahami contoh sebelumnya, pelajari penggunaan `requests`.

## Istilah penting

- **Import** — mengambil modul agar kode di dalamnya bisa digunakan.
- **Modul** — satu file Python yang dapat berisi fungsi dan kode lain.
- **Package** — folder yang mengelompokkan beberapa modul.
- **Library** — kumpulan kode siap pakai; `requests` adalah contoh library tambahan.
- **pip** — alat untuk memasang package Python.
