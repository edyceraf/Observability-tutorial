# 08. Alert dan Alertmanager

**Tujuan:** Prometheus menilai peraturan alert, Alertmanager menerimanya, dan anda menguji alert sebenar dengan mematikan satu servis. Pilihan: alert dihantar ke Telegram.
**Masa:** 25 minit.

## Konsep ringkas

```text
Prometheus (peraturan alert)  --alert-->  Alertmanager  --hantar-->  E-mel / Telegram / Slack
     "up == 0 selama 1 minit"             kumpul, ulang,
                                          senyapkan (silence)
```

- **Peraturan alert** ditulis dalam Prometheus: syarat PromQL + tempoh (`for`).
- **Alertmanager** menentukan *ke mana* dan *bila* alert dihantar, mengumpul alert serupa, dan mengelakkan spam.
- Keadaan alert: **inactive** (tiada masalah), **pending** (syarat benar, tempoh `for` belum cukup), **firing** (alert dihantar).

---

## Langkah 1: Tulis peraturan alert

```bash
sudo tee /opt/monitoring/prometheus/rules/alerts.yml > /dev/null <<'EOF'
groups:
  - name: asas
    rules:
      # Target (exporter/servis) tidak menjawab
      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Target {{ $labels.job }} ({{ $labels.instance }}) tidak menjawab"

      # CPU melebihi 90% selama 10 minit
      - alert: HostCpuTinggi
        expr: 100 - (avg by (host, instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 90
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "CPU {{ $labels.host }} {{ $value | printf \"%.0f\" }}%"

      # RAM tersedia kurang daripada 10%
      - alert: HostMemoriRendah
        expr: node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100 < 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "RAM tersedia {{ $labels.host }} tinggal {{ $value | printf \"%.0f\" }}%"

      # Ruang disk tinggal kurang daripada 15%
      - alert: HostDiskHampirPenuh
        expr: node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs"} * 100 < 15
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Disk {{ $labels.mountpoint }} di {{ $labels.host }} tinggal {{ $value | printf \"%.0f\" }}%"
EOF
```

**Struktur satu peraturan:**

| Medan | Maksud |
|---|---|
| `alert` | Nama alert |
| `expr` | Syarat PromQL. Alert aktif apabila pertanyaan ini memulangkan sebarang hasil |
| `for` | Syarat mesti benar selama tempoh ini dahulu (elak alert palsu akibat lonjakan sekejap) |
| `labels.severity` | Tahap keterukan, boleh digunakan untuk penghalaan |
| `annotations.summary` | Mesej yang dibaca manusia. `{{ $labels.x }}` dan `{{ $value }}` diisi secara automatik |

## Langkah 2: Semak peraturan

```bash
sudo docker run --rm -v /opt/monitoring/prometheus:/etc/prometheus:ro \
  --entrypoint promtool prom/prometheus:v3.1.0 check rules /etc/prometheus/rules/alerts.yml
```

**Dijangka:** `SUCCESS: 4 rules found`.

## Langkah 3: Konfigurasi Alertmanager

```bash
sudo mkdir -p /opt/monitoring/alertmanager
sudo mkdir -p /srv/monitoring/alertmanager
sudo chown -R 65534:65534 /srv/monitoring/alertmanager

sudo tee /opt/monitoring/alertmanager/alertmanager.yml > /dev/null <<'EOF'
route:
  receiver: pasukan-infra          # penerima lalai
  group_by: [alertname, host]      # alert yang sama untuk host yang sama dikumpul jadi satu mesej
  group_wait: 30s                  # tunggu 30s untuk kumpul alert yang berkaitan
  group_interval: 5m               # selang antara kemas kini bagi kumpulan yang sama
  repeat_interval: 4h              # ulang peringatan setiap 4 jam jika masih firing

receivers:
  - name: pasukan-infra
    # Belum ada saluran penghantaran. Alert boleh dilihat di UI Alertmanager dan Grafana.
    # Untuk Telegram, lihat langkah 9.
EOF

sudo docker run --rm -v /opt/monitoring/alertmanager:/etc/alertmanager:ro \
  --entrypoint amtool prom/alertmanager:v0.28.0 check-config /etc/alertmanager/alertmanager.yml
```

**Dijangka:** `SUCCESS` dan `Found: ... 1 receivers`.

## Langkah 4: Jalankan Alertmanager

```bash
sudo docker run -d --name alertmanager \
  --network monitoring \
  --restart unless-stopped \
  --user 65534:65534 \
  -p 9093:9093 \
  -v /opt/monitoring/alertmanager:/etc/alertmanager:ro \
  -v /srv/monitoring/alertmanager:/alertmanager \
  prom/alertmanager:v0.28.0 \
  --config.file=/etc/alertmanager/alertmanager.yml \
  --storage.path=/alertmanager

sleep 5
curl -s http://localhost:9093/-/ready
```

**Dijangka:** `OK`.

## Langkah 5: Sambungkan Prometheus ke peraturan dan Alertmanager

```bash
sudo tee /opt/monitoring/prometheus/prometheus.yml > /dev/null <<'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

# Fail peraturan alert
rule_files:
  - /etc/prometheus/rules/*.yml

# Hantar alert ke Alertmanager
alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
        labels:
          host: monitor
EOF

sudo docker run --rm -v /opt/monitoring/prometheus:/etc/prometheus:ro \
  --entrypoint promtool prom/prometheus:v3.1.0 check config /etc/prometheus/prometheus.yml

curl -s -X POST http://localhost:9090/-/reload && echo "Reload dihantar"
sleep 5
curl -s http://localhost:9090/api/v1/rules | jq -r '.data.groups[].rules[].name'
curl -s http://localhost:9090/api/v1/alertmanagers | jq '.data.activeAlertmanagers'
```

**Dijangka:** empat nama alert, dan satu Alertmanager aktif (`http://alertmanager:9093/api/v2/alerts`).

## Langkah 6: Tambah Alertmanager ke Grafana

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
  - name: Alertmanager
    uid: alertmanager
    type: alertmanager
    access: proxy
    url: http://alertmanager:9093
    jsonData:
      implementation: prometheus
EOF

sudo docker restart grafana
```

## Langkah 7: Uji alert sebenar

Matikan node-exporter untuk mensimulasikan server yang tidak menjawab:

```bash
sudo docker stop node-exporter
```

Perhatikan perubahan keadaan alert (ulang arahan ini beberapa kali dalam 2 minit):

```bash
curl -s http://localhost:9090/api/v1/alerts | jq '.data.alerts[] | {alert: .labels.alertname, job: .labels.job, state}'
```

| Masa selepas stop | Keadaan dijangka |
|---|---|
| ~15 saat | `"state": "pending"` (syarat benar, sedang mengira 1 minit) |
| ~1 minit 15 saat | `"state": "firing"` |

Semak bahawa Alertmanager menerimanya:

```bash
curl -s http://localhost:9093/api/v2/alerts | jq '.[] | {alert: .labels.alertname, status: .status.state}'
```

**Lihat secara visual:**

- UI Prometheus: `http://HUB_IP:9090/alerts`
- UI Alertmanager: `http://HUB_IP:9093`
- Grafana: **Alerting → Alert rules**, pilih data source *Prometheus*

Hidupkan semula dan perhatikan alert menjadi *resolved* (hilang):

```bash
sudo docker start node-exporter
```

## Langkah 8: Senyapkan alert semasa penyelenggaraan (silence)

Apabila anda sengaja mematikan servis (contohnya untuk penyelenggaraan), cipta **silence** supaya pasukan tidak menerima alert palsu:

UI Alertmanager → **New Silence** → Matcher `alertname="TargetDown"` → tempoh `1h` → **Create**.

## Langkah 9 (pilihan): Hantar alert ke Telegram

1. Dalam Telegram, buka **@BotFather**, hantar `/newbot`, ikut arahan, dan salin **token** bot.
2. Hantar sebarang mesej kepada bot anda, kemudian buka `https://api.telegram.org/botTOKEN_ANDA/getUpdates` di pelayar dan catat nombor `"chat":{"id": ...}`.
3. Simpan token dalam fail (bukan dalam `alertmanager.yml`):

```sh
read -rsp "Token bot Telegram: " TG; echo
printf '%s' "$TG" | sudo tee /opt/monitoring/alertmanager/telegram_token > /dev/null; unset TG
sudo chown 65534:65534 /opt/monitoring/alertmanager/telegram_token
sudo chmod 400 /opt/monitoring/alertmanager/telegram_token
```

4. Kemas kini penerima. **Gantikan `123456789` dengan chat ID anda:**

```sh
sudo tee /opt/monitoring/alertmanager/alertmanager.yml > /dev/null <<'EOF'
route:
  receiver: pasukan-infra
  group_by: [alertname, host]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: pasukan-infra
    telegram_configs:
      - bot_token_file: /etc/alertmanager/telegram_token
        chat_id: 123456789
        send_resolved: true
EOF

sudo docker run --rm -v /opt/monitoring/alertmanager:/etc/alertmanager:ro \
  --entrypoint amtool prom/alertmanager:v0.28.0 check-config /etc/alertmanager/alertmanager.yml
sudo docker restart alertmanager
```

5. Ulang langkah 7. Mesej alert akan tiba di Telegram, diikuti mesej *RESOLVED* selepas node-exporter dihidupkan semula.

> **Jangan simpan token dalam Git.** Jika fail `/opt/monitoring` disimpan dalam repo, tambah `alertmanager/telegram_token` ke `.gitignore`.

---

✅ **Semakan bab 08**

- [ ] `promtool check rules`: 4 peraturan
- [ ] Ujian langkah 7: alert `TargetDown` melalui `pending` → `firing` → hilang
- [ ] Alert kelihatan di UI Alertmanager

**Jika gagal:**

| Gejala | Punca dan penyelesaian |
|---|---|
| `/api/v1/rules` kosong | `rule_files` tiada dalam `prometheus.yml` atau reload tidak dihantar. Ulang langkah 5. |
| `activeAlertmanagers` kosong | Nama `alertmanager:9093` tidak dapat dicapai. Semak container `alertmanager` dalam network `monitoring`. |
| Telegram tidak menerima | `sudo docker logs alertmanager | grep -i telegram`. Punca biasa: chat ID salah, atau anda belum menghantar mesej pertama kepada bot. |

Seterusnya: [09-nginx-https.md](09-nginx-https.md)
