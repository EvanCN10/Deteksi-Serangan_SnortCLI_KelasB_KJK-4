# Deteksi Serangan Menggunakan IDS Snort

## 1. Informasi Umum

### Nama Kelompok

**KJK-4 - Kelas B**

### Anggota Kelompok

| No  | Nama Anggota                | NRP        |
| --- | --------------------------- | ---------- |
| 1   | Christiano Ronaldo Silalahi | 5027241025 |
| 2   | Evan Christian Nainggolan   | 5027241026 |
| 3   | Syifa Nurul Alfiah          | 5027241019 |
| 4   | Rayka Dharma Pranandita     | 5027241039 |

### Judul Proyek

**Deteksi Serangan Menggunakan IDS Suricata/Snort**

---

## 2. Topologi & Penempatan IDS

### Gambar Topologi

![topologi](assets/topologi.jpg)

### Posisi IDS  

**Penempatan: Tap terhadap Hub** 

**Alasan: Memudahkan dalam konfigurasi rule karena hanya perlu satu IDS untuk keseluruhan jaringan** 

---

## 3. Konfigurasi

### Interface yang Dimonitor

#### IDS Configuration
```bash
auto lo
iface lo inet loopback

# Interface Sniffing (yang nyolok ke Hub)
auto eth0
iface eth0 inet manual
    # Nyalain interface tanpa minta IP
    up ip link set eth0 up
    # Paksa mode "Kepo" (Promiscuous) biar dengerin semua traffic tetangga
    up ip link set eth0 promisc on
```

#### DHCP Configuration
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
```

### HOME_NET / EXTERNAL_NET

```yaml
# Konfigurasi HOME_NET
HOME_NET: [10.20.0.0/16]

# Konfigurasi EXTERNAL_NET
EXTERNAL_NET: !$HOME_NET
```

### Ruleset yang Digunakan
```
local.rules
```

## 4. Custom Rules

### Rule 1: Port Scanning (SYN Scan)

```bash
Rule: alert tcp 10.20.8.0/22 any -> 10.20.30.0/24 any (msg:"[IDS-ALERT] NMAP SYN Scan Detected..."; flags:S; ... count 20, seconds 10; ...)
```


**Penjelasan: Rule ini mendeteksi indikasi aktivitas network scanning dengan memicu alert jika terdapat lonjakan paket TCP SYN melebihi 20 paket dalam kurun waktu 10 detik dari subnet Mahasiswa menuju subnet Riset.** 

### Rule 2: SSH Brute Force

```bash
Rule: alert tcp any any -> 10.20.30.0/24 22 (msg:"[IDS-ALERT] SSH Brute Force..."; flags:S; ... count 5, seconds 60; ...)
```

**Penjelasan: Rule ini mengidentifikasi upaya brute force pada layanan SSH dengan memantau adanya 5 atau lebih inisiasi koneksi (flags SYN) ke port 22 pada subnet Riset dalam durasi 60 detik.**

### Rule 3: Data Exfiltration (HTTP)

```bash
Rule: alert tcp 10.20.30.10 80 -> 10.20.8.0/22 any (msg:"[IDS-ALERT] Suspicious Data Exfiltration..."; ... content:"200 OK"; ...)
```

**Penjelasan: Rule ini mendeteksi potensi pencurian data (exfiltration) dengan menandai respon lalu lintas HTTP yang mengandung status "200 OK" (tanda file berhasil diunduh) dari Server Riset menuju IP Mahasiswa.**

---

## 5. Simulasi Serangan

### 5.1 Serangan Port Scanning

#### Perintah yang Digunakan

```bash
nmap -sS -p- <target_ip>
```    

Hasil Nmap:    
![hasil nmap](assets/hasil-nmap.jpg)
#### Screenshot/Log Alert
![Port Scan Alert](assets/log-nmap.jpg)

#### Hasil Deteksi

Snort berhasil menangkap scan port syn yang dilakukan oleh mahasiswa menggunakan nmap

---

### 5.2 Serangan Brute Force

#### Perintah yang Digunakan

```bash
ssh 10.20.30.3
# lalu spam password dan reconnect ssh dengan credential yang salah
```
![Percobaan Brute Force](assets/hasil-bruteforce.jpg)

#### Screenshot/Log Alert
![Brute Force Alert](assets/log-bruteforce.jpg)

#### Hasil Deteksi
Percobaan Bruteforce berhasiul tercatat dengan baik    

---
### 5.3 Serangan Data Exfiltration

#### Perintah yang Digunakan

```bash
curl http://10.20.30.3/test.txt
```
![hasil data exfiltration](assets/hasil-dataexfiltration.jpg)
#### Screenshot/Log Alert
![Exfiltration Alert](assets/log-dataexfiltration.jpg)

#### Hasil Deteksi

Percobaan data exfiltration terdeteksi dengan baik

---

## 6. Analisis Singkat

### Apa yang Paling Mudah Dideteksi?

Port Scan SYN Nmap, karena dia melakukan banyak koneksi dan mengirim banyak request jadi kemungkinan masuk lognya cukup tinggi

### Ada False Positive?

Selama percobaan tidak ada hasil yang false positive, semua rule bekerja sesuai rencana dan desain yang sudah ditentukan

### Apa yang Perlu Ditingkatkan?

Peningkatan dari IDS yang hanya mendeteksi anomali dan melakukan logging menjadi IPS yang melakukan blocking otomatis baik itu timeout atau blocking permanen pada saat anomali, misalnya pada saat ada mahasiswa melakukan port scanning secara "kasar" atau cepat maka akan di timeout sekian waktu, begitu juga untuk kasus data exfiltration dan SSH Brute Force

---

## 7. Kesimpulan

Implementasi IDS Snort pada arsitektur jaringan ini terbukti efektif dalam mendeteksi dan mencatat berbagai jenis ancaman, termasuk Port Scanning, SSH Brute Force, dan Data Exfiltration, secara akurat sesuai dengan custom rules yang diterapkan. Kelebihan utama dari konfigurasi ini adalah tingginya akurasi deteksi tanpa ditemukannya false positive selama pengujian, namun sistem saat ini masih terbatas pada fungsi pemantauan pasif (logging) tanpa kemampuan mitigasi aktif. Oleh karena itu, untuk meningkatkan keamanan di masa mendatang, direkomendasikan agar sistem ditingkatkan menjadi Intrusion Prevention System (IPS) yang mampu melakukan pemblokiran otomatis terhadap lalu lintas mencurigakan secara real-time.
---

## Referensi
https://www.cyberciti.biz/faq/ubuntu-linux-install-openssh-server/   

