<img src="resource/logo/logo.png" alt="Logo Resiscolor" width="72">

# Resiscolor

Kalkulator kode warna resistor 4 gelang. Pilih warna tiap gelang, klik **Hitung Resistansi**, dan halaman menampilkan nilai resistansi beserta toleransinya.

Coba di [resiscolor.vercel.app](https://resiscolor.vercel.app).

![Halaman kalkulator Resiscolor](website.png)

## Cara membaca hasilnya

Gelang 1 dan 2 adalah angka, gelang 3 pengali, gelang 4 toleransi. Contoh: kuning, ungu, emas, emas berarti 47 × 0,1 = 4,7 Ω dengan toleransi ±5%.

Nilai toleransi mengikuti IEC 60062:2016. Resistor presisi yang lebih lama kadang memakai abu-abu untuk ±0,05%, jadi cek datasheet kalau ragu.

## Menjalankan di komputer sendiri

Proyek ini hanya HTML, CSS, dan JavaScript, tanpa proses build. Halamannya memakai path absolut, jadi buka lewat server lokal, bukan dengan klik dua kali `index.html`.

```sh
git clone https://github.com/mjhoncaryy/Resiscolor_4_Bands_Calculator_Resistor.git
cd Resiscolor_4_Bands_Calculator_Resistor
python -m http.server 8000
```

Lalu buka <http://localhost:8000>.

## Tim

Dibuat oleh Michael, Salman, dan Faishal, mahasiswa Teknik Elektro UPI angkatan 2024.

Kontak: timresiscolor@gmail.com

## Lisensi

[MIT](LICENSE)
 