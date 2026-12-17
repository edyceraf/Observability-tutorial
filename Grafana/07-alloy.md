# 07. Alloy (Agen Log)

**Tujuan:** log sistem server (systemd journal) dan log semua container Docker dihantar secara automatik ke Loki.
**Masa:** 15 minit.

## Konsep ringkas

- **Alloy** ialah agen pengumpul daripada Grafana. Ia membaca log daripada pelbagai sumber, memprosesnya, dan menolaknya ke Loki.
- Konfigurasi Alloy ditulis dalam bentuk **komponen** yang disambung seperti paip:

```text
[sumber log] --forward_to--> [proses / tambah label] --forward_to--> [loki.write: hantar ke Loki]
```

---

## Langkah 1: Cipta folder

```bash
sudo mkdir -p /opt/monitoring/alloy
sudo mkdir -p /srv/monitoring/alloy
```

## Langkah 2: Tulis konfigurasi Alloy

```bash
sudo tee /opt/monitoring/alloy/config.alloy > /dev/null <<'EOF'
// =====================================================================
// Alloy di server monitor: journal sistem + log container Docker -> Loki
// =====================================================================

// ---------- 1. Log systemd journal (ssh, cron, kernel, docker, dll.) ----------
// Tukar label dalaman journal kepada label yang mudah dibaca
loki.relabel "journal" {
  forward_to = []

  rule {
    source_labels = ["__journal__systemd_unit"]
    target_label  = "unit"          // contoh: ssh.service
  }
  rule {
    source_labels = ["__journal_priority_keyword"]
    target_label  = "level"         // contoh: info, warning, err
  }
}

loki.source.journal "host" {
  max_age       = "12h"             // semasa mula, baca 12 jam terakhir sahaja
  relabel_rules = loki.relabel.journal.rules
  labels        = { job = "journal", host = "monitor" }
  forward_to    = [loki.write.local.receiver]
}

// ---------- 2. Log container Docker ----------
// Cari semua container yang sedang berjalan
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

// Nama container datang dengan "/" di depan (contoh "/grafana"); buang "/"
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
  forward_to    = [loki.write.local.receiver]
}

// ---------- 3. Hantar ke Loki ----------
loki.write "local" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
EOF
```

**Fahami aliran:**

| Komponen | Fungsi |
|---|---|
| `loki.source.journal "host"` | Baca journal systemd, letak label `job="journal"`, hantar ke `loki.write.local` |
| `discovery.docker` | Senaraikan container yang berjalan |
| `discovery.relabel` | Jadikan nama container sebagai label `container` |
| `loki.source.docker` | Baca log setiap container, hantar ke `loki.write.local` |
| `loki.write "local"` | Destinasi: Loki di `http://loki:3100` |

## Langkah 3: Semak format konfigurasi

```bash
sudo docker run --rm -v /opt/monitoring/alloy:/etc/alloy:ro grafana/alloy:v1.5.1 \
  fmt /etc/alloy/config.alloy > /dev/null && echo "Sintaks OK"
```

**Dijangka:** `Sintaks OK`. Jika ada ralat, mesej akan menunjukkan nombor baris.

## Langkah 4: Jalankan Alloy

```bash
sudo docker run -d --name alloy \
  --network monitoring \
  --restart unless-stopped \
  -p 12345:12345 \
  -v /opt/monitoring/alloy/config.alloy:/etc/alloy/config.alloy:ro \
  -v /srv/monitoring/alloy:/var/lib/alloy/data \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v /var/log/journal:/var/log/journal:ro \
  -v /run/log/journal:/run/log/journal:ro \
  -v /etc/machine-id:/etc/machine-id:ro \
  grafana/alloy:v1.5.1 \
  run --server.http.listen-addr=0.0.0.0:12345 --storage.path=/var/lib/alloy/data /etc/alloy/config.alloy
```

| Pilihan | Maksud |
|---|---|
| `-p 12345:12345` | UI Alloy untuk melihat paip komponen (sementara; ditutup dalam bab 09) |
| `/srv/monitoring/alloy` | Alloy mengingati sejauh mana log telah dibaca, supaya tidak menghantar semula selepas restart |
| `/var/run/docker.sock` | Akses ke Docker untuk membaca log container |
| `/var/log/journal`, `/etc/machine-id` | Akses ke journal systemd server |

> ⚠️ **Keselamatan:** akses ke `docker.sock` sama seperti akses root ke server. Ia diterima di sini kerana Alloy ialah komponen yang kita percayai, tetapi jangan berikan `docker.sock` kepada container yang tidak dipercayai.

## Langkah 5: Semak

```bash
sleep 15
sudo docker logs alloy 2>&1 | grep -iE "error|level=warn" | tail -5
curl -s http://localhost:12345/-/ready
```

**Dijangka:** `Alloy is ready.` Tiada ralat berulang dalam log.

Buka UI Alloy: `http://HUB_IP:12345`. Anda akan melihat setiap komponen dengan status **Healthy**. Klik **Graph** untuk melihat paip dalam bentuk rajah.

Semak di Loki bahawa log tiba:

```bash
curl -sG http://localhost:3100/loki/api/v1/label/job/values | jq
curl -sG http://localhost:3100/loki/api/v1/label/container/values | jq
```

**Dijangka:** `job` mengandungi `docker`, `journal`, `ujian`; `container` mengandungi `alloy`, `grafana`, `loki`, `node-exporter`, `prometheus`.

## Langkah 6: Teroka log di Grafana

**Explore → Loki → Code**, cuba satu persatu:

```text
{job="docker", container="grafana"}
{job="docker"} |~ "(?i)error"
{job="journal", unit="ssh.service"}
sum by (container) (count_over_time({job="docker"}[5m]))
```

Pertanyaan terakhir menunjukkan container mana paling banyak menghasilkan log. Tukar paparan kepada **Time series**.

**Latihan:** log masuk semula ke server melalui SSH dalam tetingkap lain, kemudian jalankan `{job="journal", unit="ssh.service"} |= "Accepted"`. Log masuk anda sendiri akan kelihatan.

---

✅ **Semakan bab 07**

- [ ] `curl localhost:12345/-/ready` memaparkan `Alloy is ready.`
- [ ] Label `container` di Loki menyenaraikan container makmal
- [ ] Log SSH kelihatan dengan `{job="journal", unit="ssh.service"}`

**Jika gagal:**

| Gejala | Punca dan penyelesaian |
|---|---|
| Tiada `job="journal"` | Journal tidak disimpan ke disk. Semak `ls /var/log/journal`. Jika kosong: `sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald`, kemudian `sudo docker restart alloy`. |
| Log Alloy: `connection refused` ke `loki:3100` | Loki belum sedia atau tidak dalam network `monitoring`. Semak `curl localhost:3100/ready`. |
| Log Alloy: `timestamp too old` sekali selepas restart | Alloy membaca semula log lama yang melebihi 7 hari. Jika berlaku sekali dan berhenti, abaikan. |

Seterusnya: [08-alertmanager.md](08-alertmanager.md)
