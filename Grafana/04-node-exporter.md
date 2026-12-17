# 04. node-exporter (Metrik Server)

**Tujuan:** Prometheus mengumpul metrik CPU, RAM, disk dan rangkaian server `monitor`.
**Masa:** 10 minit.

## Konsep ringkas

Prometheus tidak tahu cara membaca CPU atau disk. **Exporter** ialah program kecil yang membaca maklumat itu dan memaparkannya dalam format Prometheus di `/metrics`. `node-exporter` ialah exporter untuk server Linux.

---

## Langkah 1: Jalankan node-exporter

```bash
sudo docker run -d --name node-exporter \
  --network monitoring \
  --restart unless-stopped \
  --pid host \
  -v /:/host:ro,rslave \
  prom/node-exporter:v1.8.2 \
  --path.rootfs=/host
```

| Pilihan | Maksud |
|---|---|
| `--pid host` | Lihat proses server sebenar, bukan proses dalam container sahaja |
| `-v /:/host:ro,rslave` | Akses baca sahaja ke seluruh sistem fail server, supaya saiz disk sebenar boleh dibaca |
| `--path.rootfs=/host` | Beritahu node-exporter bahawa root server berada di `/host` |

Tiada `-p`: port 9100 **tidak** dibuka ke rangkaian. Prometheus mencapainya melalui network Docker `monitoring` menggunakan nama `node-exporter`.

## Langkah 2: Semak node-exporter

```bash
sudo docker ps --filter name=node-exporter
sudo docker run --rm --network monitoring curlimages/curl:8.11.1 -s http://node-exporter:9100/metrics | grep -E '^node_(load1|memory_MemTotal_bytes) '
```

**Dijangka:**

```text
node_load1 0.12
node_memory_MemTotal_bytes 4.10123e+09
```

Arahan kedua menjalankan container `curl` sementara **di dalam** network `monitoring`, untuk membuktikan bahawa nama `node-exporter` boleh dicapai seperti yang akan dilakukan oleh Prometheus.

## Langkah 3: Tambah target ke Prometheus

Tulis semula `prometheus.yml` dengan job baharu `node`:

```bash
sudo tee /opt/monitoring/prometheus/prometheus.yml > /dev/null <<'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  # Metrik server monitor (node-exporter dalam Docker)
  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
        labels:
          host: monitor
EOF
```

**Label `host: monitor`** ialah label tambahan yang kita letak sendiri. Ia memudahkan penapisan apabila ada banyak server kemudian.

## Langkah 4: Semak dan muat semula (tanpa restart)

```bash
sudo docker run --rm -v /opt/monitoring/prometheus:/etc/prometheus:ro \
  --entrypoint promtool prom/prometheus:v3.1.0 check config /etc/prometheus/prometheus.yml

curl -s -X POST http://localhost:9090/-/reload && echo "Reload dihantar"
sleep 20
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'
```

**Dijangka:** dua target, `prometheus` dan `node`, kedua-duanya `"up"`.

## Langkah 5: Pertanyaan berguna (UI Prometheus → Query)

```text
# Peratus CPU digunakan
100 - (avg by (host) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Peratus RAM digunakan
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Peratus disk root digunakan
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100

# Trafik rangkaian masuk (bait sesaat)
rate(node_network_receive_bytes_total{device!="lo"}[5m])
```

Cuba setiap satu dan tukar ke tab **Graph**.

---

✅ **Semakan bab 04**

- [ ] Target `node` berstatus `up`
- [ ] Pertanyaan RAM memaparkan peratus yang munasabah

**Jika gagal:**

| Gejala | Punca dan penyelesaian |
|---|---|
| Target `node` `down` dengan `no such host` | Container node-exporter tidak dalam network `monitoring`. `sudo docker rm -f node-exporter` dan ulang langkah 1. |
| Ralat `path / is mounted on / but it is not a shared or slave mount` | Berlaku pada sesetengah persekitaran (contoh Docker Desktop). Buang `,rslave` daripada `-v /:/host:ro,rslave`. |

Seterusnya: [05-grafana.md](05-grafana.md)
