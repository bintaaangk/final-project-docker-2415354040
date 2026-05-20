# Laporan Hasil Praktikum: Final Project Aplikasi Berbasis Container

## Identitas Mahasiswa

- **Nama:** Bintang Kurniawan
- **NIM:** 2415354040
- **Kelas/Rombel:** 4D TRPL / Semester 4
- **Tanggal Praktikum:** 20 Mei 2026

---

## Teknologi & Tools yang Digunakan

- **Sistem Operasi:** Windows 11
- **Containerization:** Docker Desktop & Docker Compose, Docker Hub
- **Bahasa Pemrograman / Framework:** Node.js (Express)
- **Database:** MySQL
- **Tools Lain:** VS Code, Thunder Client (Ekstensi Pengganti Postman)

---

## Langkah-Langkah Praktikum & Dokumentasi

### 1. Pengujian Docker Compose, Volume, Network, Container
Pengujian pertama dilakukan dengan menyiapkan *source code* aplikasi dan `Dockerfile`, kemudian menjalankan perintah `docker compose up -d --build` untuk membangun *image* dan menjalankan *service* aplikasi serta database secara bersamaan di *background*. Docker Compose secara otomatis membuat *Network* agar kedua *service* bisa saling berkomunikasi, serta membuat *Volume* (`db_data`) untuk menyimpan data MySQL secara permanen. 

Status *container* kemudian diverifikasi menggunakan perintah `docker ps` untuk memastikan container `node_app` dan `mysql_db` berstatus *Up*.

**Dokumentasi/Screenshot:**
![Struktur Folder dan File](img/screenshot-struktur.png)
![Proses Build Docker Compose](img/screenshot-build.png)
![Status Container Running](img/screenshot-docker-ps.png)

---

### 2. Pengujian Endpoint -> Request dan Response (Browser, Postman)
Pengujian endpoint REST API (CRUD) dilakukan menggunakan ekstensi Thunder Client di VS Code untuk memastikan aplikasi terhubung dengan database MySQL dengan baik. Pengujian meliputi seluruh metode yang diwajibkan:

**Dokumentasi/Screenshot:**

**A. Testing POST (Create Data - Menambahkan User Baru):**
![Hasil POST Endpoint](img/screenshot-post.png)

**B. Testing GET (Read Data - Menampilkan Daftar User):**
![Hasil GET Endpoint](img/screenshot-get.png)

**C. Testing PUT (Update Data - Mengubah Data User):**
![Hasil PUT Endpoint](img/screenshot-put.png)

**D. Testing DELETE (Delete Data - Menghapus Data User):**
![Hasil DELETE Endpoint](img/screenshot-delete.png)

---

### 3. Pengujian upload ke Docker Hub
Setelah *image* aplikasi Node.js berhasil berjalan dengan baik di lokal (*localhost*), *image* tersebut kemudian diberi label versi menggunakan perintah `docker tag` dan diunggah (*push*) ke *repository* Docker Hub agar dapat diakses atau di-*pull* dari perangkat atau *server* lain.

**Dokumentasi/Screenshot:**
![Proses Push ke Docker Hub](img/screenshot-push-dockerhub.png)

---

### 4. Pengujian lainnya yang diperlukan
Sebagai pengujian tambahan yang esensial dalam orkestrasi Docker, dilakukan proses penghentian seluruh *service* dan penghapusan *network* yang dibuat oleh Docker Compose secara aman. Pengujian ini menggunakan perintah `docker compose down` untuk memastikan bahwa manajemen *lifecycle container* berjalan dengan baik, sementara data database tetap aman tersimpan di dalam *volume*.

**Dokumentasi/Screenshot:**
![Proses Compose Down](img/screenshot-compose-down.png)

---

## Kesimpulan
Praktikum Modul 06 ini berhasil diselesaikan dengan mengimplementasikan arsitektur *multi-container* menggunakan Node.js dan MySQL. Melalui Docker Compose, integrasi *Network* dan *Volume* dapat dilakukan secara otomatis sehingga mempermudah *deployment*. Seluruh fungsionalitas CRUD pada endpoint API berhasil merespons *request* dengan baik. 

Kendala kecil yang sempat muncul selama praktikum adalah *race condition* di mana aplikasi Node.js melakukan proses inisialisasi sebelum database MySQL benar-benar siap menerima koneksi (meskipun sudah menggunakan `depends_on`). Hal ini berhasil diatasi dengan me-*restart container* aplikasi terkait. Selain itu, pendistribusian *image* ke Docker Hub dan proses pembersihan *environment* (*compose down*) juga berhasil dilakukan tanpa error.