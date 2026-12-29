<div align="center">

<img src="LYB.png" alt="Logo LYB" width="140">

# LybPulse

**Pantau komputermu, nikmati musikmu, langsung dari desktop.**

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
![Rust](https://img.shields.io/badge/Rust-Tauri%202-orange)
![AI](https://img.shields.io/badge/Dibantu-AI-8A2BE2)
[![Versi](https://img.shields.io/github/v/release/bayu121154/lybpulse-release?label=versi)](https://github.com/bayu121154/lybpulse-release/releases/latest)

### [⬇️ Unduh Versi Terbaru](https://github.com/bayu121154/lybpulse-release/releases/latest)

</div>

---

LybPulse adalah widget desktop ringkas untuk Windows: memantau internet, sistem, disk, dan cuaca, lengkap dengan pemutar musik bergaya Notch.

Dibuat oleh **Bayu Adji Setiawan**.

## ✨ Fitur

| Widget | Fungsi |
|---|---|
| 🌐 Internet | Kecepatan download dan upload, ping, dan jitter |
| 💻 Sistem | Pemantauan kondisi komputer |
| 💾 Disk Monitor | Grafik baca/tulis dan pemakaian tiap drive |
| ⛅ Cuaca dan Jam | Jam serta cuaca sesuai kota pilihan |
| 🎵 Pemutar Musik | Kontrol media, sebagai widget desktop atau Notch |

- 🎨 Tema Ember, Frost, dan Aurora
- 🔒 Posisi widget bisa dikunci atau direset
- 🧩 Menu cepat di system tray
- 🔄 Pembaruan otomatis dengan satu klik

## 📋 Persyaratan

- Windows 10 atau 11 (64-bit)
- Microsoft Edge WebView2 Runtime (umumnya sudah terpasang)
- Koneksi internet untuk cuaca, ping, dan pembaruan

## 📥 Cara Pasang

1. Buka [halaman unduhan](https://github.com/bayu121154/lybpulse-release/releases/latest).
2. Unduh file yang berakhiran `-setup.exe`, lalu jalankan.
3. Jika Windows SmartScreen muncul, itu karena aplikasi belum memiliki sertifikat code signing. Pastikan file diunduh dari halaman ini, lalu pilih **More info > Run anyway**.

## 🚀 Cara Pakai

1. Jalankan LybPulse, ikonnya muncul di system tray.
2. Klik kanan ikon tray, pilih **Pengaturan**.
3. Pilih widget, kota cuaca, mode pemutar musik, dan tema.
4. Geser widget ke posisi yang diinginkan, lalu kunci.

Jika ada versi baru, LybPulse akan memberi tahu. Bisa juga dicek lewat **Pengaturan > Pembaruan**.

## ⚙️ Cara Kerja

- **Backend (Rust)** membaca statistik sistem, aktivitas disk lewat Windows Performance Data Helper, dan info lagu lewat Windows Media Control.
- **Tampilan (HTML, CSS, JavaScript)** berjalan di WebView2.
- **Tauri 2** menghubungkan keduanya.

## 🔐 Privasi

LybPulse tidak memerlukan akun. Aplikasi terhubung ke internet untuk mengambil data cuaca, memperkirakan lokasi lewat alamat IP, mengukur ping, dan memeriksa pembaruan.

## 🤖 Dibuat dengan Bantuan AI

LybPulse lahir dari keisengan dan kegabutan, ditemani teknologi kecerdasan buatan sebagai rekan belajar dan berkarya:

| Asisten AI | Pengembang |
|---|---|
| **Claude Sonnet 5.6** | Anthropic |
| **GPT Astra 6** | OpenAI |
| **Gemini Hydrogen** | Google |

AI membantu dalam bertukar ide, menyusun kode, mencari penyebab error, dan menulis dokumentasi. Arah, keputusan, pengujian, dan penyempurnaan tetap dilakukan oleh saya.

Proyek ini menjadi bukti bahwa dengan kemauan belajar dan alat yang tepat, sebuah ide bisa diwujudkan menjadi aplikasi nyata. 🚀

## 📚 Atribusi

| Komponen | Lisensi |
|---|---|
| [Tauri](https://tauri.app) dan plugin updater | MIT / Apache-2.0 |
| [windows-rs](https://github.com/microsoft/windows-rs) | MIT / Apache-2.0 |
| [sysinfo](https://github.com/GuillaumeGomez/sysinfo) | MIT |
| [serde dan serde_json](https://serde.rs) | MIT / Apache-2.0 |
| [base64](https://github.com/marshallpierce/rust-base64) | MIT / Apache-2.0 |
| [Data cuaca Open-Meteo](https://open-meteo.com/) | CC BY 4.0 |

## 🤲 Terima Kasih

**Alhamdulillah**, segala puji bagi **Allah SWT**. Atas izin-Nya, LybPulse bisa terwujud. 

Teristimewa untuk keluarga tercinta, sumber doa dan semangat:

- 💖 **Bunda Runie**
- 🌸 **Tata CanCique**
- 👑 **Pinces CanCique**

Terima kasih juga untuk teman-teman **pengikut di Threads** dan **anggota Telegram**. Dukungan, masukan, dan semangat kalian ikut membentuk aplikasi ini. 🙏

## 📱 Ikuti Saya

- [GitHub](https://github.com/bayu121154)
- [Instagram](https://www.instagram.com/lybtech_121154/)
- [Threads](https://www.threads.com/@lybtech_121154)
- [Telegram](https://t.me/+N9FBVX4t1pwwZGE1)

## ☕ Dukung

LybPulse gratis. Jika bermanfaat, kamu bisa berdonasi secara sukarela lewat [Saweria](https://saweria.co/LybTech121154).

---
## Source Code and Policies

- [Source code](https://github.com/bayu121154/lybpulse)
- [MIT License](https://github.com/bayu121154/lybpulse/blob/main/LICENSE)
- [Privacy Policy](https://github.com/bayu121154/lybpulse/blob/main/PRIVACY.md)
- [Code Signing Policy](https://github.com/bayu121154/lybpulse/blob/main/CODE_SIGNING.md)

<div align="center">

Dibuat dengan ❤️ oleh **Bayu Adji Setiawan** · © LybTech

</div>
