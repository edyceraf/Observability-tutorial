# 09. NGINX: HTTPS, Kata Laluan dan Tutup Port

**Tujuan:** semua akses melalui satu pintu, iaitu NGINX di port 443 (HTTPS). Port 9090, 3000, 3100, 9093 dan 12345 tidak lagi terbuka ke rangkaian. Server lain boleh menghantar metrik dan log ke sini dengan kata laluan.
**Masa:** 30 minit.

## Konsep ringkas

```text
                      +---------------- server monitor ----------------+
Pelayar  --HTTPS-->   | NGINX :443  --/-------------------> Grafana    |
Server lain --HTTPS-> |             --/api/v1/write ------> Prometheus |  (kata laluan)
                      |             --/loki/api/v1/push --> Loki       |  (kata laluan)
                      +------------------------------------------------+
```

| Konsep | Maksud |
|---|---|
| **HTTPS / TLS** | Trafik disulitkan. Kata laluan dan data tidak boleh dibaca oleh orang yang mencuri dengar rangkaian. |
| **CA (Certificate Authority)** | "Cop rasmi" yang menandatangani sijil. Kita cipta CA sendiri untuk makmal. Server lain mempercayai CA ini untuk mengesahkan bahawa mereka bercakap dengan server `monitor` yang sebenar. |
| **SAN** | Alamat (IP atau nama) yang sah untuk sijil. Pelanggan **mesti** menyambung menggunakan alamat yang sama. |
| **Basic auth** | Nama pengguna + kata laluan untuk laluan ingest (`/api/v1/write`, `/loki/api/v1/push`). |

---

## Langkah 1: Pastikan HUB_IP ditetapkan

```bash
echo "HUB_IP = $HUB_IP"
```

Jika kosong, ulang bab 01 langkah 4.

## Langkah 2: Cipta CA makmal

```bash
sudo mkdir -p /opt/monitoring/nginx/certs
sudo chmod 700 /opt/monitoring/nginx/certs
cd /opt/monitoring/nginx/certs

sudo openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout ca.key -out ca.crt -days 3650 \
  -subj "/CN=Makmal Monitoring CA"
```

Ini mencipta dua fail:

| Fail | Rahsia? | Kegunaan |
|---|---|---|
| `ca.key` | **YA. Jangan keluarkan dari server ini.** | Menandatangani sijil |
| `ca.crt` | Tidak (sijil awam) | Disalin ke server lain dan pelayar supaya mereka mempercayai sijil kita |

## Langkah 3: Cipta sijil pelayan untuk HUB_IP

```bash
cd /opt/monitoring/nginx/certs

sudo openssl req -newkey rsa:2048 -nodes \
  -keyout server.key -out server.csr -subj "/CN=$HUB_IP"

printf 'subjectAltName=IP:%s\nextendedKeyUsage=serverAuth\n' "$HUB_IP" | sudo tee server.ext

sudo openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 825 -extfile server.ext

sudo chmod 600 ca.key server.key
```

> Jika server anda mempunyai nama DNS (contoh `monitor.makmal.local`) dan pengguna akan menggunakan nama itu, gantikan `IP:%s` dengan `DNS:monitor.makmal.local`.

**Semak sijil:**

```bash
sudo openssl x509 -in /opt/monitoring/nginx/certs/server.crt -noout -subject -ext subjectAltName -enddate
sudo openssl verify -CAfile /opt/monitoring/nginx/certs/ca.crt /opt/monitoring/nginx/certs/server.crt
```

**Dijangka:**

```text
subject=CN = 192.168.1.10
X509v3 Subject Alternative Name:
    IP Address:192.168.1.10
notAfter=Mar 21 02:10:44 2029 GMT
/opt/monitoring/nginx/certs/server.crt: OK
```

## Langkah 4: Cipta pengguna ingest (untuk server lain)

```bash
read -rsp "Cipta kata laluan untuk pengguna 'ingest': " PW; echo
printf 'ingest:%s\n' "$(printf '%s' "$PW" | openssl passwd -apr1 -stdin)" | sudo tee /opt/monitoring/nginx/htpasswd > /dev/null
unset PW
sudo chown root:101 /opt/monitoring/nginx/htpasswd
sudo chmod 640 /opt/monitoring/nginx/htpasswd
sudo cat /opt/monitoring/nginx/htpasswd
```

**Dijangka:** `ingest:$apr1$...` (kata laluan disimpan sebagai *hash*, bukan teks asal).

| Perkara | Penerangan |
|---|---|
| `read -rsp` | Kata laluan ditaip tanpa dipaparkan dan tidak disimpan dalam sejarah shell |
| `101` | UID/GID pengguna `nginx` di dalam imej `nginx:alpine`, supaya NGINX boleh membaca fail ini |

> Simpan kata laluan `ingest` dalam password manager. Ia diperlukan dalam bab 10 dan 11.

## Langkah 5: Konfigurasi NGINX

```bash
sudo tee /opt/monitoring/nginx/nginx.conf > /dev/null <<'EOF'
worker_processes auto;
events { worker_connections 1024; }

http {
  server_tokens off;                 # sembunyikan versi NGINX
  client_max_body_size 32m;          # saiz maksimum satu kiriman metrik/log
  map $http_upgrade $connection_upgrade { default upgrade; '' close; }

  # HTTP (80): alihkan semua ke HTTPS
  server {
    listen 80;
    return 301 https://$host$request_uri;
  }

  # HTTPS (443)
  server {
    listen 443 ssl;
    http2 on;
    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    # Server lain menolak metrik ke Prometheus (perlu kata laluan)
    location = /api/v1/write {
      auth_basic           "ingest";
      auth_basic_user_file /etc/nginx/htpasswd;
      proxy_pass http://prometheus:9090;
    }

    # Server lain menolak log ke Loki (perlu kata laluan)
    location = /loki/api/v1/push {
      auth_basic           "ingest";
      auth_basic_user_file /etc/nginx/htpasswd;
      proxy_pass http://loki:3100;
    }

    # Selain itu: Grafana (log masuk Grafana sendiri)
    location / {
      proxy_pass http://grafana:3000;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-Proto https;
      proxy_set_header Upgrade $http_upgrade;          # untuk ciri live Grafana (WebSocket)
      proxy_set_header Connection $connection_upgrade;
    }
  }
}
EOF
```

Perhatikan bahawa **UI Prometheus, Loki, Alertmanager dan Alloy tidak didedahkan** melalui NGINX. Hanya dua laluan ingest dan Grafana.

## Langkah 6: Cipta semula container tanpa port terbuka

Kita padam container dan ciptanya semula dengan port yang hanya boleh dicapai **dari dalam server itu sendiri** (`127.0.0.1`). Data tidak hilang kerana ia berada di `/srv/monitoring`.

```bash
sudo docker stop prometheus loki alertmanager alloy grafana
sudo docker rm prometheus loki alertmanager alloy grafana
```

**Kenapa `stop` dahulu, bukan terus `docker rm -f`?** `docker stop` meminta setiap servis berhenti dengan betul dan menyimpan data dalam memori ke disk. `docker rm -f` membunuh container serta-merta, dan log yang baru diterima oleh Loki boleh hilang.

**Prometheus** (port hanya untuk `127.0.0.1`):

```bash
sudo docker run -d --name prometheus \
  --network monitoring --restart unless-stopped --user 65534:65534 \
  -p 127.0.0.1:9090:9090 \
  -v /opt/monitoring/prometheus:/etc/prometheus:ro \
  -v /srv/monitoring/prometheus:/prometheus \
  prom/prometheus:v3.1.0 \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --storage.tsdb.retention.time=15d \
  --web.enable-lifecycle \
  --web.enable-remote-write-receiver
```

**Loki:**

```bash
sudo docker run -d --name loki \
  --network monitoring --restart unless-stopped --user 10001:10001 \
  -p 127.0.0.1:3100:3100 \
  -v /opt/monitoring/loki:/etc/loki:ro \
  -v /srv/monitoring/loki:/loki \
  grafana/loki:3.3.2 \
  -config.file=/etc/loki/loki-config.yaml
```

**Alertmanager:**

```bash
sudo docker run -d --name alertmanager \
  --network monitoring --restart unless-stopped --user 65534:65534 \
  -p 127.0.0.1:9093:9093 \
  -v /opt/monitoring/alertmanager:/etc/alertmanager:ro \
  -v /srv/monitoring/alertmanager:/alertmanager \
  prom/alertmanager:v0.28.0 \
  --config.file=/etc/alertmanager/alertmanager.yml \
  --storage.path=/alertmanager
```

**Alloy:**

```bash
sudo docker run -d --name alloy \
  --network monitoring --restart unless-stopped \
  -p 127.0.0.1:12345:12345 \
  -v /opt/monitoring/alloy/config.alloy:/etc/alloy/config.alloy:ro \
  -v /srv/monitoring/alloy:/var/lib/alloy/data \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v /var/log/journal:/var/log/journal:ro \
  -v /run/log/journal:/run/log/journal:ro \
  -v /etc/machine-id:/etc/machine-id:ro \
  grafana/alloy:v1.5.1 \
  run --server.http.listen-addr=0.0.0.0:12345 --storage.path=/var/lib/alloy/data /etc/alloy/config.alloy
```

**Grafana** (tiada port langsung; diakses melalui NGINX sahaja):

```bash
sudo docker run -d --name grafana \
  --network monitoring --restart unless-stopped --user 472:472 \
  -e GF_SERVER_ROOT_URL=https://$HUB_IP/ \
  -e GF_USERS_ALLOW_SIGN_UP=false \
  -e GF_ANALYTICS_REPORTING_ENABLED=false \
  -e GF_ANALYTICS_CHECK_FOR_UPDATES=false \
  -v /opt/monitoring/grafana/provisioning:/etc/grafana/provisioning:ro \
  -v /opt/monitoring/grafana/dashboards:/etc/grafana/dashboards:ro \
  -v /srv/monitoring/grafana:/var/lib/grafana \
  grafana/grafana:11.4.0
```

`GF_SERVER_ROOT_URL` memberitahu Grafana alamat sebenar yang digunakan pengguna, supaya pautan dan pengalihan log masuk betul.

## Langkah 7: Jalankan NGINX

```bash
sudo docker run --rm -v /opt/monitoring/nginx/nginx.conf:/etc/nginx/nginx.conf:ro \
  -v /opt/monitoring/nginx/certs:/etc/nginx/certs:ro \
  -v /opt/monitoring/nginx/htpasswd:/etc/nginx/htpasswd:ro \
  --network monitoring nginx:1.27-alpine nginx -t
```

**Dijangka:** `syntax is ok` dan `test is successful`. Ujian ini memerlukan container `grafana`, `prometheus` dan `loki` sudah berjalan (langkah 6), kerana NGINX menyemak nama-nama itu.

```bash
sudo docker run -d --name nginx \
  --network monitoring --restart unless-stopped \
  -p 80:80 -p 443:443 \
  -v /opt/monitoring/nginx/nginx.conf:/etc/nginx/nginx.conf:ro \
  -v /opt/monitoring/nginx/certs:/etc/nginx/certs:ro \
  -v /opt/monitoring/nginx/htpasswd:/etc/nginx/htpasswd:ro \
  nginx:1.27-alpine
```

## Langkah 8: Uji semuanya

```bash
for i in $(seq 1 24); do
  curl -s http://localhost:3100/ready | grep -qx ready && break
  echo "Menunggu Loki... ($i)"; sleep 5
done
sudo docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

**Dijangka:** 7 container `Up`. Hanya `nginx` memaparkan `0.0.0.0:80` dan `0.0.0.0:443`. Yang lain sama ada `127.0.0.1:...` atau tiada port.

```bash
# 1. HTTP dialihkan ke HTTPS: 301
curl -s -o /dev/null -w "%{http_code}\n" http://$HUB_IP/

# 2. Grafana melalui HTTPS, dengan sijil disahkan oleh CA kita: 302 (ke halaman log masuk)
curl -s -o /dev/null -w "%{http_code}\n" --cacert /opt/monitoring/nginx/certs/ca.crt https://$HUB_IP/

# 3. Ingest TANPA kata laluan: 401 (ditolak, betul)
curl -s -o /dev/null -w "%{http_code}\n" --cacert /opt/monitoring/nginx/certs/ca.crt https://$HUB_IP/loki/api/v1/push

# 4. Port lama sudah tertutup dari rangkaian: 000 (gagal sambung, betul)
curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://$HUB_IP:9090/
curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://$HUB_IP:3000/
```

Sekarang hantar log **dengan** kata laluan melalui HTTPS, seperti yang akan dilakukan oleh server lain:

```bash
read -rsp "Kata laluan ingest: " PW; echo
curl -s -o /dev/null -w "HTTP %{http_code}\n" --cacert /opt/monitoring/nginx/certs/ca.crt \
  -u "ingest:$PW" -X POST https://$HUB_IP/loki/api/v1/push \
  -H "Content-Type: application/json" \
  -d "{\"streams\":[{\"stream\":{\"job\":\"ujian\",\"host\":\"monitor\"},\"values\":[[\"$(date +%s%N)\",\"Hello melalui HTTPS\"]]}]}"
unset PW
```

**Dijangka:** `HTTP 204`.

## Langkah 9: Buka Grafana melalui HTTPS

Pelayar: `https://HUB_IP/`

Pelayar akan memaparkan amaran sijil ("Your connection is not private"). Ini **dijangka** kerana pelayar belum mempercayai CA makmal kita. Dua pilihan:

- **Untuk makmal:** klik *Advanced → Proceed*.
- **Cara betul:** salin `ca.crt` ke komputer anda dan import ke stor sijil (Windows: klik dua kali `ca.crt` → *Install Certificate* → *Local Machine* → *Trusted Root Certification Authorities*). Selepas itu, amaran tidak muncul lagi.

```sh
# Di komputer anda (bukan di server):
scp NAMA_PENGGUNA@192.168.1.10:/opt/monitoring/nginx/certs/ca.crt .
```

Log masuk dengan kata laluan admin dari bab 05. Semua dashboard dan data masih ada.

## Langkah 10: Cara mengakses UI Prometheus/Alertmanager/Alloy sekarang

Port-port itu hanya terbuka di `127.0.0.1` server. Gunakan **terowong SSH** dari komputer anda:

```sh
ssh -L 9090:127.0.0.1:9090 -L 9093:127.0.0.1:9093 -L 12345:127.0.0.1:12345 NAMA_PENGGUNA@192.168.1.10
```

Selagi sesi SSH ini dibuka, buka `http://localhost:9090`, `http://localhost:9093` dan `http://localhost:12345` di pelayar komputer anda. Hanya orang yang boleh log masuk SSH sahaja yang boleh membukanya.

> **Jika menyimpan `/opt/monitoring` dalam Git**, jangan commit `nginx/certs/` dan `nginx/htpasswd`. Tambah kedua-duanya ke `.gitignore`.

---

✅ **Semakan bab 09**

- [ ] Ujian langkah 8: `301`, `302`, `401`, `000`, `000`, dan `HTTP 204` dengan kata laluan
- [ ] Grafana dibuka di `https://HUB_IP/`
- [ ] `ca.crt` disalin ke komputer anda (diperlukan dalam bab 10)

**Jika gagal:**

| Gejala | Punca dan penyelesaian |
|---|---|
| `nginx -t`: `host not found in upstream "grafana"` | Container `grafana` belum berjalan atau tidak dalam network `monitoring`. Jalankan langkah 6 dahulu. |
| `curl: (60) SSL certificate problem` | Alamat yang digunakan tidak sama dengan SAN sijil, atau `--cacert` salah. Semak langkah 3. |
| `502 Bad Gateway` | NGINX berjalan tetapi container belakang (grafana/loki/prometheus) mati. `sudo docker ps -a`. |
| Grafana: gelung pengalihan atau pautan ke `localhost:3000` | `GF_SERVER_ROOT_URL` tidak ditetapkan. Ulang arahan Grafana dalam langkah 6. |

Seterusnya: [10-pantau-server-lain.md](10-pantau-server-lain.md)
