# LAPORAN PRAKTIKUM KELOMPOK 6

## Workshop DevOps — Bab 5

**Oleh:**

| Nama | NRP |
| :--- | :--- |
| Noorindria Mayrien Nariswari | 3126640006 |
| Divana Syifa | 3126640017 |
| Selma Humayra Majah | 3126640019 |
| Syafa Milati Azka | 3126640033 |

**Kelas:** StrLJ Teknik Informatika A\
**Program Studi Teknik Informatika**\
Departemen Teknik Informatika dan Komputer\
Politeknik Elektronika Negeri Surabaya\
2026

## Bab 5 — PostgreSQL, pgAdmin, Volume, Backup, dan Restore

### 1. Menyiapkan Direktori Bab 5

```
mkdir -p ~/docker-lab/bab-5/{init,backup,pgadmin,scripts}
cd ~/docker-lab/bab-5

```

Proses awal untuk membuat struktur folder laboratorium (`init`, `backup`, `pgadmin`, `scripts`) menggunakan perintah `mkdir -p`. Langkah ini memastikan seluruh komponen proyek tersusun rapi dalam satu direktori induk (`bab-5`) sebelum file konfigurasi dan *script* mulai dibuat.

### 2. File `.env.example`

```
POSTGRES_DB=labdb
POSTGRES_USER=labuser
POSTGRES_PASSWORD=labpass123
PGADMIN_DEFAULT_EMAIL=admin@example.com
PGADMIN_DEFAULT_PASSWORD=adminpass123

```

```
cp .env.example .env
chmod 600 .env

```

Template variabel lingkungan yang berisi *credential* sintetis untuk *database* dan pgAdmin (seperti nama *user*, *password*, dan *database*). File ini disalin menjadi `.env` aktif dengan *permission* ketat (`chmod 600`) agar Compose dapat membaca nilainya tanpa membocorkan rahasia ke dalam repositori Git.

### 3. File `.gitignore`

```
.env
backup/*.dump
backup/*.sha256
backup/*.log

```

File konfigurasi Git yang berfungsi mencegah file kredensial sensitif seperti `.env` serta file hasil *backup* (`.dump`, `.sha256`, dan `.log`) agar tidak terekam atau terunggah secara tidak sengaja ke repositori. Dengan mengisolasi file-file tersebut, risiko kebocoran data penting atau *credential* laboratorium ke publik dapat dihindari.

### 4. File `compose.yaml`

```
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    networks:
      - data-net
    healthcheck:
      test:
        - CMD-SHELL
        - "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"
      interval: 5s
      timeout: 5s
      retries: 5

  pgadmin:
    image: dpage/pgadmin4:latest
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_DEFAULT_EMAIL}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_DEFAULT_PASSWORD}
    ports:
      - "5050:80"
    volumes:
      - pgadmin-data:/var/lib/pgadmin
      - ./pgadmin/servers.json:/pgadmin4/servers.json:ro
    networks:
      - data-net
    depends_on:
      postgres-db:
        condition: service_healthy

volumes:
  pg-data:
  pgadmin-data:

networks:
  data-net:
    driver: bridge

```

File orkestrasi Docker yang mendefinisikan *service* PostgreSQL dan pgAdmin, pembuatan volume terisolasi, *bridge network*, serta *healthcheck*. File ini mengatur agar pgAdmin baru berjalan setelah PostgreSQL siap (*healthy*), dan membatasi akses port PostgreSQL hanya ke *loopback* lokal untuk keamanan.

### 5. File `init/01-schema.sql`

```
CREATE TABLE IF NOT EXISTS students (
    id BIGSERIAL PRIMARY KEY,
    nrp VARCHAR(20) UNIQUE NOT NULL,
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students (nrp, name)
VALUES
    ('31230001', 'Mahasiswa Satu'),
    ('31230002', 'Mahasiswa Dua')
ON CONFLICT (nrp) DO NOTHING;

CREATE INDEX IF NOT EXISTS idx_students_name
    ON students (name);

```

*Script* SQL inisialisasi yang otomatis dieksekusi oleh PostgreSQL saat kontainer pertama kali dijalankan pada volume yang masih kosong. File ini berfungsi membuat struktur tabel `students`, menambahkan indeks, serta memasukkan data awal (*seed data*).

### 6. File `pgadmin/servers.json`

```
{
  "Servers": {
    "1": {
      "Name": "PostgreSQL Bab 5",
      "Group": "Laboratorium DevSecOps",
      "Host": "postgres-db",
      "Port": 5432,
      "MaintenanceDB": "labdb",
      "Username": "labuser",
      "SSLMode": "prefer"
    }
  }
}

```

File konfigurasi otomatis untuk meregistrasi server PostgreSQL ke dalam *dashboard* pgAdmin secara otomatis. File ini menggunakan *hostname* `postgres-db` (nama *service* Compose) agar pgAdmin dapat terhubung langsung melalui jaringan internal Docker.

### 7. File `scripts/backup.sh`

```
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [ ! -f .env ]; then
  echo "[FAIL] File .env tidak ditemukan." >&2
  exit 1
fi

set -a
source .env
set +a

timestamp="$(date -u +%Y%m%dT%H%M%SZ)"
dump_file="backup/${POSTGRES_DB}-${timestamp}.dump"
checksum_file="${dump_file}.sha256"

docker compose exec -T postgres-db \
  pg_dump -U "${POSTGRES_USER}" -d "${POSTGRES_DB}" \
  --format custom \
  --no-owner \
  --no-privileges \
  > "$dump_file"

test -s "$dump_file"
sha256sum "$dump_file" > "$checksum_file"

echo "[PASS] Backup: $dump_file"
echo "[PASS] Checksum: $checksum_file"

```

*Script* otomatisasi yang menjalankan perintah `pg_dump` dari dalam kontainer PostgreSQL menggunakan `docker compose exec`. *Script* ini menghasilkan file *dump* berformat kustom berstempel waktu di folder `backup/` beserta pembuatan *checksum* SHA256 untuk memastikan integritas file *backup*.

### 8. File `scripts/restore-test.sh`

```
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [ ! -f .env ]; then
  echo "[FAIL] File .env tidak ditemukan." >&2
  exit 1
fi

set -a
source .env
set +a

dump_file="${1:-}"
restore_database="${POSTGRES_DB}_restore_test"

if [ -z "$dump_file" ] || [ ! -s "$dump_file" ]; then
  echo "Penggunaan: $0 backup/nama-file.dump" >&2
  exit 1
fi

sha256sum --check "${dump_file}.sha256"

docker compose exec -T postgres-db dropdb -U "${POSTGRES_USER}" --if-exists "$restore_database"
docker compose exec -T postgres-db createdb -U "${POSTGRES_USER}" "$restore_database"

cat "$dump_file" | docker compose exec -T postgres-db \
  pg_restore -U "${POSTGRES_USER}" -d "$restore_database" --no-owner --no-privileges

total_students=$(docker compose exec -T postgres-db \
  psql -U "${POSTGRES_USER}" -d "$restore_database" -tAc "SELECT COUNT(*) FROM students;")

echo "total_students: $total_students"
echo "[PASS] Restore berhasil ke database: $restore_database"

```

*Script* pengujian untuk memverifikasi file *backup* dengan cara memulihkannya menggunakan `pg_restore` ke *database* uji terpisah (`labdb_restore_test`). Prosedur ini diawali dengan validasi *checksum* SHA256 dan diakhiri dengan verifikasi jumlah data tanpa mengganggu atau menimpa *database* utama.

### 9. Permission dan Validasi File

```
chmod +x scripts/backup.sh scripts/restore-test.sh
find . -maxdepth 3 -type f | sort
docker compose config

```

Langkah memberikan hak akses eksekusi (`chmod +x`) pada *script* backup/restore serta memeriksa validitas sintaks file Compose. Pengujian dilakukan melalui perintah `docker compose config` untuk memastikan tidak ada kesalahan format YAML atau variabel lingkungan sebelum *stack* dijalankan.

### 10. Menjalankan Stack

```
docker compose up -d

```

Proses menyalakan seluruh layanan di latar belakang menggunakan `docker compose up -d`. Pada tahap ini, status kontainer dan log dipantau hingga PostgreSQL berstatus *healthy*, sehingga *web interface* pgAdmin di `http://localhost:5050` dapat diakses dan dihubungkan ke *database*.

### 11. Menguji Schema dan Data Awal

```
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "\dt"

```

Pengujian awal menggunakan perintah `psql` dari dalam kontainer untuk memeriksa apakah skema dan data awal berhasil dibuat oleh *script* inisialisasi. Hasilnya diverifikasi dengan menampilkan daftar tabel (`students`) dan isi *record* awal.

### 12. Menguji Persistensi Volume

```
docker compose exec -T postgres-db psql -U labuser -d labdb \
  -c "SELECT nrp, name FROM students ORDER BY nrp;"

```

Prosedur untuk membuktikan bahwa data tidak hilang saat kontainer dimatikan atau dibuat ulang. Pengujian dilakukan dengan menambahkan data baru (`31230003 | Mahasiswa Tiga`), menjalankan `docker compose down` lalu `up -d` kembali, dan memastikan data baru tersebut tetap tersimpan di dalam *named volume* PostgreSQL.

### 13. Backup

```
./scripts/backup.sh
ls -lh backup/
sha256sum --check backup/*.dump.sha256

```

Eksekusi *script backup* untuk menghasilkan file `.dump` terbaru di folder `backup` *host*. Langkah ini tidak hanya mengecek keberadaan file, tetapi juga memverifikasi bahwa ukuran file lebih dari nol *byte* (`3,4K`) serta nilai *checksum* SHA256-nya valid (`OK`).

### 14. Restore Test

```
latest_dump="$(find backup -maxdepth 1 -name '*.dump' -type f | sort | tail -n 1)"
./scripts/restore-test.sh "$latest_dump"

docker compose exec -T postgres-db \
  psql -U labuser -d labdb_restore_test \
  -c "SELECT nrp, name FROM students ORDER BY nrp;"

```

Proses pengujian pemulihan data dari file *backup* terbaru ke *database* uji (`labdb_restore_test`). Tahap ini memastikan file *backup* benar-benar bisa dipakai untuk mengembalikan data dan tidak mengalami korupsi, dibuktikan dengan *query* jumlah *record* yang sesuai (`3 rows`) di *database* target uji.

### 15. Monitoring Dasar

```
docker compose ps
docker compose logs
docker compose exec -T postgres-db psql -U labuser -d labdb -c "\dt"
docker system df -v

```

Langkah pemantauan kondisi *stack* menggunakan perintah Docker dasar seperti pengecekan status (`docker compose ps`), pembacaan log (`docker compose logs`), uji respons *database* (`pg_isready`), serta pemantauan penggunaan kapasitas disk pada volume Docker (`docker system df -v`).

### 16. Cleanup Aman

```
docker compose exec -T postgres-db \
  dropdb -U labuser --if-exists labdb_restore_test

```

Prosedur pembersihan lingkungan laboratorium secara bertahap, mulai dari menghapus *database* hasil uji *restore*, menghentikan kontainer (`docker compose down`), hingga opsi menghapus volume data (`docker compose down -v`) jika seluruh eksperimen laboratorium sudah selesai dilakukan.

## Checklist PASS

* \[x\] `docker compose config` tidak menghasilkan galat.

* \[x\] PostgreSQL berstatus *healthy*.

* \[x\] Tabel `students` dan data awal tersedia.

* \[x\] pgAdmin dapat terhubung menggunakan *hostname* `postgres-db`.

* \[x\] Data tetap tersedia setelah `docker compose down` dan `up`.

* \[x\] *Backup dump* berukuran lebih dari nol.

* \[x\] *Checksum backup* valid.

* \[x\] *Restore* berhasil pada *database* `labdb_restore_test`.

* \[x\] Jumlah dan isi *record* hasil *restore* sesuai *database* sumber.

* \[x\] *Credential* dan *dump* tidak masuk repository Git.

## Kesimpulan

Secara keseluruhan, seluruh pengujian dinyatakan berhasil. Sistem *database* berbasis Docker Compose telah memenuhi aspek konfigurasi, kesehatan layanan, konektivitas, persistensi data, *backup*, integritas *backup*, *restore*, kesesuaian data, dan keamanan *credential*. Hasil ini menunjukkan bahwa implementasi *database* sudah dapat digunakan dengan mekanisme penyimpanan data yang persisten serta prosedur *backup* dan *restore* yang dapat diandalkan.