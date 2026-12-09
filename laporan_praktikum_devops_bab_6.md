# LAPORAN PRAKTIKUM BAB 6 APLIKASI PMB
## Workshop DevOps

**Disusun Oleh:**
* **Nama:** Noorindria Mayrien Nariswari
* **NRP:** 3126640006
* **Kelas:** StrLJ Teknik Informatika A

**Program Studi Teknik Informatika**  
Departemen Teknik Informatika dan Komputer  
Politeknik Elektronika Negeri Surabaya  
2026

---

## BAB I — PENDAHULUAN

### 1.1. Latar Belakang
Praktikum ini membahas penerapan *centralized logging* menggunakan Fluent Bit dan PostgreSQL pada aplikasi PMB DevSecOps Laboratory. *Centralized logging* merupakan mekanisme pengumpulan log dari beberapa layanan aplikasi ke dalam satu tempat penyimpanan terpusat agar aktivitas sistem dapat dipantau dan dianalisis.

Pada sistem ini, `app-db` digunakan untuk menyimpan transaksi pendaftaran, sedangkan `log-db` digunakan untuk menyimpan log aplikasi. Fluent Bit berperan sebagai pengumpul dan penerus log ke PostgreSQL. *Request ID* digunakan untuk menghubungkan *event* dari satu transaksi sehingga urutan kejadian dapat ditelusuri.

### 1.2. Tujuan Praktikum
Tujuan praktikum ini adalah:
1. Memahami konsep *centralized logging* menggunakan Fluent Bit dan PostgreSQL.
2. Memahami perbedaan *database* transaksi dan *database* log.
3. Mengamati log terstruktur dan penggunaan *request ID*.
4. Menguji skenario normal, *timeout*, serta *recovery*.
5. Memeriksa penyimpanan log dan mengumpulkan bukti pengujian.

---

## BAB II — LINGKUNGAN DAN ARSITEKTUR SISTEM

### 2.1. Lingkungan Praktikum
Praktikum dilakukan menggunakan Docker Desktop dengan Ubuntu melalui WSL. Seluruh perintah dijalankan dari direktori proyek `pmb-devsecops-lab`.

Komponen utama yang digunakan adalah:

| Komponen | Fungsi |
| :--- | :--- |
| `Docker Compose` | Mengelola dan menjalankan seluruh container |
| `registration-api` | Menangani permintaan pendaftaran PMB |
| `auth-service` | Menangani layanan autentikasi |
| `verification-worker` | Memproses verifikasi pendaftaran |
| `app-db` | Menyimpan data transaksi pendaftaran |
| `Fluent Bit` | Mengumpulkan dan meneruskan log layanan |
| `log-db` | Menyimpan log secara terpusat |

Portal PMB diakses melalui `http://127.0.0.1:8080`, sedangkan kesehatan Fluent Bit diperiksa melalui `http://127.0.0.1:2020/api/v1/health`.

### 2.2. Arsitektur Sistem
Alur sistem dimulai ketika pengguna mengirimkan formulir pendaftaran melalui portal PMB. Data transaksi disimpan ke `app-db`, kemudian `verification-worker` memproses verifikasi. Log yang dihasilkan oleh layanan dikumpulkan oleh Fluent Bit dan diteruskan ke `log-db`.

Pemisahan kedua *database* tersebut memungkinkan data transaksi dan catatan aktivitas aplikasi dikelola sesuai fungsinya.

![Screenshot Portal Login PMB](./images/bab6-portal-login.png)
![Screenshot Formulir Pendaftaran PMB](./images/bab6-portal-register.png)
![Screenshot Status Verifikasi PMB](./images/bab6-portal-status.png)

---

## BAB III — PELAKSANAAN PRAKTIKUM

### 3.1. Persiapan dan Setup Sistem
Praktikum dilanjutkan dengan memeriksa status container menggunakan Docker Compose untuk memastikan layanan yang dibutuhkan telah berjalan.

```bash
cd ~/pmb-devsecops-lab
docker compose up -d
docker compose ps
ls -la
```

Berkas penting yang digunakan antara lain:
* `compose.yaml` untuk konfigurasi layanan container.
* `.env` untuk konfigurasi lingkungan dan kredensial.
* `scripts/` untuk skrip demo, validasi, dan pengumpulan bukti.
* `queries/` untuk *query* analisis log.
* `reports/` untuk menyimpan bukti praktikum.

---

### 3.2. Pemeriksaan Status Layanan
Kesehatan portal PMB dan Fluent Bit diperiksa melalui perintah:

```bash
curl -fsS http://127.0.0.1:8080/healthz
curl -fsS http://127.0.0.1:2020/api/v1/health
```

Pemeriksaan ini bertujuan untuk memastikan layanan dapat diakses sebelum pengujian dilanjutkan.

---

### 3.3. Pengujian Skenario Normal
Skenario normal dilakukan untuk memastikan transaksi pendaftaran dapat diproses hingga verifikasi selesai.

```bash
./scripts/set-incident.sh none
./scripts/demo-normal.sh
```

Skenario normal diharapkan menghasilkan status `VERIFIED` (dengan `attempt = 1`). Hasil aktual diperiksa melalui *output* skrip atau halaman status pendaftaran.

---

### 3.4. Pengujian Skenario Timeout / Insiden
Pengujian *timeout* dilakukan untuk mengamati perilaku sistem ketika proses verifikasi mengalami gangguan.

```bash
./scripts/demo-incident.sh
```

Pada skenario ini, sistem melakukan tiga kali *retry* (`attempt = 3`) sebelum mencatat *event* `dependency_timeout` dengan kode `VERIFY-TIMEOUT`, sehingga transaksi berakhir dengan status `FAILED`. Pesan `[PASS]` pada skrip menunjukkan bahwa skenario insiden berhasil dijalankan sesuai rancangan.

---

### 3.5. Analisis Log Berdasarkan Request ID
Analisis log dilakukan untuk menelusuri urutan kejadian dalam suatu transaksi menggunakan *Request ID* yang menghubungkan *event* dari permintaan yang sama.

Pada skenario *timeout*, urutan *event* yang diamati meliputi `registration_submitted`, `verification_started`, `verification_retry`, dan `dependency_timeout`.

```bash
docker compose logs --since=30m fluent-bit
```

---

### 3.6. Pemeriksaan Penyimpanan Log pada PostgreSQL
Penyimpanan log diperiksa melalui PostgreSQL pada *database* `logdb` di dalam tabel `logs.fluentbit`.

```bash
docker compose exec log-db sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT COUNT(*) FROM logs.fluentbit;"'
```

Berdasarkan hasil pemeriksaan aktual, tercatat sebanyak `4287` *record* log tersedia pada tabel `logs.fluentbit`.

---

### 3.7. Pengujian Buffering dan Recovery
Pengujian *buffering* dan *recovery* dilakukan untuk mengamati pengiriman log ketika *database* log tidak tersedia sementara.

1. **Menghentikan database log sementara:**
   ```bash
   docker compose stop log-db
   ```

2. **Mengirim transaksi sintetis dan memeriksa log Fluent Bit:**
   ```bash
   ./scripts/demo-normal.sh
   docker compose logs --tail 100 fluent-bit
   ```

3. **Mengaktifkan kembali database log:**
   ```bash
   docker compose start log-db
   docker compose ps log-db
   ```

Ketika `log-db` berhenti, Fluent Bit mencatat kegagalan koneksi dan melakukan *retry*. Setelah *database* kembali tersedia, jumlah *record* kembali meningkat menjadi `4448`, menunjukkan bahwa penyimpanan log kembali berjalan.

---

### 3.8. Validasi Akhir dan Pengumpulan Evidence
Validasi akhir dan pengumpulan bukti praktikum dilakukan menggunakan:

```bash
./scripts/verify.sh
./scripts/collect-evidence.sh
ls -1 reports/
```

Berkas *evidence* yang dihasilkan di dalam folder `reports/` meliputi:
* `compose-ps.txt`
* `config-sha256.txt`
* `fluent-bit-metrics.json`
* `incident-analysis.txt`
* `registration-status.txt`

*(File `.env` tidak disertakan demi menjaga kerahasiaan credential dan secret).*

---

## BAB IV — HASIL DAN PEMBAHASAN

### 4.1. Hasil Pengujian
Hasil praktikum dirangkum sebagai berikut:

| Skenario / Komponen | Hasil Pengujian |
| :--- | :--- |
| **Skenario normal** | Status transaksi menghasilkan `VERIFIED` (`attempt = 1`) |
| **Skenario timeout** | Tiga kali *retry* dan menghasilkan kode galat `VERIFY-TIMEOUT` (`FAILED`) |
| **Centralized logging** | Log terstruktur tersimpan pada tabel `logs.fluentbit` |
| **Buffering dan recovery** | *Retry* diamati ketika `log-db` berhenti, dan pengiriman log pulih saat `log-db` aktif kembali |
| **Validasi akhir** | Seluruh pemeriksaan melalui `verify.sh` dan `collect-evidence.sh` berstatus `[PASS]` |

### 4.2. Pembahasan
Penerapan *centralized logging* memungkinkan log dari beberapa layanan dikumpulkan pada satu tempat penyimpanan. Hal ini memudahkan penelusuran aktivitas aplikasi tanpa harus memeriksa log setiap layanan secara terpisah.

Penggunaan *request ID* membantu menghubungkan *event* dari satu transaksi. Pada skenario *timeout*, *event* `retry` dan `dependency_timeout` memperlihatkan urutan kejadian ketika proses verifikasi mengalami kegagalan.

Pengujian *buffering* dan *recovery* menunjukkan perilaku pengiriman ulang log ketika *database* log mengalami gangguan sementara. Namun, keberhasilan pengiriman seluruh *event* tetap perlu dievaluasi melalui bukti yang tersedia dan tidak dapat disimpulkan hanya dari peningkatan jumlah *record*.

---

## BAB V — PENUTUP

### 5.1. Kesimpulan
Praktikum PMB DevSecOps Laboratory memberikan pemahaman mengenai penerapan *centralized logging* menggunakan Fluent Bit dan PostgreSQL. Pemisahan *database* transaksi (`app-db`) dan *database* log (`log-db`) membantu membedakan data operasional dengan catatan aktivitas aplikasi. Penggunaan *request ID* memudahkan penelusuran transaksi, sedangkan pengujian normal, *timeout*, dan *recovery* membantu mengamati perilaku sistem dalam kondisi berbeda.

### 5.2. Saran
Pengujian selanjutnya sebaiknya dilakukan dengan mencatat hasil aktual setiap skenario, memastikan *request ID* yang digunakan sesuai dengan transaksi yang diperiksa, dan menyimpan *screenshot* yang menunjukkan bukti pengujian secara jelas. *Credential* serta file `.env` harus tetap dirahasiakan.