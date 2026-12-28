# Panduan Deployment

Terakhir diperbarui: 28 Desember 2026.

Dokumen ini menjelaskan prosedur umum untuk men-deploy aplikasi ke satu host dengan Docker Compose dan reverse proxy, termasuk migrasi database, backup dan restore, serta rollback. Nilai yang bergantung pada lingkungan (domain, alamat IP, nama user, nama volume) ditulis sebagai placeholder berbentuk `<...>`.

## Status verifikasi

Setiap bagian diberi status supaya pembaca tahu mana yang sudah dijalankan dan mana yang masih rancangan.

- **Terverifikasi lokal**: sudah dijalankan di lingkungan produksi simulasi (WSL2 dan Docker Desktop, domain `*.localhost`, sertifikat TLS dari CA internal reverse proxy).
- **Rancangan**: disusun dari skrip dan dokumentasi resmi, belum pernah dijalankan.

Prosedur pada dokumen ini belum dijalankan di server publik. Bagian yang bergantung pada host publik (DNS, sertifikat TLS publik, firewall server, SSH dari CI) berstatus rancangan.

| Bagian | Status |
|---|---|
| 2. Prasyarat server | Rancangan |
| 3. Persiapan server pertama | Rancangan |
| 4. Konfigurasi `.env.production` | Terverifikasi lokal |
| 5. Deploy pertama | Terverifikasi lokal, termasuk deploy dari registry (26 Des 2026) |
| 6. Deploy rutin | Manual: terverifikasi lokal. Job otomatis: rancangan |
| 7. Migrasi produksi | Terverifikasi lokal |
| 8. Backup dan restore | Terverifikasi lokal (24 Des 2026) |
| 9. Rollback | Terverifikasi lokal (28 Des 2026) |
| 10. Verifikasi pasca-deploy | Sebagian terverifikasi lokal |
| 11. Troubleshooting | Berdasarkan pengalaman pengujian lokal |

## 1. Tujuan dan cakupan

Dokumen ini mencakup deploy ke satu host: reverse proxy yang menangani TLS, layanan aplikasi (backend dan frontend), database, dan volume untuk berkas yang diunggah pengguna. Image dibangun oleh pipeline CD di GitHub Actions, dipindai kerentanannya, lalu diterbitkan ke container registry privat dengan tag berupa SHA commit penuh (40 karakter).

Di luar cakupan: high availability, lebih dari satu host, monitoring lanjutan, dan pengelolaan infrastruktur inti.

Aturan dasar yang berlaku untuk seluruh prosedur:

- Hanya reverse proxy yang membuka port ke luar host (80 dan 443). Layanan aplikasi dan database tidak boleh mempublikasikan port.
- Volume yang menyimpan data (database, berkas unggahan, sertifikat TLS) adalah data nyata dan tidak boleh dihapus sembarangan.
- Volume berkas unggahan tetap berupa named volume, bukan bind mount, karena pemilik berkasnya diwarisi dari image.
- Volume sertifikat TLS bila dihapus memaksa penerbitan ulang sertifikat dan dapat terkena batas penerbitan dari penyedia sertifikat.

Konvensi perintah di dokumen ini:

- `dcp` adalah alias untuk Compose produksi. Alias ini hanya hidup selama sesi shell, jadi letakkan di `~/.bashrc` bila ingin permanen:

```bash
alias dcp='docker compose -f docker-compose.prod.yml --env-file .env.production'
```

- Perintah dijalankan dari direktori yang berisi `docker-compose.prod.yml` (di server: `<DIR_KERJA>`, misalnya `/opt/<NAMA_APLIKASI>`).

## 2. Prasyarat server

Status: rancangan.

- Arsitektur x86_64 (image dibangun untuk amd64).
- Minimal 2 vCPU dan 4 GB RAM. Dengan 2 GB RAM masih mungkin memakai swap, tetapi sangat sempit.
- Disk minimal 30 GB untuk lingkungan uji dan 40 GB atau lebih disarankan, karena image, data, backup, dan log akan menumpuk.
- Ubuntu 24.04, akses root atau sudo, dan akses SSH dengan key.
- IPv4 statis, port 80 dan 443 terbuka dari internet, dan sebuah domain yang bisa diarahkan ke server.

## 3. Persiapan server pertama

Status: rancangan. Langkah ini disusun dari praktik standar dan dokumentasi resmi.

### 3.1 Update dan user deploy

```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo adduser --disabled-password --gecos "" <USER_DEPLOY>
sudo install -d -m 700 -o <USER_DEPLOY> -g <USER_DEPLOY> /home/<USER_DEPLOY>/.ssh
```

Tempel **public key** (bukan private key) ke `/home/<USER_DEPLOY>/.ssh/authorized_keys`, lalu atur izin:

```bash
sudo chmod 600 /home/<USER_DEPLOY>/.ssh/authorized_keys
sudo chown <USER_DEPLOY>:<USER_DEPLOY> /home/<USER_DEPLOY>/.ssh/authorized_keys
```

Dari **sesi kedua**, pastikan login dengan key berhasil. Baru setelah itu nonaktifkan login password dan login root di `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `PermitRootLogin no`), lalu:

```bash
sudo systemctl reload ssh
```

Jangan menutup sesi pertama sebelum login dengan key terbukti berhasil.

### 3.2 Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

Catatan: Docker memasang aturan iptables sendiri sehingga port yang dipublikasikan container tidak disaring `ufw`. Karena itu aturan di bagian 1 (hanya reverse proxy yang mempublikasikan port) menjadi pengaman utama.

### 3.3 Docker

Pasang Docker Engine dan plugin Compose dengan mengikuti petunjuk resmi untuk Ubuntu (https://docs.docker.com/engine/install/ubuntu/), lalu:

```bash
sudo usermod -aG docker <USER_DEPLOY>
```

Login ulang sebagai `<USER_DEPLOY>`, kemudian periksa:

```bash
docker version
docker compose version
```

Perhatian keamanan: anggota grup `docker` setara dengan root pada host. Karena itu key SSH untuk CI (bagian 6) harus khusus untuk deploy dan tidak dipakai di tempat lain.

### 3.4 Swap (opsional, disarankan untuk RAM 4 GB)

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 3.5 Direktori kerja

```bash
sudo install -d -m 750 -o <USER_DEPLOY> -g <USER_DEPLOY> <DIR_KERJA>
```

Isi direktori ini setelah deploy pertama: berkas Compose produksi, konfigurasi reverse proxy, `scripts/`, `.env.production`, dan `backups/`.

### 3.6 DNS dan TLS

Buat A record `<DOMAIN>` yang mengarah ke `<IP_SERVER>`, tunggu propagasi, lalu periksa:

```bash
dig +short <DOMAIN>
```

Reverse proxy meminta sertifikat TLS secara otomatis untuk domain publik, dengan syarat DNS sudah benar dan port 80 dan 443 dapat dijangkau dari internet. Bagian ini belum diuji di host publik; di lingkungan lokal yang diuji, sertifikat berasal dari CA internal reverse proxy.

## 4. Konfigurasi `.env.production`

Status: terverifikasi lokal. Berkas ini berisi secret, ada di `.gitignore`, dan tidak boleh masuk git.

| Variabel | Fungsi |
|---|---|
| `DOMAIN` | Domain publik. Dipakai reverse proxy dan konfigurasi CORS. |
| `MYSQL_DATABASE` | Nama database. Diminta `restore.sh` sebagai konfirmasi. |
| `MYSQL_USER`, `MYSQL_PASSWORD` | User aplikasi. Password masuk ke URL koneksi database. |
| `MYSQL_ROOT_PASSWORD` | Dipakai backup dan restore. |
| `JWT_SECRET` | Penanda tangan token sesi. |
| `TAG` | Ditulis otomatis oleh `deploy.sh`. Jangan diubah manual. |

Pembuatan di server (secret acak, izin ketat, tanpa mencetak isinya):

```bash
cd <DIR_KERJA>
umask 077
{
  printf 'DOMAIN=%s\n' '<DOMAIN>'
  printf 'MYSQL_DATABASE=%s\n' '<NAMA_DB>'
  printf 'MYSQL_USER=%s\n' '<USER_DB>'
  printf 'MYSQL_PASSWORD=%s\n' "$(openssl rand -hex 24)"
  printf 'MYSQL_ROOT_PASSWORD=%s\n' "$(openssl rand -hex 24)"
  printf 'JWT_SECRET=%s\n' "$(openssl rand -hex 48)"
} > .env.production
chmod 600 .env.production
stat -c '%a' .env.production
```

Hasil `stat` harus `600`.

Aturan penting:

- Gunakan `openssl rand -hex`, bukan `-base64`. Password database disisipkan ke URL koneksi (`mysql://user:password@host/...`), sehingga karakter seperti `/`, `+`, `=`, `@`, atau `:` merusak URL.
- Jangan menimpa `.env.production` yang sudah ada. MySQL hanya menerapkan password dari environment saat volume masih kosong; mengubah nilainya setelah database terbentuk tidak mengubah password di database, dan aplikasi tidak akan bisa login.
- Mengganti `JWT_SECRET` membuat semua sesi aktif keluar.
- Jangan pakai `.env.production` dari laptop. Buat berkas baru dengan secret baru di server.

## 5. Deploy pertama

Status: terverifikasi lokal, termasuk deploy dari image registry dengan tag SHA (26 Desember 2026). Di host publik belum dijalankan.

### 5.1 Kirim berkas deploy ke server

Server tidak perlu meng-clone repo. Hanya berkas Compose produksi, konfigurasi reverse proxy, dan folder `scripts` yang dibutuhkan, dan semuanya harus berasal dari SHA yang sama dengan image. Dari clone lokal:

```bash
git archive <SHA> docker-compose.prod.yml Caddyfile scripts | ssh <USER_DEPLOY>@<HOST> 'tar xf - -C <DIR_KERJA>'
ssh <USER_DEPLOY>@<HOST> 'chmod +x <DIR_KERJA>/scripts/*.sh'
```

### 5.2 Login ke container registry

Image bersifat privat, jadi mesin yang menarik image memerlukan Personal Access Token (classic) dengan scope `read:packages` saja. Token classic dipakai karena registry belum menerima fine-grained token. Beri masa berlaku pendek, masukkan token tanpa meninggalkannya di riwayat shell, dan hapus token setelah tidak dipakai:

```bash
read -rsp "Token: " REGISTRY_PAT; echo
printf '%s' "$REGISTRY_PAT" | docker login ghcr.io -u <USERNAME_GITHUB> --password-stdin
unset REGISTRY_PAT
```

Gunakan username polos tanpa tanda `<` dan `>`. Pada shell, tanda itu dibaca sebagai pengalihan input, bukan sebagai bagian dari placeholder.

### 5.3 Jalankan deploy

`<SHA>` adalah commit penuh di `main` yang run CD-nya hijau, dan ketiga image bertag itu harus ada di registry. Keberadaannya dapat diperiksa sebelum deploy:

```bash
docker manifest inspect <REGISTRY>/<IMAGE>:<SHA> > /dev/null && echo ok
```

Lalu:

```bash
cd <DIR_KERJA>
./scripts/deploy.sh <SHA>
```

Urutan yang dikerjakan `deploy.sh`:

1. Memvalidasi tag dan mengambil kunci agar tidak ada dua deploy bersamaan.
2. `pull` image untuk tag tersebut (untuk tag `local`, image dibangun di mesin itu).
3. Menyalakan database dan menunggu sehat.
4. **Backup otomatis** sebelum migrasi.
5. Menjalankan migrasi (sekali jalan).
6. Menyalakan semua layanan dan menunggu sehat.
7. Memeriksa endpoint health pada `https://<DOMAIN>`.
8. Menulis `TAG=<SHA>` ke `.env.production`.

Bila langkah 5 sampai 7 gagal, skrip mencetak petunjuk rollback beserta path backup. Pada deploy pertama di host kosong tidak ada versi sebelumnya, jadi petunjuk "deploy ulang versi sebelumnya" tidak berlaku, dan arsip uploads dilewati karena volume belum ada (wajar).

Untuk mengembalikan stack lokal ke image yang dibangun di mesin sendiri setelah menguji deploy dari registry:

```bash
./scripts/deploy.sh local
```

### 5.4 Data awal (hanya sekali)

Data awal pengguna dimuat dengan perintah seed yang dijalankan satu kali setelah migrasi. Berkas data awal **tidak disertakan di image maupun di repo** karena berisi data nyata. Salin berkas itu ke server sementara (misalnya lewat `scp`), jalankan seed dengan bind mount read-only memakai `<PERINTAH_SEED>`, lalu hapus:

```bash
rm -f <PATH_BERKAS_DATA_AWAL>
```

Berkas data awal tidak disimpan di git.

## 6. Deploy rutin

Status: deploy manual terverifikasi lokal. Job deploy otomatis hanya rancangan dan tidak diimplementasikan, karena tidak bisa diuji tanpa host.

Deploy manual lewat SSH:

```bash
ssh <USER_DEPLOY>@<HOST>
cd <DIR_KERJA>
./scripts/deploy.sh <SHA>
```

Bila berkas Compose, konfigurasi reverse proxy, atau `scripts/` ikut berubah, kirim ulang dulu dengan perintah di bagian 5.1 memakai SHA yang sama.

### Rancangan job deploy

Deploy dipicu **manual** lewat `workflow_dispatch` dengan input `tag` berupa SHA penuh (divalidasi 40 karakter heksadesimal). Karena inputnya SHA, rollback sama dengan menjalankan ulang dengan SHA lama.

Prasyarat bila host sudah ada:

- Environment `production` di GitHub dengan *required reviewers* (persetujuan) dan pembatasan deployment branch ke `main`.
- Secret di environment tersebut: `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS`.
- Repository variable `DEPLOY_ENABLED=true`. Harus repository variable, bukan variable environment, karena kondisi `if` pada level job dievaluasi sebelum environment dibaca.
- Key SSH khusus CI:

```bash
ssh-keygen -t ed25519 -f <PATH_KEY> -C "ci-deploy" -N ""
```

Public key masuk ke `authorized_keys` user deploy; private key hanya dimasukkan ke secret GitHub. Isi `DEPLOY_KNOWN_HOSTS` dari `ssh-keyscan -t ed25519 <HOST>` dan cocokkan fingerprint-nya dengan yang tampil di konsol penyedia sebelum dipercaya.

- Berkas workflow harus ada di default branch agar tombol *Run workflow* muncul, dan job hanya berjalan bila dipicu dari `main`.

Alur: Actions, pilih workflow CD, *Run workflow* pada branch `main`, isi `tag` dengan SHA, tunggu persetujuan reviewer, job mengirim berkas deploy dan menjalankan `deploy.sh <SHA>` di server.

## 7. Migrasi produksi

Status: terverifikasi lokal (rehearsal, termasuk migrasi yang sengaja dibuat gagal).

Migrasi dijalankan oleh `deploy.sh` lewat image khusus migrasi **setelah** backup otomatis dan **sebelum** layanan baru dinyalakan. Prinsipnya:

- DDL MySQL tidak transaksional. Migrasi yang gagal di tengah dapat meninggalkan perubahan separuh jadi, sehingga backup sebelum migrasi wajib dan sudah diotomatiskan.
- Alat migrasi mencatat migrasi yang gagal dan menolak migrasi berikutnya sampai keadaan dipulihkan.
- Migrasi yang sudah berhasil di environment mana pun tidak boleh diedit; perubahan lanjutan dibuat sebagai migrasi baru. Migrasi yang gagal tidak pernah berhasil diterapkan, jadi boleh diperbaiki atau diganti sebelum di-deploy ulang.

### Bila migrasi gagal

1. `deploy.sh` berhenti sebelum tahap menyalakan layanan dan mencetak path backup. Aplikasi versi lama tidak dinyalakan ulang otomatis, jadi pastikan statusnya dengan `dcp ps`.
2. Pulihkan database ke keadaan sebelum migrasi:

```bash
./scripts/restore.sh <PATH_BACKUP>.sql.gz
```

Ketik nama database saat diminta. Ini menghapus database lalu memuat ulang dari backup (detail di bagian 8).

3. Perbaiki migrasi di repo lewat PR biasa, tunggu run CD hijau, lalu deploy SHA baru dengan `./scripts/deploy.sh <SHA_BARU>`.

Alternatif menandai migrasi sebagai dibalik secara manual belum diuji dan tidak dipakai di prosedur ini.

## 8. Backup dan restore

Status: terverifikasi lokal pada 24 Desember 2026 (lihat bagian 8.4).

### 8.1 Yang dicadangkan

`scripts/backup.sh` membuat dua berkas di `backups/` (izin `700`, tidak masuk git):

- `<PREFIKS>-<stempel>.sql.gz`: dump database (`--single-transaction`, `--routines`, `--triggers`, `utf8mb4`).
- `<PREFIKS>-<stempel>-uploads.tar.gz`: arsip volume berkas unggahan (dilewati bila volume belum ada).

Skrip menyimpan 7 set terbaru (`KEEP`, bisa diubah) dan menghapus yang lebih lama beserta pasangan uploads-nya. Perlu diingat bahwa `deploy.sh` juga memanggil backup di tiap deploy, sehingga deploy yang sering akan menggeser backup lama.

### 8.2 Backup manual dan terjadwal

```bash
cd <DIR_KERJA>
KEEP=14 ./scripts/backup.sh
```

Contoh cron harian (belum diuji di server; edit dengan `crontab -e` sebagai `<USER_DEPLOY>`):

```
0 2 * * * cd <DIR_KERJA> && KEEP=14 ./scripts/backup.sh >> <DIR_KERJA>/backups/cron.log 2>&1
```

### 8.3 Restore

`scripts/restore.sh` **menghapus database** lalu menggantinya dengan isi backup, dan mengganti isi volume berkas unggahan bila arsip pasangannya ada.

```bash
./scripts/restore.sh <PATH_BACKUP>.sql.gz
```

Skrip meminta nama database sebagai konfirmasi (opsi `-y` melewatinya untuk penggunaan non-interaktif). Skrip menyalakan database, menghentikan backend, memulihkan database dan berkas unggahan, lalu mengingatkan untuk menyalakan aplikasi kembali:

```bash
./scripts/deploy.sh <TAG_SAAT_INI>
```

`<TAG_SAAT_INI>` adalah nilai `TAG` di `.env.production` (`grep '^TAG=' .env.production`).

### 8.4 Prosedur verifikasi restore

Gunakan prosedur ini setiap kali ingin membuktikan bahwa backup benar-benar bisa dipulihkan. Idenya: ambil sidik jari data, backup, ubah keadaan, restore, lalu bandingkan sidik jari. Jalankan hanya dengan database menyala (tanpa backend dan reverse proxy) supaya tidak ada penulisan di tengah tes. `<VOLUME_UPLOADS>` adalah nama volume berkas unggahan (`docker volume ls`).

1. Nyalakan database dan ambil sidik jari awal:

```bash
dcp up -d --wait mysql
dcp exec -T mysql sh -c 'exec env MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysqldump -uroot --single-transaction --skip-dump-date --routines --triggers "$MYSQL_DATABASE"' | sha256sum | tee /tmp/db-before.txt
docker run --rm -v <VOLUME_UPLOADS>:/data:ro alpine:3 sh -c 'cd /data && find . -type f -exec sha256sum {} + | sort -k2' | tee /tmp/uploads-before.txt
docker run --rm -v <VOLUME_UPLOADS>:/data:ro alpine:3 sh -c 'find /data -exec stat -c "%u:%g" {} + | sort | uniq -c' | tee /tmp/owner-before.txt
```

2. Backup (dengan `KEEP` besar agar tidak ada backup lama yang terhapus), lalu salin pengaman di luar repo:

```bash
backup="$(KEEP=50 ./scripts/backup.sh)"
gzip -t "$backup" && echo "dump valid"
mkdir -p ~/backup-safety
cp "$backup" "${backup%.sql.gz}-uploads.tar.gz" ~/backup-safety/
```

3. Ubah keadaan dengan penanda:

```bash
dcp exec -T mysql sh -c 'exec env MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot "$MYSQL_DATABASE" -e "CREATE TABLE restore_marker (id INT); INSERT INTO restore_marker VALUES (1);"'
docker run --rm -v <VOLUME_UPLOADS>:/data alpine:3 sh -c 'echo marker > /data/restore-marker.txt'
```

4. Restore: `./scripts/restore.sh "$backup"`.

5. Bandingkan sidik jari. Database, berkas unggahan, dan pemilik file harus identik, dan tabel penanda harus hilang:

```bash
dcp exec -T mysql sh -c 'exec env MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysqldump -uroot --single-transaction --skip-dump-date --routines --triggers "$MYSQL_DATABASE"' | sha256sum > /tmp/db-after.txt
diff /tmp/db-before.txt /tmp/db-after.txt && echo "DATABASE IDENTIK"
dcp exec -T mysql sh -c 'exec env MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot -N "$MYSQL_DATABASE" -e "SHOW TABLES"' | grep -c restore_marker || true
docker run --rm -v <VOLUME_UPLOADS>:/data:ro alpine:3 sh -c 'cd /data && find . -type f -exec sha256sum {} + | sort -k2' > /tmp/uploads-after.txt
diff /tmp/uploads-before.txt /tmp/uploads-after.txt && echo "UPLOADS IDENTIK"
docker run --rm -v <VOLUME_UPLOADS>:/data:ro alpine:3 sh -c 'find /data -exec stat -c "%u:%g" {} + | sort | uniq -c' > /tmp/owner-after.txt
diff /tmp/owner-before.txt /tmp/owner-after.txt && echo "PEMILIK FILE IDENTIK"
```

6. Nyalakan aplikasi dengan `./scripts/deploy.sh <TAG_SAAT_INI>`, login, dan buka satu data yang punya lampiran. Hapus berkas sementara di `/tmp` setelah selesai.

Catatan hasil uji (lokal, 24 Desember 2026): dump valid, database identik, berkas unggahan identik, pemilik file identik, tabel penanda hilang, dan lampiran dapat dipratinjau dan diunduh setelah aplikasi dinyalakan kembali. Yang belum teruji: restore di server.

### 8.5 Salinan di luar server

Backup yang hanya ada di server yang sama ikut hilang bila disk atau server rusak. Salin backup secara berkala ke lokasi lain (misalnya `rsync` atau `scp` ke mesin terpisah). Belum diverifikasi; tentukan lokasi dan jadwalnya saat server sudah ada. Berkas backup berisi data nyata dan tidak disimpan di git.

## 9. Rollback

Status: terverifikasi lokal pada 28 Desember 2026, untuk kasus A dan kasus B (lihat hasil uji di akhir bagian ini). Belum dijalankan di host publik.

Prinsip: rollback adalah men-deploy ulang SHA sebelumnya. Tidak ada tag `latest`.

**Kasus A: versi baru bermasalah, skema database tidak berubah**

```bash
./scripts/deploy.sh <SHA_LAMA>
```

**Kasus B: versi baru menjalankan migrasi**

Migrasi tidak dibalik otomatis, jadi pulihkan database dari backup yang dibuat tepat sebelum migrasi (path-nya tercetak di keluaran `deploy.sh`), lalu deploy SHA lama:

```bash
./scripts/restore.sh <PATH_BACKUP>.sql.gz
./scripts/deploy.sh <SHA_LAMA>
```

Konsekuensinya: data yang ditulis setelah backup tersebut hilang. Pertimbangkan itu sebelum memilih kasus B.

Hal yang perlu disiapkan:

- Catat SHA yang sedang berjalan sebelum setiap deploy (tercetak sebagai `previous` oleh `deploy.sh`, dan tersimpan sebagai `TAG` di `.env.production`).
- Jangan menghapus paket atau versi lama di registry; rollback butuh image lama masih ada.
- Pada deploy pertama tidak ada versi sebelumnya, jadi rollback tidak berlaku.

### Hasil uji

Pengujian memakai dua SHA yang sama-sama berhasil melewati pipeline: SHA A sebagai versi lama dan SHA B sebagai versi baru. Isi aplikasi keduanya sama (hanya dokumentasi yang berbeda), tetapi tag image-nya berbeda, sehingga yang diuji adalah mekanisme perpindahan versi dan pemulihan data.

**Kasus A** (28 Desember 2026): stack berjalan di SHA A, sidik jari database diambil, lalu `deploy.sh` memasang SHA B dan kembali memasang SHA A. Hasilnya: `TAG` kembali ke SHA A, semua layanan sehat, health check lolos, sidik jari database identik dengan sebelum deploy, `deploy.sh` mencetak versi sebelumnya dengan benar di kedua langkah, dan lampiran masih dapat dibuka serta diunduh.

**Kasus B** (28 Desember 2026): SHA B dipasang sehingga backup otomatis dibuat sebelum migrasi, lalu sebuah tabel penanda ditulis ke database untuk mensimulasikan data yang masuk setelah deploy. Backup tersebut dipulihkan dengan `restore.sh`, kemudian SHA A dipasang. Hasilnya: tabel penanda hilang, sidik jari database identik dengan keadaan sebelum deploy SHA B, `TAG` kembali ke SHA A, dan lampiran masih dapat dibuka serta diunduh.

Batasan hasil uji: kedua SHA memakai skema database yang sama, sehingga kasus B menguji rantai backup, restore, dan deploy ulang dengan penanda data, bukan perubahan skema sungguhan. Perilaku migrasi yang berhasil dan migrasi yang gagal diuji terpisah (bagian 7). Pengujian di host publik belum dilakukan.

## 10. Verifikasi pasca-deploy

Status: sebagian terverifikasi lokal; HTTPS publik belum diuji.

Layanan dan health check:

```bash
dcp ps
curl -s https://<DOMAIN>/api/health
```

Semua layanan harus `healthy`, dan health check mengembalikan `"status":"ok"`. Pada lingkungan lokal dengan sertifikat CA internal, tambahkan `-k` dan `--resolve <DOMAIN>:443:127.0.0.1`.

Header dan sertifikat:

```bash
curl -sI https://<DOMAIN>/
openssl s_client -connect <DOMAIN>:443 -servername <DOMAIN> </dev/null 2>/dev/null | openssl x509 -noout -issuer -dates
```

Pastikan header keamanan ada (misalnya `Strict-Transport-Security`) dan sertifikat valid serta belum kedaluwarsa.

Port yang terbuka. Di server, hanya SSH, 80, dan 443 yang boleh mendengarkan dari luar host:

```bash
sudo ss -tlnp
```

Uji fungsional manual: login untuk setiap peran pengguna, buat data dengan lampiran, lalu pratinjau dan unduh lampirannya. Di DevTools, cookie sesi harus bertanda `HttpOnly` dan `Secure`, dan tidak boleh ada error CORS di konsol.

Simpan bukti (screenshot, keluaran perintah) secara privat, karena dapat memuat domain, alamat IP, atau nama user.

## 11. Troubleshooting

| Gejala | Penyebab umum | Tindakan |
|---|---|---|
| `pull access denied` atau `denied` saat `pull` | Belum login ke registry, token salah atau kedaluwarsa, atau SHA tidak ada di registry | Ulangi `docker login` (bagian 5.2). Pastikan run CD untuk SHA itu hijau. |
| `No such file or directory` saat `docker login` | Placeholder `<...>` ikut diketik, sehingga dibaca shell sebagai pengalihan input | Tulis username polos tanpa tanda kurung sudut. |
| `another deploy is already running` | Ada `deploy.sh` lain yang masih berjalan | Periksa `ps aux \| grep deploy.sh` dan tunggu. Berkas `.deploy.lock` sendiri tidak berbahaya. |
| Database tidak berjalan saat backup | Database belum menyala | `dcp up -d --wait mysql` |
| `Docker daemon is not reachable` | Docker mati, atau user belum masuk grup `docker` | Nyalakan Docker; login ulang setelah `usermod -aG docker`. |
| Health check gagal | Layanan belum sehat, DNS atau sertifikat bermasalah | `dcp logs --tail=100 backend caddy`; ikuti petunjuk rollback yang dicetak `deploy.sh`. |
| Situs mati setelah hanya sebagian layanan dibuat ulang | Reverse proxy tidak ikut dinyalakan | Gunakan `dcp up -d` tanpa menyebut nama layanan. |
| Build image gagal dengan `ECONNRESET` saat instalasi dependensi | Gangguan jaringan, bukan masalah lockfile | Ulangi build. |
| Pemindai kerentanan lokal: `context deadline exceeded` | Image besar, waktu habis | Ulangi dengan `--timeout 15m`. |
| Pemindai kerentanan di CI merah tanpa perubahan kode | Database kerentanan berubah harian | Naikkan versi paket terdampak atau tambahkan override dependensi, atau naikkan patch runtime. Berkas pengecualian (dengan alasan dan tanggal tinjau) hanya sebagai opsi terakhir. |
| Disk penuh | Image, log, atau backup menumpuk | `df -h`, `docker system df`, `docker image prune -f`. |

Larangan yang berlaku selalu:

- Jangan menjalankan `dcp down -v`, `docker volume prune`, atau `docker system prune --volumes`: perintah itu menghapus volume berisi data.
- Jangan menimpa `.env.production` yang sudah ada.
- Jangan mempublikasikan port layanan aplikasi atau database; hanya reverse proxy yang membuka port.
- Jangan memasukkan `.env.production`, `backups/`, atau berkas data awal ke git.
- Jangan menjalankan `npm audit fix --force`.