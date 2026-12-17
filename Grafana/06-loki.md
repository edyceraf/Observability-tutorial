# 06. Loki (Pangkalan Data Log)

**Tujuan:** Loki berjalan, anda menghantar log pertama secara manual, dan membacanya di Grafana.
**Masa:** 15 minit.

## Konsep ringkas

- Loki menyimpan **baris log**. Setiap baris mempunyai masa dan **label** (contoh `{job="nginx", host="monitor"}`).
- Loki hanya mengindeks **label**, bukan isi log. Kesannya, Loki jimat disk, tetapi label mesti sedikit dan berulang (nama servis, host). **Jangan** jadikan nilai unik seperti IP pengguna atau ID permintaan sebagai label.
- **LogQL** ialah bahasa pertanyaan Loki, bentuknya mirip PromQL.

---

## Langkah 1: Cipta folder

```bash
sudo mkdir -p /opt/monitoring/loki
sudo mkdir -p /srv/monitoring/loki
sudo chown -R 10001:10001 /srv/monitoring/loki
```

Container Loki berjalan sebagai UID **10001**.

## Langkah 2: Tulis konfigurasi Loki

```bash
sudo tee /opt/monitoring/loki/loki-config.yaml > /dev/null <<'EOF'
# Loki mod satu binari, simpan di sistem fail tempatan
auth_enabled: false

server:
  http_listen_port: 3100
  grpc_listen_port: 9096
  log_level: info

common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules

ingester:
  wal:
    flush_on_shutdown: true          # tulis log dari memori ke disk sebelum Loki berhenti

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

limits_config:
  retention_period: 168h             # simpan log 7 hari
  reject_old_samples: true
  reject_old_samples_max_age: 168h   # tolak log yang lebih lama daripada 7 hari
  ingestion_rate_mb: 8
  ingestion_burst_size_mb: 16
  volume_enabled: true

compactor:
  working_directory: /loki/compactor
  compaction_interval: 10m
  retention_enabled: true            # padam log lama secara automatik
  delete_request_store: filesystem

analytics:
  reporting_enabled: false
EOF
```

**Bahagian penting:**

| Tetapan | Maksud |
|---|---|
| `flush_on_shutdown: true` | Apabila Loki dihentikan dengan betul (`docker stop`), log yang masih dalam memori ditulis ke disk dahulu. Tanpanya, log yang baru diterima boleh hilang semasa restart (kami menguji dan mengesahkan perkara ini). |
| `schema_config` | Format storan. `tsdb` + `v13` ialah format semasa yang disyorkan. Jangan tukar selepas data ada. |
| `retention_period: 168h` | Log disimpan 7 hari (168 jam), kemudian dipadam oleh `compactor` |
| `reject_old_samples_max_age` | Log dengan cap masa lebih lama daripada 7 hari akan ditolak |

## Langkah 3: Semak konfigurasi

```bash
sudo docker run --rm -v /opt/monitoring/loki:/etc/loki:ro grafana/loki:3.3.2 \
  -config.file=/etc/loki/loki-config.yaml -verify-config
echo "Kod keluar: $?"
```

**Dijangka:** `Kod keluar: 0` (mungkin ada beberapa baris log `level=info` sebelumnya).

## Langkah 4: Jalankan Loki

```bash
sudo docker run -d --name loki \
  --network monitoring \
  --restart unless-stopped \
  --user 10001:10001 \
  -p 3100:3100 \
  -v /opt/monitoring/loki:/etc/loki:ro \
  -v /srv/monitoring/loki:/loki \
  grafana/loki:3.3.2 \
  -config.file=/etc/loki/loki-config.yaml
```

## Langkah 5: Tunggu sehingga sedia

Loki mengambil masa 30 saat hingga satu minit sebelum sedia menerima log. Arahan di bawah menyemak setiap 5 saat (maksimum 2 minit) sehingga Loki menjawab `ready`:

```bash
for i in $(seq 1 24); do
  curl -s http://localhost:3100/ready | grep -qx ready && break
  echo "Menunggu Loki... ($i)"; sleep 5
done
curl -s http://localhost:3100/ready
```

**Dijangka:** beberapa baris `Menunggu Loki...`, kemudian `ready`. Mesej `Ingester not ready: waiting for 15s after being ready` semasa menunggu adalah normal.

## Langkah 6: Hantar log pertama secara manual

Ini cara terbaik untuk memahami apa yang dilakukan oleh agen log (Alloy) kemudian: ia sekadar menghantar permintaan HTTP seperti ini.

```bash
curl -s -o /dev/null -w "HTTP %{http_code}\n" -X POST http://localhost:3100/loki/api/v1/push \
  -H "Content-Type: application/json" \
  -d "{\"streams\":[{\"stream\":{\"job\":\"ujian\",\"host\":\"monitor\"},\"values\":[[\"$(date +%s%N)\",\"Hello Loki dari makmal\"]]}]}"
```

**Dijangka:** `HTTP 204` (diterima, tiada kandungan dipulangkan).

Baca semula log tersebut:

```bash
curl -sG http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={job="ujian"}' | jq '.data.result[].values'
```

**Dijangka:**

```text
[
  [
    "1765937702123456789",
    "Hello Loki dari makmal"
  ]
]
```

Nombor panjang itu ialah cap masa dalam nanosaat.

## Langkah 7: Tambah Loki ke Grafana

Tulis semula fail data source dengan Loki:

```bash
sudo tee /opt/monitoring/grafana/provisioning/datasources/datasources.yaml > /dev/null <<'EOF'
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
  - name: Loki
    uid: loki
    type: loki
    access: proxy
    url: http://loki:3100
EOF

sudo docker restart grafana
```

Grafana membaca fail provisioning hanya semasa bermula, sebab itu ia perlu di-restart.

## Langkah 8: Lihat log di Grafana

1. Tunggu 15 saat, kemudian refresh Grafana.
2. Menu kiri: **Explore**. Di atas, pilih data source **Loki**.
3. Tukar ke mod **Code** dan taip `{job="ujian"}`. Klik **Run query**.
4. Log `Hello Loki dari makmal` akan dipaparkan. (Jika tiada, tukar julat masa di atas kanan kepada **Last 1 hour**.)

**Asas LogQL:**

| Pertanyaan | Maksud |
|---|---|
| `{job="ujian"}` | Semua log dengan label job=ujian |
| `{job="ujian"} \|= "Hello"` | Hanya baris yang mengandungi perkataan "Hello" |
| `{job="ujian"} != "debug"` | Buang baris yang mengandungi "debug" |
| `{job="ujian"} \|~ "(?i)error\|fail"` | Regex: error atau fail, tidak sensitif huruf besar/kecil |
| `count_over_time({job="ujian"}[5m])` | Bilangan baris dalam setiap 5 minit (boleh dibuat graf) |

---

✅ **Semakan bab 06**

- [ ] `curl -s localhost:3100/ready` memaparkan `ready`
- [ ] Log ujian kelihatan di Grafana Explore

**Jika gagal:**

| Gejala | Punca dan penyelesaian |
|---|---|
| Container `Restarting`, log `permission denied` | `sudo chown -R 10001:10001 /srv/monitoring/loki`, `sudo docker restart loki` |
| Push memberi `HTTP 400 ... timestamp too old` | Jam server salah. Semak `timedatectl` (bab 01). |
| Grafana tidak memaparkan data source Loki | Grafana tidak di-restart selepas menukar fail: `sudo docker restart grafana` |

Seterusnya: [07-alloy.md](07-alloy.md)
