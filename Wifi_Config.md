# GENIOS Guardian - WiFi Config - Batik Guard 8in1

> Obyek yang diamati oleh Neural Index.
> Pengamatnya di sini: https://github.com/asuveleikha-ai/praktek.aplikasi_autonomouse-batik
> Buka Neural Index: `index_neural.html`

Sistem ini bukan sekadar demo. Struktur koneksi WiFi-nya sudah dirancang agar
Mata (Infrared + Meta AI) bisa membaca alat, Otak bisa memutuskan,
Tangan bisa bertindak, Mulut bisa melaporkan — secara otomatis dan tercatat.

---

## 1. Prinsip Utama

- **Satu Pabrik, Satu Jaringan, Semua Terpantau**
- Semua alat 8in1 kirim data via WiFi ke satu titik.
- Neural Index hanya membaca dari titik itu. Tidak ada alat yang jalan sendiri tanpa tercatat.
- **Kalau WiFi putus, pabrik harus tetap selamat.** Bukan tambah bahaya.

## 2. Peta Jaringan

```
[ ESP32S3 Ketel ] --\
[ ESP32S3 Kran ] ----\
[ ESP32S3 Glassmeter ] -- WiFi 2.4GHz -- [ ROUTER PABRIK ] -- [ Neural Index / Server ]
[ ESP32S3 Turbin ] ----/        |                |
[ ESP32S3 Alternator ] --/       |                +-- [ HP Pemilik / Operator ]
[ ESP32S3 Pompa + IPAL ] --/     +-- [ Buzzer + Voice Speaker ]
```

- Router: Router Pabrik khusus, SSID: `GENIOS-PABRIK-8in1`
- Frekuensi: 2.4 GHz (jangkauan jauh, tembus dinding pabrik)
- Semua ESP32S3 pakai IP statis agar tidak rebutan alamat.

## 3. Daftar Node 8in1 - Alamat & Data

| No | Alat | Node | IP | Data yang Dikirim | Perintah yang Diterima |
|----|------|------|----|-------------------|------------------------|
| 1 | Ketel Uap 2x250L | ESP32-KETEL | 192.168.1.11 | suhu, tekanan, status heater | HEATER_ON, HEATER_OFF |
| 2 | Pipa Uap + Stop Kran Hybrid | ESP32-KRAN | 192.168.1.12 | posisi kran, tekanan pipa | KRAN_BUKA, KRAN_TUTUP, KRAN_AUTO |
| 3 | Glassmeter Isometrik | ESP32-GLASS | 192.168.1.13 | volume liter, level 3/5, 4/5 | - |
| 4 | Turbin Turbo | ESP32-TURBIN | 192.168.1.14 | RPM, getaran | TURBIN_START, TURBIN_STOP, PWM_NAIK, PWM_TURUN |
| 5 | Alternator + DC | ESP32-DC | 192.168.1.15 | Watt, Volt DC | - |
| 6 | Instalasi PLN | ESP32-PLN | 192.168.1.16 | Volt PLN, beban, ON/OFF | PINDAH_KE_DC, PINDAH_KE_PLN |
| 7 | Pompa + Air Dingin + IPAL | ESP32-POMPA | 192.168.1.17 | suhu buangan, debit air, status IPAL | POMPA_ON, POMPA_OFF, BUANG_KE_JAMBANGAN |
| 8 | Mikro Kontroler Pusat + Security | ESP32-PUSAT | 192.168.1.18 | status CCTV, status buzzer, log | BEEP, VOICE, SIRENE |

## 4. Format Data - JSON

Setiap 2 detik, tiap node kirim JSON seperti ini:

```json
{
  "node": "ESP32-KETEL",
  "time": "2026-12-04T10:02:00+07:00",
  "suhu_c": 178,
  "tekanan_bar": 2.1,
  "status": "KUNING_1",
  "wifi_rssi": -58
}
```

```json
{
  "node": "ESP32-GLASS",
  "time": "2026-12-04T10:02:00+07:00",
  "volume_liter": 150,
  "volume_max": 250,
  "level": "3/5",
  "infrared_detect": true,
  "status": "HIJAU"
}
```

```json
{
  "node": "ESP32-TURBIN",
  "time": "2026-12-04T10:02:00+07:00",
  "rpm": 2800,
  "pwm": 72,
  "status": "HIJAU"
}
```

Neural Index membaca JSON ini dan mengubah lampu, grafik, dan log otomatis:
`Mata > Otak > Tangan > Mulut`

Contoh log:
`10:02 - Infrared deteksi suhu naik - Otak turunkan PWM - Tangan buka kran 50% - Mulut: Voice Warning Kuning 1`

## 5. Endpoint - Cara Neural Index Membaca

Untuk versi demo / hackathon (tanpa server berat):

- Mode Demo: `data/demo.json` - data simulasi, untuk juri coba klik
- Mode Real: `http://192.168.1.10/api/status` - server kecil di pabrik (Raspberry Pi / Laptop)
- Mode Cloud (opsional): MQTT Topic `genios/pabrik-8in1/#`

Neural Index tidak perlu diubah total saat pindah dari Demo ke Real.
Hanya ganti sumber data: `demo.json` -> `api/status`.

## 6. Sistem Warning - Mata Menggerakkan Otak

| Lampu | Kondisi | Aksi Otomatis via WiFi |
|-------|---------|------------------------|
| Hijau - Aman | Semua normal | Jadwal jalan terus |
| Kuning 1 - Warn Ringan | Suhu naik / volume turun | Turunkan PWM heater, Voice: "Perhatian, suhu naik", Kirim notif ke HP |
| Kuning 2 - Warn Sedang | Tekanan tinggi / overload | Buka kran 50%, naikkan pompa, majukan jadwal maintenance |
| Kuning 3 - Diabaikan | Kuning 2 selama 3 menit tanpa tombol "Saya Cek" | Voice keras: "Warning diabaikan, sistem ambil alih" |
| Merah - Emergency | Bahaya tinggi | STOP OTOMATIS TOTAL: Heater OFF, Turbin STOP, Kran Utama TERBUKA, Air dingin terus mengalir ke Jambangan > IPAL. Tabung dan pipa tidak rusak karena uap tidak terkunci. |

**Aturan Emas:**
Kalau Merah, jangan kunci uap di dalam. Buka kran, alirkan air dingin biasa,
buang ke jambangan pendingin, baru ke IPAL. Dingin masuk, panas keluar, tabung selamat.

## 7. Kalau WiFi Putus - Pabrik Tetap Selamat

Ini yang membedakan sistem kami dari operator biasa.

- Tiap ESP32 punya **Fail-Safe Lokal**:
  - Jika tidak ada perintah dari Neural Index selama 10 detik, ESP32 masuk mode AMAN sendiri.
  - Heater otomatis OFF, Kran air dingin otomatis TERBUKA, Buzzer lokal bunyi.
- Tidak ada kondisi di mana WiFi putus = pabrik meledak.
- Saat WiFi kembali, ESP32 kirim log "WiFi putus 10:05 - 10:07, mode aman aktif" ke Neural Index.

## 8. Stop Kran Hybrid - Otomatis / Manual / Remote

- **Otomatis:** Diperintah Otak via WiFi.
- **Manual:** Diputar tangan di lokasi, sensor tetap catat posisi.
- **Hybrid / Remote:** Pemilik bisa BUKA / TUTUP dari HP via Neural Index, dari mana saja.
- Semua perubahan kran tercatat di log, siapa yang buka, jam berapa, kenapa.

## 9. Listrik - PLN + DC

- **PLN:** Listrik utama. Dipantau Volt, beban.
- **DC dari Mesin:** Turbin > Alternator > DC. Target 2400-3000W.
- Jika PLN drop: Otomatis pindah ke DC untuk pompa pendingin + lampu emergency.
- Pompa pendingin tidak pernah mati. Ini kunci keselamatan.
- Di Neural Index: Bar PLN vs DC selalu terlihat.

## 10. IPAL - Buangan Bersih

Alur buangan yang benar:

```
Air Panas Ketel > Kolam Jambangan Pendingin > IPAL Pabrik > IPAL Utama > Dibuang Bersih
```

- Jangan buang air panas langsung ke got.
- Di Neural Index, pipa IPAL ada status: suhu buangan, sudah dingin atau belum, sudah masuk IPAL atau belum.
- Ini bukti pabrik mikir lingkungan, bukan cuma produksi.

## 11. CCTV + Security - Banyak Mata

- Kamera utama: Ketel Uap depan.
- 4 sudut wajib: Turbin Kiri, Turbin Kanan, Pipa Atas, Pipa Bawah / Jambangan.
- CCTV lain: Ruang kerja, pintu, gudang.
- Kamera bisa bergantian otomatis (auto-scan 10 detik per kamera) atau dipilih manual di Neural Index.
- Semua tools terpantau, semua sisi teramati.

## 12. Cara Coba di Hackathon

1. Buka Neural Index: `index_neural.html` di repo Practical Application.
2. Klik tab: Ruang Kerja / Keran + Glassmeter / Turbin + Listrik / Semua Tools.
3. Klik lampu Hijau -> Kuning 1 -> Kuning 2 -> Kuning 3 -> Merah, dengar beep.
4. Klik [BUKA] / [TUTUP] di kotak Kran, lihat status berubah.
5. Geser slider Glassmeter, lihat volume berubah.
6. Lihat log otomatis di bawah.

Untuk versi Real, ganti `data/demo.json` dengan `http://192.168.1.10/api/status`.

## 13. Kenapa Sistem Ini Layak Diperhatikan Internasional

- Bukan hanya membuat produk. Menjamin produk selamat, pabrik aktif terpantau, pemilik tenang.
- Operator hanya fokus kerja di bidangnya. Kami fokus menjaga sistemnya agar kerja operator itu aman.
- Satu sistem yang mengawasi, maintaining, menjaga, mengendalikan — dengan bukti log, bukan janji.
- Skala: Dari 1 pabrik batik ke semua manufaktur yang pakai ketel, pipa uap, turbin, dan pompa.

---

**Team:** GENIOS Guardian - Tuan Cin, Nishanth Ponugoti, Tony Wijaya
**Submission Utama:** https://github.com/asuveleikha-ai/praktek.aplikasi_autonomouse-batik
**Obyek:** https://github.com/AIchaliveret/batik-guard-8in1
**Event:** AGENT STACK 48
