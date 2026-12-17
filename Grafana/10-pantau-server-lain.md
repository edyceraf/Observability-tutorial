# 10. Pantau Server Lain: `db01` dengan MariaDB

**Tujuan:** server kedua (`db01`) yang menjalankan MariaDB dipantau sepenuhnya. Prometheus menarik metrik server dan pangkalan data. Alloy di `db01` menolak log ke `monitor` melalui HTTPS dengan kata laluan.
**Masa:** 40 minit.

```text
            server monitor                         server db01
  Prometheus --tarik :9100, :9104-------------> node_exporter, mysqld_exporter
  NGINX :443 <--tolak log (HTTPS + kata laluan)-- Alloy
```

Bab ini dibuat di **dua server**. Setiap langkah ditanda **[db01]** atau **[monitor]**.

---

## Bahagian A: Sediakan `db01`

### Langkah 1 [db01]: Kemas kini dan tetapkan pemboleh ubah

Log masuk ke `db01`, kemudian:

```bash
sudo hostnamectl set-hostname db01
sudo timedatectl set-timezone Asia/Kuala_Lumpur
sudo NEEDRESTART_SUSPEND=1 apt-get update
sudo NEEDRESTART_SUSPEND=1 apt-get install -y curl gpg
```

Tetapkan IP server `monitor`. **Gantikan dengan IP monitor anda:**

```bash
echo 'export HUB_IP=192.168.1.10' >> ~/.bashrc
source ~/.bashrc
echo "HUB_IP = $HUB_IP"
hostname -I          # catat IP db01, contoh 192.168.1.20
```

### Langkah 2 [db01]: Pasang MariaDB

```bash
sudo NEEDRESTART_SUSPEND=1 apt-get install -y mariadb-server
sudo systemctl is-active mariadb
sudo mariadb -e "SELECT VERSION();"
```

**Dijangka:** `active` dan versi seperti `10.11.x-MariaDB`.

> Pada Ubuntu, pengguna `root` MariaDB log masuk melalui *unix socket*: `sudo mariadb` tanpa kata laluan. Ini selamat kerana hanya pengguna sudo boleh melakukannya.

## Bahagian B: Exporter di `db01`

### Langkah 3 [db01]: Pasang node_exporter dan mysqld_exporter

Kali ini kita pasang daripada pakej Ubuntu (bukan Docker), kerana `db01` ialah server biasa tanpa Docker.

```bash
sudo NEEDRESTART_SUSPEND=1 apt-get install -y prometheus-node-exporter prometheus-mysqld-exporter
systemctl is-active prometheus-node-exporter
curl -s localhost:9100/metrics | grep '^node_uname_info'
```

**Dijangka:** `active` dan satu baris `node_uname_info{...} 1`.

### Langkah 4 [db01]: Cipta pengguna pangkalan data untuk exporter

```bash
read -rsp "Cipta kata laluan untuk pengguna DB 'exporter': " PW; echo
sudo mariadb -e "CREATE USER IF NOT EXISTS 'exporter'@'localhost' IDENTIFIED BY '$PW' WITH MAX_USER_CONNECTIONS 3;
  GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'exporter'@'localhost';"
unset PW
sudo mariadb -e "SELECT user, host, max_user_connections FROM mysql.user WHERE user='exporter';"
```

| Hak | Kenapa |
|---|---|
| `PROCESS` | Lihat senarai thread/sambungan |
| `REPLICATION CLIENT` | Baca status replikasi |
| `SELECT` | Baca statistik (pengguna ini **tidak boleh** mengubah data) |
| `MAX_USER_CONNECTIONS 3` | Exporter tidak boleh menghabiskan sambungan pangkalan data |
| `@'localhost'` | Hanya boleh log masuk dari `db01` itu sendiri |

### Langkah 5 [db01]: Fail kelayakan exporter

Kata laluan disimpan dalam fail yang hanya boleh dibaca oleh root dan kumpulan `prometheus`.

```bash
sudo install -m 0640 -o root -g prometheus /dev/null /etc/mysql/exporter.cnf
read -rsp "Kata laluan pengguna DB 'exporter' (sama seperti langkah 4): " PW; echo
printf '[client]\nuser=exporter\npassword=%s\nsocket=/run/mysqld/mysqld.sock\n' "$PW" | sudo tee /etc/mysql/exporter.cnf > /dev/null
unset PW
sudo ls -l /etc/mysql/exporter.cnf
```

**Dijangka:** `-rw-r----- 1 root prometheus ... /etc/mysql/exporter.cnf`.

### Langkah 6 [db01]: Arahkan mysqld_exporter kepada fail itu

Pakej Ubuntu membaca pilihan daripada `/etc/default/prometheus-mysqld-exporter`, dalam baris `ARGS=`.

```bash
grep -n '^ARGS=' /etc/default/prometheus-mysqld-exporter || echo "Tiada baris ARGS"
```

Jika baris `ARGS=` wujud, gantikannya:

```bash
sudo sed -i 's|^ARGS=.*|ARGS="--config.my-cnf=/etc/mysql/exporter.cnf"|' /etc/default/prometheus-mysqld-exporter
```

Jika memaparkan "Tiada baris ARGS", tambah:

```sh
echo 'ARGS="--config.my-cnf=/etc/mysql/exporter.cnf"' | sudo tee -a /etc/default/prometheus-mysqld-exporter
```

Mulakan semula dan semak:

```bash
grep -n '^ARGS=' /etc/default/prometheus-mysqld-exporter
sudo systemctl restart prometheus-mysqld-exporter
sleep 3
curl -s localhost:9104/metrics | grep -E '^mysql_up '
curl -s localhost:9104/metrics | grep -E '^mysql_global_status_threads_connected '
```

**Dijangka:** `mysql_up 1`. Jika `mysql_up 0`, exporter berjalan tetapi gagal log masuk ke MariaDB. Lihat "Jika gagal" di hujung bab.

### Langkah 7 [db01]: Firewall: benarkan hanya server monitor

```bash
sudo ufw allow OpenSSH
sudo ufw allow from $HUB_IP to any port 9100 proto tcp
sudo ufw allow from $HUB_IP to any port 9104 proto tcp
sudo ufw --force enable
sudo ufw status
```

Port exporter hanya terbuka kepada `monitor`, bukan kepada seluruh rangkaian.

## Bahagian C: Daftar `db01` di Prometheus

### Langkah 8 [monitor]: Uji capaian dari monitor

Log masuk ke `monitor`. **Gantikan `192.168.1.20` dengan IP db01:**

```bash
export DB01_IP=192.168.1.20
curl -s --max-time 5 http://$DB01_IP:9100/metrics | grep -c '^node_'
curl -s --max-time 5 http://$DB01_IP:9104/metrics | grep '^mysql_up '
```

**Dijangka:** satu nombor besar (ratusan baris metrik `node_`) dan `mysql_up 1`. Jika timeout, firewall menyekat (langkah 7, atau firewall rangkaian/VM).

### Langkah 9 [monitor]: Senarai target dalam fail berasingan

Kita gunakan **file_sd**: senarai target dalam fail sendiri. Prometheus membaca semula fail ini secara automatik apabila ia berubah, tanpa reload. Untuk menambah server baharu kemudian, cuma tambah satu baris.

```bash
sudo tee /opt/monitoring/prometheus/targets/linux.yml > /dev/null <<EOF
# Server Linux (node_exporter :9100)
- targets: ["$DB01_IP:9100"]
  labels:
    host: db01
EOF

sudo tee /opt/monitoring/prometheus/targets/mysql.yml > /dev/null <<EOF
# MariaDB/MySQL (mysqld_exporter :9104)
- targets: ["$DB01_IP:9104"]
  labels:
    host: db01
EOF

cat /opt/monitoring/prometheus/targets/linux.yml /opt/monitoring/prometheus/targets/mysql.yml
```

Perhatikan `<<EOF` **tanpa** tanda petik: `$DB01_IP` digantikan dengan IP sebenar. Semak output `cat` memaparkan IP, bukan `$DB01_IP`.

### Langkah 10 [monitor]: Tambah job ke Prometheus

```bash
sudo tee /opt/monitoring/prometheus/prometheus.yml > /dev/null <<'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/rules/*.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  # Server monitor sendiri
  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
        labels:
          host: monitor

  # Server Linux lain (senarai dalam targets/linux.yml)
  - job_name: node-servers
    file_sd_configs:
      - files: ["/etc/prometheus/targets/linux.yml"]

  # MariaDB/MySQL (senarai dalam targets/mysql.yml)
  - job_name: mysql
    file_sd_configs:
      - files: ["/etc/prometheus/targets/mysql.yml"]
EOF
```

### Langkah 11 [monitor]: Alert untuk MariaDB

```bash
sudo tee /opt/monitoring/prometheus/rules/mysql.yml > /dev/null <<'EOF'
groups:
  - name: mysql
    rules:
      - alert: MySQLDown
        expr: mysql_up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "MariaDB di {{ $labels.host }} tidak dapat dicapai oleh exporter"

      - alert: MySQLSambunganTinggi
        expr: mysql_global_status_threads_connected / mysql_global_variables_max_connections * 100 > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Sambungan MariaDB di {{ $labels.host }} melebihi 80% had"
EOF
```

### Langkah 12 [monitor]: Semak dan muat semula

```bash
sudo docker run --rm -v /opt/monitoring/prometheus:/etc/prometheus:ro \
  --entrypoint promtool prom/prometheus:v3.1.0 check config /etc/prometheus/prometheus.yml

curl -s -X POST http://localhost:9090/-/reload && echo "Reload dihantar"
sleep 20
curl -s http://localhost:9090/api/v1/targets | jq -r '.data.activeTargets[] | "\(.labels.job)\t\(.labels.host // "-")\t\(.health)"'
```

**Dijangka:**

```text
prometheus      -        up
node            monitor  up
node-servers    db01     up
mysql           db01     up
```

## Bahagian D: Log `db01` ke Loki (Alloy)

### Langkah 13 [db01]: Pasang Alloy daripada repositori Grafana

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo NEEDRESTART_SUSPEND=1 apt-get update
sudo NEEDRESTART_SUSPEND=1 apt-get install -y alloy
alloy --version
```

Benarkan pengguna `alloy` membaca journal sistem:

```bash
sudo usermod -aG systemd-journal alloy
id alloy
```

**Dijangka:** `id alloy` menyenaraikan kumpulan `systemd-journal`.

### Langkah 14 [db01]: Salin sijil CA dari monitor

`db01` perlu mempercayai sijil server monitor (bab 09). Salin `ca.crt` (**bukan** `ca.key`):

```bash
ssh NAMA_PENGGUNA@$HUB_IP 'sudo cat /opt/monitoring/nginx/certs/ca.crt' | sudo tee /etc/alloy/monitor-ca.crt > /dev/null
openssl x509 -in /etc/alloy/monitor-ca.crt -noout -subject
curl -s -o /dev/null -w "%{http_code}\n" --cacert /etc/alloy/monitor-ca.crt https://$HUB_IP/
```

Gantikan `NAMA_PENGGUNA` dengan pengguna SSH anda di `monitor`. **Dijangka:** `subject=CN = Makmal Monitoring CA` dan `302`.

### Langkah 15 [db01]: Simpan kata laluan ingest dalam fail

```bash
read -rsp "Kata laluan ingest (dari bab 09): " PW; echo
printf '%s' "$PW" | sudo tee /etc/alloy/ingest-password > /dev/null
unset PW
sudo chown root:alloy /etc/alloy/ingest-password
sudo chmod 640 /etc/alloy/ingest-password
```

### Langkah 16 [db01]: Konfigurasi Alloy

Pakej Alloy membaca `/etc/alloy/config.alloy`. Kita gantikan kandungan contohnya. `HUB_IP` dimasukkan secara automatik.

```bash
sudo tee /etc/alloy/config.alloy > /dev/null <<EOF
// Alloy di db01: journal sistem (termasuk MariaDB) -> Loki di server monitor (HTTPS)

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
  labels        = { job = "journal", host = "db01" }
  forward_to    = [loki.write.monitor.receiver]
}

// Baca kata laluan daripada fail (tidak ditulis dalam konfigurasi)
local.file "ingest_password" {
  filename  = "/etc/alloy/ingest-password"
  is_secret = true
}

loki.write "monitor" {
  endpoint {
    url = "https://$HUB_IP/loki/api/v1/push"
    basic_auth {
      username = "ingest"
      password = local.file.ingest_password.content
    }
    tls_config {
      ca_file = "/etc/alloy/monitor-ca.crt"
    }
  }
}
EOF

grep -n "url" /etc/alloy/config.alloy
```

**Dijangka:** `url = "https://192.168.1.10/loki/api/v1/push"` (IP monitor anda, bukan `$HUB_IP`).

### Langkah 17 [db01]: Mulakan Alloy

```bash
alloy fmt /etc/alloy/config.alloy > /dev/null && echo "Sintaks OK"
sudo systemctl enable alloy
sudo systemctl restart alloy
sleep 10
systemctl is-active alloy
sudo journalctl -u alloy -n 20 --no-pager | grep -iE "error|401|x509" || echo "Tiada ralat"
```

**Dijangka:** `Sintaks OK`, `active`, `Tiada ralat`.

## Bahagian E: Lihat hasil di Grafana

**Metrik** (Explore → Prometheus):

```text
up{host="db01"}
mysql_global_status_threads_connected{host="db01"}
rate(mysql_global_status_questions{host="db01"}[5m])
```

**Log** (Explore → Loki):

```text
{host="db01"}
{host="db01", unit="mariadb.service"}
```

**Dashboard:** import dashboard **1860** sekali lagi tidak perlu. Pada dashboard Node Exporter Full yang sedia ada, tukar **Job** kepada `node-servers` untuk melihat `db01`. Untuk MariaDB, import dashboard komuniti untuk mysqld_exporter (contoh **14057**, *MySQL Exporter Quickstart and Dashboard*) melalui **Dashboards → New → Import**. Jika sesetengah panel kosong, versi dashboard tidak sepadan dengan versi exporter. Gunakan pertanyaan di atas untuk membina panel sendiri.

## Bahagian F: Uji alert MariaDB

```bash
# [db01] matikan MariaDB seketika (MAKMAL SAHAJA, jangan buat di production)
sudo systemctl stop mariadb
```

Selepas kira-kira 1 minit, alert `MySQLDown` akan `firing` (UI Alertmanager melalui terowong SSH, atau Grafana → Alerting). Kemudian:

```bash
sudo systemctl start mariadb
```

Lihat juga log henti/mula di Loki: `{host="db01", unit="mariadb.service"}`.

---

✅ **Semakan bab 10**

- [ ] Target `node-servers` dan `mysql` untuk db01 berstatus `up`
- [ ] Log `{host="db01"}` kelihatan di Grafana
- [ ] Ujian alert `MySQLDown` berjaya

**Jika gagal:**

| Gejala | Punca dan penyelesaian |
|---|---|
| `mysql_up 0` | `sudo journalctl -u prometheus-mysqld-exporter -n 20`. Punca biasa: kata laluan dalam `exporter.cnf` tidak sama dengan langkah 4, atau socket berbeza (`sudo mariadb -e "SHOW VARIABLES LIKE 'socket'"`). |
| Target db01 `down`, `context deadline exceeded` | Firewall. Dari monitor: `curl -s --max-time 5 http://IP_DB01:9100/metrics \| head -1` |
| Alloy: `401 Unauthorized` | Kata laluan dalam `/etc/alloy/ingest-password` salah. Pastikan tiada baris baharu tambahan (gunakan `printf`, bukan `echo`). |
| Alloy: `x509: certificate signed by unknown authority` | `monitor-ca.crt` bukan CA server monitor. Ulang langkah 14. |
| Alloy: `x509: certificate is valid for X, not Y` | `HUB_IP` di db01 tidak sama dengan SAN sijil monitor. |
| Tiada log journal | `id alloy` tidak menunjukkan `systemd-journal`. Ulang `usermod` dan `sudo systemctl restart alloy`. |

Seterusnya: [11-kubernetes.md](11-kubernetes.md)
