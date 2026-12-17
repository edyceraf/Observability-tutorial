# 13. Satukan Semua dengan Docker Compose

**Tujuan:** tujuh arahan `docker run` yang panjang digantikan dengan satu fail `compose.yaml`. Satu arahan menghidupkan, mengemas kini atau menghentikan keseluruhan sistem.
**Masa:** 20 minit.
**Prasyarat:** bab 01 hingga 09 (dan bab 12 jika anda memasang GeoIP).

## Kenapa sekarang, bukan dari awal?

Dengan `docker run`, anda telah melihat **setiap** pilihan dan faham fungsinya. Compose hanya menulis pilihan yang sama dalam format YAML. Dalam persekitaran sebenar, Compose lebih baik kerana:

- Konfigurasi lengkap dalam satu fail yang boleh disimpan dalam Git.
- `docker compose up -d` mencipta semula hanya container yang berubah.
- Tiada risiko tertinggal satu pilihan semasa mencipta semula container.

## Perbandingan `docker run` dan Compose

| `docker run` | `compose.yaml` |
|---|---|
| `--name prometheus` | `container_name: prometheus` |
| `--restart unless-stopped` | `restart: unless-stopped` |
| `--user 65534:65534` | `user: "65534:65534"` |
| `-p 127.0.0.1:9090:9090` | `ports: ["127.0.0.1:9090:9090"]` |
| `-v /a:/b:ro` | `volumes: ["/a:/b:ro"]` |
| `-e NAMA=nilai` | `environment: { NAMA: nilai }` |
| arahan selepas nama imej | `command: [...]` |
| `--network monitoring` | `networks:` (di hujung fail) |

---

## Langkah 1: Tulis `compose.yaml`

```bash
sudo tee /opt/monitoring/compose.yaml > /dev/null <<'EOF'
# Sistem monitoring makmal: semua servis dalam satu fail.
# Konfigurasi di /opt/monitoring, data di /srv/monitoring.
name: monitoring

services:
  prometheus:
    image: prom/prometheus:v3.1.0
    container_name: prometheus
    restart: unless-stopped
    user: "65534:65534"
    ports: ["127.0.0.1:9090:9090"]
    volumes:
      - /opt/monitoring/prometheus:/etc/prometheus:ro
      - /srv/monitoring/prometheus:/prometheus
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=15d
      - --web.enable-lifecycle
      - --web.enable-remote-write-receiver

  node-exporter:
    image: prom/node-exporter:v1.8.2
    container_name: node-exporter
    restart: unless-stopped
    pid: host
    volumes:
      - /:/host:ro,rslave
    command: ["--path.rootfs=/host"]

  alertmanager:
    image: prom/alertmanager:v0.28.0
    container_name: alertmanager
    restart: unless-stopped
    user: "65534:65534"
    ports: ["127.0.0.1:9093:9093"]
    volumes:
      - /opt/monitoring/alertmanager:/etc/alertmanager:ro
      - /srv/monitoring/alertmanager:/alertmanager
    command:
      - --config.file=/etc/alertmanager/alertmanager.yml
      - --storage.path=/alertmanager

  loki:
    image: grafana/loki:3.3.2
    container_name: loki
    restart: unless-stopped
    user: "10001:10001"
    ports: ["127.0.0.1:3100:3100"]
    volumes:
      - /opt/monitoring/loki:/etc/loki:ro
      - /srv/monitoring/loki:/loki
    command: ["-config.file=/etc/loki/loki-config.yaml"]

  alloy:
    image: grafana/alloy:v1.5.1
    container_name: alloy
    restart: unless-stopped
    ports: ["127.0.0.1:12345:12345"]
    volumes:
      - /opt/monitoring/alloy/config.alloy:/etc/alloy/config.alloy:ro
      - /opt/monitoring/alloy/geoip:/geoip:ro          # bab 12 (folder kosong jika tiada GeoIP)
      - /srv/monitoring/alloy:/var/lib/alloy/data
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /var/log/journal:/var/log/journal:ro
      - /run/log/journal:/run/log/journal:ro
      - /etc/machine-id:/etc/machine-id:ro
    command:
      - run
      - --server.http.listen-addr=0.0.0.0:12345
      - --storage.path=/var/lib/alloy/data
      - /etc/alloy/config.alloy
    depends_on: [loki]

  grafana:
    image: grafana/grafana:11.4.0
    container_name: grafana
    restart: unless-stopped
    user: "472:472"
    environment:
      GF_SERVER_ROOT_URL: https://${HUB_IP}/
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_ANALYTICS_REPORTING_ENABLED: "false"
      GF_ANALYTICS_CHECK_FOR_UPDATES: "false"
    volumes:
      - /opt/monitoring/grafana/provisioning:/etc/grafana/provisioning:ro
      - /opt/monitoring/grafana/dashboards:/etc/grafana/dashboards:ro
      - /srv/monitoring/grafana:/var/lib/grafana
    depends_on: [prometheus, loki]

  nginx:
    image: nginx:1.27-alpine
    container_name: nginx
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - /opt/monitoring/nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - /opt/monitoring/nginx/certs:/etc/nginx/certs:ro
      - /opt/monitoring/nginx/htpasswd:/etc/nginx/htpasswd:ro
    depends_on: [grafana, prometheus, loki]

# Gunakan network "monitoring" yang telah dicipta dalam bab 02
networks:
  default:
    name: monitoring
    external: true
EOF
```

`${HUB_IP}` dibaca daripada fail `.env` dalam folder yang sama. Cipta fail itu:

```bash
echo "HUB_IP=$HUB_IP" | sudo tee /opt/monitoring/.env
sudo mkdir -p /opt/monitoring/alloy/geoip
```

## Langkah 2: Semak fail

```bash
cd /opt/monitoring
sudo docker compose config --quiet && echo "compose.yaml sah"
sudo docker compose config | grep GF_SERVER_ROOT_URL
```

**Dijangka:** `compose.yaml sah` dan `GF_SERVER_ROOT_URL: https://192.168.1.10/` (IP anda).

## Langkah 3: Tukar dari `docker run` ke Compose

Container lama perlu dipadam dahulu kerana nama container sama. **Data tidak hilang** (ia di `/srv/monitoring`).

```bash
sudo docker stop nginx grafana alloy loki alertmanager node-exporter prometheus
sudo docker rm nginx grafana alloy loki alertmanager node-exporter prometheus
cd /opt/monitoring
sudo docker compose up -d
```

## Langkah 4: Semak

```bash
for i in $(seq 1 24); do
  curl -s http://localhost:3100/ready | grep -qx ready && break
  echo "Menunggu Loki... ($i)"; sleep 5
done
cd /opt/monitoring
sudo docker compose ps
curl -s http://localhost:9090/-/ready
curl -s http://localhost:3100/ready
curl -s -o /dev/null -w "Grafana melalui NGINX: %{http_code}\n" --cacert /opt/monitoring/nginx/certs/ca.crt https://$HUB_IP/
```

**Dijangka:** 7 servis `running`, `Prometheus Server is Ready.`, `ready`, dan `Grafana melalui NGINX: 302`. Log masuk ke Grafana: dashboard, kata laluan dan data sejarah masih ada.

## Arahan harian Compose

Jalankan dari folder `/opt/monitoring`:

| Arahan | Fungsi |
|---|---|
| `sudo docker compose ps` | Status semua servis |
| `sudo docker compose logs -f grafana` | Ikuti log satu servis (`Ctrl+C` untuk keluar) |
| `sudo docker compose restart loki` | Mulakan semula satu servis |
| `sudo docker compose up -d` | Selepas menukar `compose.yaml`: cipta semula **hanya** servis yang berubah |
| `sudo docker compose pull && sudo docker compose up -d` | Naik taraf selepas menukar versi imej dalam fail |
| `sudo docker compose down` | Hentikan dan padam semua container (data kekal) |

## Naik taraf versi dengan selamat

1. Baca nota keluaran (*release notes*) versi baharu, terutamanya bahagian *breaking changes*.
2. Backup data: `sudo tar czf /root/monitoring-backup-$(date +%F).tgz /opt/monitoring /srv/monitoring/grafana`
3. Tukar versi imej dalam `compose.yaml` (contoh `grafana/grafana:11.4.0` → versi baharu).
4. `sudo docker compose pull grafana && sudo docker compose up -d grafana`
5. Semak log dan dashboard. Jika bermasalah, kembalikan versi lama dalam fail dan ulang langkah 4.

---

✅ **Semakan bab 13**

- [ ] `sudo docker compose ps` memaparkan 7 servis `running`
- [ ] Grafana melalui HTTPS berfungsi dan data lama masih ada

Seterusnya: [14-troubleshooting.md](14-troubleshooting.md)
