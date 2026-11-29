# ☀️ HELIOTROPS – Smart Solar Light Tracker

**Sistem pelacak cahaya matahari berbasis Internet of Things (IoT) menggunakan ESP32 untuk mengoptimalkan posisi panel surya berdasarkan intensitas cahaya.**

## 📌 Tentang Proyek

HELIOTROPS (Smart Solar Light Tracker) merupakan proyek berbasis Internet of Things (IoT) yang dirancang untuk menggerakkan panel surya secara otomatis mengikuti arah datangnya cahaya dengan intensitas paling tinggi.

Sistem ini menggunakan empat Modul LDR KY-018 untuk mendeteksi intensitas cahaya dari empat arah, yaitu atas, bawah, kiri, dan kanan. Data dari sensor diproses oleh Mikrokontroler ESP32 DevKit untuk mengendalikan dua Stepper Motor 28BYJ-48 yang mengatur pergerakan panel surya secara horizontal dan vertikal melalui Driver ULN2003.

Selain melakukan pelacakan cahaya, sistem ini juga dilengkapi Modul Sensor Arus dan Tegangan INA219 untuk memantau parameter kelistrikan panel surya. Seluruh data pengukuran dikirim menggunakan protokol MQTT, disimpan ke dalam database SQLite, dan ditampilkan melalui dashboard berbasis Streamlit.

## ✨ Fitur Utama

- **Automatic Solar Tracking** – Menggerakkan panel surya secara otomatis mengikuti arah cahaya dengan intensitas tertinggi.
- **Four-Direction Light Detection** – Mendeteksi intensitas cahaya menggunakan empat Modul LDR KY-018.
- **Dual-Axis Movement** – Mengatur pergerakan panel surya secara horizontal dan vertikal menggunakan dua Stepper Motor 28BYJ-48 dengan Driver ULN2003.
- **Electrical Monitoring** – Memantau tegangan, arus, daya, dan estimasi energi menggunakan Modul Sensor INA219.
- **LCD Monitoring** – Menampilkan informasi sistem melalui LCD 16×2 dengan Modul I2C.
- **Real-Time Dashboard** – Menampilkan data sensor dan posisi panel surya melalui dashboard Streamlit.
- **Remote Control** – Mengaktifkan dan menghentikan sistem tracking melalui dashboard.
- **Data Logging** – Menyimpan hasil pengukuran ke dalam database SQLite.
- **MQTT Communication** – Menghubungkan ESP32 dengan server dan dashboard menggunakan protokol MQTT.
- **Local Tracking** – Sistem tracking tetap berjalan secara lokal pada ESP32 meskipun koneksi internet atau MQTT terputus.

## 🛠️ Komponen Hardware

### Komponen Utama

| No. | Komponen | Spesifikasi / Varian | Jumlah | Fungsi |
|---|---|---|---|---|
| 1 | Mikrokontroler | ESP32 DevKit (Built-in Wi-Fi) | 1 unit | Pusat kendali sistem untuk membaca sensor, mengontrol motor, dan mengirimkan data telemetri. |
| 2 | Panel Surya (PV) | Taffware Polycrystalline (5V, 220mA, 1.1W) | 1 unit | Menangkap radiasi matahari dan mengubahnya menjadi energi listrik. |
| 3 | Motor Penggerak | Stepper Motor 28BYJ-48 (5V) + Driver ULN2003 | 2 unit | Menggerakkan orientasi panel surya secara horizontal dan vertikal (dual-axis). |
| 4 | Sensor Cahaya | Modul LDR KY-018 | 4 unit | Mendeteksi intensitas cahaya dari empat arah sebagai dasar perhitungan posisi panel surya. |
| 5 | Tombol Kontrol | Push Button R13-507 (16 mm) | 1 unit | Memberikan kontrol fisik untuk mengaktifkan atau menghentikan mode light tracker. |
| 6 | Modul Tampilan | LCD 16×2 dengan Modul I2C | 1 unit | Menampilkan status sistem, pembacaan sensor, dan informasi posisi panel secara langsung. |
| 7 | Baterai | Baterai Li-ion 18650 (3.7V–4.2V) | 2 unit | Menyimpan energi listrik sebagai sumber daya sistem. |
| 8 | Tempat Baterai | Holder Baterai 18650 Slot 2 (Paralel) | 1 unit | Menempatkan dan menghubungkan dua baterai 18650 secara paralel. |
| 9 | Media Perakitan | Full Size Breadboard (830 Tie Points) | 1 unit | Media untuk merakit, menghubungkan, dan menguji rangkaian elektronik. |

### Komponen Pendukung

| No. | Komponen | Spesifikasi / Varian | Jumlah | Fungsi |
|---|---|---|---|---|
| 1 | Kabel Jumper | Male-to-Male, Male-to-Female, Female-to-Female | Secukupnya | Menghubungkan jalur daya dan data antar-pin komponen elektronik. |
| 2 | Sensor Arus dan Tegangan | Modul Sensor INA219 (I2C Interface) | 1 unit | Mengukur tegangan, arus, dan daya listrik yang dihasilkan panel surya untuk pemantauan melalui dashboard. |

**Catatan:**
- Dua Stepper Motor 28BYJ-48 digunakan untuk sistem pergerakan panel surya dua sumbu (horizontal dan vertikal).
- Setiap Stepper Motor 28BYJ-48 menggunakan Driver ULN2003.
- Empat Modul LDR KY-018 ditempatkan pada empat arah untuk mendeteksi perbedaan intensitas cahaya.
- Modul Sensor INA219 digunakan untuk memantau parameter kelistrikan panel surya melalui komunikasi I2C.
- Pengukuran energi dalam Wh merupakan hasil akumulasi perhitungan daya terhadap waktu oleh sistem, bukan pengukuran langsung dari Modul Sensor INA219.

## 💻 Teknologi yang Digunakan

**Hardware & Embedded System**
- ESP32 DevKit
- Arduino IDE
- C++ (Arduino Framework)
- Modul LDR KY-018
- Stepper Motor 28BYJ-48
- Driver ULN2003
- Modul Sensor INA219
- LCD 16×2 dengan Modul I2C

**Backend & Database**
- Python
- MQTT
- Mosquitto Broker
- SQLite
- Paho MQTT

**Dashboard & Visualisasi**
- Streamlit
- Pandas
- Plotly

## 📂 Struktur Folder Proyek

```text
HELIOTROPS/
│
├── cek_rangkaian_only/
│   ├── cek_rangkaian_only.ino
│   └── baca.txt
│
├── server/
│   ├── create_db.py
│   ├── database.py
│   └── mqtt_subscriber.py
│
├── database/
│   └── heliotrops.db
│
├── dashboard/
│   └── app.py
│
└── heliotrops_esp32/
    └── heliotrops_esp32.ino
```

### Keterangan Folder

| Folder | Keterangan |
|---|---|
| `cek_rangkaian_only` | Berisi kode khusus untuk mengecek dan menguji rangkaian hardware ESP32. |
| `server` | Berisi program Python untuk inisialisasi database dan penerimaan data MQTT. |
| `database` | Menyimpan database SQLite hasil pengukuran sensor. |
| `dashboard` | Berisi aplikasi dashboard monitoring dan kontrol berbasis Streamlit. |
| `heliotrops_esp32` | Berisi firmware utama ESP32 untuk menjalankan sistem HELIOTROPS secara terintegrasi. |

### ⚠️ Catatan Folder `cek_rangkaian_only`

Folder `cek_rangkaian_only` merupakan program terpisah yang hanya digunakan untuk melakukan pengecekan dan pengujian rangkaian hardware.

Program ini dapat digunakan untuk memeriksa koneksi komponen, seperti Mikrokontroler ESP32 DevKit, Modul LDR KY-018, Modul Sensor INA219, LCD 16×2 dengan Modul I2C, dan Stepper Motor 28BYJ-48 sebelum menjalankan firmware utama.

**Program ini tidak menggunakan:**
- MQTT Broker.
- Python Server.
- Database SQLite.
- Streamlit Dashboard.
- Koneksi ke sistem backend.

Gunakan program ini hanya untuk keperluan pengecekan rangkaian, bukan sebagai firmware utama sistem HELIOTROPS.

## 📡 MQTT Communication

HELIOTROPS menggunakan dua topik MQTT utama:

| Topic | Arah Komunikasi | Fungsi |
|---|---|---|
| `heliotrops/sensor_data` | ESP32 → Server | Mengirim data hasil pembacaan sensor. |
| `heliotrops/control` | Dashboard → ESP32 | Mengirim perintah ON/OFF tracking. |

## 📊 Informasi Monitoring Dashboard

Dashboard HELIOTROPS menyediakan beberapa informasi utama:

1. **Intensitas Cahaya** – Rata-rata pembacaan empat Modul LDR KY-018.
2. **Arah Cahaya** – Estimasi arah berdasarkan posisi azimuth.
3. **Azimuth** – Posisi sudut horizontal panel surya.
4. **Elevasi** – Posisi sudut vertikal panel surya.
5. **Tegangan Panel** – Tegangan panel surya dalam Volt (V).
6. **Arus Panel** – Arus panel surya dalam miliampere (mA).
7. **Grafik Intensitas Cahaya** – Visualisasi perubahan intensitas cahaya.
8. **Riwayat Database** – Menampilkan data pengukuran yang tersimpan.
9. **Download CSV** – Mengunduh data riwayat pengukuran.
10. **Kontrol Tracker** – Mengaktifkan atau menghentikan tracking melalui dashboard.

## 🔄 Alur Kerja Sistem

1. Empat Modul LDR KY-018 membaca intensitas cahaya dari berbagai arah.
2. Mikrokontroler ESP32 DevKit memproses nilai pembacaan sensor.
3. Dua Stepper Motor 28BYJ-48 dengan Driver ULN2003 mengatur posisi panel surya berdasarkan perbedaan intensitas cahaya.
4. Modul Sensor INA219 membaca parameter kelistrikan panel surya.
5. ESP32 mengirimkan data pengukuran melalui MQTT ketika koneksi tersedia.
6. MQTT Subscriber menerima data dari ESP32.
7. Data pengukuran disimpan ke dalam database SQLite.
8. Dashboard Streamlit mengambil data dari database untuk ditampilkan.
9. Pengguna dapat mengirim perintah ON/OFF melalui dashboard.

**Catatan:** Tracking tetap berjalan secara lokal pada ESP32 ketika koneksi MQTT terputus. Namun, data selama koneksi terputus tidak disimpan dalam antrean untuk dikirim ulang setelah koneksi pulih.

## 🎯 Tujuan Proyek

Proyek HELIOTROPS dikembangkan sebagai implementasi teknologi Internet of Things (IoT) dalam sistem pelacakan cahaya matahari otomatis.

Melalui proyek ini, beberapa konsep teknologi yang diterapkan meliputi:

- Pemrograman Mikrokontroler ESP32 DevKit.
- Integrasi sensor dan aktuator.
- Sistem otomasi berbasis sensor.
- Komunikasi IoT menggunakan MQTT.
- Pengelolaan database menggunakan SQLite.
- Pengembangan backend menggunakan Python.
- Visualisasi data menggunakan Streamlit dan Plotly.

## 👨‍💻 Pengembang

**1. Grahito Ardianto Purnomo (123240001)**

**2. Fahri Hidayatullah (123240002)**

**3. Krocasadigandra Arzaq Kubro Muhammad (123240015)**

**4. Hardanu Ilham Purnama (123240166)**

Mahasiswa Informatika  
Universitas Pembangunan Nasional "Veteran" Yogyakarta

---

**HELIOTROPS – Smart Solar Light Tracker**

*An IoT-Based Automatic Solar Tracking System.*
