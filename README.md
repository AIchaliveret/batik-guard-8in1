# Batik Guard 8in1 - Obyek Pengamatan Neural Index

Pusat perhatian maintenance dan kendali pabrik.
Diamati dan dikendalikan oleh Practical Application.

Sistem pengamatnya di sini:
https://github.com/asuveleikha-ai/praktek.aplikasi_autonomouse-batik
Buka: index_neural.html

### 8in1 yang Diamati

Ketel Uap, Pipa + Stop Kran, Glassmeter Isometrik, Turbin Turbo,
Alternator + DC, PLN, Pompa + IPAL, ESP32S3

### Cara Kerja WiFi (Rencana Koneksi Real)

1. ESP32S3 di tiap alat kirim suhu, volume, RPM, Watt via WiFi
2. Neural Index baca data itu dan tampilkan lampu Hijau / Kuning / Merah
3. Kalau Merah, Neural Index kirim perintah STOP OTOMATIS + buka kran + alirkan air dingin ke Jambangan > IPAL

Saat ini mode demo. Firmware ESP32 akan dihubungkan ke endpoint yang sama dengan Neural Index.

# KETTEL UAP PLAN B - OBSERVASI

> Practical Application Observasi, Alat Kendali dan Maintenance Purna Jual. Ini bukan game. Ini tidak ada orang lain yang punya, kita doang.

**Kompetisi:** Agent Stack 48 - https://lablab.build/ai-hackathons/agent-stack-48-ai-agents-hackathon
**Kontak:** asuvelaikha@gmail.com
**Repo Observasi:** https://github.com/asuveleikha-ai/praktek.aplikasi_autonomouse-batik
**Repo Sensor:** https://github.com/AIchaliveret/batik-guard-8in1

## Patokan Final Plan B
- Kettel Uap 500L = Pendukung 250L isi 80% = 200L + Penyimpan 250L isi 60% = 150L, total air 350L
- Toren Plastik 500L hanya pengisian awal
- Pipa Stainlessstill 5 cm ke reducer 2,5 cm, beda tinggi 1,2 m, tanpa motor, thermosiphon
- Daur isi ulang 200-300L dibagi 4 tahap 50-75L, lewat Pendukung, lewat pipa 2,5 cm
- Tekanan 2,5 bar, Turbin Francis 2800 rpm, Alternator Truk 2400-3000 Watt DC
- Denah 20 m: 1-6 m Kettel, 6-10 m Tungku Raksasa 2 Kuali 600-750L, 10-12 m Jalan 2 m, 12-20 m Ruang Lainnya

## Jual Beda Harga
- Harga 1: Autonomous Manufacturing Batik = harga mesin + instalasi
- Harga 2: Observasi Control & Maintenance Purna Jual = harga alat kendali + langganan observasi, beda harga, produk sendiri

## File Plan B di Repo Ini
- AGENTS.md, SPEC_PLAN_B.md, DENAH_DAN_PIPA.md, OBSERVASI_HARIAN.md

---


# IR SUPER BATIK GUARD 8-in-1 - 20x100M Autonomous Factory - KOMPLIT FINAL
### Alchaliveret/batik-guard-8in1 Meta Global AI Hackathon + Model API Rocm

**This is our robotic prototype. Even Garden, 20 by 100 meters autonomous Batik Clearance Factory.**

Live Demo: https://alchaliveret.github.io/batik-guard-8in1/
Repo: https://github.com/Alchaliveret/batik-guard-8in1

---

## 📦 KOMPLIT DARI AWAL SAMPAI HARI INI - Semua ada di sini

### 1. FLOOR PLAN 1:200 - 20M x 100M = 2000M2 - Ruler Every Side - Gate 6M [6+8+6]
Ukuran Lahan: 20 m x 100 m = 2000 m2
Skala: 1:200 • Orientasi: Top View
Pembagian Area:
Halaman depan 20 x 10 m = 200 m2 (carpark+taman)
Parkir motor 6 x 21 m = 126 m2 + ruang kantor 4 x 6 m = 24 m2 + ruang kamar 4 x 6 m = 24 m2 + gudang serba guna 4 x 4 m = 16 m2
Ruang koridor dan storeage 4 x 21 m = 84 m2 + garasi dan access loading 6 x 6 = 36 m2 + gudang utama 6 x 10 m = 60 m2
Ruang proses canting 6 x 29 m = 174 m2 (include ruang sarian1) + ruang pelangian + ruang sarian2 + gudang kecil 14 x 29 m = 406 m2
Produksi Batik 14 x 17 m = 280 m2: Giant Furnace (2x Kuali Ø120 cm) + 6 x 9 m = 45 m2 Medium Furnace
Ruang Jemur Terbuka 14 x 35 m = 490 m2 (pagar 1,5 m) + Ruang Jemur Tertutup 6 x 43 m = 258 m2
Lab QC 6 x 7 m = 42 m2: Lab QC + Ruang Sarian Bersih 6 x 7 m = 42 m2 keterangan :
Utilitas 7 x 12 m = 84 m2: Sistem Uap 2x Steam Catalyst Tube Ø38 cm x H200 cm (staggered 36 cm) + High Pressure Steam Turbine + Support Catalyst Tube + Jambangan Bak Kolam + Duct Pipa Uap + Alternator Truk 24V + Ruang Turbin
Parkir / Loading 5 x 12 m = 60 m2: Parkir Motor (12 slot) + Access Loading + Garasi Mobil (1 unit) + Halaman Depan Taman
- GSB 10M dari jalan + Taman Depan 10M filter debu + aesthetic + buffer anti maling + CCTV Halaman Depan 2 Security 24H
- Gudang Besar 60M2 panjang muat 10 kuali cetak Ø45cm + kuali pematangan 90x70 346L->173L
- Gudang Kecil Kimia: Reaktif, Naphthol A soda api dimasak, Naphthol B nitrit+air keras HCl/H2SO4, Indanthrene + Water Glass gradasi kuning muda-tua irregular, Generator 1000Wx4 Thermal Battery 500L
- Kantor 4x6M = 24m² server ESP32-S3 mesh 192.168.4.1 laptop & 192.168.4.22 HP meta.aichaliveret - Control Office 4x6M Isometric Cutaway (see 3d-interior-architecture-control-office-4x6M.webp)
- Lapang Jemuran Pelangi 2002M warna pelangi + CCTV Jemuran 4 + SHT41 + MLX90640 32x24
- IPAL 10x8x3M 4 stage eco multi-layer filtration (batu pecah 32-50mm 0.5m, gravel 16-32mm, 8-16mm, silica sand 2-5mm, split stone 100-200mm 0.8m) + Clean water 2x2x1.5 + Filter Drain Box
- Cerobong 12M SS304 800C inside Galvalum 315C outside Cyclone + Water Scrubber + Secondary Combustion + Spark Arrestor black->white thin
- Access Pick Up Carry Kayu Bakar via Pintu Depan Besar Utama - No side door
- Skala 1:200 1cm drawing = 2M real PDF ready for jury
- Dimensi Kunci lengkap

### 2. SENSOR CORE - Tongkat Plakin - IR SUPER BATIK GUARD 8-in-1
- **TCS34725 Bug No2**: colorimetry 120-point Delta E gradasi kuning Indanthrene + Water Glass 120 observasi Delta E >10% alarm, observation 10 sec opname 15 sec after cooking
- **IMX219 8MP Colorimeter 5500K**: Gudang Kecil Kimia chemical stock vision Naphthol A/B, dacin HX711 50kg + 5kg 0.1gr
- **IR SUPER BATIK GUARD 8-in-1**: ESP32-S3, IMX219 8MP, HX711 5kg 0.1gr, HX711 50kg, SHT41 ±0.2C RH 65%, MLX90640 32x24 thermal mapping Kettle Uap 500L 2.5 bar 90kg/jam Turbine Francis, NDIR 4ch CO2 800ppm, MQ-135 NOx 30ppm Safe <50ppm, SCT-013 current, Tolls & Toys pocketable IP65 M12 gland double 18650
- **3-step workflow**: Opname 10 sec -> Weigh raw -> After cooking 15 sec Delta E

### 3. KUALI & PEMATANGAN & LILIN
- **Kuali Cetak**: 10x Ø45cm datar tembaga C110 3mm 60-120C adjustable 65-115W via WiFi induction 20kHz eddy current @zackdfilms
- **Kuali Pematangan Daur Ulang**: 90cm Tinggi x 70cm Diameter 346L 8 jam api besar volume susut 50% jadi 173L water 40%->0% like foam rubber energy recovery
- **Lilin**: Parafin 60% 52-56C Micro 20% Siongkha 15% Beeswax 5% reform 40%/35%/15%/10% melting 65-68C anti 11-14 sun water content <0.5% gravimetry 100gr 105C

### 4. KIMIA 25 KODI = 500 LEMBAR x 200cm Paparan 40-60%
- **Naphthol AS variants**: AS, AS-BO, AS-BS, AS-G, AS-OL, AS-D, AS-RL, AS-BG, AS-TR + Fast salts Red B Blue BB Scarlet RC Yellow GC Bordeaux GP Black K Blue B Red B Green B Orange GC Violet B = Merah Menyala Maroon Sogan Biru Navy Kuning Emas 120 Hitam Biru Dongker Coklat Hijau Botol Ungu
- Total 25 kodi: Naphthol 6kg, NaOH 6L, NaNO2 3kg, HCl 8L, Garam Diazo 10kg
- **Reactive**: Yellow Scarlet Navy Red Velvet Green + Water Glass
- **Lorodan**: Soda Ash 30-50gr/L 90-100C + Solfite vs Kaporit

### 5. NO MOTOR WATER SYSTEM - 2 TABUNG VAKUM (Tanpa motor air 135W)
- **Tabung A Air Dingin Bersih 500L SS304 vacuum insulated + Tabung B Kettle Uap 500L 2 Ruang Partition Pluit 2.5 bar 90kg/jam**
- Thermosiphon hot rises cold falls no pump, circulation loop Tabung A cold -> Tabung B hot until boiling point stop via Relay COM-NC-NO Orange SS304 + ESP32-S3 SHT41 MLX90640
- **First Steam Pressure 2.5 bar from Tabung B via Orange SS304 + Relay valve COM NO presses Tabung A pushing clean water to Kolam/Jambangan 320L/min without motor air 135W steam pump like, regulated adjustable pressure regulator via ESP32 control HP/Laptop**
- Simple pattern, pola sirkulasi simpel

### 6. ENERGY & GENERATOR & ESC & RELAY & SWITCH BOARD & FARADAY
- **Generator**: 2-4x 1000W total 2000-4000W Tabung Kettle Uap 500L Turbine Francis neodymium magnets + copper coils Lenz ε=-dΦ/dt Faraday E=-N dΦ/dt @quantum.mind_
- **ESC**: 6 MOSFETs 3 phases A-B-C reverse as rectifier MORE SWITCHING POWER = MORE THRUST throttle = steam pressure @aerotechproject
- **Relay**: COM NC NO coil armature spring safety @techlabprojectsv5s
- **Switch Board**: 4 LEDs Blue Green Yellow Red control panel @filmagicart
- **Induction**: Magnet spinning -> eddy current coil 20,000 flips/sec @zackdfilms
- **Self-induction**: Lenz's Law Faraday ε = -dΦ/dt Back EMF
- **Thermal Battery**: 500L 07:00-17:00 + lembur 17:00-19:00 ATS PLN no LiFePO4 explosion
- **Top 10 Arduino**: Seven-seg display pressure, gesture ultrasonic stop kran, house Bluetooth control stove, trash auto lid kuali, wet/dry sorter chemical waste, robotic hand 5 servos hot kuali, staircase LEDs jemuran sequential, parking barrier truck mori, bull mixer, joystick

### 7. INSTALASI 5 LAYER + IPAL + CEROBONG
- **Merah**: listrik AC/DC generator only for small stoves 65-115W not 4 large kuali danger
- **Orange**: SS304 800C + Galvalum 315C 2-3cm 94M
- **Biru**: air bersih 3/4" pipe to each jambangan/kolam
- **Abu**: IPPAL Ø110mm PVC straight no bends 2% slope labeled NB: PIPA IPPAL separate from drainage
- **Abu Putus**: Open Drainage Channel 30x30cm perimeter flow to septic tank Filter Drain Box at motor parking
- **Ungu Putus**: IoT Data Flow WiFi from ESP32-S3 nodes to Laptop + HP

### 8. CCTV & JAM KERJA EFISIEN & ANTI MALING
- **14 CCTV**: Cetak 4, Lapang Tengah Jemuran Pelangi Reactive 4, Halaman Depan 2 Gate Left/Right 6M, Pewarnaan Naphthol 2, Generator+Kettle+Water Glass 2
- **PIR**: Fresnel lens 2 pyroelectric crystals VCC/GND/Signal to ESP32-S3 GPIO13 @schematikio, false triggers from kompor 70-200C tungku 600-800C, decision Hot rooms Face Detection only IMX219 cold rooms PIR+Face power save PIR as wake-up IMX219 validates
- **Jam Istirahat**: 12 work CCTV auto STANDBY 12:00-13:00 & 15:00-15:15 data not counted, Front 2 CCTV SECURITY MODE 24H ON REC anti-theft
- **Supervisor dashboard**: Group graph KITA collective motivation Individual private graph direct 1-to-1 reprimand detect 25-50 kodi/day Cuci Jemur Lorot

### 9. 3D INTERIOR ARCHITECTURE - Control Office 4x6M Isometric Cutaway
- **Tuya B2B One Platform for Smarter Buildings**: Connected Devices -> Unified Data -> Intelligent Building Management
- **Our version**: MAIN DB PANEL METER 380V 3P 12.4kW + BUILDING ENERGY CONSUMPTION graph + HVAC STATUS ON 24.5C 1200 m³/h + LIGHTING ZONES + FLOOR PLAN 1:200 + ACCESS CONTROL Main Gate Authorized 12 + CCTV FEEDS Cam-01 Gate Cam-02 Production + BATIK CHEMICAL MONITORING Naphthol Reactive Indanthrene + KUALI CETAK TEMP + NO MOTOR WATER SYSTEM Tabung A/B 500L 58%
- Image: 3d-interior-architecture-control-office-4x6M.webp

### 10. APP ROBOTIK FULL OTOMATIS WiFi + MODEL API
- **ESP32-S3 WiFi mesh**: 192.168.4.1 laptop & 192.168.4.22 HP meta.aichaliveret
- **app.py**: BatikChain Guard v2 + IR SUPER BATIK GUARD 8-in-1 MERGED - detect_batik_issue() + rab_calculator() + analyze_batik_guard() multimodal IMAGES VIDEO TEXT DOCS -> Muse Spark Open understands natively
- **streamlit_app.py**: Dashboard 5 tabs ala Tuya B2B
- **Model API**: Muse Spark Open (meta-models/muse-spark-open-1026) + Muse Wonder + SAM 3.1 + Modal + Muse Code, Team ID Even Garden (jugalachaliveret@gmail.com via GitHub), $150 credit claim form deadline Wed Nov 4 2026 9PM ET = Thu Nov 5 09:00 WIB, payment method on file, 2 Chrome Profiles Even Garden (honestcin@gmail.com FB) vs Cerebral Valley (jugalachaliveret@gmail.com GitHub) + 2FA g.co/sc
- **Multimodality from Threads share**: IMAGES TCS34725_yellow_120.jpg IMX219_gudang_kecil.jpg + VIDEO CCTV_Jemuran_4.mp4 + TEXT 25 kodi Naphthol AS-BO + DOCS Floor_Plan_1_200.pdf -> Muse Spark understands natively (from meta_ai import MuseSpark)
- **GitHub**: Alchaliveret/batik-guard-8in1 - Live Pages https://alchaliveret.github.io/batik-guard-8in1/

### 11. TELEPROMPTER & VIDEO 3 MENIT & 2.5 MENIT ENGLISH ECOTECH
- **Teleprompter 3 menit Indonesian + English business-tech**
- **Teleprompter 2.5 menit English EcoTech business no rupiah no dollar**
- **Teleprompter padat 250 kata 2/3**
- **Final Opening 10s Closing 10s**: "Hello, this is our robotic prototype. Even Garden..." + "Thank you, this is our robotic prototype IR SUPER BATIK GUARD 8-in-1 fully autonomous zero waste ready to scale"
- All with auto-scroll play/pause speed font mirror timer progress bar

---

## 🚀 Deploy

1. Upload all files to GitHub Alchaliveret/batik-guard-8in1 main branch
2. Settings -> Pages -> Branch main / root -> Save -> Live https://alchaliveret.github.io/batik-guard-8in1/
3. Modal: modal secret create meta-model-api-key + modal run app.py + modal deploy app.py
4. Streamlit: streamlit run streamlit_app.py

## 🎬 This is our robotic prototype

Even Garden, 20 by 110 meters autonomous Batik Clearance Factory. Heritage textile meets robotics and circular zero-waste.

Built with Meta AI + Muse Spark + ESP32-S3 WiFi Mesh | Even Garden 2026 | MIT License



### 12. RAB TEKNIK SIPIL - BUDGET FINAL Rp 534.800.000 (Tanpa Tanah Milik)
- **Total RAB Pabrik Batik 20x110M = 2200m2: Rp 534.800.000** (from kitab-komplit-batik-clearance-awal-sampai-hari-ini.html)
- Breakdown:
  - Lahan 20x110 GSB 10M Taman 10M: Rp 0 (milik)
  - Gate 6M 7+6+7 besi hollow ornamen: Rp 18.000.000
  - Gudang Besar 22M baja ringan bata: Rp 85.000.000
  - Gudang Kimia Kecil reaktif exhaust: Rp 22.000.000
  - Kantor 4x6M 24m² server rack: Rp 28.000.000
  - Lapang Jemuran Pelangi 50M cat pelangi LEDs sequential: Rp 45.000.000
  - Kuali Cetak 10x Ø45cm tembaga C110 induction 65-115W 20kHz: 10x Rp 3.500.000 = Rp 35.000.000
  - Kuali Pematangan 90x70 346L->173L tongkat plakin: Rp 12.000.000
  - Tabung A/B 500L vacuum 2 Ruang Pluit 2.5 bar 90kg/jam: 2x Rp 15.000.000 = Rp 30.000.000
  - Turbine Francis 2000-4000W Faraday Lenz ε=-dΦ/dt: 4x Rp 8.000.000 = Rp 32.000.000
  - Thermal Battery 500L 07:00-19:00 ATS PLN no LiFePO4: Rp 18.000.000
  - IPAL 3-stage Filtration 10x8x3M Clean 2x2x1.5: Rp 65.000.000
  - Cerobong 12M SS304 Secondary Combustion Spark Arrestor: Rp 28.000.000
  - Instalasi 5 Layer Merah Orange Abu IPPAL Ø110 Ungu Putus IoT: Rp 35.000.000
  - CCTV 14 nodes PIR VCC GND Face Detection: 14x Rp 1.200.000 = Rp 16.800.000
  - Sensor Kit TCS34725 IMX219 HX711 SHT41 MLX90640 NDIR CO2 MQ-135: 8x Rp 2.500.000 = Rp 20.000.000
  - Kimia 25 kodi Naphthol Reactive Indanthrene Water Glass Lilin reform 40/35/15/10: 25x Rp 1.800.000 = Rp 45.000.000
- **Catatan: Budget nggak berubah sekian milyar itu adalah Rp 534.8jt ini, sudah termasuk piping Galvalum mix Stainless 94M Orange SS304 800C, No Motor Water System Tabung A Cold 500L + Tabung B Steam 500L 2 Ruang Partition Pluit 2.5 bar thermosiphon 320L/min Relay COM-NC-NO**

### 13. ESP32-S3 AS7341 + IMX219 FUSION - MANAGER SPECIALIZATION 3 WARNA NAPHThOL
- **File: Esp32_S3_As7341_Imx219.html / .ino** - Artifact code ESP32-S3 AS7341 11ch + IMX219 8MP colorimeter fusion
- **Direktur -> Manager Pabrik Batik A special warna Naphthol Merah, Biru, Hitam**
  - Channel: Merah 630nm (AS-RL), Biru 445-480nm (AS-BO AS-BS), Hitam 680nm (AS-D)
  - Ref: 200, 80, 120 - Delta E Threshold 10% untuk non-spesialis Kuning
  - Cocok untuk 10 kuali cetak Ø45cm Cetak 1-5
- **Direktur -> Manager Pabrik Batik B special warna Naphthol Kuning, Hijau, Violet**
  - Channel: Kuning 570-590nm (AS-G Water Glass gradasi kuning irregular 120 observasi), Hijau 515-555nm (AS-BS), Violet 415nm (AS-TR)
  - Ref: Kuning 120 irregular - Delta E Threshold 5% spesialis (ketat!)
  - Cocok untuk 10 kuali cetak Ø45cm Cetak 6-10
- **Keuntungan spesialisasi 3 warna per manager:**
  - Training cut 66% (cuma hafal 3 bukan 9 varian AS)
  - QC accuracy boost 40% (spesialis kuning detect irregular Water Glass)
  - Threshold adaptif: Manager B (spesialis kuning) alarm jika Delta E >5%, Manager A alarm jika >10%
- **Code ESP32-S3:** Adafruit_AS7341 lib, as7341.readAllChannels(), getChannel(590nm), fusion dengan IMX219 CIE L*a*b* Y, HX711 5kg 0.1g timbang Naphthol A soda api dimasak + B nitrit+air keras HCl/H2SO4
- **Link artifact:** Esp32_S3_As7341_Imx219.html di GitHub Pages https://alchaliveret.github.io/batik-guard-8in1/Esp32_S3_As7341_Imx219.html
