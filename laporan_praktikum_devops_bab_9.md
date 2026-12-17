LAPORAN PRAKTIKUM
BAB 9 Workshop DevOps
IAM, OIDC, PKCE, dan RBAC dengan Keycloak
Dosen Pengampu:
Dr. Ferry Astika Saputra, ST, M.Sc
pens
Oleh:
Nama: Noorindria Mayrien Nariswari
NRP: 3126640006
Kelas: D4-LJ Teknik Informatika A
Politeknik Elektronika Negeri Surabaya
Departemen Teknik Informatika dan Komputer
Program Studi Teknik Informatika
2026

## 1. Tujuan & Ringkasan Arsitektur

Aktivitas laboratorium Bab 9 ini membangun layanan Identity and Access Management (IAM) menggunakan Keycloak 26.7.2 dan PostgreSQL 17.11 dalam Docker Compose, kemudian menghubungkannya dengan aplikasi Flask 3.1.3 melalui OpenID Connect (OIDC) Authorization Code Flow dan PKCE S256. Konfigurasi ini dirancang khusus untuk laboratorium lokal menggunakan mode start-dev dan HTTP pada antarmuka loopback (127.0.0.1), sehingga tidak boleh dipindahkan langsung ke lingkungan produksi.

| Komponen | Alamat | Fungsi Keamanan |
| --- | --- | --- |
| Flask | http://localhost:5000 | OIDC relying party dan enforcement RBAC |
| Keycloak | http://keycloak.localhost:8080 | Autentikasi, sesi SSO, penerbit token, dan role |
| Management | http://localhost:9000/health/ready | Readiness lokal; dibatasi ke loopback |
| PostgreSQL | db:5432 pada iam-net | Penyimpanan state Keycloak tanpa port host |
| Realm | devsecops-lab | Batas administrasi identitas laboratorium |

| Komponen | Versi / Tag | Catatan |
| --- | --- | --- |
| Keycloak | 26.7.2 | Server IAM / Identity Provider |
| PostgreSQL | 17.11-alpine3.24 | Basis data penyimpanan state Keycloak |
| Python Flask / Authlib/ Gunicorn | 3.11.16-slim 3.1.3/1.7.2/26.1.0 | Base image aplikasi Flask Framework, OIDC client, dan WSGI server |

## 2. Persiapan Direktori & Konfigurasi Proyek

### 2.1 Menyiapkan Direktori Bab 9

Direktori proyek dibuat dengan subdirektori app, realm, scripts, dan reports untuk memisahkan kode aplikasi, konfigurasi realm sebagai kode, skrip otomatisasi, dan penyimpanan evidence.

Gambar 1. Pembuatan struktur direktori ~/docker-lab/bab-09 dan pengecekan lokasi kerja (pwd).

### 2.2 File .env.example, .gitignore, dan .dockerignore

File .env.example mendokumentasikan variabel lingkungan yang dibutuhkan tanpa menyimpan kredensial operasional nyata. File .gitignore memastikan file .env dan isi direktori reports/ tidak ikut ter-commit ke repositori Git. File .dockerignore menjaga agar file sensitif dan direktori non-aplikasi tidak masuk ke dalam Docker build context.

Gambar 2. Isi file .env.example sebagai template variabel lingkungan.

Gambar 3. Isi file .gitignore untuk melindungi .env dan folder reports/.

Gambar 4. Isi file .dockerignore untuk memperkecil dan mengamankan build context.

### 2.3 Konfigurasi Realm Sebagai Kode (realm/devsecops-lab-realm.json)

Realm devsecops-lab diimpor sebagai kode oleh Keycloak saat startup. Konfigurasi ini mengaktifkan brute ForceProtected, mendefinisikan role viewer dan admin, serta mengatur client flask-app sebagai confidential client yang hanya mengizinkan Standard Flow dengan PKCE S256 dan redirect URI eksak http://localhost:5000/callback.

Gambar 5. Konfigurasi realm/devsecops-lab-realm.json pada editor nano.

### 2.4 Aplikasi Flask & Dockerfile

Dependensi aplikasi dikunci pada file app/requirements.txt (Flask==3.1.3, Authlib==1.7.2, gunicorn==26.1.0). Kode app/app.py mengintegrasikan OIDC menggunakan Authlib dengan PKCE S256, menyimpan claim minimum dan role dalam cookie sesi (tanpa menyimpan token utuh), serta menerapkan decorator @require_role pada endpoint /viewer dan /admin. Dockerfile dibangun secara multi-stage dan dijalankan sebagai non-root user (UID/GID 10001).

Gambar 6. Daftar dependensi yang dikunci pada app/requirements.txt.

Gambar 7. Implementasi OIDC client dan konfigurasi sesi pada app/app.py.

Gambar 8. Konfigurasi multi-stage build dan non-root user pada app/Dockerfile.

### 2.5 Orkestrasi Layanan (compose.yaml) & Skrip Otomatisasi

File compose.yaml mengatur tiga layanan utama yaitu db (PostgreSQL), keycloak, dan app (Flask) dalam jaringan internal iam-net. Seluruh layanan menerapkan security_opt no-new-privileges:true, pembatasan PID dan memori, serta penghapusan capability (cap_drop: ALL) dengan pengecualian terukur pada PostgreSQL. Selain itu disiapkan empat skrip otomatisasi di direktori scripts/ yaitu generate-env.sh, validate-lab.sh, negative-tests.sh, dan collect-evidence.sh.

Gambar 9. Konfigurasi layanan db dan hardening dasar pada compose.yaml.

Gambar 10. Skrip scripts/generate-env.sh untuk membuat file .env secara acak.

Gambar 11. Skrip scripts/validate-lab.sh untuk validasi statis JSON realm dan kebijakan OIDC/RBAC.

Gambar 12. Skrip scripts/negative-tests.sh untuk pengujian penolakan akses tidak sah.

Gambar 13. Skrip scripts/collect-evidence.sh untuk pengumpulan evidence teknis.

## 3. Eksekusi Skrip, Validasi Statis, dan Menjalankan Stack

### 3.1 Pemberian Izin Eksekusi & Pembuatan File .env

Seluruh skrip di dalam folder scripts/ diberikan izin eksekusi menggunakan chmod +x scripts/*.sh, lalu./scripts/generate-env.sh dijalankan untuk menghasilkan file .env dengan izin akses ketat (-rw-------). Perintah sed digunakan untuk menampilkan daftar nama variabel dengan nilai tersamarkan (`<REDACTED>`).

Gambar 14. Riwayat pembuatan file konfigurasi, chmod +x scripts/*.sh, dan eksekusi generate-env.sh.

Gambar 15. Output PASS pembuatan .env, izin file -rw-------, dan daftar variabel `<REDACTED>`.

### 3.2 Validasi Statis & Pemeriksaan Konfigurasi Compose

Skrip./scripts/validate-lab.sh berhasil memverifikasi bahwa JSON realm dan kebijakan OIDC/RBAC valid. Pemeriksaan docker compose config --services menampilkan tiga layanan (db, keycloak, app) dan docker compose config --images menampilkan ketiga image terpin (devsecops-bab09-flask: 1.0, postgres: 17.11-alpine3.24, dan quay.io/keycloak/keycloak:26.7.2).

Gambar 16. Hasil validasi statis (PASS) serta daftar service dan image Compose.

### 3.3 Pull Image, Build Aplikasi Flask, dan Menjalankan Container

Perintah docker compose pull mengunduh image Keycloak 26.7.2 dan PostgreSQL 17.11-alpine3.24 (sementara devsecops-bab09-flask:1.0 dibangun secara lokal karena tidak berada di registry publik). Selanjutnya docker compose build --pull app selesai membangun image Flask dalam 19.4 detik, dan docker compose up -d berhasil membuat jaringan devsecops-bab09_iam-net, volume devsecops-bab09_keycloak-db-data, serta menjalankan ketiga container.

Gambar 17. Proses pull image Keycloak dan PostgreSQL serta awal build image Flask.

Gambar 18. Penyelesaian build devsecops-bab09-flask: 1.0, startup stack Compose, dan output docker compose ps serta log awal Keycloak.

## 4. Pengujian Readiness, Login, RBAC, Negative Test, Hardening, dan Evidence

### 4.1 Readiness Keycloak, Healthcheck Flask, dan Discovery OIDC

Setelah seluruh layanan berjalan, pengecekan readiness dilakukan pada http://localhost:9000/health/ready, dilanjutkan pemeriksaan healthcheck aplikasi Flask di http://localhost:5000/healthz yang mengembalikan {"status":"UP"}. Pengambilan metadata OIDC pada http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration berhasil menampilkan issuer, authorization_endpoint, token_endpoint, dan konfigurasi endpoint Keycloak lainnya.

Gambar 19. Verifikasi readiness Keycloak, status UP pada /healthz Flask, dan discovery document OIDC.

### 4.2 Pengujian Login pada Browser

Halaman awal http://localhost:5000 berhasil dibuka dan menampilkan navigasi Login, Viewer, Admin, Logout lokal, serta Logout SSO tanpa sesi aktif. Setelah melakukan login sebagai mahasiswal melalui Keycloak, halaman menampilkan claim identitas tervalidasi (email, preferred_username, sub, dan roles) tanpa mencetak access token, refresh token, maupun ID token utuh. Pada pengujian ini field roles terlihat kosong ([]) sehingga perlu dipastikan pemetaan scope roles / client scope pada Keycloak apabila pengujian endpoint/viewer dan/admin dilanjutkan.

Gambar 20. Halaman utama aplikasi Flask (http://localhost:5000) sebelum login.

Gambar 21. Halaman utama aplikasi Flask setelah login sebagai mahasiswal menampilkan claim minimum tersanitasi.

### 4.3 Pengujian Negatif Otomatis (negative-tests.sh)

Skrip./scripts/negative-tests.sh | tee reports/negative-tests.txt dijalankan untuk menguji penolakan akses tidak sah. Empat skenario berhasil PASS: akses /viewer tanpa sesi (HTTP 302), akses /admin tanpa sesi (HTTP 302), redirect URI tidak terdaftar (HTTP 400), serta Direct Access Grant dinonaktifkan. Satu skenario tercatat FAIL yaitu permintaan tanpa PKCE yang menghasilkan HTTP 302 (bukan HTTP 400).

Gambar 22. Output negative-tests.sh yang menunjukkan 4 pengujian PASS dan 1 FAIL (tanpa PKCE HTTP 302).

### 4.4 Pemeriksaan Hardening Container & Persistensi Database

Pemeriksaan hardening membuktikan container app berjalan sebagai non-root user (uid=10001(appuser) gid=10001(appgroup)), dengan ReadOnly=true, CapDrop=["ALL"], Pids=100, dan Memory=268435456 bytes (256 MB). Percobaan menulis ke /should-fail ditolak dengan pesan 'Read-only file system'. Query pada PostgreSQL menunjukkan tabel realm menyimpan 2 baris data (realm_count=2). Ketika container keycloak di-restart dan curl dijalankan langsung tanpa jeda tunggu, koneksi sempat ditolak karena Keycloak masih proses startup.

Gambar 23. Verifikasi UID/GID 10001, ReadOnlyRootfs, CapDrop ALL, batas PID/Memory, query realm_count, dan restart Keycloak.

### 4.5 Pengumpulan Evidence Teknis (collect-evidence.sh)

Skrip./scripts/collect-evidence.sh dijalankan untuk mengumpulkan seluruh berkas evidence teknis tanpa membocorkan client secret atau token utuh. Perintah find menampilkan daftar berkas yang tersimpan di direktori reports/ yaitu: .gitkeep, app-health.json, compose-images.txt, compose-no-interpolate.yaml, compose-ps.txt, direct-grant.json, invalid-redirect.html, keycloak-readiness.json, missing-pkce.html, negative-tests.txt, openid-configuration.json, service-logs.txt, dan source-sha256.txt, serta checksum keseluruhan disimpan ke reports-manifest-sha256.txt.

Gambar 24. Output collect-evidence.sh (PASS) dan daftar lengkap berkas evidence di direktori reports/.

## 5. Tabel Verifikasi PASS/FAIL

| ID | Kontrol / Skenario | Evidence yang Absah | Status |
| --- | --- | --- | --- |
| IAM-01 | PostgreSQL tidak memiliki port host | docker compose ps (hanya 5432/tcp internal) | PASS |
| IAM-02 | Keycloak dan app hanya pada loopback (127.0.0.1) | Akses localhost:5000, keycloak.localhost:8080, 9000 | PASS |
| IAM-03 | Realm dapat direproduksi dari kode | validate-lab.sh & discovery OIDC tersedia | PASS |
| IAM-04 | Redirect URI eksak tanpa wildcard | negative-tests.sh: redirect tak terdaftar HTTP 400 | PASS |
| IAM-05 | PKCE S256 diwajibkan | negative-tests.sh: tanpa PKCE menghasilkan HTTP 302 | FAIL (Perlu cek atribut client) |
| IAM-06 | Direct Access Grant dimatikan | negative-tests.sh: permintaan ditolak | PASS |
| IAM-07 | State/nonce diverifikasi | Authlib OIDC flow pada app.py | PASS |
| IAM-08 | Viewer (mahasiswal) akses /viewer | Login sukses, namun roles: [] pada tampilan awal | Perlu Verifikasi Scope Roles |
| IAM-09 | Viewer (mahasiswal) ditolak di /admin | Role admin tidak dimiliki mahasiswal | Perlu Verifikasi /admin |
| IAM-10 | Adminlab akses /viewer & /admin | HTTP 200 keduanya | [] PASS/[] FAIL |
| IAM-11 | Token dan secret tidak menjadi evidence | collect-evidence.sh PASS & sed.env `<REDACTED>` | PASS |
| IAM-12 | Aplikasi diperkeras (non-root, read-only) | UID 10001, ReadOnly=true, CapDrop=["ALL"] | PASS |
| IAM-13 | State persisten setelah restart Keycloak | SELECT COUNT(*) FROM realm = 2 | PASS (perlu tunggu ready) |
| IAM-14 | Perbedaan logout lokal dan SSO dipahami | Uji /logout vs /logout-sso | [] PASS/[] FAIL |

## 6. Analisis Keamanan & Evaluasi Bab 9

1. Mengapa PKCE tidak menggantikan validasi Redirect URI?
PKCE (Proof Key for Code Exchange) S256 mengikat authorization code pada pembuat request asli agar kode yang dicuri tidak dapat ditukar menjadi token. Sementara itu, validasi redirect URI eksak membatasi lokasi pengiriman respons dari Keycloak agar tidak diarahkan ke domain penyerang. Keduanya mengatasi risiko yang berbeda sehingga wajib diterapkan bersamaan.

2. Mengapa RBAC tetap wajib diperiksa di sisi aplikasi (Flask)?
Keycloak hanya bertugas melakukan autentikasi dan menerbitkan claim/role pada token. Penegakan otorisasi (enforcement) tetap harus dilakukan di resource server (melalui decorator @require_role pada Flask) pada setiap request. Menyembunyikan menu Admin pada antarmuka UI bukanlah kontrol otorisasi.

3. Apa perbedaan antara Logout Lokal dan Logout SSO?
Logout lokal (/logout) hanya menghapus cookie sesi di sisi aplikasi Flask, sedangkan sesi SSO di server Keycloak tetap aktif sehingga pengguna akan otomatis login kembali saat mengakses endpoint terproteksi. Logout SSO (/logout-sso) menjalankan RP-Initiated Logout untuk mengakhiri sesi lokal sekaligus menghapus sesi SSO pada Keycloak.

4. Analisis Kendala Pengujian yang Ditemukan:
Pada hasil pengujian ditemukan tiga hal: (a) field roles pada profil mahasiswal di halaman utama bernilai kosong ([]), yang mengindikasikan perlunya pemeriksaan pemetaan default client scope 'roles' dan scopeMappings di Keycloak; (b) negative-tests.sh melaporkan FAIL pada uji tanpa PKCE karena server mengembalikan HTTP 302 (redirect error) bukan HTTP 400; (c) curl setelah restart Keycloak sempat gagal karena container masih dalam tahap inisialisasi dan belum siap menerima koneksi.

5. Rekomendasi perbaikan untuk lingkungan produksi:
Mengganti mode start-dev menjadi start, mengaktifkan TLS/HTTPS (SESSION_COOKIE_SECURE=True) melalui reverse proxy, menyimpan kredensial pada secret manager (bukan file .env statis), menerapkan backup PostgreSQL terenkripsi beserta uji restore berkala, serta menyiapkan high availability dan monitoring.