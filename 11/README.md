# LAPORAN PRAKTIKUM

## Sistem Terdistribusi dan Terdesentralisasi

## Modul 11: Sistem Terdesentralisasi, Blockchain dan Web 3.0

| Identitas | Isi |
| --- | --- |
| Nama | Nasykhariyanda Pratama |
| NIM | 205410181 |
| Kelas | <!-- TODO: Isi kelas --> |
| Program Studi | Informatika |
| Universitas | Universitas Teknologi Digital Indonesia |
| Tanggal | <!-- TODO: Isi tanggal praktikum --> |


## 0. Pengantar

Praktikum ini membahas pengenalan sistem terdesentralisasi, blockchain, dan Web 3.0. Ketiganya saling berkaitan: sistem terdesentralisasi adalah konsepnya, blockchain adalah salah satu teknologi untuk mewujudkannya, dan Web 3.0 adalah visi Internet yang dibangun di atas sistem terdesentralisasi.

Lingkungan yang digunakan pada praktikum ini: [ISI MANUAL] (sistem operasi, versi Python, dan browser untuk MetaMask).

### 0.1 Keterkaitan sistem terdesentralisasi, blockchain, dan Web 3.0

Tabel berikut merangkum pengertian ketiga konsep sesuai uraian pada modul.

| Konsep | Pengertian | Catatan |



| --- | --- | --- |



| Sistem terdesentralisasi | Arsitektur yang mendelegasikan kontrol dan pengambilan keputusan ke sekumpulan node yang saling terhubung, bukan ke satu otoritas pusat. | Merupakan konsep abstrak dari suatu domain pengetahuan. |



| Blockchain | Salah satu teknologi untuk mengimplementasikan dan merealisasikan sistem terdesentralisasi. | Sistem terdesentralisasi tidak identik dengan blockchain; alternatif lain misalnya jaringan P2P dan Holochain. |



| Web 3.0 | Visi Internet generasi ketiga yang berfokus pada desentralisasi, transparansi, dan kontrol penuh pengguna atas data pribadi. | Memanfaatkan teknologi terdesentralisasi untuk mencapai visinya. |





### 0.2 Perbandingan Web 2.0 dan Web 3.0

Modul membedakan Web 3.0 dari Web 2.0 terutama pada pihak yang menguasai layanan dan data.

| Aspek | Web 2.0 | Web 3.0 |



| --- | --- | --- |



| Pihak yang menguasai | Perusahaan teknologi besar | Jaringan node yang terdesentralisasi |



| Kontrol data pribadi | Berada di tangan penyedia platform | Kontrol penuh berada pada pengguna |



| Arsitektur | Terpusat pada penyedia layanan | Terdesentralisasi |



| Teknologi pendukung | Server milik penyedia layanan | Teknologi sistem terdesentralisasi, misalnya blockchain |





## 1. Cara Kerja Blockchain

Blockchain tersusun atas blok-blok data yang saling terhubung dan dikunci menggunakan hash. Hash adalah string berisi angka dan karakter yang dihasilkan oleh suatu algoritma dari sebuah string; pada praktikum ini dipakai algoritma SHA-256 dari pustaka hashlib Python.

### 1.1 Membuat hash SHA-256 dari teks

Interpreter Python dijalankan, lalu teks "UTDI" dan "Fakultas Teknologi Informasi" di-hash dengan SHA-256. Metode encode('utf-8') mengubah teks menjadi bytes, sedangkan hexdigest() menampilkan hasil hash dalam bentuk heksadesimal.

| python; # perintah berikut diketik di dalam interpreter Python (>>>); import hashlib; text = "UTDI"; hash_object = hashlib.sha256(text.encode('utf-8')); hex_dig = hash_object.hexdigest(); print(f"SHA-256 Hash: {hex_dig}"); text = "Fakultas Teknologi Informasi"; hash_object = hashlib.sha256(text.encode('utf-8')); hex_dig = hash_object.hexdigest(); print(f"SHA-256 Hash: {hex_dig}") |



| --- |





Pada modul, teks "UTDI" menghasilkan hash e26d7d497c24...a5127e64 dan teks "Fakultas Teknologi Informasi" menghasilkan 55763386b23c...2ef608fa. Hasil pada percobaan sendiri:

![Gambar 1. Hasil hash SHA-256 untuk teks "UTDI" dan "Fakultas Teknologi Informasi"](dokumentasi/images/image1.png)

### 1.2 Membuat berkas CoreBlockchain.py

Berkas CoreBlockchain.py berisi kelas CoreBlockchain yang merepresentasikan satu blok. Setiap blok menyimpan indeks, timestamp, data, hash blok sebelumnya, nonce, dan hash miliknya sendiri yang dihitung oleh metode count_hash().

| import UtdiBlockchain; informatika_blockchain = UtdiBlockchain.UtdiBlockchain(); # Membuat 2 data:; informatika_blockchain.add_block("Bambang transfer ke Zaky sebesar 5 koin"); informatika_blockchain.add_block("Zaky transfer ke Didik sebesar 10 koin"); # Cetak isi Blockchain; for block in informatika_blockchain.chain:; print(f"Blok #{block.idx}"); print(f"Data: {block.data}"); print(f"Hash Sebelumnya: {block.previous_hash}"); print(f"Hash Sekarang  : {block.hash}\n" + "-"*40) |



| --- |





![Gambar 2. Isi berkas CoreBlockchain.py](dokumentasi/images/image2.png)

### 1.3 Membuat berkas UtdiBlockchain.py

Berkas UtdiBlockchain.py berisi kelas UtdiBlockchain yang mengelola rantai blok dalam list chain. Saat objek dibuat, blok genesis langsung ditambahkan, dan metode add_block() menambahkan blok baru yang dikunci dengan hash blok terakhir.

| nano UtdiBlockchain.py; # isi berkas UtdiBlockchain.py:; import CoreBlockchain; class UtdiBlockchain:; def __init__(self):; self.chain = []; self.init_genesis_block() # Genesis is the first block in Blockchain; def init_genesis_block(self):; # Genesis always has 9 for previous block.; first_block = CoreBlockchain.CoreBlockchain(0, "Blok Genesis / Awal", "0"); self.chain.append(first_block); def add_block(self, new_data):; last_block = self.chain[-1]; new_block = CoreBlockchain.CoreBlockchain(; idx=len(self.chain),; data=new_data,; previous_hash=last_block.hash   # Lock new block with hash from; # previous block; ); self.chain.append(new_block) |



| --- |





![Gambar 3. Isi berkas UtdiBlockchain.py](dokumentasi/images/image3.png)

### 1.4 Membuat berkas demo blockhain_demo_01.py

Berkas demo membuat objek informatika_blockchain, menambahkan dua blok transaksi, lalu mencetak isi setiap blok. Nama berkas mengikuti perintah pada modul (blockhain_demo_01.py), dan ketiga berkas harus berada di direktori yang sama karena saling di-import.

| nano blockhain_demo_01.py; # isi berkas blockhain_demo_01.py:; import UtdiBlockchain; informatika_blockchain = UtdiBlockchain.UtdiBlockchain(); # Membuat 2 data:; informatika_blockchain.add_block("Bambang transfer ke Zaky sebesar 5 koin"); informatika_blockchain.add_block("Zaky transfer ke Didik sebesar 10 koin"); # Cetak isi Blockchain; for block in informatika_blockchain.chain:; print(f"Blok #{block.idx}"); print(f"Data: {block.data}"); print(f"Hash Sebelumnya: {block.previous_hash}"); print(f"Hash Sekarang  : {block.hash}\n" + "-"*40) |



| --- |





![Gambar 4. Isi berkas blockhain_demo_01.py dan ketiga berkas dalam satu direktori](dokumentasi/images/image4.png)

### 1.5 Menjalankan demo UtdiBlockchain

Demo dijalankan dari direktori yang berisi ketiga berkas. Output menampilkan tiga blok, yaitu Blok #0 (genesis), Blok #1, dan Blok #2, masing-masing dengan data, hash sebelumnya, dan hash sekarang.

| python blockhain_demo_01.py |



| --- |





Hash sebelumnya pada setiap blok harus sama dengan hash sekarang pada blok sebelumnya. Nilai hash akan berbeda setiap kali program dijalankan karena timestamp (time.time()) ikut di-hash, sehingga nilai pada modul tidak dapat dijadikan pembanding langsung. Hasil percobaan dicatat pada tabel berikut.

| Blok | Data | Hash Sebelumnya | Hash Sekarang |



| --- | --- | --- | --- |



| #0 | Blok Genesis / Awal | 0 | 7515f79de191addc1ece085f379e0cf3a67d2c6551f948e333d083f1ed9936e4 |



| #1 | Bambang transfer ke Zaky sebesar 5 koin | 7515f79de191addc1ece085f379e0cf3a67d2c6551f948e333d083f1ed9936e4 | f7d5c44b1df81e87d41b1eafbe702603be33badb1ead32ed3156bf0e4ad83f1d |



| #2 | Zaky transfer ke Didik sebesar 10 koin | f7d5c44b1df81e87d41b1eafbe702603be33badb1ead32ed3156bf0e4ad83f1d | f79bfed663b9b80b063498e324f971e808123b8ac253b3c1e1538d86381e5585 |





![Gambar 5. Output demo UtdiBlockchain (Blok #0 sampai Blok #2)](dokumentasi/images/image5.png)

## 2. Pengenalan Blockchain dan Ethereum

Pada dasarnya ada tiga tipe blockchain, yaitu public, private, dan consortium blockchain. Praktikum ini memakai Ethereum sebagai public blockchain; Ethereum juga memiliki implementasi level private yang dikembangkan tim Consensys, yaitu Hyperledger Besu (https://besu.hyperledger.org/private-networks).

| Tipe | Keanggotaan | Lingkup penggunaan |



| --- | --- | --- |



| Public blockchain | Tidak ada batasan bagi siapa pun untuk bergabung | Melibatkan node di seluruh dunia; contohnya Ethereum yang dipakai pada praktikum ini |



| Private blockchain | Hanya node pada jaringan lokal tertentu | Lingkungan private tertentu; secara infrastruktur sama dengan public blockchain |



| Consortium blockchain | Hanya anggota organisasi yang diizinkan | Digunakan oleh lebih dari satu organisasi |





Untuk memakai Ethereum diperlukan sebuah account yang dibuat melalui wallet. Wallet yang banyak digunakan untuk Ethereum adalah MetaMask (https://metamask.io).

### 2.1 Membuka halaman unduhan MetaMask

Halaman MetaMask dibuka untuk memilih versi ekstensi yang sesuai dengan browser yang dipakai. Browser yang digunakan pada praktikum ini: [ISI MANUAL].

| Buka  : https://metamask.io; Klik  : Get MetaMask; Pilih : Firefox / Chrome / Brave / Opera / Edge (sesuai browser) |



| --- |





![Gambar 6. Halaman unduhan MetaMask dengan pilihan browser](dokumentasi/images/image6.png)

### 2.2 Memasang ekstensi MetaMask

Untuk Firefox, ekstensi dipasang dari halaman add-on Mozilla dengan menekan Add to Firefox lalu Add. Pada browser lain, ekstensi dipasang dari toko ekstensi browser yang bersangkutan.

| Buka : https://addons.mozilla.org/en-US/firefox/addon/ether-metamask/; Klik : Add to Firefox; Klik : Add |



| --- |





![Gambar 7. Ekstensi MetaMask berhasil ditambahkan ke browser](dokumentasi/images/image7.png)

### 2.3 Mengaktifkan MetaMask

Setelah terpasang, MetaMask diaktifkan melalui menu Extensions pada toolbar browser.

| Klik : ikon Extensions (toolbar browser); Klik : MetaMask |



| --- |





![Gambar 8. Mengaktifkan MetaMask dari menu Extensions](dokumentasi/images/image8.png)

### 2.4 Membuat wallet baru

Wallet baru dibuat dengan metode Secret Recovery Phrase, lalu dilindungi password minimal 8 karakter. Password ini hanya membuka MetaMask di perangkat tersebut dan tidak dapat di-reset oleh MetaMask jika hilang.

| Klik  : Continue; Pilih : Create a new wallet; Pilih : Use Secret Recovery Phrase; Isi   : Create new password dan Confirm password (minimal 8 karakter); Klik  : Create password |



| --- |





![Gambar 9. Pembuatan wallet dan password MetaMask](dokumentasi/images/image9.png)

### 2.5 Menyimpan Recovery Phrase

MetaMask membuat Recovery Phrase yang menjadi kunci pemulihan wallet. Frasa ini harus disimpan di tempat aman dan tidak boleh diketahui orang lain; setelah validasi Recovery Phrase dijawab, MetaMask menampilkan pemberitahuan bahwa pembuatan account telah selesai.

| Simpan : Recovery Phrase di tempat aman (jangan dibagikan); Jawab  : validasi Recovery Phrase; Lihat  : pemberitahuan pembuatan account selesai |



| --- |





| [Tempel screenshot di sini: pemberitahuan MetaMask bahwa pembuatan account/wallet telah selesai (JANGAN men-screenshot halaman yang menampilkan Recovery Phrase)] |



| --- |





![Gambar 10. Pemberitahuan pembuatan account MetaMask selesai](dokumentasi/images/image10.png)

### 2.6 Melihat account pada wallet

Setelah account dibuat, wallet sudah dapat dipakai untuk bertransaksi cryptocurrency, tidak hanya ETH. Nama account terlihat di bagian kiri atas halaman utama MetaMask.

| Buka  : MetaMask; Lihat : nama account di bagian kiri atas (Account 1) |



| --- |





![Gambar 11. Halaman utama MetaMask dan nama account](dokumentasi/images/image11.png)

### 2.7 Mengubah nama account

Nama account dapat diubah melalui menu account dengan memilih Rename. Nama account yang dipakai pada praktikum ini:

| Klik : Account 1; Klik : Rename; Isi  : nama account baru |



| --- |





![Gambar 12. Mengubah nama account MetaMask](dokumentasi/images/image12.png)

### 2.8 Mengaktifkan jaringan uji Sepolia

Penggunaan public blockchain (mainnet) mengharuskan pembelian ETH, sehingga untuk menguji dan mengakrabkan diri dengan proses blockchain dipakai testnet. Testnet Ethereum yang digunakan saat ini adalah Sepolia.

| Buka  : menu MetaMask -> Networks; Aktif : Show test networks; Pilih : Sepolia |



| --- |





| Aspek | Public blockchain (mainnet) | Testnet Sepolia |



| --- | --- | --- |



| Cara memperoleh ETH | Membeli ETH secara nyata | Meminta token dari faucet (https://faucets.chain.link/) |



| Nilai ETH | ETH bernilai nyata | Tidak mempunyai nilai apa pun |



| Tujuan penggunaan | Transaksi sebenarnya | Menguji dan mengakrabkan diri dengan proses blockchain dan cryptocurrency |





![Gambar 13. Jaringan Sepolia aktif di MetaMask](dokumentasi/images/image13.png)

### 2.9 Menghubungkan wallet ke faucet Chainlink

Token ETH testnet diminta melalui faucet Chainlink dengan memilih Ethereum Sepolia dan memasukkan alamat Ethereum. Wallet kemudian dihubungkan ke situs faucet melalui MetaMask. Alamat wallet yang digunakan:

| Buka  : https://faucets.chain.link/; Pilih : Ethereum Sepolia -> Continue; Isi   : alamat Ethereum (account MetaMask) -> Connect; Pilih : MetaMask (setujui Terms of Service); Klik  : Connect (di jendela MetaMask) |



| --- |





![Gambar 14. Menghubungkan MetaMask ke faucet Chainlink](dokumentasi/images/image14.png)

### 2.10 Konfirmasi signature request dan meminta token

Faucet meminta signature untuk memastikan bahwa peminta token adalah pemilik wallet. Setelah signature dikonfirmasi, token diminta dengan Get Tokens dan ditunggu sampai proses pengiriman berhasil.

| Klik : Get tokens; Klik : Confirm (pada Signature request di MetaMask); Klik : Get Tokens -> tunggu sampai pengiriman berhasil |



| --- |





Jumlah token yang diterima:

![Gambar 15. Permintaan token Sepolia berhasil](dokumentasi/images/image15.png)

### 2.11 Memeriksa token di MetaMask

Token yang diterima diperiksa pada MetaMask dengan jaringan Sepolia. Wallet ini disimpan karena akan dipakai pada praktikum Smart Contracts berikutnya.

| Buka  : MetaMask (jaringan Sepolia); Lihat : saldo / daftar token pada account |



| --- |





Saldo setelah faucet:

![Gambar 16. Saldo token testnet di MetaMask](dokumentasi/images/image16.png)

## 3. Tugas

### 3.1 Tugas 1: Simpulan proses hash

Script hash pada bagian 1.1 telah dijalankan (Gambar 1). Tabel berikut merangkum hasil hash yang tercantum pada modul.

| Teks masukan | Panjang teks | Hash SHA-256 (sesuai modul) | Panjang hash |



| --- | --- | --- | --- |



| UTDI | 4 karakter | e26d7d497c24e33ca2027102df133770c250847dd64280218fb7cb38a5127e64 | 64 karakter |



| Fakultas Teknologi Informasi | 28 karakter | 55763386b23c14645c89874760dd19a42023e7b67b080e4d0d142ac82ef608fa | 64 karakter |





Hasil percobaan sendiri dibandingkan dengan modul: [ISI MANUAL].

Simpulan terkait hasil proses hash:

Panjang tetap. Teks 4 karakter maupun 28 karakter sama-sama menghasilkan hash 64 karakter heksadesimal (256 bit).

Deterministik. Teks yang sama selalu menghasilkan hash yang sama, sehingga hash dapat dipakai untuk memeriksa keaslian data.

Sensitif terhadap perubahan. Sifat SHA-256 membuat perubahan kecil pada masukan menghasilkan hash yang sama sekali berbeda.

Satu arah. Teks asli tidak dapat dihitung balik dari nilai hash-nya.

Dasar penguncian blok. Karena sifat-sifat tersebut, perubahan isi sebuah blok akan mengubah hash-nya sehingga kaitan dengan blok berikutnya terputus.

### 3.2 Tugas 2: Penjelasan source code

CoreBlockchain.py mendefinisikan struktur satu blok. Atribut dan metodenya dijelaskan pada tabel berikut.

| Atribut / metode | Penjelasan |



| --- | --- |



| idx | Nomor urut blok di dalam rantai (genesis bernomor 0). |



| timestamp | Waktu pembuatan blok dari time.time(), dalam detik sejak epoch. |



| data | Isi blok; pada demo berupa teks transaksi. |



| previous_hash | Hash blok sebelumnya. Atribut inilah yang menghubungkan blok menjadi rantai. |



| nonce | Number used only once. Di kode ini bernilai 0 dan tidak diubah karena belum ada proses mining (proof of work). |



| hash | Hash blok yang dihitung sekali saat objek dibuat dengan memanggil count_hash(). |



| count_hash() | Menggabungkan idx, timestamp, data, previous_hash, dan nonce menjadi satu string, mengubahnya ke bytes dengan encode(), lalu menghitung SHA-256 dan mengembalikan hasil heksadesimalnya. |





UtdiBlockchain.py mengelola kumpulan blok:

__init__() membuat list kosong chain, lalu langsung memanggil init_genesis_block().

init_genesis_block() membuat blok pertama dengan indeks 0, data "Blok Genesis / Awal", dan previous_hash "0". Komentar pada kode menyebut angka 9, tetapi nilai yang benar-benar dipakai adalah "0".

add_block(new_data) mengambil blok terakhir (self.chain[-1]), membuat blok baru dengan indeks len(self.chain) dan previous_hash berupa hash blok terakhir, lalu menambahkannya ke chain.

blockhain_demo_01.py memakai kedua kelas tersebut:

Membuat objek informatika_blockchain, yang otomatis berisi blok genesis.

Menambahkan dua blok transaksi: "Bambang transfer ke Zaky sebesar 5 koin" dan "Zaky transfer ke Didik sebesar 10 koin".

Melakukan perulangan pada chain untuk mencetak nomor blok, data, hash sebelumnya, dan hash sekarang, dipisahkan garis 40 karakter "-".

Secara keseluruhan, setiap blok baru menyimpan hash blok sebelumnya, dan hash tersebut ikut dihitung ke dalam hash blok baru. Jika data suatu blok diubah lalu hash-nya dihitung ulang, nilainya tidak akan cocok lagi dengan previous_hash pada blok berikutnya. Kode ini masih sederhana karena belum memiliki fungsi validasi rantai, proses mining dengan nonce, maupun jaringan antar-node.

### 3.3 Tugas 3 Nomor 1: Penjelasan istilah

| Istilah | Penjelasan | Contoh |



| --- | --- | --- |



| DApps (Decentralized Applications) | Aplikasi yang logika backend-nya berjalan sebagai smart contract di blockchain, bukan di server terpusat. Antarmukanya biasanya berupa web yang terhubung ke blockchain melalui wallet seperti MetaMask. | Uniswap, OpenSea |



| NFT (Non-Fungible Token) | Token unik yang tidak dapat dipertukarkan satu banding satu dengan token lain dan menjadi bukti kepemilikan aset digital tertentu. Di Ethereum, NFT umumnya mengikuti standar ERC-721 atau ERC-1155. | Karya seni digital, tiket, item game |



| DEX (Decentralized Exchange) | Bursa pertukaran aset kripto tanpa perantara terpusat. Pertukaran dijalankan smart contract langsung dari wallet pengguna, sehingga aset tidak dititipkan ke pihak bursa. | Uniswap, Curve |



| Tokenization | Proses merepresentasikan hak atas suatu aset, baik aset nyata maupun digital, sebagai token di blockchain. Token tersebut dapat dipecah menjadi bagian kecil, dipindahtangankan, dan dilacak riwayatnya. | Tokenisasi emas, properti, atau obligasi |



| Stablecoins | Token kripto yang nilainya dipatok ke aset yang stabil, umumnya dolar AS, agar tidak berfluktuasi seperti ETH. Penjaminnya dapat berupa cadangan uang fiat, aset kripto, atau mekanisme algoritmik. | USDC, USDT, DAI |





### 3.4 Tugas 3 Nomor 2: Peranti pengembangan DApps di Ethereum

Untuk membangun DApps di Ethereum, saya memilih kombinasi peranti berikut dengan Hardhat sebagai kerangka kerja utama.

| Peranti | Peran | Alasan dipilih |



| --- | --- | --- |



| Solidity | Bahasa pemrograman smart contract | Bahasa yang paling banyak dipakai di Ethereum, dengan dokumentasi, contoh, dan komunitas yang paling luas. |



| Remix IDE | IDE berbasis browser untuk prototipe | Tidak perlu instalasi, cocok untuk mencoba dan men-debug kontrak kecil sebelum dipindahkan ke proyek. |



| Hardhat | Kerangka kerja kompilasi, pengujian, dan deployment | Berbasis JavaScript/TypeScript sehingga satu ekosistem dengan frontend web, memiliki jaringan lokal untuk pengujian, pesan error dan stack trace yang jelas, serta banyak plugin (misalnya verifikasi kontrak). |



| OpenZeppelin Contracts | Pustaka smart contract standar | Menyediakan implementasi ERC-20, ERC-721, dan kontrol akses yang sudah diaudit, sehingga mengurangi risiko celah keamanan. |



| ethers.js | Pustaka penghubung frontend dengan blockchain | Ringan dan terintegrasi dengan Hardhat, dipakai untuk membaca data kontrak dan mengirim transaksi melalui MetaMask. |



| MetaMask dan testnet Sepolia | Wallet dan jaringan uji | Sudah disiapkan pada praktikum ini; ETH dari faucet dapat dipakai untuk deployment dan uji coba tanpa biaya nyata. |





Alasan utama memilih Hardhat adalah alur kerjanya yang lengkap: kontrak ditulis dengan Solidity, dikompilasi dan diuji di jaringan lokal Hardhat, lalu di-deploy ke Sepolia memakai account MetaMask. Frontend kemudian dibuat dengan ethers.js agar pengguna dapat berinteraksi dengan kontrak melalui MetaMask. Truffle dan Ganache tidak dipilih karena sudah dihentikan pengembangannya oleh Consensys. Foundry dapat menjadi alternatif jika pengujian ingin ditulis langsung dalam Solidity dan membutuhkan eksekusi yang sangat cepat, termasuk fuzz testing.

## 4. Kendala dan Solusi

Kendala yang ditemui selama praktikum dicatat pada tabel berikut.

| Kendala | Penyebab | Solusi |



| --- | --- | --- |



| Jaringan sepolia tidak ada |  | Penambahan secara manual jaringan sepolia dimetamask |





## 5. Kesimpulan

Sistem terdesentralisasi adalah konsep pendelegasian kontrol ke banyak node, blockchain adalah salah satu teknologi untuk mewujudkannya, dan Web 3.0 adalah visi Internet yang dibangun di atasnya.

SHA-256 menghasilkan hash 64 karakter heksadesimal yang deterministik, dan sifat ini menjadi dasar penguncian blok pada blockchain.

Pada UtdiBlockchain, setiap blok menyimpan hash blok sebelumnya, sehingga blok-blok saling terkunci mulai dari blok genesis.

Blockchain terbagi menjadi tipe public, private, dan consortium; praktikum ini memakai Ethereum sebagai public blockchain.

Account Ethereum dibuat dengan MetaMask dan diisi token dari faucet testnet Sepolia yang tidak bernilai, sebagai persiapan praktikum Smart Contracts.
