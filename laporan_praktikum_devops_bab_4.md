# LAPORAN PRAKTIKUM KELOMPOK 6
## Workshop DevOps — Bab 4

**Oleh:**

| Nama | NRP |
| :--- | :--- |
| Noorindria Mayrien Nariswari | 3126640006 |
| Divana Syifa | 3126640017 |
| Selma Humayra Majah | 3126640019 |
| Syafa Milati Azka | 3126640033 |

**Kelas:** StrLJ Teknik Informatika A  
**Program Studi Teknik Informatika**  
Departemen Teknik Informatika dan Komputer  
Politeknik Elektronika Negeri Surabaya  
2026

---

## Bab 4 — Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS

### 1. Membuat Direktori
```bash
mkdir -p ~/docker-lab/bab-4/{apache/sites,nginx/conf,certs,logs/nginx,app}
cd ~/docker-lab/bab-4
ls
```
**Analisis:**  
Pembuatan direktori tersebut bertujuan untuk memisahkan file konfigurasi, *volume bind mount*, dan laporan agar lebih rapi serta tidak tercampur dengan praktikum di bab lainnya. Di dalam direktori utamanya, terdapat folder spesifik seperti `apache/sites` untuk menyimpan file web statis dan `nginx/conf` sebagai tempat pengaturan konfigurasi *reverse proxy*. Folder `certs` dibuat untuk menyimpan sertifikat TLS, serta `logs/nginx` agar catatan aktivitas dan *error* server bisa dibaca langsung dari komputer *host*. Terakhir, folder `app` disiapkan untuk menaruh kode sumber aplikasi *backend*, di mana pengelompokan semua folder ini akan sangat memudahkan proses pembersihan sistem setelah praktikum selesai.

---

### 2. Sertifikat TLS Laboratorium
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/lab.key \
  -out certs/lab.crt \
  -subj "/CN=localhost/O=DevSecOps Docker Lab" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

chmod 600 certs/lab.key
chmod 644 certs/lab.crt
```
**Analisis:**  
Perintah tersebut dieksekusi untuk membuat sertifikat TLS *self-signed* menggunakan OpenSSL guna keperluan simulasi koneksi HTTPS di lingkungan praktikum. Proses ini menghasilkan kunci privat (`lab.key`) dan sertifikat publik (`lab.crt`) yang berlaku selama satu tahun, lalu menyimpannya ke dalam direktori `certs`. Setelah berkas terbentuk, perintah `chmod` digunakan untuk membatasi hak akses secara ketat, terutama pada kunci privat agar tidak dibaca oleh pengguna yang tidak berhak. Sertifikat buatan sendiri ini selanjutnya akan dipasang pada layanan *reverse proxy* Nginx untuk menangani proses terminasi enkripsi TLS sebelum meneruskan koneksi ke *backend*.

---

### 3. File `compose.yaml`
![Screenshot compose.yaml](./images/bab4-compose-yaml.png)

```yaml
services:
  proxy:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
      - "127.0.0.1:8443:443"
    volumes:
      - ./nginx/conf:/etc/nginx/conf.d:ro
      - ./certs:/etc/nginx/certs:ro
      - ./logs/nginx:/var/log/nginx
    networks:
      - web-net
    depends_on:
      apache-web:
        condition: service_started
      flask-app:
        condition: service_healthy

  apache-web:
    image: httpd:2.4-alpine
    volumes:
      - ./apache/sites:/usr/local/apache2/htdocs:ro
    networks:
      - web-net

  flask-app:
    build:
      context: ./app
      dockerfile: Dockerfile
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health')"]
      timeout: 3s
      interval: 5s
      retries: 5
      start_period: 5s
    networks:
      - web-net

networks:
  web-net:
    driver: bridge
```
**Analisis:**  
Berkas `compose.yaml` mendefinisikan arsitektur *web stack* dengan Nginx sebagai *reverse proxy*. Konfigurasi ini mengatur agar container Nginx mempublikasikan port `8080` dan `8443` secara spesifik ke *localhost* (`127.0.0.1`), memasang direktori konfigurasi dan sertifikat secara *read-only*, serta menetapkan urutan *startup* (melalui `depends_on`) agar layanan Nginx baru dimulai setelah layanan `apache-web` berjalan dan `flask-app` dalam kondisi sehat (*healthy*).

---

### 4. File `nginx/conf/default.conf`
![Screenshot nginx/conf/default.conf](./images/bab4-nginx-conf.png)

```nginx
upstream apache_backend {
    server apache-web:80;
}

upstream flask_backend {
    server flask-app:5000;
}

server {
    listen 80;
    server_name localhost;
    return 301 https://$host:8443$request_uri;
}

server {
    listen 443 ssl;
    server_name localhost;

    ssl_certificate     /etc/nginx/certs/lab.crt;
    ssl_certificate_key /etc/nginx/certs/lab.key;

    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options DENY;
    add_header Referrer-Policy no-referrer;

    location / {
        proxy_pass http://apache_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/ {
        proxy_pass http://flask_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
**Analisis:**  
Konfigurasi `nginx/conf/default.conf` mengatur Nginx untuk berperan sebagai *reverse proxy* dan menangani terminasi TLS. Pada bagian awal, terdapat dua blok `upstream` untuk menghubungkan Nginx dengan layanan *backend*, yaitu `apache-web` pada port `80` dan `flask-app` pada port `5000`. Selanjutnya, blok `server` pertama menerima lalu lintas HTTP tak terenkripsi di port `80` dan secara otomatis mengalihkannya (*redirect 301*) ke koneksi HTTPS yang aman pada port `8443`. Blok `server` kedua mendengarkan lalu lintas pada port `443` dan memuat sertifikat publik (`lab.crt`) beserta kunci privat (`lab.key`) untuk mengenkripsi koneksi jaringan.

---

### 5. File `apache/sites/index.html`
![Screenshot apache/sites/index.html](./images/bab4-apache-index.png)

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>DevSecOps Bab 4</title>
</head>
<body>
    <h1>Apache di Belakang Nginx</h1>
    <p>Halaman Bab 4 berhasil dilayani melalui reverse proxy.</p>
    <p><a href="/api/">Uji Flask API</a></p>
</body>
</html>
```
**Analisis:**  
Berkas HTML sederhana ini disajikan oleh *web server* Apache yang berada di belakang Nginx sebagai *reverse proxy*. Di dalamnya memuat elemen judul dasar, pesan keberhasilan, serta sebuah tautan hiperteks yang mengarah ke *endpoint* `/api/` untuk menguji *backend* aplikasi Flask.

---

### 6. File `app/requirements.txt`
![Screenshot app/requirements.txt](./images/bab4-requirements.png)

```text
Flask==3.1.2
gunicorn==23.0.0
```
**Analisis:**  
Berkas ini mendefinisikan daftar pustaka (dependensi) Python yang dibutuhkan untuk menjalankan layanan *backend* aplikasi dengan versi spesifik secara ketat, yaitu *framework* `Flask` versi `3.1.2` dan *server* web WSGI `gunicorn` versi `23.0.0`.

---

### 7. File `app/app.py`
![Screenshot app/app.py](./images/bab4-app-py.png)

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.get("/")
def index():
    return jsonify(
        status="ok",
        service="flask-app",
        message="API Bab 4 berhasil diakses melalui Nginx",
        forwarded_proto=request.headers.get("X-Forwarded-Proto"),
    )

@app.get("/health")
def health():
    return jsonify(status="healthy"), 200
```
**Analisis:**  
Skrip ini mendefinisikan rute utama (`/`) untuk memvalidasi keberhasilan akses melalui *reverse proxy* dengan merender nilai *header* jaringan `X-Forwarded-Proto`, serta menyediakan rute `/health` yang berfungsi sebagai titik pengecekan kesehatan (*health check*) agar Docker Compose mengetahui bahwa layanan sudah siap.

---

### 8. File `app/Dockerfile`
![Screenshot app/Dockerfile](./images/bab4-dockerfile.png)

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd --system --uid 10001 --no-create-home appuser
USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```
**Analisis:**  
Instruksi `Dockerfile` ini membangun *image* layanan Flask berbasis `python:3.12-slim` dengan menyalin kode aplikasi dan menginstal dependensinya. Selain itu, konfigurasi ini menerapkan praktik keamanan yang baik dengan membuat dan menggunakan akun *non-root* (`appuser`) untuk menjalankan aplikasi melalui server Gunicorn pada port `5000`.

---

### 9. Validasi Struktur dan Konfigurasi
```bash
cd ~/docker-lab/bab-4
find . -maxdepth 3 -type f | sort
docker compose config
docker compose config --services
```
**Analisis:**  
Ketiga *service* (`flask-app`, `apache-web`, dan `proxy`) muncul dan konfigurasi YAML valid tanpa galat.

---

### 10. Build dan Menjalankan Stack
![Screenshot Build dan Run Stack](./images/bab4-compose-up.png)

```bash
docker compose up -d --build
docker compose ps
docker compose logs --tail 100
```
**Analisis:**  
Eksekusi perintah `docker compose up -d --build` berhasil membangun *image* dan menjalankan seluruh layanan, terlihat dari status container `apache-web`, `flask-app` (dalam kondisi *healthy*), serta `proxy` yang aktif beroperasi dengan pemetaan portnya masing-masing.

---

### 11. Pengujian Cepat (HTTP Redirect, HTTPS, API, dan TLS)

![Screenshot Pengujian Curl dan OpenSSL](./images/bab4-curl-openssl.png)

1. **HTTP harus redirect ke HTTPS:**
   ```bash
   curl -I http://localhost:8080/
   ```
   Mengembalikan status `HTTP/1.1 301 Moved Permanently` dengan target `Location: https://localhost:8443/`.

2. **Halaman Apache melalui Nginx:**
   ```bash
   curl -k -i https://localhost:8443/
   ```
   Mengembalikan status `HTTP/1.1 200 OK` beserta halaman HTML dari *backend* Apache.

3. **Flask API & Health Endpoint melalui Nginx:**
   ```bash
   curl -k https://localhost:8443/api/
   curl -k -i https://localhost:8443/api/health
   ```
   Mengembalikan respons JSON `{"forwarded_proto": "https", "message": "API Bab 4 berhasil diakses melalui Nginx", "service": "flask-app", "status": "ok"}` dan `{"status": "healthy"}`.

4. **Informasi TLS:**
   ```bash
   openssl s_client -connect localhost:8443 -servername localhost -brief </dev/null
   ```
   Koneksi berhasil dibangun (`CONNECTION ESTABLISHED`) menggunakan protokol modern `TLSv1.3` dengan *ciphersuite* `TLS_AES_256_GCM_SHA384`.

---

### 12. Pemeriksaan Isolasi Jaringan
```bash
docker compose ps
docker network inspect bab-4_web-net
docker compose exec proxy wget -qO- http://apache-web/
docker compose exec proxy wget -qO- http://flask-app:5000/health
```
**Analisis:**  
Perintah `docker network inspect bab-4_web-net` membuktikan bahwa container `proxy`, `apache-web`, dan `flask-app` tergabung dalam satu jejaring privat yang sama (`172.18.0.0/16`). Container Nginx (`proxy`) dapat berkomunikasi langsung dengan layanan *backend* menggunakan nama *host* (resolusi DNS internal Docker), sementara *backend service* terisolasi dari akses langsung *host*.

---

### 13. Pemeriksaan Log
```bash
docker compose logs proxy
docker compose logs apache-web
docker compose logs flask-app
tail -n 20 logs/nginx/access.log
tail -n 20 logs/nginx/error.log
```
**Analisis:**  
Rangkaian log membuktikan bahwa seluruh komponen *web stack* beroperasi normal dan saling terintegrasi. Inspeksi pada `access.log` dan `error.log` yang tersimpan di mesin *host* memperlihatkan detail interaksi klien secara langsung tanpa adanya kegagalan sistem yang fatal.

---

### 14. Hasil di Web Browser
![Screenshot Halaman Web Apache di Browser](./images/bab4-browser-apache.png)
![Screenshot Endpoint API di Browser](./images/bab4-browser-api.png)

**Analisis:**  
Saat diakses melalui *browser* pada `https://10.252.108.111:8443`, halaman statis HTML "Apache di Belakang Nginx" dan tautan "Uji Flask API" dirender dengan baik. Saat mengakses `/api/`, *browser* menampilkan respons JSON dari layanan `flask-app` dengan `"forwarded_proto": "https"`.

---

## Checklist PASS

- [x] **`docker compose config` tidak menghasilkan galat:** Sintaks dan struktur konfigurasi valid.
- [x] **`flask-app` berstatus `healthy`:** Ketiga container berjalan dan `flask-app` siap menerima *request*.
- [x] **HTTP port `8080` menghasilkan redirect `301`:** Pengalihan otomatis dari HTTP ke HTTPS berfungsi.
- [x] **HTTPS port `8443` menampilkan halaman Apache:** Mengembalikan `HTTP/1.1 200 OK` dan konten HTML Apache.
- [x] **`/api/` menghasilkan JSON Flask:** *Reverse proxy* berhasil meneruskan permintaan ke `flask-app`.
- [x] **TLS 1.2 atau TLS 1.3 berhasil dinegosiasikan:** Diverifikasi melalui `openssl s_client`.
- [x] **Apache dan Flask tidak memiliki *published port*:** Port hanya terekspos di jaringan internal Docker.
- [x] **Request tercatat pada *access log* Nginx:** Tercatat rapi di `logs/nginx/access.log`.

---

## Evaluasi dan Latihan Mandiri

### 1. Mengapa reverse proxy tidak seharusnya menjalankan semua logic aplikasi?
*Reverse proxy* tidak boleh menjalankan seluruh *logic* aplikasi karena tugas utamanya adalah mengelola lalu lintas jaringan seperti *routing*, *load balancing*, dan *caching*; jika dipaksa memproses *query database* atau transaksi yang berat, CPU dan RAM *proxy* akan terkuras sehingga menciptakan *bottleneck* bagi seluruh sistem serta merusak prinsip pemisahan tugas (*separation of concerns*).

### 2. Apa perbedaan TLS termination dan end-to-end TLS?
Perbedaan utamanya terletak pada titik dekripsi data, di mana pada *TLS termination* proses dekripsi HTTPS dilakukan di *reverse proxy* dan komunikasi ke *backend* diteruskan sebagai HTTP biasa tanpa enkripsi, sedangkan pada *end-to-end TLS* data tetap terenkripsi penuh dari *browser client* melewati *proxy* hingga baru didekripsi di dalam *backend server* demi keamanan *zero trust*.

### 3. Bagaimana cara mengisolasi backend agar tidak langsung diakses dari host?
Cara mengisolasi *backend* agar tidak bisa diakses langsung dari *host* adalah dengan memasukkannya ke dalam *private custom network* (misalnya Docker *network* terpisah) dan tidak memublikasikan portnya ke IP *host* (menghapus bagian `ports` pada `docker-compose` dan hanya mengandalkan komunikasi antar-kontainer), atau membatasi port *backend* menggunakan *firewall* agar hanya menerima akses dari IP milik *reverse proxy*.

### 4. Apa konsekuensi menyimpan private key TLS di bind mount?
Menyimpan *private key* TLS melalui *bind mount* sangat berisiko karena jika kontainer berhasil diretas, penyerang bisa memanfaatkan jalur *bind mount* untuk mengakses *filesystem host*, belum lagi masalah izin akses (*permission*) yang sering dikonfigurasi terlalu bebas (`chmod 777`) sehingga *private key* tersebut makin rentan tercuri atau terekspos secara tidak sengaja.

### 5. Bandingkan log Nginx dan log Apache dari sisi format dan kegunaan debugging.
Dari sisi format dan *debugging*, log Nginx cenderung lebih ringkas, konsisten, dan sangat efektif untuk mendiagnosis masalah performa jaringan serta *latency upstream*, sementara log Apache jauh lebih *verbose* dan menyertakan rincian modul internal sehingga sangat berguna untuk melacak *crash* pada level fungsi atau *script handler* aplikasi.