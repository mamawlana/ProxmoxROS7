# Panduan Deploy Mikhmon V3 (RouterOS 7) di Proxmox VE

Mikhmon V3 adalah aplikasi web berbasis PHP, sehingga **tidak perlu di-compile menjadi file binary**. Di dalam file zip asli terdapat file bawaan Windows (`MikhmonServer.exe` dan folder `php/` berisi `.dll`) yang tidak bisa berjalan langsung di Linux/Proxmox.

Paket ini sudah dibersihkan dari file Windows dan dilengkapi installer otomatis untuk **Proxmox LXC (Debian / Ubuntu)** maupun **Docker**.

## Cara 1 — LXC Container Debian/Ubuntu (Paling Ringan & Disarankan)

1. Di Proxmox VE, buat **LXC Container** baru:
   - Template: **Debian 12** atau **Ubuntu 22.04 / 24.04**
   - Spesifikasi minimum: 1 Core CPU, 512 MB RAM, 4–8 GB Disk
   - Network: pastikan mendapat IP yang bisa mengakses router MikroTik (port API `8728` / `8729`)
2. Upload file `MikhmonV3-RoS7-Proxmox.zip` ke dalam container (misal ke `/root/`), bisa lewat `scp` atau WinSCP.
3. Masuk ke Console LXC container, lalu jalankan:
   ```bash
   apt update && apt install -y unzip
   unzip /root/MikhmonV3-RoS7-Proxmox.zip -d /root/
   cd /root/MikhmonV3-RoS7-Proxmox
   bash install.sh
   ```
4. Buka browser dan akses alamat yang tampil setelah instalasi (`http://<IP-LXC>/`).
   - **Username default:** `mikhmon`
   - **Password default:** `1234`

*(Catatan: Anda juga bisa mengubah `date.timezone` di `/etc/php/*/apache2/conf.d/99-mikhmon.ini` jika zona waktu berbeda dari `Asia/Makassar` / WITA.)*

## Cara 2 — Menggunakan Docker (Jika sudah terpasang Docker di LXC/VM)

```bash
unzip MikhmonV3-RoS7-Proxmox.zip
cd MikhmonV3-RoS7-Proxmox
docker compose up -d --build
```
Akses di browser melalui `http://<IP-HOST>:8080/`.

## Catatan RouterOS 7
Sesuai catatan pada file asli (`Readme-Asli.txt`):
- Edit lalu **simpan ulang profile user** di Mikhmon agar script hapus voucher dan penyesuaian tanggal untuk laporan penjualan di RouterOS 7 aktif otomatis.
- Pastikan API MikroTik aktif (`/ip/service enable api`) dan dapat dijangkau dari IP LXC container.
