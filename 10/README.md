# Laporan Praktikum — Modul 10: Data Terdistribusi (YugabyteDB)

> **Mata Kuliah:** Sistem Terdistribusi dan Terdesentralisasi  
> **Program Studi:** Informatika — Universitas Teknologi Digital Indonesia  
> **Tanggal:** 10 Desember 2026

| Field | Isi |
|-------|-----|
| Nama | Nasykhariyanda Pratama |
| NIM | 205410181 |

---

## Daftar Isi

0. [Pengantar](#0-pengantar)
1. [Instalasi](#1-instalasi)
2. [Membuat Klaster](#2-membuat-klaster)
3. [Sharding](#3-sharding)
4. [Shutdown YugabyteDB](#4-shutdown-yugabytedb)
5. [Tugas](#5-tugas)
6. [Kendala dan Solusi](#6-kendala-dan-solusi)
7. [Kesimpulan](#7-kesimpulan)

---

## 0. Pengantar

Praktikum ini membahas **data terdistribusi** sebagai strategi mengelola skalabilitas dan *high availability* data. Sebagai contoh nyata digunakan **YugabyteDB**, basis data SQL terdistribusi yang dijalankan sebagai klaster 3 node pada satu komputer (Ubuntu 26.04 di WSL).

YugabyteDB memiliki dua jalur rilis:
- **STS** (Standard/Short-Term Support) — untuk fitur terbaru
- **LTS** (Long-Term Support) — menekankan stabilitas dan keamanan

Praktikum ini memakai versi **LTS 2025.2.3.0**.

### 0.1 Mengunduh YugabyteDB

Berkas diunduh dari situs resmi menggunakan `wget`. Ukuran berkas sekitar **457 MB**.

```bash
wget https://software.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```

![Gambar 1. Unduhan YugabyteDB selesai](dokumentasi/images/image1.png)

---

## 1. Instalasi

### 1.1 Ekstraksi

```bash
tar -xvf yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```

Terbentuk direktori `yugabyte-2025.2.3.0` berisi folder `bin`, `lib`, `postgres`, `tools`, dll.

![Gambar 2. Proses ekstraksi berkas YugabyteDB](dokumentasi/images/image2.png)

### 1.2 Memindahkan ke Subdirektori

```bash
mkdir -p ~/software/dbms
mv yugabyte-2025.2.3.0 ~/software/dbms/
ls -la ~/software/dbms/yugabyte-2025.2.3.0/
```

![Gambar 3. Isi direktori yugabyte-2025.2.3.0 setelah dipindahkan](dokumentasi/images/image3.png)

### 1.3 Membuat Symlink

Symlink dibuat agar path tidak bergantung pada nomor versi.

```bash
cd ~/software/dbms
ln -s yugabyte-2025.2.3.0 yugabytedb
ls -la yugabyte*
```

![Gambar 4. Symlink yugabytedb mengarah ke yugabyte-2025.2.3.0](dokumentasi/images/image4.png)

### 1.4 Menjalankan post_install.sh

Skrip menyiapkan komponen kriptografi (modul OpenSSL FIPS). Instalasi berhasil jika output berakhir **INSTALL PASSED**.

```bash
cd ~/software/dbms/yugabytedb/bin
./post_install.sh
```

![Gambar 5. Hasil post_install.sh dengan status INSTALL PASSED](dokumentasi/images/image5.png)

### 1.5 Mengubah ulimit

YugabyteDB membuka banyak berkas dan proses sekaligus, sehingga batas sumber daya perlu dinaikkan. Edit `/etc/security/limits.conf`:

```
*  -  core        unlimited
*  -  data        unlimited
*  -  fsize       unlimited
*  -  sigpending  119934
*  -  memlock     64
*  -  rss         unlimited
*  -  nofile      1048576
*  -  msgqueue    819200
*  -  stack       8192
*  -  cpu         unlimited
*  -  nproc       12000
*  -  locks       unlimited
```

> **Penyesuaian WSL:** Pada WSL, `limits.conf` tidak terbaca otomatis. Jalankan secara manual di setiap sesi:

```bash
ulimit -n 1048576
ulimit -n
```

![Gambar 6. Isi limits.conf dan nilai ulimit -n setelah dinaikkan](dokumentasi/images/image6.png)

### 1.6 Membuat Berkas Environment Variable

```bash
mkdir -p ~/env/bash/dbms
nano ~/env/bash/dbms/yugabytedb

# Isi berkas:
export PATH="$HOME/software/dbms/yugabytedb/bin:$HOME/software/dbms/yugabytedb/postgres/bin:$HOME/software/dbms/yugabytedb/tools:$PATH"

source ~/env/bash/dbms/yugabytedb
yugabyted --help
```

![Gambar 7. Isi berkas env variable dan output yugabyted --help](dokumentasi/images/image7.png)

---

## 2. Membuat Klaster

Klaster terdiri atas **3 node**, masing-masing menyimpan data di direktori sendiri (`~/var/node1`, `~/var/node2`, `~/var/node3`) dan memakai alamat loopback berbeda (`127.0.0.1`, `127.0.0.2`, `127.0.0.3`). Setiap node diberi zona berbeda sehingga klaster memiliki fault tolerance tingkat zona.

### 2.1 Node 1

```bash
yugabyted start --advertise_address=127.0.0.1 --base_dir=${HOME}/var/node1 \
  --cloud_location=aws.us-east-2.us-east-2a

yugabyted status --base_dir=${HOME}/var/node1
```

![Gambar 8. Node 1 berhasil dijalankan dan statusnya Running](dokumentasi/images/image8.png)

### 2.2 Node 2

Node 2 bergabung melalui opsi `--join`. *Universe UUID* sama dengan node 1 — tanda keduanya dalam satu klaster.

```bash
yugabyted start --advertise_address=127.0.0.2 --base_dir=${HOME}/var/node2 \
  --cloud_location=aws.us-east-2.us-east-2b --join 127.0.0.1

yugabyted status --base_dir=${HOME}/var/node2
```

![Gambar 9. Node 2 bergabung ke klaster](dokumentasi/images/image9.png)

### 2.3 Node 3

Setelah node ketiga aktif, **Replication Factor** berubah menjadi 3.

```bash
yugabyted start --advertise_address=127.0.0.3 --base_dir=${HOME}/var/node3 \
  --cloud_location=aws.us-east-2.us-east-2c --join 127.0.0.1

yugabyted status --base_dir=${HOME}/var/node3
```

![Gambar 10. Node 3 bergabung dan Replication Factor menjadi 3](dokumentasi/images/image10.png)

### 2.4 Mengatur Data Placement

```bash
yugabyted configure data_placement --base_dir=${HOME}/var/node1 --fault_tolerance=zone
```

![Gambar 11. Konfigurasi data placement berhasil](dokumentasi/images/image11.png)

### 2.5 Web UI YugabyteDB

Antarmuka web tersedia di `http://localhost:15433`.

![Gambar 12. Halaman Overview YugabyteDB UI](dokumentasi/images/image12.png)

![Gambar 13. Halaman Nodes pada YugabyteDB UI](dokumentasi/images/image13.png)

---

## 3. Sharding

YugabyteDB membagi tabel menjadi **tablet**. Ada dua mekanisme sharding:

### 3.1 Range Sharding

Baris disimpan **berurutan** berdasarkan nilai primary key (ASC). Default: satu tabel = satu tablet.

```sql
ysqlsh -h 127.0.0.1 -U yugabyte -d yugabyte

CREATE TABLE user_range (id INT, name VARCHAR(50), PRIMARY KEY(id ASC));
INSERT INTO user_range VALUES (1,'user range 1'),(2,'user range 2'),
  (3,'user range 3'),(4,'user range 4'),(5,'user range 5'),(6,'user range 6');
SELECT * FROM user_range;
```

Hasil `SELECT` tampil berurutan dari id 1 sampai 6.

![Gambar 14. Hasil SELECT pada tabel user_range (berurutan)](dokumentasi/images/image14.png)

### 3.2 Membagi Tabel dengan SPLIT

Klausa `SPLIT AT VALUES` membagi tabel langsung menjadi beberapa tablet saat dibuat.

```sql
CREATE TABLE users (
    user_id INT,
    username VARCHAR,
    PRIMARY KEY (user_id ASC)
) SPLIT AT VALUES ((3), (6), (9));

INSERT INTO users VALUES (1,'user 1'),(2,'user 2'),(3,'user 3'),
  (4,'user 4'),(5,'user 5'),(6,'user 6');

SELECT * FROM yb_table_properties('user_range'::regclass);
SELECT * FROM yb_table_properties('users'::regclass);
```

`user_range` memiliki **1 tablet**, `users` memiliki **4 tablet**.

![Gambar 15. Jumlah tablet pada tabel user_range (1) dan users (4)](dokumentasi/images/image15.png)

### 3.3 EXPLAIN pada Range Sharding

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range;
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id=1;
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id > 2 AND id < 6;
```

![Gambar 16. EXPLAIN SELECT * pada user_range (Rows Scanned: 6)](dokumentasi/images/image16.png)

![Gambar 17. EXPLAIN WHERE id=1 pada user_range (Rows Scanned: 1)](dokumentasi/images/image17.png)

![Gambar 18. EXPLAIN WHERE id > 2 AND id < 6 pada user_range (Rows Scanned: 3)](dokumentasi/images/image18.png)

**Simpulan range sharding:**
- Query semua baris → membaca seluruh baris (6 baris)
- Query satu baris → hanya membaca 1 baris
- Query rentang → hanya membaca baris yang sesuai (3 baris), **tidak** membaca seluruh data ✅

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM users WHERE user_id=1;
```

![Gambar 19. EXPLAIN WHERE user_id=1 pada tabel users yang di-split (Rows Scanned: 1)](dokumentasi/images/image19.png)

### 3.4 Hash Sharding

Baris disebar berdasarkan **nilai hash** dari primary key — urutan tidak mengikuti nilai id.

```sql
CREATE TABLE user_hash (id INT, name VARCHAR, PRIMARY KEY(id HASH));
INSERT INTO user_hash VALUES (1,'user hash 1'),(2,'user hash 2'),
  (3,'user hash 3'),(4,'user hash 4'),(5,'user hash 5'),(6,'user hash 6');
SELECT * FROM user_hash;
```

Hasil `SELECT` tampil dalam **urutan acak** karena baris tersebar berdasarkan hash.

![Gambar 20. Hasil SELECT pada tabel user_hash (urutan acak)](dokumentasi/images/image20.png)

### 3.5 EXPLAIN pada Hash Sharding

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash;
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id=1;
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id>2 AND id<6;
```

![Gambar 21. EXPLAIN SELECT * pada user_hash (Rows Scanned: 6)](dokumentasi/images/image21.png)

![Gambar 22. EXPLAIN WHERE id=1 pada user_hash (Rows Scanned: 1)](dokumentasi/images/image22.png)

![Gambar 23. EXPLAIN WHERE id > 2 AND id < 6 pada user_hash (Rows Scanned: 6)](dokumentasi/images/image23.png)

**Simpulan hash sharding:**
- Query semua baris → membaca seluruh baris (6 baris)
- Query satu baris → hanya membaca 1 baris
- Query rentang → tetap membaca **semua** baris (6 baris) ⚠️

### 3.6 Perbandingan Range vs Hash Sharding

| Query | Range Sharding (rows scanned) | Hash Sharding (rows scanned) |
|-------|:---:|:---:|
| `SELECT *` (semua baris) | 6 | 6 |
| `WHERE id = 1` (satu baris) | 1 | 1 |
| `WHERE id > 2 AND id < 6` (range) | **3** ✅ | **6** ⚠️ |

> **Range sharding** efisien untuk query rentang karena data tersimpan berurutan.  
> **Hash sharding** menyebar data merata dan cocok untuk akses berdasarkan kunci tertentu, tetapi query rentang harus memindai seluruh baris.

---

## 4. Shutdown YugabyteDB

Keluar dari `ysqlsh` dengan `\q`, lalu hentikan node dari node 3 ke node 1.

```bash
yugabyted stop --base_dir=${HOME}/var/node3
yugabyted stop --base_dir=${HOME}/var/node2
yugabyted stop --base_dir=${HOME}/var/node1
```

![Gambar 24. Ketiga node berhasil dihentikan](dokumentasi/images/image24.png)

---

## 5. Tugas

### 5.1 Langkah 0–4

Seluruh langkah 0 sampai 4 telah dikerjakan dan dijelaskan pada bagian-bagian di atas.

### 5.2 Sertifikasi Yugabyte University

Sertifikasi diambil melalui [Yugabyte University](https://university.yugabyte.com/).

- **Nama sertifikasi:** [isi nama sertifikasi]
- **Tautan GitHub:** [isi tautan repositori atau profil GitHub]

![Gambar 25. Sertifikat Yugabyte University](dokumentasi/images/image25.png)

---

## 6. Kendala dan Solusi

| Kendala | Penyebab | Solusi |
|---------|---------|--------|
| `wsl --install` menampilkan `ERROR_ALREADY_EXISTS` | Distro Ubuntu sudah terpasang sebelumnya | Periksa dengan `wsl -l -v`, lalu masuk dengan `wsl -d Ubuntu` |
| `sudo` menolak password | Password Linux salah atau terlupa | Reset password: `wsl -d Ubuntu -u root` lalu `passwd hp` |
| `ulimit -n` tetap 10240 | WSL tidak membaca `limits.conf` saat sesi dimulai | Jalankan `ulimit -n 1048576` secara manual di setiap sesi terminal |
| Node 1 gagal start (`initdb` gagal) | Locale `en_US.UTF-8` belum tersedia | `sudo apt install -y locales && sudo locale-gen en_US.UTF-8`, kemudian `yugabyted destroy` dan start ulang |
| `configure data_placement`: *not enough nodes to set-up a RF-3 cluster* | Node 3 belum dijalankan | Jalankan node 3 dengan `--join 127.0.0.1`, lalu ulangi perintah data placement |

---

## 7. Kesimpulan

1. YugabyteDB berhasil dipasang dan dijalankan sebagai **klaster 3 node** dengan Replication Factor 3 dan toleransi kegagalan satu zona.
2. **Sharding** membagi tabel menjadi tablet berdasarkan primary key; jumlah tablet dapat diatur dengan `SPLIT AT VALUES`.
3. **Range sharding** efisien untuk query rentang (rows scanned sesuai jumlah baris yang dibutuhkan), sedangkan **hash sharding** memindai semua baris pada query rentang.
4. Pemilihan mekanisme sharding perlu disesuaikan dengan **pola query** aplikasi.

---

*Dibuat untuk keperluan akademik — Sistem Terdistribusi dan Terdesentralisasi*
