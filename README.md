# Jam digital Arduino dengan tampilan suhu dan kelembapan

Arduino Uno membaca waktu dari modul RTC DS1307 serta suhu dan kelembapan dari sensor DHT22. Empat modul matriks LED MAX7219 menampilkan informasi tersebut. Suhu dapat ditampilkan dalam °C dan °F. Pustaka MD_Parola mengatur animasi teks.

## Cara menjalankan

1. Buka [program jam digital](codedigital_clock.ino) menggunakan Arduino IDE. Simpan [berkas bentuk angka](Font7Seg.h) di folder yang sama agar baris `#include "Font7Seg.h"` dapat dibaca.
2. Pastikan pustaka `MD_Parola`, `MD_MAX72XX`, `DHT sensor library`, `SPI`, serta `Wire` untuk komunikasi I2C tersedia.
3. Hubungkan komponen sesuai [diagram sambungan](diagram.png) dan periksa nomor pin pada program.
4. Unggah program ke Arduino Uno dan periksa tampilan waktu, suhu, dan kelembapan.

Rangkaian juga dapat disimulasikan di Wokwi.

**Pembuat** — Aldy Putra Manurung
