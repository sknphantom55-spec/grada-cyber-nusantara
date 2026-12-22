# grada-cyber-nusantara
# GRADA CYBER - Web OSINT & Auto Exploit

**Developer:** ZEKAI  
**Org:** GRADA SIBER NUSANTARA  
**Status:** 85% Development  
**Platform:** Termux (Android), Debian, Ubuntu, Kali Linux

---

## Apa Itu GRADA CYBER?

GRADA CYBER adalah tools **web OSINT (Open Source Intelligence)** dan **auto exploit scanner** untuk pengujian keamanan web. Tools ini menggabungkan crawling, deteksi file sensitif, verifikasi multi-stage, dan exploit otomatis dalam satu engine sequential berbasis *request-budget*.

Tools ini **bukan** scanner biasa — setiap temuan wajib lolos **verifikasi berlapis** sebelum masuk laporan final. Temuan yang gagal verifikasi dipindahkan ke `unverified.txt`, sehingga false positive ditekan semaksimal mungkin.

---

## Cara Kerja (Arsitektur)

GRADA CYBER bekerja dalam 8 tahap berurutan:

### 1. Dependency Check
Memeriksa dan menginstal otomatis:
- `curl`, `python3`, `git`, `openssl`, `jq`, `nmap`
- Python: `requests`, `beautifulsoup4`, `urllib3`, `lxml`

### 2. Target Validation
- Meminta URL target
- Auto-prefix `https://` jika format tidak lengkap
- Cek koneksi (HTTP status)
- Deteksi WAF (Cloudflare, Akamai, AWS WAF, Sucuri, Imperva, ModSecurity)

### 3. Sensitive Path Probing
Memeriksa 100+ path sensitif dengan **signature matching** — bukan sekadar status 200:

| Path | Signature yang dicek |
|------|---------------------|
| `/.env` | `APP_KEY`, `DB_PASSWORD`, `DB_HOST` |
| `/.git/config` | `[core]`, `repositoryformatversion` |
| `/wp-config.php` | `DB_NAME`, `DB_PASSWORD` |
| `/db.sql`, `/dump.sql` | `INSERT INTO`, `CREATE TABLE` |
| `/phpinfo.php` | `PHP Version`, `php.ini` |
| `/swagger.json` | `swagger`, `paths` |
| `/credentials.json` | `private_key`, `client_email` |
| `/server-status` | `Apache Server Status` |

### 4. Multi-Stage Verification (Anti False Positive)
Setiap temuan diverifikasi ulang:

**SQL Injection** — 3 tahap:
1. Error-based: kirim `'` → cek error MySQL/PgSQL/SQLite/ORA
2. Boolean-based: bandingkan `' AND '1'='1` vs `' AND '1'='2` → selisih panjang > 100 byte
3. Time-based: `' AND SLEEP(3)-- -` → selisih waktu > 2.5 detik

**XSS** — 2 token acak:
- Kirim payload dengan token random 2x
- Token harus muncul **utuh tanpa encoding**
- Harus berada di context executable (`<script>` atau `onerror=`)
- Kalau hanya muncul 1x → `unverified`

**Login Success** — 4 syarat:
- Respons valid vs invalid harus **berbeda** (status/length)
- Harus ada **cookie baru**
- Halaman tujuan harus punya marker login (`logout`, `dashboard`, `profile`)
- Tidak boleh kembali ke form login

**Admin Dashboard** — 4 syarat:
- Tidak ada `<input type="password">` (bukan halaman login)
- Marker admin ditemukan minimal 2
- Ada navigasi admin (`href` mengandung `admin`/`dashboard`/`panel`)
- Ukuran body > 800 byte

**Database Dump** — scoring:
- `CREATE TABLE` ditemukan: +2
- `INSERT INTO` ditemukan: +2
- Multi-table: +2
- Email ditemukan: +1
- Field password: +1
- Size > 500 byte: +1
- **Score ≥ 5** baru dianggap verified

**Backdoor / Shell** — 2x exec proof:
- Response harus mengandung `<?php` + fungsi eksekusi (`eval`, `system`, `shell_exec`, `passthru`, `exec`)
- Kirim `echo TOKEN_RANDOM` 2x → token harus muncul di respons 2x

**WAF Bypass** — 6 variasi header:
- `X-Forwarded-For: 127.0.0.1`
- `X-Originating-IP: 127.0.0.1`
- `X-Remote-IP: 127.0.0.1`
- `X-Original-URL: /admin`
- `X-Rewrite-URL: /admin`
- `X-Custom-IP-Authorization: 127.0.0.1`
- Bypass hanya diakui jika respons benar-benar berisi konten nyata (bukan halaman error)

### 5. Crawler Sequential
- **Mode sequential** (bukan thread pool) — 1 request per waktu
- Delay default 0.8 detik + random jitter
- **Request budget** default 100 — crawl berhenti saat budget habis
- Auto backoff jika target balas 429/503 (delay dinaikkan 2x, max 3s)
- Ekstrak: link internal, form, parameter, email, file JS

### 6. Form Testing
Untuk setiap form ditemukan:
- **XSS test** (multi-token)
- **SQLi test** (error/boolean/time)
- **Credential brute** (10 pasang default: `admin:admin`, `admin:password`, `root:root`, dll)
- **Auth bypass SQL** (6 payload: `admin' --`, `' OR '1'='1`, dll)
- **Shell upload** (PHP payload polyglot GIF89a)

### 7. External Tools (Opsional)
- `sqlmap` — dump database untuk SQLi verified
- `whatweb` — fingerprint teknologi
- `ffuf`, `nuclei`, `nikto` — di-skip pada mode sequential (terlalu agresif)

### 8. GitHub Developer Discovery
- Cek `/.git/config` → ambil email/URL repo
- Search GitHub API: repo & commit terkait domain
- Enrich profil developer

---

## Output Files

Semua hasil disimpan di folder `grada_cyber_out/`:

| File | Isi |
|------|-----|
| `leaks.txt` | File sensitif terverifikasi (dengan konten) |
| `urls.txt` | Daftar URL hasil crawl |
| `keyword_hits.txt` | URL dengan keyword sensitif |
| `extras.txt` | Email, parameter, form, JS |
| `admin_leaks.txt` | Admin dashboard bocor |
| `database_dump.txt` | Dump database verified |
| `exploit_log.txt` | Log semua exploit hit |
| `verified_data.txt` | **Ringkasan hasil verifikasi final** |
| `backdoor_shell.txt` | Backdoor & shell upload |
| `bug_report.txt` | Bug & celah umum |
| `waf_bypass.txt` | WAF bypass berhasil |
| `advanced_injection.txt` | Log injection lanjutan |
| `developer_found.txt` | Developer discovery |
| `creds_found.txt` | Credential verified |
| `api_endpoints.txt` | Endpoint API verified |
| `auth_bypass.txt` | Login bypass verified |
| `unverified.txt` | **Temuan gagal validasi** |
| `validation_detail.txt` | **Bukti multi-stage verification** |
| `github.txt` | Hasil GitHub search |
| `grada_cyber.txt` | Laporan lengkap |

---

## Konfigurasi

Edit variabel di bagian atas `grada-cyber.sh`:

```bash
MAX_PAGES=100          # BUDGET TOTAL REQUEST (bukan jumlah halaman)
MAX_CRAWL_DEPTH=3      # Kedalaman crawl
WORKERS=1              # Sequential (dicatat, tidak dipakai thread)
DELAY=0.8              # Delay antar request (detik)
TIMEOUT=15             # Timeout per request
KEYWORDS="admin,login,password,..."  # Keyword scan
```

**Target lambat:** `DELAY=2.0`, `TIMEOUT=30`, `MAX_PAGES=50`  
**Target cepat (lab):** `DELAY=0.2`, `TIMEOUT=10`, `MAX_PAGES=500`

---

## Disclaimer

Tools ini hanya untuk pengujian keamanan yang **sah** (authorized penetration testing), edukasi, dan bug bounty dengan izin. Penggunaan tanpa izin tertulis adalah ilegal. Developer tidak bertanggung jawab atas penyalahgunaan.

---

## Lisensi

MIT License — bebas digunakan, dimodifikasi, dan didistribusikan.

---
---

# CARA INSTALASI & MENJALANKAN

> **PENTING:** Nama file script di repo ini adalah **`grada-cyber.sh`** (pakai strip `-`), bukan underscore. Jalankan sesuai nama file tersebut.  
> **Jangan tempel semua perintah sekaligus** — jalankan satu per satu, tunggu selesai, baru lanjut baris berikutnya.

Pilih panduan sesuai perangkat kamu:

---

## 📱 A. Termux (Android)

Termux punya lingkungan berbeda — tidak perlu `sudo`, dan `pip` langsung jalan tanpa venv.

### 1. Update & install paket dasar

```bash
pkg update && pkg upgrade -y
```

```bash
pkg install -y curl python git openssl jq nmap
```

> Jika `nmap` gagal di Termux, skip saja — script tetap jalan tanpa nmap.

### 2. Clone repo

```bash
git clone https://github.com/sknphantom55-spec/grada-cyber-nusantara.git
```

```bash
cd grada-cyber-nusantara
```

```bash
ls
```

Pastikan muncul `grada-cyber.sh`. Jika tidak muncul, berarti upload belum selesai.

### 3. Install Python library

```bash
pip install requests beautifulsoup4 urllib3 lxml
```

### 4. Beri izin eksekusi & jalankan

```bash
chmod +x grada-cyber.sh
```

```bash
bash grada-cyber.sh
```

### Catatan khusus Termux

- **Tidak perlu `sudo`** — Termux tidak punya root.
- **Error `externally-managed-environment` tidak muncul** di Termux — `pip install` biasa sudah cukup.
- Jika `pip install` gagal karena koneksi, pakai: `pip install --timeout 60 requests beautifulsoup4 urllib3 lxml`
- **Penyimpanan:** Termux menyimpan file di `/data/data/com.termux/files/home/` — folder `grada-cyber-nusantara` ada di sana.
- **Akses file hasil:** lihat dengan `cat grada_cyber_out/verified_data.txt` langsung di Termux.
- **Jangan pakai `sudo apt`** di Termux — itu untuk Linux desktop.

---

## 🐧 B. Debian 11 / Debian 12

Debian 12 punya proteksi `pip` global yang ketat — butuh `--break-system-packages`.

### 1. Update & install dependency

```bash
sudo apt update && sudo apt upgrade -y
```

```bash
sudo apt install -y curl python3 python3-pip git openssl jq nmap
```

### 2. Clone repo

```bash
git clone https://github.com/sknphantom55-spec/grada-cyber-nusantara.git
```

```bash
cd grada-cyber-nusantara
```

### 3. Install Python library

```bash
pip3 install requests beautifulsoup4 urllib3 lxml
```

Jika muncul error **`externally-managed-environment`** (khusus Debian 12+):

```bash
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
```

Alternatif tanpa pip:

```bash
sudo apt install -y python3-requests python3-bs4 python3-urllib3 python3-lxml
```

### 4. Jalankan

```bash
chmod +x grada-cyber.sh
```

```bash
bash grada-cyber.sh
```

### Catatan khusus Debian

- **Debian 11 (Bullseye):** `pip3 install` biasa sudah cukup.
- **Debian 12 (Bookworm):** wajib `--break-system-packages` atau pakai `apt install python3-...`.
- **VPS tanpa GUI:** semua perintah jalan di terminal, hasil dibaca via `cat`.
- **Container/Docker:** pastikan `ca-certificates` terinstal (`sudo apt install ca-certificates`).

---

## 🟠 C. Ubuntu 20.04 / 22.04 / 24.04

Ubuntu 24.04 juga kena proteksi `externally-managed-environment` seperti Debian 12.

### 1. Update & install dependency

```bash
sudo apt update && sudo apt upgrade -y
```

```bash
sudo apt install -y curl python3 python3-pip git openssl jq nmap
```

### 2. Clone repo

```bash
git clone https://github.com/sknphantom55-spec/grada-cyber-nusantara.git
```

```bash
cd grada-cyber-nusantara
```

### 3. Install Python library

```bash
pip3 install requests beautifulsoup4 urllib3 lxml
```

Jika muncul error **`externally-managed-environment`** (Ubuntu 24.04+):

```bash
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
```

Alternatif aman — pakai venv:

```bash
python3 -m venv venv
source venv/bin/activate
pip install requests beautifulsoup4 urllib3 lxml
```

Alternatif tanpa pip:

```bash
sudo apt install -y python3-requests python3-bs4 python3-urllib3 python3-lxml
```

### 4. Jalankan

```bash
chmod +x grada-cyber.sh
```

```bash
bash grada-cyber.sh
```

### Catatan khusus Ubuntu

- **Ubuntu 20.04:** `pip3 install` biasa cukup.
- **Ubuntu 22.04:** biasanya cukup `pip3 install` biasa.
- **Ubuntu 24.04:** wajib `--break-system-packages` atau venv.
- Jika pakai venv, ingat: setiap kali buka terminal baru, jalankan `source venv/bin/activate` dulu sebelum `bash grada-cyber.sh`.

---

## 🐉 D. Kali Linux / Parrot OS

Kali sudah banyak tools bawaan — hampir semua dependency sudah ada.

### 1. Install dependency

```bash
sudo apt update
```

```bash
sudo apt install -y curl python3 python3-pip git openssl jq nmap
```

### 2. Clone repo

```bash
git clone https://github.com/sknphantom55-spec/grada-cyber-nusantara.git
```

```bash
cd grada-cyber-nusantara
```

### 3. Install Python library

```bash
pip3 install requests beautifulsoup4 urllib3 lxml
```

Jika error `externally-managed-environment`:

```bash
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
```

### 4. Jalankan

```bash
chmod +x grada-cyber.sh
```

```bash
bash grada-cyber.sh
```

---

## ▶️ Cara Menjalankan (Berlaku untuk Semua Platform)

Setelah instalasi selesai, langkah menjalankan sama di semua platform:

### Langkah 1 — Jalankan script

```bash
bash grada-cyber.sh
```

Atau jika sudah `chmod +x`:

```bash
./grada-cyber.sh
```

### Langkah 2 — Masukkan target

Akan muncul prompt:

```
  [?] Masukkan link target (contoh: https://gradasibernusantara.go.id)
      Format: http:// atau https:// ...

  target> 
```

Ketik target lalu Enter. Contoh:

```
target> https://example.com
```

| Input | Hasil |
|-------|-------|
| `https://example.com` | valid langsung |
| `http://example.com` | valid langsung |
| `example.com` | auto jadi `https://example.com` |
| `example` | ditolak, minta ulang |

### Langkah 3 — Tunggu proses

Script berjalan melalui 8 tahap otomatis (lihat bagian Cara Kerja di atas). Ringkasan akan muncul di akhir:

```
  ============== GRADA CYBER SUMMARY ==============
    target   : https://example.com  (ONLINE)
    waf      : Cloudflare
    mode     : sequential (workers=1, delay=0.80s)
    budget   : 100/100 requests
    pages    : 23
    leaks    : 4
    ...
  ================================================
```

### Langkah 4 — Baca hasil

Semua hasil ada di folder `grada_cyber_out/`:

```bash
# Laporan lengkap
cat grada_cyber

# Hasil verifikasi final (paling penting)
cat grada_cyber_out/verified_data.txt

# Bukti verifikasi multi-stage
cat grada_cyber_out/validation_detail.txt

# Temuan gagal validasi
cat grada_cyber_out/unverified.txt

# Dump database (jika ada)
cat grada_cyber_out/database_dump.txt

# Credentials berhasil
cat grada_cyber_out/creds_found.txt

# Admin dashboard bocor
cat grada_cyber_out/admin_leaks.txt
```

---

## 🛠️ Troubleshooting (Semua Platform)

### Error: `bash: grada_cyber.sh: No such file or directory`
Kamu pakai underscore, padahal nama file di repo pakai **strip**. Jalankan:
```bash
bash grada-cyber.sh
```
Cek daftar file dengan `ls` dulu.

### Error: `externally-managed-environment` (Debian 12 / Ubuntu 24.04)
```bash
pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml
```

### Error: `python3-pip: command not found`
```bash
sudo apt install -y python3-pip
```
(Khusus Termux: `pkg install python`)

### Error: `nmap: command not found`
```bash
sudo apt install -y nmap
```
(Khusus Termux: `pkg install nmap`)  
Script tetap jalan tanpa nmap — step nmap di-skip otomatis.

### Error: `Permission denied` saat jalankan script
```bash
chmod +x grada-cyber.sh
```

### Error: `Authentication failed` saat `git clone`
- Pastikan URL benar: `https://github.com/sknphantom55-spec/grada-cyber-nusantara.git`
- Jangan tempel perintah lain di baris yang sama
- Jika repo private, pakai Personal Access Token sebagai password

### Error: `curl: (6) Could not resolve host`
Cek koneksi: `ping 8.8.8.8` dan `cat /etc/resolv.conf`

### Script berhenti di tengah jalan
Budget habis (`MAX_PAGES=100`). Naikkan di script:
```bash
MAX_PAGES=500
```
Atau turunkan delay: `DELAY=0.3`

### Scan terlalu lambat
```bash
DELAY=0.3
TIMEOUT=10
```

### Target memblokir (429 / 503)
Script otomatis backoff. Jika tetap diblokir, naikkan delay:
```bash
DELAY=2.0
```

---

## 📋 Ringkasan Cepat per Platform

| Platform | Install dependency | Python library | Jalankan |
|----------|-------------------|----------------|----------|
| **Termux** | `pkg install -y curl python git openssl jq nmap` | `pip install requests beautifulsoup4 urllib3 lxml` | `bash grada-cyber.sh` |
| **Debian 11** | `sudo apt install -y curl python3 python3-pip git openssl jq nmap` | `pip3 install requests beautifulsoup4 urllib3 lxml` | `bash grada-cyber.sh` |
| **Debian 12** | `sudo apt install -y curl python3 python3-pip git openssl jq nmap` | `pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml` | `bash grada-cyber.sh` |
| **Ubuntu 20/22** | `sudo apt install -y curl python3 python3-pip git openssl jq nmap` | `pip3 install requests beautifulsoup4 urllib3 lxml` | `bash grada-cyber.sh` |
| **Ubuntu 24** | `sudo apt install -y curl python3 python3-pip git openssl jq nmap` | `pip3 install --break-system-packages requests beautifulsoup4 urllib3 lxml` | `bash grada-cyber.sh` |
| **Kali/Parrot** | `sudo apt install -y curl python3 python3-pip git openssl jq nmap` | `pip3 install requests beautifulsoup4 urllib3 lxml` | `bash grada-cyber.sh` |

---

**GRADA SIBER NUSANTARA**  
Developer: ZEKAI  
Status: 85% Development
