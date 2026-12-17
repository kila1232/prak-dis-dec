# Praktikum Distributed System (`prak-dis-dec`)

Repository ini berisi dokumentasi, laporan, source code, dan materi pembelajaran untuk mata kuliah **Praktikum Distributed System** (*Sistem Terdistribusi dan Terdesentralisasi*). Setiap pertemuan disusun dalam direktori terpisah (`01` hingga `14`) agar rapi, konsisten, dan mudah diakses oleh dosen maupun mahasiswa.

## Identitas Mahasiswa

- **Nama:** <!-- TODO: Nama lengkap -->
- **NIM:** <!-- TODO: NIM -->
- **Kelas:** <!-- TODO: Kelas -->
- **Program Studi:** Informatika
- **Tahun Akademik:** <!-- TODO: Contoh: 2026/2027 -->

## Daftar Pertemuan (01–14)

Keterangan status: `Belum dikerjakan` | `Dalam proses` | `Selesai`

| Pertemuan | Judul / Topik | Tautan | Status |
| :---: | --- | --- | --- |
| 01 | Pengenalan Sistem Terdistribusi dan Terdesentralisasi | [Folder 01](./01/) | Selesai |
| 02 | Proses dan Komunikasi Antar Proses | [Folder 02](./02/) | Selesai |
| 03 | Sinkronisasi dan Koordinasi (Vector Clock & Multithreading) | [Folder 03](./03/) | Selesai |
| 04 | Konsistensi dan Replikasi | [Folder 04](./04/) | Selesai |
| 05 | Fault Tolerance | [Folder 05](./05/) | Selesai |
| 06 | Distributed File System | [Folder 06](./06/) | Selesai |
| 07 | Cloud Computing dan *Containerized Application* | [Folder 07](./07/) | Dalam proses |
| 08 | Arsitektur Microservices untuk Sistem Terdistribusi | [Folder 08](./08/) | Dalam proses |
| 09 | <!-- TODO: Judul/Topik Pertemuan 09 --> | [Folder 09](./09/) | Belum dikerjakan |
| 10 | <!-- TODO: Judul/Topik Pertemuan 10 --> | [Folder 10](./10/) | Belum dikerjakan |
| 11 | <!-- TODO: Judul/Topik Pertemuan 11 --> | [Folder 11](./11/) | Belum dikerjakan |
| 12 | <!-- TODO: Judul/Topik Pertemuan 12 --> | [Folder 12](./12/) | Belum dikerjakan |
| 13 | <!-- TODO: Judul/Topik Pertemuan 13 --> | [Folder 13](./13/) | Belum dikerjakan |
| 14 | <!-- TODO: Judul/Topik Pertemuan 14 --> | [Folder 14](./14/) | Belum dikerjakan |

## Struktur Repository

```text
prak-dis-dec/
├── README.md
├── .gitignore
├── 01/
│   ├── praktikum/
│   └── dokumentasi/
├── 02/
│   ├── praktikum/
│   └── dokumentasi/
...
└── 14/
    ├── praktikum/
    └── dokumentasi/
```

Setiap folder pertemuan (`01`–`14`) memiliki:

- `praktikum/` — tempat menyimpan source code dan file pendukung praktikum.
- `dokumentasi/` — tempat menyimpan tangkapan layar (*screenshot*) hasil praktikum.
- Tambahkan `README.md` setelah praktikum dikerjakan untuk menulis laporan.

> **Catatan struktur bawaan:** Pada pertemuan `03`–`05` dan `07`, direktori yang sudah ada sebelumnya (`03/kode`, `04/kode`, `05/kode`, `07/flask-app`, dan `07/screenshots`) tetap dipertahankan tanpa diubah atau dipindahkan.

## Aturan Penamaan dan Pengisian

- Setelah mengerjakan praktikum, buat `README.md` di folder pertemuan terkait dan tulis laporan langsung di sana (bukan dalam bentuk PDF).
- Simpan source code di `XX/praktikum/` dengan nama file huruf kecil dan tanda hubung (misalnya `pertemuan-08.py`).
- Simpan screenshot di `XX/dokumentasi/` dengan nama deskriptif (misalnya `hasil-pertemuan-08.png`).
- Perbarui kolom **Judul / Topik** dan **Status** pada tabel di atas seiring pengerjaan.

## Catatan

Seluruh laporan pada repository ini dibuat sebagai bagian dari tugas perkuliahan dan dapat diperbarui seiring berlangsungnya praktikum.
