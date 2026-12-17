# 03. Prometheus

**Tujuan:** Prometheus berjalan dalam Docker, memantau dirinya sendiri, dan anda menjalankan pertanyaan PromQL pertama.
**Masa:** 15 minit.

## Konsep ringkas

- Prometheus ialah **pangkalan data siri masa** (time series): setiap metrik ialah nombor + masa + label.
- Ia **menarik (scrape)** metrik daripada setiap *target* melalui HTTP (`http://target/metrics`) mengikut jadual.
- Contoh satu metrik: `up{job="prometheus", instance="localhost:9090"} 1`. Di sini `up` ialah nama metrik, `job` dan `instance` ialah label, dan `1` ialah nilai (1 = target hidup, 0 = mati).
- **PromQL** ialah bahasa pertanyaan untuk membaca metrik.

---

## Langkah 1: Cipta folder

```bash
sudo mkdir -p /opt/monitoring/prometheus/rules /opt/monitoring/prometheus/targets
sudo mkdir -p /srv/monitoring/prometheus
sudo chown -R 65534:65534 /srv/monitoring/prometheus
ls -ln /srv/monitoring
```

**Kenapa `65534`?** Container Prometheus berjalan sebagai pengguna `nobody` (UID 65534), bukan root. Folder data mesti dimiliki pengguna ini, jika tidak Prometheus gagal menulis dan container akan restart berulang kali.

## Langkah 2: Tulis fail konfigurasi

```bash
sudo tee /opt/monitoring/prometheus/prometheus.yml > /dev/null <<'EOF'
# Konfigurasi Prometheus
global:
  scrape_interval: 15s       # tarik metrik setiap 15 saat
  evaluation_interval: 15s   # nilai peraturan alert setiap 15 saat

scrape_configs:
  # Prometheus memantau dirinya sendiri
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]
EOF

cat /opt/monitoring/prometheus/prometheus.yml
```

## Langkah 3: Semak konfigurasi sebelum dijalankan

Imej Prometheus membawa alat `promtool` untuk menyemak fail konfigurasi. Biasakan diri menyemak **sebelum** menjalankan.

```bash
sudo docker run --rm -v /opt/monitoring/prometheus:/etc/prometheus:ro \
  --entrypoint promtool prom/prometheus:v3.1.0 \
  check config /etc/prometheus/prometheus.yml
```

**Dijangka:**

```text
Checking /etc/prometheus/prometheus.yml
 SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax
```

Jika ada ralat (biasanya jarak/indentasi YAML), betulkan fail dan semak semula.

## Langkah 4: Jalankan Prometheus

```bash
sudo docker run -d --name prometheus \
  --network monitoring \
  --restart unless-stopped \
  --user 65534:65534 \
  -p 9090:9090 \
  -v /opt/monitoring/prometheus:/etc/prometheus:ro \
  -v /srv/monitoring/prometheus:/prometheus \
  prom/prometheus:v3.1.0 \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --storage.tsdb.retention.time=15d \
  --web.enable-lifecycle \
  --web.enable-remote-write-receiver
```

**Penerangan setiap baris:**

| Pilihan | Maksud |
|---|---|
| `-d` | Jalankan di latar belakang |
| `--name prometheus` | Nama container (juga nama yang digunakan oleh container lain untuk memanggilnya) |
| `--network monitoring` | Sambung ke network yang dicipta dalam bab 02 |
| `--restart unless-stopped` | Mula semula secara automatik jika container mati atau server reboot |
| `--user 65534:65534` | Jalankan sebagai `nobody`, bukan root |
| `-p 9090:9090` | Buka UI Prometheus di port 9090 (sementara untuk pembelajaran; ditutup dalam bab 09) |
| `-v .../prometheus:/etc/prometheus:ro` | Konfigurasi, baca sahaja (`ro`) |
| `-v /srv/.../prometheus:/prometheus` | Data metrik |
| `--storage.tsdb.retention.time=15d` | Simpan metrik 15 hari |
| `--web.enable-lifecycle` | Benarkan muat semula konfigurasi tanpa restart (`/-/reload`) |
| `--web.enable-remote-write-receiver` | Benarkan sistem lain **menolak** metrik ke sini (digunakan dalam bab 11) |

## Langkah 5: Semak

```bash
sudo docker ps --filter name=prometheus
sleep 5
sudo docker logs prometheus 2>&1 | tail -5
curl -s http://localhost:9090/-/ready
```

**Dijangka:**

```text
... Up 10 seconds   0.0.0.0:9090->9090/tcp   prometheus
... msg="Server is ready to receive web requests."
Prometheus Server is Ready.
```

Semak target melalui API (tunggu sehingga scrape pertama selesai):

```bash
sleep 15
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'
```

**Dijangka:** `"health": "up"` untuk job `prometheus`. Jika memaparkan `"unknown"`, scrape pertama belum berlaku. Tunggu 15 saat dan ulang.

## Langkah 6: Buka UI dan pertanyaan pertama

Dalam pelayar: `http://HUB_IP:9090` (contoh `http://192.168.1.10:9090`).

1. **Status → Target health**: job `prometheus` berstatus **UP**.
2. Klik **Query**, taip pertanyaan di bawah satu persatu, dan tekan **Execute**:

| Pertanyaan | Maksud |
|---|---|
| `up` | Semua target: 1 = hidup, 0 = mati |
| `prometheus_tsdb_head_series` | Bilangan siri metrik yang sedang disimpan |
| `rate(prometheus_http_requests_total[5m])` | Kadar permintaan HTTP sesaat ke Prometheus, purata 5 minit |

Klik tab **Graph** untuk melihat nilai sepanjang masa.

> **Konsep `rate()`:** banyak metrik ialah *counter* (sentiasa naik, contohnya jumlah permintaan sejak mula). `rate(...[5m])` menukarnya kepada "berapa sesaat" dalam 5 minit terakhir. Inilah yang biasanya anda mahu lihat dalam graf.

---

✅ **Semakan bab 03**

- [ ] `curl -s http://localhost:9090/-/ready` memaparkan `Prometheus Server is Ready.`
- [ ] UI di `http://HUB_IP:9090` boleh dibuka dan `up` memaparkan nilai 1

**Jika gagal:**

| Gejala | Punca dan penyelesaian |
|---|---|
| `docker ps` memaparkan `Restarting` | `sudo docker logs prometheus`. Jika `permission denied`: ulang `chown` dalam langkah 1. |
| `Conflict. The container name "/prometheus" is already in use` | Container lama masih wujud: `sudo docker rm -f prometheus`, kemudian ulang langkah 4. Data tidak hilang. |
| Pelayar tidak dapat membuka port 9090 | Uji `curl localhost:9090/-/ready` di server. Jika berjaya di server, punca ialah firewall rangkaian/VM. |

Seterusnya: [04-node-exporter.md](04-node-exporter.md)
