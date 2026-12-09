# LAPORAN PRAKTIKUM BAB 7
**Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana**  
**Workshop DevOps**

| | |
| :--- | :--- |
| **Nama** | : Noorindria Mayrien Nariswari |
| **NRP** | : 3126640006 |
| **Kelas** | : StrLJ Teknik Informatika A |

Politeknik Elektronika Negeri Surabaya  
Departemen Teknik Informatika dan Komputer  
Program Studi Teknik Informatika  
2026

---

## 1. Menyiapkan Direktori, File Konfigurasi, dan Validasi Sintaks

![Langkah 1](screenshots/1-persiapan-direktori.png)

Langkah pertama adalah membuat struktur direktori `~/docker-lab/bab-7` beserta subdirektori untuk Prometheus, Grafana, scripts, dan reports. Selanjutnya dibuat file konfigurasi utama meliputi `.env.example` yang disalin menjadi `.env` dengan hak akses `chmod 600`, `.gitignore`, `compose.yaml`, konfigurasi Prometheus (`prometheus.yml`, `recording-rules.yml`, `alert-rules.yml`, dan unit test `rules.test.yml`), provisioning Grafana (`datasources.yml`, `provider.yml`, dan `bab-7-overview.json`), serta script `verify-stack.sh` dan `connect-bab6.sh`. Setelah seluruh script diberi izin eksekusi (`chmod +x`), dilakukan pengecekan sintaks menggunakan `bash -n`, `docker compose config --quiet`, dan `python3 -m json.tool`.

## 2. Validasi Konfigurasi dan Unit Test Aturan Prometheus dengan Promtool

![Langkah 2a](screenshots/2a-promtool-pull.png)
![Langkah 2b](screenshots/2b-promtool-download.png)
![Langkah 2c](screenshots/2c-promtool-extract.png)
![Langkah 2d](screenshots/2d-promtool-success.png)

Sebelum menyalakan seluruh layanan monitoring, dilakukan validasi konfigurasi dan pengujian unit test aturan alert menggunakan perintah `docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml` serta `test rules /etc/prometheus/tests/rules.test.yml`. Setelah proses pengunduhan dan ekstraksi image `prom/prometheus:v3.14.0` selesai, `promtool` menampilkan hasil `SUCCESS` untuk validasi sintaks konfigurasi, 5 aturan pada `recording-rules.yml`, 5 aturan pada `alert-rules.yml`, serta pengujian unit test `TargetDown`.

## 3. Penanganan Error Shared Mount pada Node Exporter di WSL 2

![Langkah 3](screenshots/3-error-shared-mount.png)

Saat menjalankan perintah `docker compose up -d` untuk pertama kali, layanan `node-exporter` mengalami kegagalan dengan pesan `Error response from daemon: path / is mounted on / but it is not a shared mount` karena konfigurasi mount volume root `/:/host:ro,rslave` membutuhkan propagation mount bertipe shared pada lingkungan WSL 2.

## 4. Menjalankan Stack Monitoring dan Verifikasi dengan `verify-stack.sh`

![Langkah 4](screenshots/4-verify-stack.png)

Untuk mengatasi galat mount tersebut, dijalankan perintah `sudo mount --make-rshared /` pada terminal WSL 2, kemudian dilanjutkan dengan menjalankan kembali `docker compose up -d`. Seluruh keempat kontainer (`bab-7-node-exporter-1`, `bab-7-prometheus-1`, `bab-7-cadvisor-1`, dan `bab-7-grafana-1`) berhasil berjalan dengan status `Up` seperti terlihat pada output `docker compose ps`. Eksekusi `./scripts/verify-stack.sh` memastikan kesiapan HTTP Prometheus pada `http://127.0.0.1:9090/-/ready`, kesiapan Grafana pada `http://127.0.0.1:3000/api/health`, serta terdeteksinya sedikitnya tiga target yang berstatus `up`.

## 5. Pemeriksaan Target dan Query PromQL pada Web UI Prometheus

![Langkah 5](screenshots/5-prometheus-query.png)

Antarmuka web Prometheus diakses melalui alamat lokal `http://127.0.0.1:9090` dan dijalankan query dasar `up`. Hasil eksekusi menampilkan tiga seri target yang aktif dengan nilai `1`, yaitu `cadvisor:8080` (job `cadvisor`), `prometheus:9090` (job `prometheus`), dan `node-exporter:9100` (job `node-exporter`).

## 6. Login dan Akses Antarmuka Web Grafana

![Langkah 6a](screenshots/6a-grafana-login.png)
![Langkah 6b](screenshots/6b-grafana-home.png)

Antarmuka Grafana diakses melalui browser pada alamat `http://127.0.0.1:3000`. Setelah memasukkan akun administrator sesuai variabel `GRAFANA_ADMIN_USER` dan `GRAFANA_ADMIN_PASSWORD` yang tersimpan pada file `.env`, sistem berhasil masuk ke halaman utama Grafana (`127.0.0.1:3000/?orgId=1`) untuk memantau dashboard dan sumber data yang telah ter-provision.