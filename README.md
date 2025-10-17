# 🐳 phpMyAdmin Docker Setup

Konfigurasi ini menjalankan **phpMyAdmin** menggunakan **Docker Compose** dengan pengaturan upload dan timeout yang lebih tinggi agar proses import database besar berjalan lancar.

---

## 📁 Struktur Proyek

```

.
├── docker-compose.yml
└── phpmyadmin-php.ini

````

---

## ⚙️ Deskripsi

Container ini menggunakan image resmi [`phpmyadmin/phpmyadmin`](https://hub.docker.com/r/phpmyadmin/phpmyadmin) dengan beberapa penyesuaian:

- **Upload limit** dinaikkan menjadi `100M` agar bisa import database besar.
- **Timeout & memory limit** diperpanjang untuk mencegah error `Could not load the progress of the import`.
- **Sesi PHP** disimpan di volume terpisah (`/sessions`) agar tidak hilang saat container restart.
- File konfigurasi tambahan (`phpmyadmin-php.ini`) dipasang ke container untuk override nilai bawaan PHP.

---

## 🧩 File: `docker-compose.yml`

```yaml
services:
  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: phpmyadmin
    restart: unless-stopped
    ports:
      - "8081:80"
    environment:
      # Konfigurasi koneksi ke database
      - PMA_HOST=172.17.0.1
      - PMA_PORT=3306
      - PMA_USER=docker
      - PMA_PASSWORD=password

      # Naikkan batas upload (upload_max_filesize & post_max_size)
      - UPLOAD_LIMIT=100M
    volumes:
      # Volume untuk menyimpan sesi PHP (agar tidak hilang di restart)
      - pma_sessions:/sessions

      # File konfigurasi PHP tambahan
      - ./phpmyadmin-php.ini:/usr/local/etc/php/conf.d/phpmyadmin.ini:ro

    networks:
      - default

networks:
  default:
    name: phpmyadmin-net

volumes:
  pma_sessions:
````

---

## ⚙️ File: `phpmyadmin-php.ini`

File ini berisi konfigurasi PHP tambahan untuk memperpanjang batas waktu dan memori eksekusi.

```ini
max_execution_time = 600
max_input_time = 600
memory_limit = 100M
; Baris di bawah ini redundant dengan UPLOAD_LIMIT tapi aman untuk konsistensi
post_max_size = 100M
upload_max_filesize = 100M
session.gc_maxlifetime = 7200
```

---

## 🚀 Cara Menjalankan

### 1. Jalankan container

```bash
docker compose up -d
```

### 2. Akses phpMyAdmin

Buka di browser:

```
http://localhost:8081
```

Login sesuai kredensial database yang kamu atur:

* **Host:** `172.17.0.1`
* **User:** `docker`
* **Password:** `password`

> Kamu bisa ubah `PMA_HOST`, `PMA_USER`, dan `PMA_PASSWORD` sesuai kebutuhan.

---

## 🧰 Tips Tambahan

* Jika kamu ingin menaikkan batas upload lebih tinggi (mis. 512 MB), ubah di dua tempat:

  * Environment: `UPLOAD_LIMIT=512M`
  * File `phpmyadmin-php.ini`: `post_max_size` dan `upload_max_filesize`
* Untuk update image phpMyAdmin ke versi terbaru:

  ```bash
  docker compose pull
  docker compose up -d --force-recreate
  ```

---

## 🧠 Catatan Teknis

* Variabel `UPLOAD_LIMIT` secara otomatis mengatur `upload_max_filesize` dan `post_max_size` di image resmi phpMyAdmin.
* File `phpmyadmin-php.ini` digunakan untuk override nilai lain seperti `max_execution_time` dan `memory_limit`.
* Volume `pma_sessions` mencegah sesi pengguna hilang saat container di-restart, sehingga proses impor tidak gagal.

---

## 🧾 Lisensi

Konfigurasi ini menggunakan image resmi phpMyAdmin yang berlisensi [GPL-2.0](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html).
File konfigurasi tambahan ini dapat digunakan dan dimodifikasi bebas untuk kebutuhan proyek kamu.
