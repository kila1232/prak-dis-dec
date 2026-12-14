# Laporan Praktikum Sistem Terdistribusi dan Terdesentralisasi

## Modul 7: Cloud Computing dan *Containerized Application*

**Nama:** <!-- TODO: nama lengkap -->  
**NIM:** <!-- TODO: NIM -->  
**Program Studi:** Informatika  
**Mata Kuliah:** Sistem Terdistribusi dan Terdesentralisasi  
**Dosen:** Dr. Bambang Purnomosidi D. P.

---

## Tujuan Praktikum

1. Memahami konsep *Cloud Computing* dengan pendekatan **XaaS** (*Everything as a Service*).
2. Membedakan layanan **SaaS**, **PaaS**, dan **IaaS**.
3. Menjalankan aplikasi tutorial Flask dalam lingkungan Python yang terisolasi.
4. Menyiapkan konfigurasi Docker untuk mengemas aplikasi sebagai *containerized application*.

---

## Dasar Teori

### Cloud Computing dan XaaS

**Cloud Computing** adalah penyediaan sumber daya komputasi—misalnya server, penyimpanan, jaringan, database, serta perangkat lunak—melalui jaringan. Dalam pendekatan **XaaS**, pengguna memperoleh sumber daya tersebut sebagai layanan, sedangkan penyedia layanan menangani bagian infrastruktur sesuai jenis layanan yang dipilih.

| Model | Pengertian | Contoh vendor/layanan |
| --- | --- | --- |
| **SaaS** (*Software as a Service*) | Aplikasi siap pakai yang diakses pengguna melalui internet. Pengguna tidak mengelola server maupun aplikasi dasarnya. | Google Workspace oleh Google |
| **PaaS** (*Platform as a Service*) | Platform untuk membangun dan menjalankan aplikasi tanpa mengelola sistem operasi atau *runtime* dasar. | Heroku oleh Salesforce |
| **IaaS** (*Infrastructure as a Service*) | Infrastruktur virtual seperti VM, jaringan, dan penyimpanan. Pengguna masih mengelola OS serta aplikasi. | Amazon EC2 oleh AWS |

### Pembagian Tanggung Jawab XaaS

```text
Lapisan sistem      On-premises      IaaS             PaaS             SaaS
Aplikasi            Pengguna         Pengguna         Pengguna         Provider
Data                Pengguna         Pengguna         Pengguna         Provider
Runtime             Pengguna         Pengguna         Provider         Provider
Middleware          Pengguna         Pengguna         Provider         Provider
Sistem Operasi      Pengguna         Pengguna         Provider         Provider
Virtualisasi        Pengguna         Provider         Provider         Provider
Server              Pengguna         Provider         Provider         Provider
Storage             Pengguna         Provider         Provider         Provider
Networking          Pengguna         Provider         Provider         Provider
```

Pada **IaaS**, penyedia menyediakan infrastruktur virtual dan pengguna mengonfigurasi OS sampai aplikasi. Pada **PaaS**, pengguna cukup mengelola kode aplikasi dan data. Pada **SaaS**, hampir seluruh lapisan dikelola penyedia sehingga pengguna langsung memakai aplikasi.

### Containerized Application dan Docker

**Containerized Application (CA)** adalah aplikasi yang dikemas bersama dependensi, *runtime*, dan konfigurasi yang diperlukan agar dapat berjalan secara konsisten. Docker menggunakan `Dockerfile` untuk membuat *image*, lalu *image* tersebut dijalankan sebagai **container**.

Keuntungan utama container adalah portabilitas, lingkungan yang konsisten, dan proses *deployment* yang lebih mudah.

---

## Tugas 0: Analisis XaaS

### 1. SaaS — Google Workspace

Google Workspace adalah kumpulan aplikasi produktivitas berbasis cloud, seperti Gmail, Google Drive, Google Docs, Google Sheets, Google Slides, dan Google Meet. Pengguna dapat berkolaborasi melalui browser tanpa memasang atau mengelola server aplikasi. Pembaruan aplikasi, keamanan layanan, serta infrastruktur dikelola oleh Google.

### 2. PaaS — Heroku

Heroku menyediakan platform untuk menjalankan aplikasi web dan API. Pengembang dapat melakukan *deployment* dari Git, menentukan *runtime* (misalnya Python atau Node.js), lalu memakai layanan tambahan seperti database. Pengembang berfokus pada kode aplikasi, sedangkan pengelolaan server dan *runtime* disediakan oleh platform.

### 3. IaaS — Amazon EC2

Amazon EC2 menyediakan mesin virtual (*instance*) dengan pilihan CPU, RAM, penyimpanan, jaringan, dan sistem operasi. Pengguna dapat memasang aplikasi sesuai kebutuhan, namun tetap bertanggung jawab mengelola OS, pembaruan, konfigurasi jaringan, serta aplikasinya.

---

## Praktik Aplikasi Flask

> **Catatan lingkungan:** Modul mencontohkan penggunaan WSL/Ubuntu dan Docker. Tahap aplikasi Flask berhasil dijalankan secara lokal pada Windows menggunakan Python 3.14.10 dan `uv`. Pemeriksaan terakhir menunjukkan WSL/Ubuntu dan Docker Desktop belum tersedia pada komputer ini; karena itu tahap `docker build` dan `docker run` belum dapat diverifikasi.

### 1. Menyiapkan Source Code

Source code tutorial Flask versi `3.1.3` diambil dari repositori resmi Flask, kemudian direktori `examples/tutorial` disalin ke:

```text
07/flask-app/
├── flaskr/
├── tests/
├── pyproject.toml
├── Dockerfile
└── README.rst
```

### 2. Membuat Virtual Environment Python

Interpreter yang tersedia pada komputer praktik adalah Python 3.14.10. Virtual environment dibuat menggunakan `uv`:

```powershell
uv venv --python C:\Users\HP\AppData\Local\Programs\Python\Python314\python.exe .venv
```

Hasilnya adalah direktori `.venv` di dalam proyek `flask-app`.

### 3. Menginstal Dependensi Aplikasi

Perintah yang dijalankan:

```powershell
uv pip install --python .venv\Scripts\python.exe -e .
```

Dependensi yang berhasil terinstal meliputi `flask==3.1.3`, `werkzeug`, `jinja2`, `click`, dan paket pendukung Flask lainnya.

### 4. Inisialisasi Database

Database SQLite aplikasi berhasil dibuat menggunakan perintah:

```powershell
.\.venv\Scripts\flask.exe --app flaskr init-db
```

Output:

```text
Initialized the database.
```

### 5. Menjalankan dan Menguji Aplikasi

Aplikasi Flask dijalankan secara lokal pada port `5000`:

```powershell
.\.venv\Scripts\flask.exe --app flaskr run --host=127.0.0.1 --port=5000
```

Pengujian HTTP ke `http://127.0.0.1:5000/` menghasilkan:

```text
StatusCode : 200
StatusDescription : OK
```

Selain itu, pengujian melalui Flask test client juga mengembalikan status berikut:

```text
HTTP / 200
```

Status `200 OK` membuktikan rute halaman utama aplikasi dapat diproses dengan benar.

---

## Membuat Konfigurasi Container Docker

Berkas `07/flask-app/Dockerfile` dibuat di direktori root aplikasi.

```dockerfile
FROM python:3.14

RUN mkdir /app
WORKDIR /app

ADD . /app/

RUN pip install -e .
RUN flask --app flaskr init-db

EXPOSE 5000
CMD ["flask", "--app", "flaskr", "run", "--host=0.0.0.0", "--port=5000"]
```

Penjelasan konfigurasi:

- `FROM python:3.14` memakai *base image* Python 3.14.
- `WORKDIR /app` menentukan direktori kerja aplikasi di dalam container.
- `ADD . /app/` menyalin source code proyek ke container.
- `RUN pip install -e .` memasang aplikasi dan dependensinya.
- `RUN flask --app flaskr init-db` membuat database SQLite ketika image dibangun.
- `EXPOSE 5000` mendokumentasikan port aplikasi.
- `CMD [...]` menjalankan Flask pada `0.0.0.0:5000` saat container aktif.

Jika Docker Desktop telah terpasang dan aktif, langkah lanjutan sesuai modul adalah:

```bash
docker build -f Dockerfile -t flaskr:1.0.0 .
docker run --rm -p 5000:5000 flaskr:1.0.0
docker ps
```

Kemudian aplikasi dapat dibuka melalui `http://localhost:5000`.

---

## Hasil dan Kesimpulan

1. XaaS membagi tanggung jawab pengelolaan sumber daya antara pengguna dan provider; SaaS memiliki pengelolaan provider paling besar, sedangkan IaaS memberi kendali pengguna paling besar.
2. Source code tutorial Flask telah disiapkan pada `07/flask-app`.
3. Virtual environment Python, instalasi dependensi, inisialisasi database, dan pengujian halaman utama Flask berhasil dilakukan dengan status HTTP `200 OK`.
4. Konfigurasi `Dockerfile` telah disiapkan sesuai materi Modul 7.
5. Pengujian Docker belum dilakukan karena Docker Desktop dan WSL belum terinstal pada komputer praktik ini. Setelah keduanya tersedia, perintah `docker build` dan `docker run` dapat dijalankan untuk melengkapi tahap containerization serta screenshot asli hasilnya.
