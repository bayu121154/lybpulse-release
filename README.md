# LybPulse

Widget desktop ringkas untuk Windows: memantau internet, sistem, disk, dan cuaca, lengkap dengan pemutar musik bergaya Notch.

Dibuat oleh **Bayu Adji Setiawan**.

## Fitur

| Widget | Fungsi |
|---|---|
| Internet | Kecepatan download dan upload, ping, dan jitter |
| Sistem | Pemantauan kondisi komputer |
| Disk Monitor | Grafik baca/tulis dan pemakaian tiap drive |
| Cuaca dan Jam | Jam serta cuaca sesuai kota pilihan |
| Pemutar Musik | Kontrol media, sebagai widget desktop atau Notch |

- Tema Ember, Frost, dan Aurora
- Posisi widget bisa dikunci atau direset
- Menu cepat di system tray
- Pembaruan otomatis (segera hadir)

## Persyaratan

- Windows 10 atau 11 (64-bit)
- Microsoft Edge WebView2 Runtime (umumnya sudah terpasang)
- Koneksi internet untuk cuaca dan ping

## Unduh dan Pasang

1. Buka halaman **Releases** di repo ini.
2. Unduh versi terbaru dan jalankan.
3. Jika Windows SmartScreen muncul, itu karena aplikasi belum memiliki sertifikat code signing. Pastikan file diunduh dari halaman ini, lalu pilih **More info > Run anyway**.

Rilis pertama sedang disiapkan.

## Cara Pakai

1. Jalankan LybPulse, ikonnya muncul di system tray.
2. Klik kanan ikon tray, pilih **Pengaturan**.
3. Pilih widget yang ingin ditampilkan, kota cuaca, mode pemutar musik, dan tema.
4. Geser widget ke posisi yang diinginkan, lalu kunci.

## Cara Kerja

- **Backend (Rust)** membaca data dari komputer: statistik sistem, aktivitas disk melalui Windows Performance Data Helper, dan info lagu melalui Windows Media Control.
- **Tampilan (HTML, CSS, JavaScript)** berjalan di WebView2 dan menampilkan data tersebut sebagai widget.
- **Tauri 2** menghubungkan keduanya.

## Privasi

LybPulse tidak memerlukan akun. Aplikasi terhubung ke internet untuk mengambil data cuaca, memperkirakan lokasi lewat alamat IP, dan mengukur ping.

## Atribusi

| Komponen | Lisensi |
|---|---|
| [Tauri](https://tauri.app) | MIT / Apache-2.0 |
| [windows-rs](https://github.com/microsoft/windows-rs) | MIT / Apache-2.0 |
| [sysinfo](https://github.com/GuillaumeGomez/sysinfo) | MIT |
| [serde dan serde_json](https://serde.rs) | MIT / Apache-2.0 |
| [base64](https://github.com/marshallpierce/rust-base64) | MIT / Apache-2.0 |
| [Data cuaca Open-Meteo](https://open-meteo.com/) | CC BY 4.0 |

## Ikuti Saya

- [GitHub](https://github.com/bayu121154)
- [Instagram](https://www.instagram.com/lybtech_121154/)
- [Threads](https://www.threads.com/@lybtech_121154)
- [Telegram](https://t.me/+N9FBVX4t1pwwZGE1)

## Dukung

LybPulse gratis. Jika bermanfaat, kamu bisa berdonasi secara sukarela lewat [Saweria](https://saweria.co/LybTech121154).

© Bayu Adji Setiawan
