# LAPORAN PRAKTIKUM
**BAB 8 Workshop DevOps**

Dosen Pengampu: Dr. Ferry Astika Saputra, ST, M.Sc

**Oleh:**

| | | |
| :--- | :---: | :--- |
| Nama | : | Noorindria Mayrien Nariswari |
| NRP | : | 3126640006 |
| Kelas | : | D4-LJ Teknik Informatika A |

Politeknik Elektronika Negeri Surabaya  
Departemen Teknik Informatika dan Komputer  
Program Studi Teknik Informatika  
2026

---

## Bab 8 Hardening Container, Secrets, Trivy, dan Private Registry

Pada praktikum Bab 8 ini saya melakukan pengerasan (hardening) pada container aplikasi Flask dan private registry, pengelolaan secret berbasis file dengan bind mount, pemindaian keamanan menggunakan Trivy tanpa memasang Docker socket, serta distribusi image ke private registry yang sudah dilengkapi TLS dan autentikasi htpasswd bcrypt. Seluruh berkas dan perintah disusun mengikuti struktur direktori `~/docker-lab/bab-8` sesuai revisi November 2026.

### Daftar Berkas Praktikum

| No. | Nama File | Fungsi |
| :--- | :--- | :--- |
| 1 | .env.example | Template identitas dan credential sintetis registry |
| 2 | .gitignore | Mencegah secret, private key, dan laporan lokal masuk Git |
| 3 | .dockerignore | Mengecilkan build context dan mencegah data sensitif masuk image |
| 4 | app/requirements.txt | Dependency Python yang dipin |
| 5 | app/app.py | Aplikasi Flask untuk pengujian hardening dan secret mount |
| 6 | app/Dockerfile | Multi-stage build dan user non-root |
| 7 | secrets/app_secret.txt.example | Contoh format secret tanpa nilai aktif |
| 8 | compose.yaml | Hardening runtime aplikasi dan registry TLS |
| 9 | scripts/generate-registry-assets.sh | Membuat sertifikat serta akun registry bcrypt |
| 10 | scripts/scan-image.sh | Scan image, konfigurasi, secret, SBOM, dan security gate |
| 11 | scripts/push-registry.sh | Push hanya setelah gate lulus dan verifikasi registry |
| 12 | scripts/verify-hardening.sh | Negative test terhadap identity, filesystem, capability, secret, dan registry |

### 1. Menyiapkan Direktori Bab 8

Langkah pertama adalah membuat struktur direktori `~/docker-lab/bab-8` beserta subfolder `app`, `secrets`, `registry/certs`, `registry/auth`, `scripts`, dan `reports`. Direktori `secrets/` dan `registry/` diberi izin `700` agar akun lain di host tidak bisa melihat isinya.

*Gambar 1.1 Persiapan direktori ~/docker-lab/bab-8, pembuatan berkas, dan validasi sintaks*

### 2. Pembuatan File Konfigurasi dan Aplikasi (.env, .gitignore, .dockerignore, app/)

Selanjutnya saya membuat file konfigurasi dasar (`.env.example` lalu disalin ke `.env` dengan `chmod 600`), `.gitignore`, dan `.dockerignore` supaya file sensitif seperti private key dan laporan lokal tidak ikut masuk Git maupun build context. Di dalam folder `app/`, saya menyiapkan `requirements.txt`, `app.py`, serta `Dockerfile` multi-stage dengan user non-root UID 10001.

*Gambar 2.1 Isi file .env.example*

*Gambar 2.2 Isi file .gitignore*

*Gambar 2.3 Isi file .dockerignore*

*Gambar 2.4 Isi file app/requirements.txt*

*Gambar 2.5 Isi file app/app.py*

*Gambar 2.6 Isi file app/Dockerfile*

### 3. Pembuatan File compose.yaml dan Script Otomasi

Pada tahap ini saya menyusun `compose.yaml` yang menerapkan hardening runtime pada service `app` (non-root `10001:10001`, `init: true`, `read_only: true`, tmpfs `/tmp`, `cap_drop: ALL`, `no-new-privileges`, serta batas PID, CPU, memory, dan swap). Service `app` dan `registry` dipisahkan ke network `app-net` dan `registry-net` tanpa opsi `internal: true` agar port publish ke `127.0.0.1` tetap terpasang oleh Docker. Saya juga membuat empat script di folder `scripts/`, yaitu `generate-registry-assets.sh`, `scan-image.sh`, `push-registry.sh`, dan `verify-hardening.sh`.

*Gambar 3.1 Isi file compose.yaml*

*Gambar 3.2 Isi file scripts/generate-registry-assets.sh*

*Gambar 3.3 Isi file scripts/scan-image.sh*

*Gambar 3.4 Isi file scripts/push-registry.sh*

*Gambar 3.5 Isi file scripts/verify-hardening.sh*

### 4. Izin Eksekusi dan Validasi Statis

Setelah semua script selesai dibuat, saya memberikan izin eksekusi menggunakan `chmod +x scripts/*.sh` lalu melakukan validasi sintaks pada seluruh script Bash, file Python `app/app.py`, dan konfigurasi Compose dengan `docker compose config --quiet`. Hasil validasi statis terlihat pada Gambar 1.1 dan tidak ditemukan error sintaks.

### 5. Membuat Secret, Sertifikat, dan Akun Registry

Secret aktif dibuat dengan nilai acak menggunakan `openssl rand -hex 32 > secrets/app_secret.txt` dan diberi mode `444` di dalam direktori bermode `700` agar tetap bisa dibaca oleh UID 10001 di container. Selanjutnya pengecekan izin file dilakukan menggunakan `stat` dan informasi sertifikat (subject, issuer, masa berlaku, dan SAN) diperiksa menggunakan `openssl x509`.

*Gambar 5.1 Pemeriksaan mode file dengan stat dan detail SAN sertifikat menggunakan openssl x509*

### 6. Memahami Validasi TLS pada Docker Engine

Sebelum melakukan push ke registry lokal, saya mengecek konfigurasi `InsecureRegistryCIDRs` pada Docker Engine. Hasilnya menampilkan `["127.0.0.0/8","::1/128"]`, artinya Docker Engine menganggap localhost sebagai insecure registry secara default sehingga push/pull ke `localhost:5000` saja belum membuktikan validasi TLS.

*Gambar 6.1 Output docker info InsecureRegistryCIDRs dan awal proses docker compose build --pull app*

### 7. Build dan Menjalankan Runtime yang Diperkeras

Tahap ini membangun image `pens-web:1.0`, menjalankan service `app` dan `registry` di background menggunakan `docker compose up -d app registry`, lalu mengecek status container dengan `docker compose ps` serta respons JSON dari `http://127.0.0.1:8088/`. Terlihat bahwa service `app` merespons dengan `uid` 10001, `gid` 10001, dan `secret_mounted` bernilai `true`.

*Gambar 7.1 Hasil build image pens-web:1.0 dan status docker compose ps*

*Gambar 7.2 Respons JSON aplikasi http://127.0.0.1:8088/ dan hasil awal verify-hardening.sh*

### 8. Menjalankan Negative Test Hardening

Script `./scripts/verify-hardening.sh` dijalankan untuk menguji kontrol keamanan runtime aplikasi. Dari hasil yang tampil, 10 kontrol aplikasi (UID 10001, penolakan tulis ke rootfs, tmpfs `/tmp`, Linux capability nol, NoNewPrivs, secret read-only, secret tidak ada di env, tidak ada `docker.sock`, limit memory/CPU/PID, dan health endpoint) berstatus `PASS`. Proses sempat dihentikan dengan Ctrl+C karena `registry` sedang dalam kondisi `Restarting` sehingga pengecekan registry belum selesai.

*Gambar 8.1 Output verify-hardening.sh, penyimpanan inspect JSON, dan awal scan-image.sh*

### 9. Pemindaian Trivy, SBOM, dan Security Gate

Pemindaian dilakukan dengan `./scripts/scan-image.sh` menggunakan Trivy v0.74.0 terhadap arsip image `pens-web-1.0.tar` sehingga container Trivy tidak membutuhkan mount `/var/run/docker.sock`. Pada percobaan awal, security gate memberikan status `[BLOCKED]` karena masih terdeteksi temuan HIGH/CRITICAL pada base image Debian 13.7. Setelah dilakukan pembaruan dan pemindaian ulang (OS terdeteksi Debian 13.8), security gate akhirnya berstatus `PASS`, laporan, SBOM, dan checksum berhasil dibuat, serta verifikasi `sha256sum --check reports/SHA256SUMS` menghasilkan status `OK` untuk seluruh file yang ada.

*Gambar 9.1 Proses unduh vulnerability DB Trivy dan pemindaian image*

*Gambar 9.2 Pemindaian SBOM CycloneDX dan misconfiguration oleh Trivy*

*Gambar 9.3 Hasil scan-image.sh awal dengan status security gate [BLOCKED]*

*Gambar 9.4 Hasil scan-image.sh ulang (Debian 13.8) dengan status [PASS] dan verifikasi sha256sum*

### 10. Menguji dan Mengisi Private Registry

Setelah security gate `PASS`, dilakukan pengujian endpoint anonim `https://localhost:5000/v2/` dengan `curl` dan eksekusi `./scripts/push-registry.sh`. Pengujian `curl` sempat dihentikan (`^C`) dan perintah `./scripts/push-registry.sh` menghasilkan galat `'login attempt to http://localhost:5000/v2/ failed with status: 404 Not Found'` karena koneksi registry lokal belum merespons sesuai konfigurasi HTTPS/endpoint yang diharapkan.

*Gambar 10.1 Pengujian endpoint registry, hasil ./scripts/push-registry.sh, dan pemeriksaan secret pada image*

### 11. Membuktikan Secret Tidak Masuk Image

Sebagai pembuktian akhir, dilakukan pemeriksaan apakah nilai secret aktif muncul pada riwayat build (`docker history --no-trunc`) maupun di dalam filesystem image (`/app`, `/opt`, `/etc`, `/usr/local`) dengan mengirimkan nilai secret melalui stdin. Kedua pengujian pada Gambar 10.1 menghasilkan status `[PASS]`: nilai secret tidak ditemukan pada history image maupun filesystem image.

### Verifikasi dan Skenario Pengujian (Tabel PASS/FAIL)

| No. | Kontrol | Evidence yang Sahih | Status (PASS/FAIL) |
| :--- | :--- | :--- | :--- |
| 1 | User non-root | id -u dan response aplikasi (UID 10001) | PASS |
| 2 | Read-only rootfs | Penulisan ke filesystem root ditolak | PASS |
| 3 | Writable path terkontrol | tmpfs /tmp dapat digunakan aplikasi | PASS |
| 4 | Capability | Seluruh Linux capability efektif telah dihapus | PASS |
| 5 | Privilege escalation | NoNewPrivs aktif | PASS |
| 6 | Seccomp | Seccomp pada /proc/1/status bernilai 2 | BELUM DIUJI |
| 7 | Secret injection | Secret read-only, secret_mounted true, tidak ada APP_SECRET di env | PASS |
| 8 | Docker socket | Docker socket tidak tersedia di container aplikasi | PASS |
| 9 | Resource limit | Limit memory, CPU, PID, dan read-only rootfs aktif | PASS |
| 10 | Healthcheck | Health endpoint aplikasi merespons sukses | PASS |
| 11 | Scan lengkap | Laporan JSON, config, secret, SBOM, dan sha256sum OK | PASS |
| 12 | Security gate | gate-status.txt bernilai PASS setelah pemindaian ulang | PASS |
| 13 | TLS registry | curl dengan CA lab terputus (^C) | BELUM SELESAI |
| 14 | Authentication | Request /v2/ anonim belum menghasilkan HTTP 401 | BELUM SELESAI |
| 15 | Distribusi | push-registry.sh gagal (404 Not Found pada http://localhost:5000/v2/) | FAIL |
| 16 | Secret tidak tertanam | Nilai secret tidak ditemukan di history maupun filesystem image | PASS |

### 12. Cleanup

Setelah seluruh pengujian dan pengambilan bukti selesai, service dapat dihentikan tanpa menghapus volume registry menggunakan perintah `docker compose --profile tools down --remove-orphans`, atau dibersihkan seluruhnya termasuk volume menggunakan tambahan flag `--volumes`.

[TEMPAT SCREENSHOT: Kotak Perintah J — Cleanup container dan network]

---

## EVALUASI MANDIRI BAB 8

**1. Mengapa network aplikasi dan registry tidak menggunakan internal: true?**  
Karena pada Docker, container yang hanya terhubung ke network `internal: true` tidak akan dipasangkan port publish ke host. Akibatnya layanan aplikasi di port 8088 dan registry di port 5000 tidak dapat diakses dari localhost meskipun status container sudah berjalan (Up). Sebagai gantinya, service dihubungkan ke network non-internal terpisah (`app-net` dan `registry-net`) dengan port publish yang dibatasi hanya pada `127.0.0.1`.

**2. Mengapa mode file secret dan private key dibuat 0444 di dalam direktori 0700?**  
Pada Docker Compose non-Swarm, secret berbasis file dipasang sebagai bind mount sehingga izin file di host terbawa langsung ke dalam container. Karena aplikasi berjalan sebagai user non-root UID 10001 dan registry berjalan tanpa capability `DAC_OVERRIDE`, file bermode `0600` milik akun host tidak dapat dibaca. Mode `0444` memungkinkan proses di container membaca file tersebut, sedangkan direktori induk bermode `0700` melindungi file agar tidak bisa diakses oleh akun lain di host.

**3. Mengapa pemeriksaan is_file() saja tidak cukup pada health check aplikasi?**  
Pemeriksaan `is_file()` hanya memastikan berkas ada di path `/run/secrets/app_secret`, tetapi tidak menjamin berkas tersebut benar-benar bisa dibaca oleh UID aplikasi. Jika mode file di host salah (misalnya `0600`), file tetap ada tetapi aplikasi akan gagal membacanya saat berjalan. Oleh karena itu aplikasi harus mencoba membaca isi file dan memvalidasi panjang minimalnya tanpa pernah mencetak nilai secret ke response maupun log.

**4. Mengapa push ke localhost:5000 tidak dianggap sebagai bukti validasi TLS?**  
Docker Engine secara default menganggap alamat `127.0.0.0/8` dan `::1/128` sebagai insecure registry, sehingga Engine akan tetap memakai HTTPS tetapi mengabaikan kesalahan validasi sertifikat. Karena itu, validasi TLS pada praktikum ini dibuktikan secara terpisah menggunakan klien `curl` dengan menyertakan CA lab (harus berhasil) dan tanpa CA lab (harus gagal dengan exit code 60).

**5. Mengapa Trivy pada lab ini memindai arsip image dan tidak memasang /var/run/docker.sock?**  
Memasang `/var/run/docker.sock` ke dalam container memberikan akses administratif yang sangat luas setara root ke Docker daemon di host. Dengan menyimpan image ke berkas arsip (`.tar`) dan memindai arsip tersebut, container Trivy tetap terisolasi dengan rootfs read-only dan tidak memperluas permukaan serangan pada host.

---

## Analisis Wajib:

**1. Jelaskan satu masalah yang muncul dan cara Anda mendiagnosisnya.**  
Masalah yang muncul saat praktikum ada dua, yaitu (a) security gate pada `scan-image.sh` awalnya berstatus `[BLOCKED]` pada base image Debian 13.7 sebelum akhirnya lulus `[PASS]` pada pemindaian ulang Debian 13.8, dan (b) `./scripts/push-registry.sh` gagal dengan galat `'login attempt to http://localhost:5000/v2/ failed with status: 404 Not Found'` karena container registry sempat `Restarting`. Cara mendiagnosisnya adalah memeriksa log dengan `docker compose logs registry`, memastikan izin file `domain.key`/`htpasswd` serta path mount di `compose.yaml`, dan meninjau `reports/trivy-gate.txt`.

**2. Jelaskan risiko keamanan atau operasional yang relevan pada bab ini.**  
Dari sisi keamanan, risiko utamanya adalah masih adanya akses keluar (egress) dari container karena network tidak menggunakan `internal: true`, serta penggunaan sertifikat self-signed dan credential `.env` yang tidak aman jika terbawa ke lingkungan produksi. Dari sisi operasional, penggunaan tag versi patch lama dan pembaruan database vulnerability Trivy dapat menyebabkan status security gate berubah menjadi `BLOCKED` secara tiba-tiba sehingga memerlukan pembaruan image dan triage ulang.

**3. Berikan rekomendasi perbaikan bila lab ini akan dibawa ke production-like environment.**  
Rekomendasi perbaikannya adalah menggunakan secret manager khusus seperti Vault atau KMS sebagai pengganti file `.env`, memakai nama DNS nyata dengan sertifikat dari Certificate Authority (CA) yang tepercaya, menerapkan lockfile dengan hash dan digest image yang dikunci, menambahkan pembatasan egress di level host atau firewall, serta menetapkan prosedur rotasi credential dan sertifikat secara berkala tanpa menghilangkan image di registry.