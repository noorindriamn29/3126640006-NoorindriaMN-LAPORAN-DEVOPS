# LAPORAN PRAKTIKUM
## BAB 1 — Workshop DevOps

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

## Praktikum 1 - Menetapkan Baseline Laboratorium

![Screenshot Praktikum 1 Baseline Laboratorium](./images/praktikum1-baseline.png)

### Persiapan Awal Environment
Sebelum memulai praktikum, dilakukan beberapa tahapan persiapan *environment* dengan alur:  
`Update` → `Install tools` → `Atur akses Docker` → `Aktifkan akses`

1. **Update daftar package**
   ```bash
   sudo apt update
   ```
   Sebelum menginstal *tools*, dilakukan `apt update` supaya Ubuntu menggunakan informasi *package* yang terbaru.

2. **Install tools yang dibutuhkan**
   ```bash
   sudo apt install docker.io git openssl curl docker-compose-v2
   ```
   Command ini digunakan untuk menginstal semua *tools* yang akan dipakai selama praktikum.

3. **Memberikan akses Docker ke user**
   ```bash
   sudo usermod -aG docker $USER
   ```
   Digunakan supaya *user* yang sedang digunakan bisa menjalankan Docker tanpa harus selalu menulis `sudo`.

4. **Menerapkan perubahan group**
   ```bash
   newgrp docker
   ```
   Setelah *user* dimasukkan ke *group* Docker, perubahan tersebut perlu diterapkan ke *session* terminal yang sedang digunakan agar akses *group* Docker langsung aktif tanpa harus *logout* dan *login* kembali.

---

### Langkah Kerja & Analisis Baseline

1. **Membuat direktori laboratorium**
   ```bash
   mkdir -p ~/devsecops-lab/{app,policy,reports,sbom,keys}
   ```
   Command ini digunakan untuk membuat folder utama `devsecops-lab` beserta beberapa sub-folder di dalamnya.

2. **Masuk ke direktori laboratorium**
   ```bash
   cd ~/devsecops-lab
   ```
   Command `cd` (*change directory*) digunakan untuk berpindah folder, sehingga posisi terminal berada di dalam direktori `devsecops-lab` untuk menjalankan perintah-perintah berikutnya.

3. **Mengecek versi Docker**
   ```bash
   docker version
   ```
   Command ini digunakan untuk melihat versi Docker yang terpasang sekaligus mengecek apakah Docker *client* dan *server/engine* dapat berkomunikasi. Berdasarkan hasil *screenshot*, Docker berhasil diakses dan Docker Engine berjalan dengan baik.

4. **Mengecek Docker Compose**
   ```bash
   docker compose version
   ```
   Command ini digunakan untuk mengecek ketersediaan Docker Compose serta memastikan versi yang terpasang dapat dijalankan.

5. **Mengecek versi Git**
   ```bash
   git --version
   ```
   Command ini digunakan untuk mengecek versi Git yang terpasang pada sistem.

6. **Mengecek versi OpenSSL**
   ```bash
   openssl version
   ```
   Command ini digunakan untuk melihat versi OpenSSL yang tersedia di sistem.

7. **Mengecek versi dan kemampuan Curl**
   ```bash
   curl --version
   ```
   `curl` digunakan untuk melakukan komunikasi atau *request* melalui berbagai protokol jaringan (misalnya HTTP atau HTTPS), sehingga dapat dipakai untuk pengujian *endpoint* atau API.

8. **Mengecek Security Options Docker**
   ```bash
   docker info --format '{{json .SecurityOptions}}'
   ```
   Command `docker info` digunakan untuk melihat informasi konfigurasi Docker Engine. Hasilnya menunjukkan adanya **AppArmor**, **Seccomp** dengan *builtin profile*, dan **cgroup namespace**. 
   
   Hal ini menandakan bahwa Docker pada *environment* praktikum sudah memiliki beberapa mekanisme isolasi dan pembatasan keamanan bawaan. Namun, hasil ini **tidak berarti** *container* sudah sepenuhnya aman atau *hardened*, karena perintah tersebut hanya menampilkan mekanisme keamanan yang tersedia pada level Docker *host*.

---

## Evaluasi dan Latihan Mandiri BAB 1

### 1. Mengapa DevSecOps tidak sekadar penambahan scanner?
DevSecOps bukan sekadar menempelkan alat *scanner* di saluran otomatisasi (*pipeline*), melainkan perubahan budaya kerja dan proses bersama agar keamanan diterapkan sejak tahap desain hingga aplikasi berjalan. Tanpa mengubah cara kerja tim, *scanner* hanya akan memindai kode secara buta, memicu ratusan tumpukan laporan tanpa pemilik yang jelas, dan berakhir menjadi penghambat kerja (*bottleneck*) atau malah diabaikan oleh tim pengembang.

### 2. Evidence yang membedakan klaim vs kontrol terverifikasi
Klaim keamanan hanya berupa pengakuan yang belum terbukti, sedangkan kontrol terverifikasi dibuktikan oleh *evidence* (bukti digital) bernilai teknis yang dapat dibaca mesin (*machine-readable*) dan dilacak asal-usulnya, seperti:
* Berkas laporan **SARIF**
* Daftar komponen **SBOM** (*Software Bill of Materials*)
* Stempel digital (**signature / digest**)
* Catatan riwayat pembuatan aplikasi (**provenance**)

Bukti berbasis data terstruktur ini jauh lebih kuat dan tidak dapat dimanipulasi seperti sekadar tangkapan layar (*screenshot*) biasa.

### 3. Pengaruh shared responsibility terhadap ownership risiko dan temuan
Prinsip tanggung jawab bersama (*shared responsibility*) membagi tugas keamanan secara adil sesuai porsinya masing-masing tanpa tumpang tindih:
* **Pengembang (Developer):** Bertugas memperbaiki celah keamanan pada kode.
* **Tim Keamanan (Security Team):** Membuat aturan, standar, dan panduan keamanan.
* **Pemilik Produk (Product Owner):** Memegang kendali atas toleransi risiko serta izin pengecualian (*waiver*).

Pembagian peran yang transparan ini memastikan setiap masalah keamanan langsung memiliki penanggung jawab yang jelas tanpa perlu saling melempar tanggung jawab.