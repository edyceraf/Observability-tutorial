# Tutorial Monitoring dan Logging dengan Grafana (Dari Kosong)

Tutorial ini membina sistem **monitoring (metrik), logging (log) dan alert** yang lengkap, langkah demi langkah, bermula dari server Ubuntu kosong.

Tiada skrip automasi. Setiap fail konfigurasi ditulis sendiri (copy paste), dan setiap servis dijalankan **satu persatu** dan disemak sebelum ke langkah seterusnya. Selepas tamat, anda faham apa fungsi setiap komponen dan bagaimana ia bersambung.

## Apa yang akan dibina

```mermaid
flowchart LR
  subgraph MON["Server monitor (Docker)"]
    ngx["NGINX :443<br/>HTTPS + kata laluan"]
    prom["Prometheus<br/>simpan metrik"]
    loki["Loki<br/>simpan log"]
    graf["Grafana<br/>dashboard"]
    am["Alertmanager<br/>hantar alert"]
    ne["node-exporter<br/>metrik server"]
    alloy["Alloy<br/>kutip log"]
  end
  subgraph DB["Server db01"]
    ne2["node_exporter"]
    me["mysqld_exporter"]
    alloy2["Alloy"]
  end
  subgraph K8S["Cluster Kubernetes (lanjutan)"]
    kps["Prometheus kecil"]
    alloy3["Alloy"]
  end
  user(["Anda (pelayar)"]) -->|HTTPS| ngx
  ngx --> graf
  graf --> prom
  graf --> loki
  prom -->|tarik metrik| ne
  prom -->|tarik metrik| ne2
  prom -->|tarik metrik| me
  prom --> am
  alloy --> loki
  alloy2 -->|tolak log| ngx
  kps -->|tolak metrik| ngx
  alloy3 -->|tolak log| ngx
  ngx --> prom
  ngx --> loki
```

| Komponen | Fungsi dalam satu ayat |
|---|---|
| **Prometheus** | Pangkalan data metrik. Ia **menarik** (scrape) nombor seperti CPU, RAM dan disk daripada sasaran setiap 15 saat. |
| **node-exporter** | Agen kecil yang mendedahkan metrik server (CPU, RAM, disk, rangkaian) untuk ditarik oleh Prometheus. |
| **Grafana** | Paparan: dashboard, graf dan carian log. Ia tidak menyimpan data sendiri. |
| **Loki** | Pangkalan data log. Seperti Prometheus, tetapi untuk baris log. |
| **Alloy** | Agen yang membaca log (systemd journal, container) dan **menolak**nya ke Loki. |
| **Alertmanager** | Menerima alert daripada Prometheus dan menghantarnya (e-mel, Telegram). |
| **NGINX** | Satu-satunya pintu masuk: HTTPS dan kata laluan. Servis lain disembunyikan di belakangnya. |

## Keperluan makmal

| Server | Kegunaan | Minimum | Bab |
|---|---|---|---|
| `monitor` | Semua komponen monitoring | Ubuntu 24.04, 2 vCPU, 4 GB RAM, 40 GB disk | 01 hingga 09 |
| `db01` | Server yang dipantau (MariaDB) | Ubuntu 24.04, 1 vCPU, 2 GB RAM, 20 GB disk | 10 |
| `k3s01` | Cluster Kubernetes (pilihan, lanjutan) | Ubuntu 24.04, 2 vCPU, 4 GB RAM, 30 GB disk | 11 |

Semua server mesti boleh berhubung antara satu sama lain dan ada akses internet (untuk memuat turun pakej dan imej Docker). VM di VirtualBox, VMware, Proxmox atau cloud boleh digunakan.

## Kandungan

| Bab | Fail | Hasil |
|---|---|---|
| 01 | [01-sediakan-server.md](01-sediakan-server.md) | Server dikemas kini, masa betul, firewall asas |
| 02 | [02-pasang-docker.md](02-pasang-docker.md) | Docker dipasang dan diuji |
| 03 | [03-prometheus.md](03-prometheus.md) | Prometheus berjalan, pertanyaan PromQL pertama |
| 04 | [04-node-exporter.md](04-node-exporter.md) | Metrik CPU, RAM dan disk server |
| 05 | [05-grafana.md](05-grafana.md) | Dashboard pertama |
| 06 | [06-loki.md](06-loki.md) | Pangkalan data log berjalan |
| 07 | [07-alloy.md](07-alloy.md) | Log server dan container mengalir ke Loki |
| 08 | [08-alertmanager.md](08-alertmanager.md) | Alert berfungsi (dan Telegram, pilihan) |
| 09 | [09-nginx-https.md](09-nginx-https.md) | HTTPS, kata laluan, port lain ditutup |
| 10 | [10-pantau-server-lain.md](10-pantau-server-lain.md) | Server `db01` dengan MariaDB dipantau (metrik + log) |
| 11 | [11-kubernetes.md](11-kubernetes.md) | Cluster Kubernetes menghantar metrik dan log (lanjutan) |
| 12 | [12-geoip.md](12-geoip.md) | Peta lokasi pelawat daripada log NGINX (pilihan) |
| 13 | [13-docker-compose.md](13-docker-compose.md) | Semua servis disatukan dalam satu fail Compose |
| 14 | [14-troubleshooting.md](14-troubleshooting.md) | Masalah lazim dan cara menyelesaikannya |

Ikut bab **mengikut urutan**. Setiap bab bergantung pada bab sebelumnya.

## Cara menggunakan tutorial ini

1. **Salin satu blok kod pada satu masa**, tampal ke terminal, tekan Enter, dan baca outputnya sebelum ke blok seterusnya.
2. Baris yang bermula dengan `#` ialah **komen** (penerangan). Komen tidak dijalankan, jadi selamat ditampal.
3. Blok bertanda **Dijangka** menunjukkan contoh output. Output anda mungkin berbeza sedikit (tarikh, nombor), tetapi bentuknya patut sama.
4. Apabila arahan memaparkan ralat, **berhenti**. Rujuk bahagian "Jika gagal" dalam bab itu atau [14-troubleshooting.md](14-troubleshooting.md). Jangan teruskan dengan langkah yang gagal.
5. Gantikan nilai contoh seperti `192.168.1.10` dengan nilai sebenar makmal anda.

### Asas yang perlu tahu

| Perkara | Maksud |
|---|---|
| `sudo` | Jalankan arahan sebagai pentadbir (root). Ia akan meminta kata laluan anda sekali. |
| `sudo tee FAIL <<'EOF'` ... `EOF` | Cara menulis fail konfigurasi dengan copy paste. Semua baris antara `<<'EOF'` dan `EOF` disimpan ke dalam fail. Pastikan baris `EOF` terakhir juga ditampal. |
| `<<'EOF'` vs `<<EOF` | Dengan tanda petik, teks disimpan **sama tepat**. Tanpa tanda petik, pemboleh ubah seperti `$HUB_IP` digantikan dengan nilainya. |
| `curl` | Menghantar permintaan HTTP dari terminal. Digunakan untuk menyemak servis. |
| `docker ps` | Senarai container yang sedang berjalan. |
| `docker logs NAMA` | Log container. Tempat pertama untuk dirujuk apabila container bermasalah. |

## Versi perisian dalam tutorial

| Perisian | Imej / versi |
|---|---|
| Prometheus | `prom/prometheus:v3.1.0` |
| node-exporter | `prom/node-exporter:v1.8.2` |
| Grafana | `grafana/grafana:11.4.0` |
| Loki | `grafana/loki:3.3.2` |
| Alloy | `grafana/alloy:v1.5.1` |
| Alertmanager | `prom/alertmanager:v0.28.0` |
| NGINX | `nginx:1.27-alpine` |

Versi ditetapkan (bukan `latest`) supaya semua pelajar mendapat hasil yang sama. Dalam persekitaran sebenar, semak keluaran stabil terkini dan nota perubahan sebelum menaik taraf.

## Struktur folder di server `monitor`

```text
/opt/monitoring/          <- konfigurasi (kecil, boleh disimpan dalam Git)
├── prometheus/           prometheus.yml, rules/, targets/
├── alertmanager/         alertmanager.yml
├── loki/                 loki-config.yaml
├── grafana/              provisioning/, dashboards/
├── alloy/                config.alloy
└── nginx/                nginx.conf, certs/, htpasswd
/srv/monitoring/          <- data (besar, perlu backup)
├── prometheus/  ├── alertmanager/  ├── loki/  ├── grafana/  └── alloy/
```

Konfigurasi dan data diasingkan. Container boleh dipadam dan dicipta semula pada bila-bila masa tanpa kehilangan data, kerana data berada di `/srv/monitoring` pada server dan bukan di dalam container.
