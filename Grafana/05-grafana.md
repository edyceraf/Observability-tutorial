# 05. Grafana

**Tujuan:** Grafana berjalan, disambung ke Prometheus secara automatik, dan anda mempunyai dashboard server pertama.
**Masa:** 20 minit.

## Konsep ringkas

- Grafana **tidak menyimpan metrik**. Ia membaca daripada **data source** (Prometheus, Loki dan lain-lain) dan memaparkannya.
- **Provisioning** = konfigurasi Grafana melalui fail. Data source dan dashboard dicipta secara automatik semasa Grafana bermula, jadi tidak perlu klik satu persatu dan hasilnya sama setiap kali.

---

## Langkah 1: Cipta folder

```bash
sudo mkdir -p /opt/monitoring/grafana/provisioning/datasources
sudo mkdir -p /opt/monitoring/grafana/provisioning/dashboards
sudo mkdir -p /opt/monitoring/grafana/dashboards
sudo mkdir -p /srv/monitoring/grafana
sudo chown -R 472:472 /srv/monitoring/grafana
```

Container Grafana berjalan sebagai UID **472**.

## Langkah 2: Data source Prometheus (provisioning)

```bash
sudo tee /opt/monitoring/grafana/provisioning/datasources/datasources.yaml > /dev/null <<'EOF'
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus              # ID tetap: dashboard boleh merujuknya
    type: prometheus
    access: proxy                # Grafana (bukan pelayar) yang menghubungi Prometheus
    url: http://prometheus:9090  # nama container dalam network "monitoring"
    isDefault: true
EOF
```

## Langkah 3: Pembekal dashboard (provisioning)

Fail ini memberitahu Grafana supaya memuatkan setiap fail JSON dalam folder `dashboards`.

```bash
sudo tee /opt/monitoring/grafana/provisioning/dashboards/dashboards.yaml > /dev/null <<'EOF'
apiVersion: 1
providers:
  - name: makmal
    folder: Makmal
    type: file
    allowUiUpdates: true
    options:
      path: /etc/grafana/dashboards
EOF
```

## Langkah 4: Jalankan Grafana

```bash
sudo docker run -d --name grafana \
  --network monitoring \
  --restart unless-stopped \
  --user 472:472 \
  -p 3000:3000 \
  -e GF_USERS_ALLOW_SIGN_UP=false \
  -e GF_ANALYTICS_REPORTING_ENABLED=false \
  -e GF_ANALYTICS_CHECK_FOR_UPDATES=false \
  -v /opt/monitoring/grafana/provisioning:/etc/grafana/provisioning:ro \
  -v /opt/monitoring/grafana/dashboards:/etc/grafana/dashboards:ro \
  -v /srv/monitoring/grafana:/var/lib/grafana \
  grafana/grafana:11.4.0
```

| Pilihan | Maksud |
|---|---|
| `-p 3000:3000` | UI Grafana di port 3000 (sementara; bab 09 memindahkannya ke HTTPS) |
| `GF_USERS_ALLOW_SIGN_UP=false` | Orang lain tidak boleh mendaftar akaun sendiri |
| `GF_ANALYTICS_REPORTING_ENABLED=false` | Jangan hantar statistik penggunaan ke luar |
| `GF_ANALYTICS_CHECK_FOR_UPDATES=false` | Jangan semak versi baharu di grafana.com |
| `/var/lib/grafana` | Pangkalan data Grafana (pengguna, dashboard yang disimpan, tetapan) |

## Langkah 5: Semak

```bash
sleep 15
sudo docker logs grafana 2>&1 | grep -iE "HTTP Server Listen|error" | tail -5
curl -s http://localhost:3000/api/health | jq
```

Baris `HTTP Server Listen` bermaksud Grafana sudah sedia. Ralat yang menyebut `grafana.com` (contoh pemasangan plugin) bermaksud server tiada akses internet ke grafana.com. Ia tidak menghalang Grafana berfungsi.

**Dijangka:**

```text
{
  "database": "ok",
  "version": "11.4.0",
  ...
}
```

Semak bahawa data source telah dicipta (pengguna lalai `admin`, kata laluan `admin`):

```bash
curl -s -u admin:admin http://localhost:3000/api/datasources | jq '.[] | {name, uid, url}'
```

## Langkah 6: Log masuk dan tukar kata laluan

1. Pelayar: `http://HUB_IP:3000`
2. Pengguna `admin`, kata laluan `admin`.
3. Grafana **memaksa** anda menukar kata laluan. Pilih kata laluan kuat dan simpan dalam password manager.

> Selepas ini, arahan `curl -u admin:admin` tidak lagi berfungsi. Gantikan dengan kata laluan baharu anda jika mahu menggunakan API.

4. **Connections → Data sources → Prometheus**. Tatal ke bawah dan klik **Test**. Mesej yang dijangka: `Successfully queried the Prometheus API`.

## Langkah 7: Import dashboard server (Node Exporter Full)

Komuniti Grafana berkongsi ribuan dashboard di [grafana.com/grafana/dashboards](https://grafana.com/grafana/dashboards). Kita import dashboard **1860 (Node Exporter Full)**:

1. Menu kiri: **Dashboards → New → Import**.
2. Dalam *Find and import dashboards*, taip `1860` dan klik **Load**.
3. Pada **Prometheus**, pilih data source `Prometheus`.
4. Klik **Import**.

Di bahagian atas dashboard, pilih **Job** = `node`. Senarai server (host/instance) di sebelahnya akan memaparkan `node-exporter:9100`. Anda akan melihat CPU, RAM, disk dan rangkaian server `monitor`.

> **Jika import gagal** dengan ralat rangkaian, server Grafana tiada akses internet ke grafana.com. Muat turun JSON dari laman dashboard itu di komputer anda, kemudian **Import → Upload dashboard JSON file**.

## Langkah 8: Bina panel sendiri (latihan)

1. **Dashboards → New → New dashboard → Add visualization → Prometheus**.
2. Dalam kotak pertanyaan (mod **Code**), tampal:
   ```text
   (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
   ```
3. Di panel kanan: **Title** = `RAM digunakan`, **Standard options → Unit** = `Percent (0-100)`.
4. Klik **Save dashboard**, beri nama `Latihan saya`.

---

✅ **Semakan bab 05**

- [ ] Log masuk Grafana berjaya dan kata laluan admin telah ditukar
- [ ] Data source Prometheus: **Test** berjaya
- [ ] Dashboard Node Exporter Full memaparkan data

**Jika gagal:**

| Gejala | Punca dan penyelesaian |
|---|---|
| Container `Restarting`, log `GF_PATHS_DATA ... is not writable` | `sudo chown -R 472:472 /srv/monitoring/grafana` kemudian `sudo docker restart grafana` |
| Data source Test gagal: `no such host` | Grafana dan Prometheus tidak dalam network yang sama. Semak `sudo docker inspect grafana --format '{{json .NetworkSettings.Networks}}'` |
| Lupa kata laluan admin | `sudo docker exec -it grafana grafana cli admin reset-admin-password KATA_LALUAN_BARU` |

Seterusnya: [06-loki.md](06-loki.md)
