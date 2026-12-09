# LAPORAN PRAKTIKUM
## BAB 2 — Workshop DevOps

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

## Praktikum Bab 2: Konsep Container dan Instalasi Docker

### Persiapan Direktori Praktikum
```bash
mkdir -p ~/docker-lab/bab-2
cd ~/docker-lab/bab-2
```

### 1. Instalasi Docker Engine Ubuntu

![Screenshot Instalasi Docker Engine](./images/bab2-instalasi-docker.png)

1. **Update package dan install dependensi repositori**
   ```bash
   sudo apt update
   sudo apt install -y ca-certificates curl gnupg lsb-release
   ```

2. **Menambahkan GPG Key resmi Docker**
   ```bash
   sudo install -m 0755 -d /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   sudo chmod a+r /etc/apt/keyrings/docker.gpg
   ```

3. **Menambahkan repositori Docker ke APT sources**
   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt update
   ```

4. **Menginstal Docker Engine, CLI, Containerd, dan Plugin**
   ```bash
   sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```
   *(Catatan: Terdapat konflik paket `docker-compose-plugin` dengan `docker-compose-v2` yang sebelumnya sudah terpasang).*

5. **Konfigurasi akses user non-root & menjalankan Docker Daemon**
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   docker version
   ```
   Saat pertama kali dijalankan, Docker daemon belum aktif (`Cannot connect to the Docker daemon`), sehingga layanan dijalankan secara manual dan diuji dengan `hello-world`:
   ```bash
   sudo systemctl start docker
   docker run hello-world
   ```

---

### 2. Container Nginx dan Ubuntu Interaktif

![Screenshot Container Nginx dan Ubuntu](./images/bab2-nginx-ubuntu.png)

1. **Menarik image dan menjalankan container Nginx di background**
   ```bash
   docker pull nginx:1.26
   docker run -d --name web-public -p 8080:80 nginx:1.26
   ```

2. **Mengecek status, log, dan akses HTTP container**
   ```bash
   docker ps
   docker logs --tail 20 web-public
   curl http://localhost:8080
   ```

3. **Menjalankan container Ubuntu secara interaktif**
   ```bash
   docker run -it --name ubuntu-test ubuntu:22.04 /bin/bash
   # Di dalam container:
   cat /etc/os-release
   exit
   ```

4. **Membersihkan container percobaan**
   ```bash
   docker rm -f web-public ubuntu-test
   ```

---

### 3. Dockerfile Custom Web Statis

![Screenshot Build dan Run Custom Web](./images/bab2-custom-web.png)

1. **Membuat direktori, file `index.html`, dan `Dockerfile`**
   ```bash
   mkdir -p ~/docker-lab/custom-web && cd ~/docker-lab/custom-web
   ```

   **File `index.html`:**
   ```html
   <h1>Docker Lab PENS</h1>
   <p>Container berhasil berjalan.</p>
   ```

   **File `Dockerfile`:**
   ```dockerfile
   FROM nginx:1.26-alpine
   LABEL maintainer="admin@pens.ac.id"
   COPY index.html /usr/share/nginx/html/index.html
   EXPOSE 80
   CMD ["nginx", "-g", "daemon off;"]
   ```

2. **Membangun (Build) image dan menjalankan container**
   ```bash
   docker build -t pens-web:1.0 .
   docker run -d --name pens-app -p 9090:80 pens-web:1.0
   curl http://localhost:9090
   ```

---

## Verifikasi dan Skenario Pengujian

- [x] Docker Engine aktif dan `docker version` menampilkan Client serta Server.
- [x] User non-root dapat menjalankan `docker ps` tanpa `sudo`.
- [x] Container Nginx dapat diakses dari browser/curl melalui port host.
- [x] Image `pens-web:1.0` berhasil dibangun dan dijalankan.
- [x] Mahasiswa dapat menjelaskan perbedaan `EXPOSE` dan `-p`.

---

## Evaluasi Mandiri BAB 2

### 1. Mengapa penggunaan tag `latest` tidak dianjurkan untuk deployment yang harus reproducible?
Penggunaan tag `latest` tidak dianjurkan karena bersifat dinamis dan dapat berpindah menunjuk ke versi image yang berbeda setiap kali ada pembaruan, sehingga merusak sifat reproduksibilitas *build*. Untuk menjaga *deployment* tetap konsisten dan terverifikasi, organisasi harus memilih *base image* dengan tag spesifik atau melakukan *pinning* berdasarkan *digest* kriptografis (*content-addressable*) agar versi image yang ditarik selalu sama dan tidak berubah secara tidak sadar.

### 2. Jelaskan peran `containerd` dan `runc` dalam arsitektur Docker.
Dalam arsitektur *runtime* modern Docker, Docker Daemon mendelegasikan pengelolaan *lifecycle* penuh container (seperti *pull* image, pengelolaan *storage*, dan jaringan) kepada `containerd` sebagai *high-level container runtime*. Sementara itu, `runc` bertindak sebagai *low-level runtime* berbasis spesifikasi OCI (*OCI Runtime Specification*) yang bertugas mengeksekusi dan membuat proses container secara langsung di tingkat OS dengan mengonfigurasi *namespace* dan *cgroup*.

### 3. Apa konsekuensi keamanan dari memasukkan user ke group `docker`?
Memasukkan akun pengguna ke dalam group `docker` memberikan kemampuan yang pada praktiknya setara dengan akses `root` penuh pada sistem *host*. Hal ini disebabkan pengguna dapat membuat container dengan opsi `--privileged` atau melakukan *bind mount* langsung ke *filesystem host* (seperti menyambungkan *socket* Docker atau `/root`), sehingga berpotensi melewati batasan isolasi dan menciptakan celah privilese (*privilege escalation*).

### 4. Bandingkan layer image `nginx:1.26-alpine` dan image custom yang Anda buat.
Image `nginx:1.26-alpine` bertindak sebagai *base image* *read-only* yang memuat sistem operasi minimal Alpine Linux serta pustaka dan biner Nginx. Sedangkan image *custom* yang dibuat menambah satu *layer* baru di atas *base image* tersebut melalui instruksi `COPY`, yang hanya menyimpan perbedaan (*delta*) berkas `index.html` buatan sendiri tanpa menduplikasi *layer* OS di bawahnya berkat mekanisme *copy-on-write*.

### 5. Kapan sebaiknya memilih VM daripada container?
Virtual Machine (VM) sebaiknya dipilih apabila sistem membutuhkan tingkat isolasi keamanan yang lebih kuat berbasis *hypervisor*, perlu menjalankan sistem operasi (*guest OS*) atau kernel yang berbeda dari *host*, atau untuk menangani *workload legacy* dan kepatuhan ketat yang mensyaratkan batas infrastruktur secara fisik/perangkat keras. Sebaliknya, container lebih cocok untuk *microservices*, *scaling* cepat, dan lingkungan CI/CD karena berbagi kernel *host*.

---

## Analisis Wajib

### 1. Jelaskan satu masalah yang muncul dan cara Anda mendiagnosisnya.
Kendala yang paling sering terjadi adalah *pipeline* CI/CD mendadak gagal pada tahap *security scan* akibat adanya pendeteksian celah keamanan baru (CVE) pada *dependency* pihak ketiga. Cara mendiagnosisnya dilakukan dengan mengecek rincian *build log* untuk melihat pesan *error* dan *exit code*, mengisolasi paket mana yang memicu peringatan, lalu memverifikasinya kembali secara lokal guna memastikan temuan tersebut nyata dan bukan sekadar *false positive*.

### 2. Jelaskan risiko keamanan atau operasional yang relevan pada bab ini.
Dari sisi keamanan, meloloskan temuan *scanner* atau memberikan persetujuan pengecualian (*waiver*) secara asal-asalan berisiko tinggi membiarkan celah berbahaya masuk ke lingkungan produksi hingga membuka jalan bagi peretasan atau kebocoran data. Sementara dari sisi operasional, penerapan aturan pemblokiran (*hard gate*) yang terlalu agresif tanpa toleransi justru bisa melumpuhkan alur rilis aplikasi, membuat tim pengembang tidak dapat meluncurkan fitur baru maupun perbaikan *bug* darurat tepat waktu.

### 3. Berikan rekomendasi perbaikan bila lab ini akan dibawa ke production-like environment.
Agar siap dipakai di skala produksi, sistem perlu mengunci versi *dependency* menggunakan *lockfile* atau *image digest*, memanfaatkan repositori privat (*mirroring*) yang sudah disaring agar tidak langsung mengambil berkas dari internet publik, serta menerapkan kebijakan pemblokiran bertahap (*policy gate*) yang hanya menahan rilis pada celah *Critical* ber-SLA jelas agar operasional tim tetap berjalan lancar.