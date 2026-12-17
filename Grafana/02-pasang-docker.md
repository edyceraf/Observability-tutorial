# 02. Pasang Docker

**Tujuan:** Docker Engine dipasang daripada repositori rasmi Docker dan diuji.
**Masa:** 10 minit.

## Konsep ringkas

| Istilah | Maksud |
|---|---|
| **Imej** | "Pakej" aplikasi yang lengkap (contoh: `prom/prometheus:v3.1.0`). Dimuat turun sekali. |
| **Container** | Imej yang sedang berjalan. Boleh dihentikan, dipadam dan dicipta semula. |
| **Volume / bind mount** (`-v`) | Folder pada server yang dikongsi dengan container. Data disimpan di sini supaya tidak hilang apabila container dipadam. |
| **Port** (`-p`) | Membuka port container kepada rangkaian. `-p 9090:9090` = port 9090 server ke port 9090 container. |
| **Network** | Rangkaian maya. Container dalam network yang sama boleh memanggil satu sama lain menggunakan **nama** (contoh: `http://prometheus:9090`). |

---

## Langkah 1: Buang pakej Docker lama (jika ada)

Ubuntu menyediakan pakej Docker tidak rasmi yang boleh bercanggah dengan versi rasmi.

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt-get remove -y $pkg 2>/dev/null
done
```

Mesej `Package 'xxx' is not installed` adalah normal.

## Langkah 2: Tambah repositori rasmi Docker

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

cat /etc/apt/sources.list.d/docker.list
```

**Dijangka** (Ubuntu 24.04):

```text
deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu noble stable
```

**Apa yang berlaku:** kita memuat turun kunci GPG Docker (untuk mengesahkan pakej benar-benar daripada Docker), kemudian memberitahu `apt` di mana repositori Docker berada.

## Langkah 3: Pasang Docker Engine

```bash
sudo NEEDRESTART_SUSPEND=1 apt-get update
sudo NEEDRESTART_SUSPEND=1 apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Langkah 4: Hidupkan Docker dan uji

```bash
sudo systemctl enable --now docker
sudo systemctl is-active docker
sudo docker version --format 'Client {{.Client.Version}} / Server {{.Server.Version}}'
sudo docker compose version
```

**Dijangka:**

```text
active
Client 29.x.x / Server 29.x.x
Docker Compose version v2.x.x (atau lebih baharu)
```

Uji container pertama:

```bash
sudo docker run --rm hello-world
```

Anda akan melihat `Hello from Docker!`. Ini membuktikan Docker boleh memuat turun imej dan menjalankan container. `--rm` memadam container itu selepas ia tamat.

> **Kenapa kita guna `sudo docker`?** Menambah pengguna ke kumpulan `docker` (supaya tidak perlu `sudo`) sama seperti memberi akses root penuh. Untuk pembelajaran yang selamat, kita kekalkan `sudo`.

## Langkah 5: Cipta network dan folder makmal

```bash
sudo docker network create monitoring
sudo docker network ls | grep monitoring

sudo mkdir -p /opt/monitoring /srv/monitoring
ls -ld /opt/monitoring /srv/monitoring
```

Semua container monitoring akan disambungkan ke network `monitoring`, jadi mereka boleh berhubung menggunakan nama container.

---

✅ **Semakan bab 02**

- [ ] `sudo docker run --rm hello-world` berjaya
- [ ] `sudo docker network ls` memaparkan `monitoring`
- [ ] Folder `/opt/monitoring` dan `/srv/monitoring` wujud

**Jika gagal:**

| Masalah | Penyelesaian |
|---|---|
| `Could not resolve host: download.docker.com` | Server tiada internet atau DNS. Uji `ping -c2 8.8.8.8` dan `ping -c2 google.com`. |
| `Cannot connect to the Docker daemon` | `sudo systemctl start docker`, kemudian semak `sudo journalctl -u docker -n 30`. |

Seterusnya: [03-prometheus.md](03-prometheus.md)
