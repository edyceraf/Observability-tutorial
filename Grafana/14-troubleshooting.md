# 14. Troubleshooting dan Pengajaran Sebenar

**Prinsip utama:** kumpul bukti dahulu, baru ubah. Jangan restart servis secara rawak, kerana restart boleh memadam petunjuk yang anda perlukan.

## Kaedah 5 langkah

1. **Apa gejalanya?** Panel kosong? Container restart? Alert tidak sampai?
2. **Di mana ia putus?** Ikut aliran data: sumber → agen/exporter → rangkaian → NGINX → Prometheus/Loki → Grafana.
3. **Lihat log** komponen pada titik itu: `sudo docker logs NAMA --tail 50`, atau `sudo journalctl -u SERVIS -n 50`.
4. **Uji satu sambungan** dengan `curl`.
5. **Ubah satu perkara**, uji semula, dan catat apa yang diubah.

## Arahan diagnosis paling berguna

```sh
sudo docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'   # semua container dan status
sudo docker logs NAMA --tail 50                                         # log container
sudo docker inspect NAMA --format '{{json .State}}' | jq                # kenapa container mati
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health, lastError}'
curl -s http://localhost:3100/ready                                     # Loki sedia?
df -h /srv/monitoring; sudo du -sh /srv/monitoring/*                     # ruang disk
timedatectl                                                             # jam server
```

---

## Masalah lazim

### 1. Container sentiasa `Restarting`

```sh
sudo docker logs NAMA --tail 30
```

| Mesej | Punca | Penyelesaian |
|---|---|---|
| `permission denied` | Pemilik folder data salah | `chown` mengikut UID: Prometheus/Alertmanager `65534`, Loki `10001`, Grafana `472` |
| `yaml: line N` / `parsing YAML` | Indentasi salah (tab, jarak tidak sekata) | Semak dengan `promtool`, `amtool`, atau `loki -verify-config` |
| `address already in use` | Port sudah digunakan program lain | `sudo ss -ltnp \| grep :PORT` |

### 2. Target Prometheus `down`

| `lastError` | Maksud |
|---|---|
| `no such host` | Nama container salah, atau container tidak dalam network `monitoring` |
| `connection refused` | Hos dicapai tetapi tiada program mendengar di port itu (exporter mati) |
| `context deadline exceeded` | Paket disekat: firewall hos (ufw) atau firewall rangkaian |

### 3. Panel Grafana memaparkan "No data"

1. Salin pertanyaan panel ke **Explore**. Adakah ia memulangkan data?
2. Jika tidak, buang penapis satu persatu (contoh: buang `{host="db01"}`) untuk mencari label yang salah.
3. Semak julat masa (atas kanan). Data baharu tidak wujud untuk "Last 7 days" jika baru dipasang hari ini.

### 4. SSH terputus semasa `apt install`

**Kisah sebenar:** semasa memasang exporter pada server pangkalan data, sesi SSH terputus sejurus selepas `apt` selesai. Kebimbangan pertama ialah pangkalan data telah dimulakan semula. Siasatan menunjukkan `needrestart` telah memulakan semula **agen antivirus (EDR)**, yang memutuskan sambungan SSH. Pangkalan data tidak terjejas.

**Pengajaran:** sentiasa jalankan `apt` pada server penting dengan `sudo NEEDRESTART_SUSPEND=1 apt-get ...`, dan di dalam `tmux`. Selepas terputus, **semak dahulu** sebelum membuat apa-apa:

```sh
sudo mariadb -e "SHOW GLOBAL STATUS LIKE 'Uptime';"    # uptime panjang = DB tidak restart
journalctl --since "30 min ago" | grep -i needrestart
```

### 5. Skrip semakan memberi amaran palsu "exporter tidak menjawab"

**Kisah sebenar:** skrip semakan dengan `set -o pipefail` menjalankan `curl ... | grep -m1 metrik`. `grep -m1` berhenti selepas padanan pertama, `curl` menerima isyarat SIGPIPE dan keluar dengan kod ralat, lalu `pipefail` menganggap seluruh paip gagal walaupun exporter menjawab dengan baik.

**Pengajaran:** jangan gabungkan `grep -m1` dengan `pipefail` untuk semakan. Sebelum mempercayai pembetulan, **hasilkan semula pepijat dahulu**, kemudian buktikan pembetulan menghapuskannya.

### 6. Peta Grafana memaparkan "API KEY REQUIRED"

Basemap lalai panel Geomap memerlukan kunci API daripada penyedia jubin. Tukar **Basemap layer** kepada **OpenStreetMap** (`"type": "osm-standard"` dalam JSON). Ingat bahawa jubin dimuat oleh pelayar pengguna, jadi pelayar mesti boleh mencapai `tile.openstreetmap.org`.

### 7. Latency p95 menunjukkan berpuluh minit

Jika anda mengira masa respons daripada log NGINX (`$request_time`), sambungan **WebSocket** (status HTTP **101**) kekal terbuka sehingga berpuluh minit, dan masa itu bukan masa respons sebenar. Kecualikan status 101 dalam pertanyaan: `| status != "101"`.

### 8. Kadar ralat 4xx sangat tinggi

Sebelum menyalahkan monitoring, cari punca:

```text
topk(10, sum by (path, status) (count_over_time({container="nginx"} | status =~ "4.." [1h])))
```

**Kisah sebenar:** kadar 4xx hampir 80% ialah agen pengurusan cluster yang gagal berdaftar dan mencuba semula setiap beberapa saat. Itu masalah sebenar yang **didedahkan** oleh monitoring, bukan ralat monitoring. Belajar membezakan kedua-duanya.

### 9. `timestamp too old` dalam log Alloy

Loki menolak log yang lebih lama daripada `reject_old_samples_max_age` (7 hari dalam tutorial ini). Jika ia berlaku **sekali** selepas Alloy dimulakan semula (Alloy membaca semula log lama), abaikan. Jika **berterusan**, semak jam server (`timedatectl`) dan folder kedudukan Alloy (`/srv/monitoring/alloy`) wujud dan boleh ditulis.

### 9b. Log terbaru hilang selepas Loki dimulakan semula

**Kisah sebenar (semasa menguji tutorial ini):** log yang diterima beberapa saat sebelum Loki dimulakan semula hilang, walaupun Loki menjawab `HTTP 204` (diterima). Ujian ulangan mengesahkan:

| Cara henti Loki | Tanpa `flush_on_shutdown` | Dengan `flush_on_shutdown: true` |
|---|---|---|
| `docker restart` / `docker compose restart` | Hilang | Selamat |
| `docker stop` + `docker rm`, kemudian cipta semula | Hilang | Selamat |
| `docker rm -f` (bunuh serta-merta) | Tidak menentu | Hilang |

**Pengajaran:** tetapkan `ingester.wal.flush_on_shutdown: true` (bab 06), dan sentiasa hentikan Loki dengan `docker stop`, bukan `docker rm -f`.

### 10. Agen di server lain: `401` atau `x509`

| Ralat | Punca | Penyelesaian |
|---|---|---|
| `401 Unauthorized` | Kata laluan ingest salah | Semak fail kata laluan. Gunakan `printf`, bukan `echo`, untuk mengelak baris baharu tambahan. |
| `certificate signed by unknown authority` | Agen tidak mempunyai `ca.crt` yang betul | Salin semula `ca.crt` dari `monitor` |
| `certificate is valid for X, not Y` | Alamat yang digunakan agen tidak sama dengan SAN sijil | Gunakan alamat yang sama tepat (IP atau DNS) dengan sijil, atau jana semula sijil |

### 11. Port masih boleh dicapai walaupun ufw menyekatnya

Docker menulis peraturan iptables sendiri yang **memintas ufw**. Cara betul menutup port container: jangan terbitkannya (`-p`), atau ikat ke `127.0.0.1` (`-p 127.0.0.1:9090:9090`), seperti dalam bab 09.

### 12. Disk penuh

```sh
df -h /srv/monitoring
sudo du -sh /srv/monitoring/*
```

- Prometheus: kurangkan `--storage.tsdb.retention.time`, atau tambah `--storage.tsdb.retention.size=50GB`.
- Loki: kurangkan `retention_period`, dan cari punca log paling banyak:

```text
topk(10, sum by (container) (bytes_over_time({job="docker"}[1h])))
```

---

## Senarai semak sebelum digunakan di production

- [ ] Kata laluan admin Grafana ditukar, akaun bernama untuk setiap pentadbir (bukan berkongsi `admin`)
- [ ] Hanya port 80/443 (NGINX) terbuka ke rangkaian
- [ ] `ca.key`, `server.key`, `htpasswd` dan token tidak disimpan dalam Git
- [ ] Backup `/opt/monitoring` dan `/srv/monitoring/grafana` dijadualkan
- [ ] Tempoh simpanan metrik dan log dipersetujui (termasuk keperluan privasi untuk IP pengguna)
- [ ] Alert diuji (bab 08) dan sampai ke saluran sebenar (e-mel/Telegram)
- [ ] Tarikh luput sijil (`notAfter`) dicatat dalam kalendar pasukan
