# 12. GeoIP: Peta Lokasi Pelawat daripada Log NGINX (Pilihan)

**Tujuan:** setiap baris log akses NGINX ditambah maklumat negara, bandar dan koordinat berdasarkan IP pelawat, kemudian dipaparkan pada peta di Grafana.
**Masa:** 30 minit.
**Prasyarat:** bab 01 hingga 09.

## Konsep ringkas

```text
NGINX log:  8.8.8.8 - - [17/Dec/2026:10:00:00 +0800] "GET / HTTP/2.0" 302 ...
                |
Alloy:      regex -> client_ip=8.8.8.8, status=302
            geoip -> negara=United States, bandar=..., lat/long
                |
Loki:       baris log + "structured metadata" (geoip_country_name, ...)
                |
Grafana:    peta (Geomap) + 10 negara teratas
```

| Konsep | Maksud |
|---|---|
| **Pangkalan data GeoIP** | Fail `.mmdb` yang memetakan julat IP kepada lokasi. Kita gunakan **DB-IP City Lite** (percuma, lesen CC BY 4.0, perlu sebut "IP Geolocation by DB-IP"). |
| **Structured metadata** | Medan tambahan pada setiap baris log yang **boleh ditapis** tetapi **bukan label**. IP dan bandar mempunyai terlalu banyak nilai unik untuk dijadikan label Loki. |
| **IP peribadi** | IP dalaman (`10.x`, `172.16-31.x`, `192.168.x`) tiada lokasi. Pelawat dari LAN tidak muncul di peta. |

> **Privasi:** IP pelawat ialah data peribadi (contohnya di bawah PDPA Malaysia). Dalam persekitaran sebenar, tetapkan tempoh simpanan log yang dipersetujui organisasi.

---

## Langkah 1: Muat turun pangkalan data GeoIP

Fail baharu diterbitkan setiap bulan. Arahan ini mencuba bulan semasa, kemudian bulan lepas.

```bash
sudo mkdir -p /opt/monitoring/alloy/geoip
cd /opt/monitoring/alloy/geoip
for M in $(date -u +%Y-%m) $(date -u -d "-1 month" +%Y-%m); do
  if sudo curl -fsSL -o dbip-city-lite.mmdb.gz "https://download.db-ip.com/free/dbip-city-lite-$M.mmdb.gz"; then
    echo "Dimuat turun: $M"; break
  fi
done
sudo gunzip -f dbip-city-lite.mmdb.gz
ls -lh /opt/monitoring/alloy/geoip/
```

**Dijangka:** fail `dbip-city-lite.mmdb` bersaiz kira-kira 120 hingga 130 MB.

## Langkah 2: NGINX mencatat IP sebenar di belakang proksi

Dalam makmal, kita menguji dengan header `X-Forwarded-For` (seperti yang dihantar oleh load balancer sebenar). Tambah dua baris `set_real_ip_from` dan `real_ip_header` dalam blok `http`:

```bash
sudo tee /opt/monitoring/nginx/nginx.conf > /dev/null <<'EOF'
worker_processes auto;
events { worker_connections 1024; }

http {
  server_tokens off;
  client_max_body_size 32m;
  map $http_upgrade $connection_upgrade { default upgrade; '' close; }

  # Percayai X-Forwarded-For HANYA daripada rangkaian Docker (untuk ujian makmal).
  # Production: gantikan dengan IP load balancer/WAF sebenar sahaja.
  set_real_ip_from 172.16.0.0/12;
  real_ip_header   X-Forwarded-For;

  server {
    listen 80;
    return 301 https://$host$request_uri;
  }

  server {
    listen 443 ssl;
    http2 on;
    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    location = /api/v1/write {
      auth_basic           "ingest";
      auth_basic_user_file /etc/nginx/htpasswd;
      proxy_pass http://prometheus:9090;
    }

    location = /loki/api/v1/push {
      auth_basic           "ingest";
      auth_basic_user_file /etc/nginx/htpasswd;
      proxy_pass http://loki:3100;
    }

    location / {
      proxy_pass http://grafana:3000;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-Proto https;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection $connection_upgrade;
    }
  }
}
EOF

sudo docker exec nginx nginx -t && sudo docker exec nginx nginx -s reload && echo "NGINX dimuat semula"
```

> ⚠️ **Keselamatan:** `set_real_ip_from` bermaksud "percayai header ini daripada alamat ini". Jika anda mempercayai seluruh internet, sesiapa sahaja boleh memalsukan IP mereka. Hanya percayai IP proksi anda sendiri.

## Langkah 3: Kemas kini konfigurasi Alloy

Log container kini melalui `loki.process "nginx"`. Hanya baris daripada container `nginx` diproses dengan GeoIP. Container lain diteruskan tanpa perubahan.

```bash
sudo tee /opt/monitoring/alloy/config.alloy > /dev/null <<'EOF'
// Alloy di server monitor: journal + log container, dengan GeoIP untuk NGINX

// ---------- 1. Journal sistem ----------
loki.relabel "journal" {
  forward_to = []
  rule {
    source_labels = ["__journal__systemd_unit"]
    target_label  = "unit"
  }
  rule {
    source_labels = ["__journal_priority_keyword"]
    target_label  = "level"
  }
}

loki.source.journal "host" {
  max_age       = "12h"
  relabel_rules = loki.relabel.journal.rules
  labels        = { job = "journal", host = "monitor" }
  forward_to    = [loki.write.local.receiver]
}

// ---------- 2. Log container Docker ----------
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

discovery.relabel "containers" {
  targets = discovery.docker.containers.targets
  rule {
    source_labels = ["__meta_docker_container_name"]
    regex         = "/(.*)"
    target_label  = "container"
  }
}

loki.source.docker "containers" {
  host          = "unix:///var/run/docker.sock"
  targets       = discovery.docker.containers.targets
  relabel_rules = discovery.relabel.containers.rules
  labels        = { job = "docker", host = "monitor" }
  forward_to    = [loki.process.nginx.receiver]      // BERUBAH: lalu proses GeoIP dahulu
}

// ---------- 3. GeoIP untuk log akses NGINX ----------
// Format log NGINX "combined":
//   $remote_addr - $remote_user [$time_local] "$request" $status $bytes "$referer" "$user_agent"
loki.process "nginx" {
  forward_to = [loki.write.local.receiver]

  stage.match {
    selector = "{container=\"nginx\"}"

    // Ambil IP, method, laluan dan status daripada baris log
    stage.regex {
      expression = `^(?P<client_ip>[0-9a-fA-F:.]+) - \S+ \[[^\]]+\] "(?P<method>[A-Z]+) (?P<path>\S+) [^"]*" (?P<status>\d{3}) `
    }

    // Cari lokasi IP
    stage.geoip {
      source  = "client_ip"
      db      = "/geoip/dbip-city-lite.mmdb"
      db_type = "city"
    }

    // Simpan sebagai structured metadata (bukan label)
    stage.structured_metadata {
      values = {
        client_ip                = "",
        method                   = "",
        status                   = "",
        geoip_country_name       = "",
        geoip_city_name          = "",
        geoip_location_latitude  = "",
        geoip_location_longitude = "",
      }
    }
  }
}

// ---------- 4. Hantar ke Loki ----------
loki.write "local" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
EOF

sudo docker run --rm -v /opt/monitoring/alloy:/etc/alloy:ro grafana/alloy:v1.5.1 \
  fmt /etc/alloy/config.alloy > /dev/null && echo "Sintaks OK"
```

## Langkah 4: Cipta semula container Alloy dengan pangkalan data GeoIP

```bash
sudo docker stop alloy
sudo docker rm alloy
sudo docker run -d --name alloy \
  --network monitoring --restart unless-stopped \
  -p 127.0.0.1:12345:12345 \
  -v /opt/monitoring/alloy/config.alloy:/etc/alloy/config.alloy:ro \
  -v /opt/monitoring/alloy/geoip:/geoip:ro \
  -v /srv/monitoring/alloy:/var/lib/alloy/data \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v /var/log/journal:/var/log/journal:ro \
  -v /run/log/journal:/run/log/journal:ro \
  -v /etc/machine-id:/etc/machine-id:ro \
  grafana/alloy:v1.5.1 \
  run --server.http.listen-addr=0.0.0.0:12345 --storage.path=/var/lib/alloy/data /etc/alloy/config.alloy

sleep 15
curl -s http://localhost:12345/-/ready
sudo docker logs alloy 2>&1 | grep -iE "geoip|error" | tail -5
```

**Dijangka:** `Alloy is ready.` dan tiada ralat GeoIP.

## Langkah 5: Hasilkan trafik ujian dengan IP awam

```bash
for IP in 8.8.8.8 1.1.1.1 9.9.9.9 8.8.4.4; do
  curl -sk -o /dev/null -H "X-Forwarded-For: $IP" https://localhost/
done
sudo docker logs nginx 2>&1 | tail -4
```

**Dijangka:** empat baris log yang bermula dengan IP awam tersebut (bukan IP dalaman).

**Kenapa `https://localhost/`, bukan `https://$HUB_IP/`?** Sambungan ke `localhost` melalui proksi Docker, jadi NGINX melihatnya datang dari rangkaian Docker (`172.x`) yang kita percayai dalam langkah 2. Sambungan ke `$HUB_IP` dilihat datang dari IP server itu sendiri, yang tidak dipercayai, jadi header `X-Forwarded-For` diabaikan. Inilah tepat cara `set_real_ip_from` melindungi anda.

## Langkah 6: Semak di Loki

```bash
sleep 10
curl -sG http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={container="nginx"} | geoip_country_name != ""' \
  --data-urlencode 'limit=4' \
  | jq -r '.data.result[] | "\(.stream.client_ip)\t\(.stream.geoip_country_name)\t\(.stream.geoip_city_name // "-")"'
```

**Dijangka** (lokasi mungkin berbeza mengikut versi pangkalan data):

```text
8.8.8.8     United States   Mountain View
1.1.1.1     Australia       ...
```

Di Grafana: **Explore → Loki** → `{container="nginx"} | geoip_country_name != ""`, buka satu baris dan lihat medan `geoip_*`.

## Langkah 7: Dashboard peta

Kita tulis dashboard sebagai fail JSON. Grafana memuatkannya secara automatik (bab 05, provisioning).

```bash
sudo tee /opt/monitoring/grafana/dashboards/nginx-geoip.json > /dev/null <<'EOF'
{
  "uid": "makmal-nginx-geoip",
  "title": "Makmal / NGINX Pelawat",
  "schemaVersion": 39,
  "time": { "from": "now-6h", "to": "now" },
  "refresh": "1m",
  "panels": [
    {
      "id": 1, "type": "stat", "title": "Permintaan",
      "gridPos": { "h": 4, "w": 6, "x": 0, "y": 0 },
      "datasource": { "type": "loki", "uid": "loki" },
      "targets": [ { "refId": "A", "queryType": "instant",
        "expr": "sum(count_over_time({container=\"nginx\"} | client_ip != \"\" [$__range]))" } ]
    },
    {
      "id": 2, "type": "stat", "title": "Ralat 4xx/5xx",
      "gridPos": { "h": 4, "w": 6, "x": 6, "y": 0 },
      "datasource": { "type": "loki", "uid": "loki" },
      "targets": [ { "refId": "A", "queryType": "instant",
        "expr": "sum(count_over_time({container=\"nginx\"} | status =~ \"[45]..\" [$__range]))" } ]
    },
    {
      "id": 3, "type": "stat", "title": "Negara",
      "gridPos": { "h": 4, "w": 6, "x": 12, "y": 0 },
      "datasource": { "type": "loki", "uid": "loki" },
      "targets": [ { "refId": "A", "queryType": "instant",
        "expr": "count(sum by (geoip_country_name) (count_over_time({container=\"nginx\"} | geoip_country_name != \"\" [$__range])))" } ]
    },
    {
      "id": 4, "type": "geomap", "title": "Lokasi pelawat",
      "description": "IP Geolocation by DB-IP (https://db-ip.com). IP dalaman tiada lokasi.",
      "gridPos": { "h": 13, "w": 16, "x": 0, "y": 4 },
      "datasource": { "type": "loki", "uid": "loki" },
      "targets": [ { "refId": "A", "queryType": "instant",
        "expr": "sum by (geoip_city_name, geoip_country_name, geoip_location_latitude, geoip_location_longitude) (count_over_time({container=\"nginx\"} | geoip_location_latitude != \"\" [$__range]))" } ],
      "transformations": [
        { "id": "labelsToFields", "options": { "mode": "columns" } },
        { "id": "merge", "options": {} },
        { "id": "convertFieldType", "options": { "fields": {}, "conversions": [
          { "targetField": "geoip_location_latitude", "destinationType": "number" },
          { "targetField": "geoip_location_longitude", "destinationType": "number" } ] } }
      ],
      "options": {
        "view": { "id": "zero", "lat": 0, "lon": 0, "zoom": 1 },
        "controls": { "showZoom": true, "mouseWheelZoom": true, "showAttribution": true },
        "basemap": { "type": "osm-standard", "name": "Peta" },
        "layers": [ {
          "type": "markers", "name": "Pelawat", "tooltip": true,
          "location": { "mode": "coords", "latitude": "geoip_location_latitude", "longitude": "geoip_location_longitude" },
          "config": { "showLegend": true, "style": {
            "size": { "field": "Value", "min": 5, "max": 30, "fixed": 6 },
            "color": { "fixed": "red" }, "opacity": 0.6 } }
        } ]
      }
    },
    {
      "id": 5, "type": "bargauge", "title": "10 negara teratas",
      "gridPos": { "h": 13, "w": 8, "x": 16, "y": 4 },
      "datasource": { "type": "loki", "uid": "loki" },
      "targets": [ { "refId": "A", "queryType": "instant",
        "expr": "topk(10, sum by (geoip_country_name) (count_over_time({container=\"nginx\"} | geoip_country_name != \"\" [$__range])))",
        "legendFormat": "{{geoip_country_name}}" } ],
      "options": { "displayMode": "gradient", "orientation": "horizontal",
        "reduceOptions": { "calcs": ["lastNotNull"], "fields": "", "values": false } }
    },
    {
      "id": 6, "type": "logs", "title": "Log akses NGINX (terkini)",
      "gridPos": { "h": 10, "w": 24, "x": 0, "y": 17 },
      "datasource": { "type": "loki", "uid": "loki" },
      "targets": [ { "refId": "A", "expr": "{container=\"nginx\"} | client_ip != \"\"" } ],
      "options": { "showTime": true, "wrapLogMessage": true, "sortOrder": "Descending" }
    }
  ]
}
EOF

jq -e .title /opt/monitoring/grafana/dashboards/nginx-geoip.json && echo "JSON sah"
```

**Dijangka:** `"Makmal / NGINX Pelawat"` dan `JSON sah`. Dalam masa kira-kira 10 saat, buka **Grafana → Dashboards → Makmal → Makmal / NGINX Pelawat**. Titik merah akan muncul pada peta untuk IP ujian dalam langkah 5.

> **Peta tanpa jubin (latar putih)?** Jubin OpenStreetMap dimuat oleh **pelayar anda**, bukan oleh server. Komputer yang membuka Grafana mesti boleh mencapai `tile.openstreetmap.org`.

## Langkah 8: Kemas kini pangkalan data setiap bulan

DB-IP menerbitkan fail baharu setiap bulan. Ulang langkah 1, kemudian:

```sh
sudo docker restart alloy
```

---

✅ **Semakan bab 12**

- [ ] Pertanyaan langkah 6 memaparkan negara untuk IP ujian
- [ ] Dashboard *Makmal / NGINX Pelawat* memaparkan titik pada peta

**Jika gagal:**

| Gejala | Punca dan penyelesaian |
|---|---|
| Alloy: `failed to open geoip database` | Fail `.mmdb` tiada atau tidak dilekapkan. Semak `ls -lh /opt/monitoring/alloy/geoip` dan pilihan `-v .../geoip:/geoip:ro`. |
| Log NGINX memaparkan `172.x.x.x`, bukan IP ujian | `set_real_ip_from` tidak dimuatkan. Ulang langkah 2, semak `nginx -t`. |
| Pertanyaan kosong tetapi log NGINX ada | Regex tidak sepadan. Bandingkan satu baris `sudo docker logs nginx` dengan format dalam langkah 3. |

Seterusnya: [13-docker-compose.md](13-docker-compose.md)
