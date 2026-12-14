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
| 01 | Pengenalan Sistem Terdistribusi dan Terdesentralisasi | [Pertemuan 01](./01/README.md) | Selesai |
| 02 | Proses dan Komunikasi Antar Proses | [Pertemuan 02](./02/README.md) | Selesai |
| 03 | Sinkronisasi dan Koordinasi (Vector Clock & Multithreading) | [Pertemuan 03](./03/README.md) | Selesai |
| 04 | Konsistensi dan Replikasi | [Pertemuan 04](./04/README.md) | Selesai |
| 05 | Fault Tolerance | [Pertemuan 05](./05/README.md) | Selesai |
| 06 | Distributed File System | [Pertemuan 06](./06/README.md) | Selesai |
| 07 | Cloud Computing dan *Containerized Application* | [Pertemuan 07](./07/README.md) | Dalam proses |
| 08 | <!-- TODO: Judul/Topik Pertemuan 08 --> | [Pertemuan 08](./08/README.md) | Belum dikerjakan |
| 09 | <!-- TODO: Judul/Topik Pertemuan 09 --> | [Pertemuan 09](./09/README.md) | Belum dikerjakan |
| 10 | <!-- TODO: Judul/Topik Pertemuan 10 --> | [Pertemuan 10](./10/README.md) | Belum dikerjakan |
| 11 | <!-- TODO: Judul/Topik Pertemuan 11 --> | [Pertemuan 11](./11/README.md) | Belum dikerjakan |
| 12 | <!-- TODO: Judul/Topik Pertemuan 12 --> | [Pertemuan 12](./12/README.md) | Belum dikerjakan |
| 13 | <!-- TODO: Judul/Topik Pertemuan 13 --> | [Pertemuan 13](./13/README.md) | Belum dikerjakan |
| 14 | <!-- TODO: Judul/Topik Pertemuan 14 --> | [Pertemuan 14](./14/README.md) | Belum dikerjakan |

## Struktur Repository

```text
prak-dis-dec/
├── README.md
├── .gitignore
├── 01/
│   ├── README.md
│   ├── praktikum/
│   └── dokumentasi/
├── 02/
│   ├── README.md
│   ├── praktikum/
│   └── dokumentasi/
...
└── 14/
    ├── README.md
    ├── praktikum/
    └── dokumentasi/
```

Setiap folder pertemuan (`01`–`14`) memiliki:

- `README.md` — laporan atau rangkuman materi pertemuan dalam format Markdown.
- `praktikum/` — tempat menyimpan source code dan file pendukung praktikum.
- `dokumentasi/` — tempat menyimpan tangkapan layar (*screenshot*) hasil praktikum.

> **Catatan struktur bawaan:** Pada pertemuan `03`–`05` dan `07`, direktori yang sudah ada sebelumnya (`03/kode`, `04/kode`, `05/kode`, `07/flask-app`, dan `07/screenshots`) tetap dipertahankan tanpa diubah atau dipindahkan.

## Aturan Penamaan dan Pengisian

- Tulis laporan langsung pada `README.md` di masing-masing folder pertemuan (bukan dalam bentuk PDF).
- Simpan seluruh source code di `XX/praktikum/` dengan nama file huruf kecil dan tanda hubung (misalnya `pertemuan-08.py`).
- Simpan seluruh screenshot di `XX/dokumentasi/` dengan nama deskriptif (misalnya `hasil-pertemuan-08.png`), lalu tampilkan di bagian **Dokumentasi** pada `README.md`.
- Perbarui kolom **Judul / Topik** dan **Status** pada tabel di atas setiap kali mengerjakan atau menyelesaikan pertemuan.

## Catatan

Seluruh rangkuman dan laporan pada repository ini dibuat sebagai bagian dari tugas perkuliahan dan dapat diperbarui seiring berlangsungnya praktikum.
