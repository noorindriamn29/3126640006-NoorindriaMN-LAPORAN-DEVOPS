# LAPORAN PRAKTIKUM
## BAB 3 — Workshop DevOps

**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc

**Disusun Oleh:**
* **Nama:** Noorindria Mayrien Nariswari
* **NRP:** 3126640006
* **Kelas:** D4-LJ Teknik Informatika A

**Program Studi Teknik Informatika**  
Departemen Teknik Informatika dan Komputer  
Politeknik Elektronika Negeri Surabaya  
2026

---

## Praktikum Bab 3: Docker Network, Volume, Bind Mount, tmpfs, dan Compose

### Persiapan Direktori Praktikum
```bash
mkdir -p ~/docker-lab/bab-3
cd ~/docker-lab/bab-3
```

### 1. User-defined Bridge Network

![Screenshot User-defined Bridge Network](./images/bab3-bridge-network.png)

1. **Membuat network bridge kustom dan menjalankan dua container**
   ```bash
   docker network create --driver bridge --subnet 172.20.0.0/16 lab-net
   docker run -d --name server-a --network lab-net nginx:alpine
   docker run -d --name server-b --network lab-net nginx:alpine
   ```

2. **Menguji konektivitas antar container menggunakan nama**
   ```bash
   docker exec server-a ping -c 3 server-b
   ```
   Hasil menunjukkan `0% packet loss`, membuktikan resolusi DNS internal berjalan otomatis antar container di dalam *user-defined bridge*.

3. **Menghapus container pengujian**
   ```bash
   docker rm -f server-a server-b
   ```

---

### 2. Volume Backup dan Restore

![Screenshot Volume Backup dan Restore](./images/bab3-volume-backup.png)

1. **Membuat named volume dan container penulis log**
   ```bash
   docker volume create data-vol
   docker run -d --name writer -v data-vol:/app/data alpine:3.20 sh -c "while true; do date >> /app/data/log.txt; sleep 5; done"
   sleep 15
   docker rm -f writer
   ```

2. **Memverifikasi persistensi data setelah container dihapus**
   ```bash
   docker run --rm -v data-vol:/data alpine:3.20 cat /data/log.txt
   ```

3. **Melakukan backup volume menjadi arsip `.tar.gz`**
   ```bash
   docker run --rm -v data-vol:/source:ro -v $(pwd):/backup alpine:3.20 tar czf /backup/data-vol-backup.tar.gz -C /source .
   ```

---

### 3. Compose Multi-Container (Nginx - Flask - PostgreSQL)

![Screenshot Compose Multi-Container](./images/bab3-compose-stack.png)

1. **Mempersiapkan struktur folder dan file konfigurasi**
   ```bash
   mkdir -p html app
   ```

   **File `compose.yaml`:**
   ```yaml
   services:
     web:
       image: nginx:alpine
       ports:
         - "8080:80"
       volumes:
         - ./html:/usr/share/nginx/html:ro
         - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
       networks: [frontend]
       depends_on: [app]

     app:
       build: ./app
       environment:
         DB_HOST: db
         DB_NAME: labdb
         DB_USER: labuser
         DB_PASS: labpass123
       networks: [frontend, backend]
       depends_on:
         db:
           condition: service_healthy

     db:
       image: postgres:16-alpine
       environment:
         POSTGRES_DB: labdb
         POSTGRES_USER: labuser
         POSTGRES_PASSWORD: labpass123
       volumes:
         - pg-data:/var/lib/postgresql/data
       networks: [backend]
       healthcheck:
         test: ["CMD-SHELL", "pg_isready -U labuser -d labdb"]
         interval: 5s
         timeout: 5s
         retries: 5

   volumes:
     pg-data:

   networks:
     frontend:
     backend:
   ```

   **File `app/Dockerfile`:**
   ```dockerfile
   FROM python:3.12-slim
   WORKDIR /app
   RUN pip install --no-cache-dir flask psycopg2-binary
   COPY app.py .
   EXPOSE 5000
   CMD ["python", "app.py"]
   ```

   **File `app/app.py`:**
   ```python
   from flask import Flask
   import os
   import psycopg2

   app = Flask(__name__)

   @app.route("/")
   def index():
       return "Flask App is running"

   @app.route("/health")
   def health():
       try:
           conn = psycopg2.connect(
               host=os.getenv("DB_HOST"),
               dbname=os.getenv("DB_NAME"),
               user=os.getenv("DB_USER"),
               password=os.getenv("DB_PASS")
           )
           conn.close()
           return "OK - Database connection successful", 200
       except Exception as e:
           return f"Database connection failed: {e}", 500

   app.run(host="0.0.0.0", port=5000)
   ```

   **File `nginx.conf`:**
   ```nginx
   server {
       listen 80;
       location / {
           proxy_pass http://app:5000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

2. **Menjalankan stack dan melakukan pengujian**
   ```bash
   docker compose up -d
   docker compose ps
   docker compose logs --tail 100
   curl -v http://localhost:8080
   ```

3. **Inspeksi Network, Volume, dan Container**
   ```bash
   docker network ls
   docker volume ls
   docker inspect bab-3-app-1
   docker inspect bab-3-db-1
   docker inspect bab-3-web-1
   ```

---

## Verifikasi dan Skenario Pengujian

- [x] Container di *user-defined bridge* dapat saling *resolve* menggunakan nama.
- [x] Data di *named volume* tetap ada setelah container dihapus.
- [ ] *Bind mount* menunjukkan perubahan file *host* tanpa *rebuild* image.
- [ ] `tmpfs` kehilangan data setelah container *restart*.
- [x] Compose *stack* `web-app-db` berjalan dan API `/health` menampilkan koneksi database.

---

## Evaluasi Mandiri BAB 3

### 1. Mengapa user-defined bridge lebih baik daripada default bridge untuk multi-container app?
*User-defined bridge* jauh lebih baik karena menyediakan isolasi jaringan yang lebih aman dan mendukung fitur resolusi DNS internal otomatis antar kontainer berdasarkan nama *service* atau nama container. Sebaliknya, pada *default bridge*, container tidak dapat saling menyapa dengan nama (harus menggunakan IP yang rentan berubah saat *restart*) dan seluruh container yang terhubung berada pada satu zona datar tanpa segmentasi, sehingga meningkatkan risiko keamanan dan menyulitkan manajemen aplikasi *multi-container*.

### 2. Apa risiko bind mount terhadap keamanan host?
Risiko utama *bind mount* adalah terbukanya akses langsung container ke *filesystem host* dengan izin tulis (*write access*) secara *default*, yang memungkinkan proses di dalam container mengubah, merusak, atau menghapus berkas penting milik *host*. Apabila container terkompromi atau dijalankan sebagai akun berhak akses tinggi (`root`), penyerang dapat memanipulasi direktori *host* yang di-*mount* untuk menembus isolasi sistem (*container escape*) dan mengeksploitasi *host OS*.

### 3. Apa perbedaan `docker compose down` dan `docker compose down -v`?
Perintah `docker compose down` hanya menghentikan dan menghapus container, *network*, serta *secret/config* yang dibuat oleh proyek Compose tanpa menyentuh data persisten. Sedangkan perintah `docker compose down -v` melakukan pembersihan penuh yang bersifat destruktif dengan cara menghapus container, *network*, sekaligus seluruh *named volume* yang terdaftar pada file Compose, sehingga menyebabkan seluruh data persisten (seperti basis data) hilang secara permanen.

### 4. Kapan `depends_on` dengan `healthcheck` lebih tepat daripada `depends_on` biasa?
`depends_on` dengan `healthcheck` (`condition: service_healthy`) lebih tepat digunakan ketika *service* turunan (seperti aplikasi *backend*) membutuhkan *dependency* (seperti PostgreSQL) dalam kondisi benar-benar siap melayani permintaan (*ready to accept connections*), bukan sekadar prosesnya sudah hidup. `depends_on` biasanya hanya menjamin urutan pembuatan/penjalanan container, sehingga aplikasi riskan *crash* akibat mencoba terhubung ke database yang masih dalam proses inisialisasi atau pemulihan (*recovery*).

### 5. Bagaimana strategi backup volume untuk database produksi?
Strategi *backup volume* produksi harus mengutamakan konsistensi data aplikasi dengan cara menjalankan perintah *database-native dump* (seperti `pg_dump`) atau mengambil *snapshot/tarball* dari volume saat container database dihentikan sementara (*graceful pause*). Berkas *backup* tersebut kemudian harus dikompresi, dienkripsi, disimpan di lokasi eksternal/terpisah dari *host*, serta dilengkapi dengan manajemen retensi, *monitoring* kapasitas, dan pengujian prosedur pemulihan (*test restore*) secara berkala.

---

## Analisis Wajib

### 1. Jelaskan satu masalah yang muncul dan cara Anda mendiagnosisnya.
Masalah yang sering terjadi adalah kegagalan *pipeline* CI/CD akibat *scanner* mendeteksi kerentanan baru (CVE) pada paket pihak ketiga saat proses pemindaian *dependency*. Cara mendiagnosisnya dimulai dari memeriksa *build log* untuk mengidentifikasi lokasi celah, memverifikasi apakah dampaknya memengaruhi fungsi utama aplikasi, serta memastikan bahwa indikasi tersebut bukan *false positive*.

### 2. Jelaskan risiko keamanan atau operasional yang relevan pada bab ini.
Risiko keamanannya adalah potensi masuknya celah *Critical* atau *High* ke lingkungan produksi jika tim mengabaikan peringatan *scanner* demi mengejar tenggat waktu rilis. Sedangkan risiko operasionalnya adalah macetnya alur rilis akibat *hard gate* yang terlalu ketat, sehingga perbaikan *bug* mendesak atau pembaruan fitur terhambat.

### 3. Berikan rekomendasi perbaikan bila lab ini akan dibawa ke production-like environment.
Rekomendasi utamanya adalah mengunci seluruh versi paket menggunakan *lockfile* atau *image digest*, menyalurkan *dependency* melalui repositori internal yang terisolasi, serta menerapkan kebijakan pemblokiran bertahap (*soft gate*) agar rilis hanya tertahan oleh celah berisiko tinggi yang sudah memiliki jalur perbaikan (*patch*).