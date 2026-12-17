# 11. Kubernetes: Cluster Menghantar Metrik dan Log (Lanjutan)

**Tujuan:** cluster Kubernetes (k3s satu node) menghantar metrik dan log pod ke server `monitor` melalui HTTPS.
**Masa:** 45 minit.
**Prasyarat:** bab 01 hingga 09 siap. Server ketiga `k3s01` (Ubuntu 24.04, 2 vCPU, 4 GB RAM).

## Konsep ringkas

Untuk server biasa, Prometheus di `monitor` **menarik** metrik. Untuk Kubernetes, arah dibalikkan: cluster **menolak** data ke `monitor`.

```text
+----------- cluster k3s -----------+                 +---- monitor ----+
| Prometheus kecil (simpan 6 jam) --|--remote write-->| NGINX -> Prometheus
| node-exporter, kube-state-metrics |   (HTTPS)       |                 |
| Alloy (log pod + events) ---------|--push log------>| NGINX -> Loki   |
+-----------------------------------+                 +-----------------+
```

**Kenapa tolak, bukan tarik?** Pod dan IP dalam Kubernetes sentiasa berubah, dan rangkaian dalaman cluster biasanya tidak boleh dicapai dari luar. Lebih mudah dan lebih selamat jika cluster yang menghantar keluar ke satu alamat tetap.

| Komponen dalam cluster | Fungsi |
|---|---|
| **kube-prometheus-stack** | Pakej Helm: Prometheus Operator, Prometheus, node-exporter, kube-state-metrics (status pod/deployment) |
| **Label `cluster`** | Setiap metrik dan log ditanda `cluster="makmal-k3s"`, supaya boleh dibezakan daripada cluster lain |
| **Alloy** | Membaca log setiap pod dan Kubernetes *events* melalui API Kubernetes |

---

## Bahagian A: Sediakan cluster k3s

### Langkah 1 [k3s01]: Asas server

```bash
sudo hostnamectl set-hostname k3s01
sudo timedatectl set-timezone Asia/Kuala_Lumpur
sudo NEEDRESTART_SUSPEND=1 apt-get update
sudo NEEDRESTART_SUSPEND=1 apt-get install -y curl
echo 'export HUB_IP=192.168.1.10' >> ~/.bashrc       # GANTI dengan IP monitor
echo 'export KUBECONFIG=$HOME/.kube/config' >> ~/.bashrc
source ~/.bashrc
echo "HUB_IP = $HUB_IP"
```

### Langkah 2 [k3s01]: Pasang k3s

k3s ialah Kubernetes ringan daripada SUSE/Rancher. Pemasang rasminya memuat turun binari dan mencipta servis systemd.

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.31.4+k3s1 sh -
sudo systemctl is-active k3s
```

Sediakan `kubectl` untuk pengguna anda:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config
kubectl get nodes
```

**Dijangka:** satu node `k3s01` berstatus `Ready` (mungkin mengambil masa sehingga satu minit).

### Langkah 3 [k3s01]: Pasang Helm

Helm ialah "apt untuk Kubernetes": memasang aplikasi lengkap daripada *chart*.

```bash
sudo snap install helm --classic
helm version --short
```

### Langkah 4 [k3s01]: Uji laluan ke monitor dari dalam cluster

```bash
kubectl run nettest --rm -i --restart=Never --image=curlimages/curl:8.11.1 -- \
  curl -sk -o /dev/null -w "%{http_code}\n" https://$HUB_IP/
```

**Dijangka:** `302` (kemudian `pod "nettest" deleted`). Jika `000`, pod tidak dapat mencapai monitor di port 443. Selesaikan firewall sebelum teruskan.

## Bahagian B: Rahsia (Secret) untuk menyambung ke monitor

### Langkah 5 [k3s01]: Namespace dan sijil CA

```bash
kubectl create namespace monitoring

ssh NAMA_PENGGUNA@$HUB_IP 'sudo cat /opt/monitoring/nginx/certs/ca.crt' > /tmp/monitor-ca.crt
openssl x509 -in /tmp/monitor-ca.crt -noout -subject
kubectl -n monitoring create secret generic ingest-ca --from-file=ca.crt=/tmp/monitor-ca.crt
rm /tmp/monitor-ca.crt
```

### Langkah 6 [k3s01]: Kata laluan ingest

```bash
read -rsp "Kata laluan ingest (dari bab 09): " PW; echo
kubectl -n monitoring create secret generic ingest-auth \
  --from-literal=username=ingest --from-literal=password="$PW"
unset PW
kubectl -n monitoring get secrets
```

**Dijangka:** dua Secret, `ingest-ca` dan `ingest-auth`.

> **Secret** menyimpan data sensitif dalam Kubernetes. Pod membacanya sebagai fail atau pemboleh ubah persekitaran, jadi kata laluan tidak ditulis dalam fail konfigurasi.

## Bahagian C: Metrik (kube-prometheus-stack)

### Langkah 7 [k3s01]: Tambah repositori Helm

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

> **Jika `helm repo add prometheus-community` gagal dengan `context deadline exceeded`:** indeks repositori itu besar dan boleh tamat masa pada rangkaian perlahan atau di belakang antivirus/proksi yang memeriksa HTTPS. Langkau repo itu dan gunakan versi OCI dalam langkah 9 (tidak perlu memuat turun indeks).

### Langkah 8 [k3s01]: Fail values

`<<EOF` tanpa tanda petik: `$HUB_IP` akan digantikan dengan IP sebenar.

```bash
mkdir -p ~/monitoring
cat > ~/monitoring/kps-values.yaml <<EOF
# kube-prometheus-stack VERSI RINGAN: kumpul dan hantar sahaja.
# Grafana, Alertmanager dan peraturan alert sudah ada di server monitor.
fullnameOverride: kps

grafana:
  enabled: false
alertmanager:
  enabled: false
defaultRules:
  create: false

prometheus:
  prometheusSpec:
    retention: 6h                       # penampan sementara jika monitor tidak dapat dicapai
    externalLabels:
      cluster: makmal-k3s               # label pada SETIAP metrik dari cluster ini
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    resources:
      requests: { cpu: 100m, memory: 512Mi }
      limits: { memory: 1Gi }
    remoteWrite:
      - url: https://$HUB_IP/api/v1/write
        basicAuth:
          username: { name: ingest-auth, key: username }
          password: { name: ingest-auth, key: password }
        tlsConfig:
          ca:
            secret: { name: ingest-ca, key: ca.crt }

prometheus-node-exporter:
  tolerations:
    - operator: Exists                  # berjalan di semua node termasuk control-plane

# k3s menjalankan komponen ini di dalam satu proses; tidak boleh di-scrape secara berasingan
kubeEtcd: { enabled: false }
kubeScheduler: { enabled: false }
kubeControllerManager: { enabled: false }
kubeProxy: { enabled: false }
EOF

grep -n "url:\|cluster:" ~/monitoring/kps-values.yaml
```

**Dijangka:** `url: https://192.168.1.10/api/v1/write` (IP monitor anda) dan `cluster: makmal-k3s`.

### Langkah 9 [k3s01]: Pasang

```bash
helm -n monitoring upgrade --install kps prometheus-community/kube-prometheus-stack \
  --version 93.11.0 -f ~/monitoring/kps-values.yaml --wait --timeout 10m
kubectl -n monitoring get pods
```

Alternatif OCI (chart yang sama, terus dari GitHub Container Registry):

```sh
helm -n monitoring upgrade --install kps oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --version 93.11.0 -f ~/monitoring/kps-values.yaml --wait --timeout 10m
```

**Dijangka:** pod `kps-operator`, `kps-kube-state-metrics`, `kps-prometheus-node-exporter-xxxxx` dan `prometheus-kps-prometheus-0`, semuanya `Running`. Pemasangan pertama mengambil masa beberapa minit kerana imej dimuat turun. Jika `--wait` tamat masa, semak `kubectl -n monitoring get pods` dan `kubectl -n monitoring get events --sort-by=.lastTimestamp | tail`.

### Langkah 10 [k3s01]: Semak penghantaran

```bash
sleep 60
kubectl -n monitoring logs prometheus-kps-prometheus-0 -c prometheus | grep -iE "remote|401|x509" | tail -5
```

Tiada `401`, `x509` atau `error` berulang. Kemudian di **Grafana → Explore → Prometheus**:

```text
count by (job) (up{cluster="makmal-k3s"})
```

**Dijangka:** job seperti `kubelet`, `node-exporter`, `kube-state-metrics`, `apiserver`.

## Bahagian D: Log (Alloy)

### Langkah 11 [k3s01]: Fail values Alloy

Alloy dijalankan sebagai **satu pod** (Deployment) yang membaca log semua pod dan events melalui API Kubernetes. Ini mudah dan memadai untuk cluster kecil.

```bash
cat > ~/monitoring/alloy-values.yaml <<EOF
alloy:
  configMap:
    create: true
    content: |
      // Log semua pod (melalui API Kubernetes)
      discovery.kubernetes "pods" {
        role = "pod"
      }

      discovery.relabel "pods" {
        targets = discovery.kubernetes.pods.targets
        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
      }

      loki.source.kubernetes "pods" {
        targets    = discovery.relabel.pods.output
        forward_to = [loki.write.monitor.receiver]
      }

      // Kubernetes events (OOMKilled, BackOff, FailedScheduling ...).
      // Events hilang dari API selepas ~1 jam; di Loki ia disimpan.
      loki.source.kubernetes_events "events" {
        log_format = "logfmt"
        forward_to = [loki.write.monitor.receiver]
      }

      loki.write "monitor" {
        endpoint {
          url = "https://$HUB_IP/loki/api/v1/push"
          basic_auth {
            username = sys.env("INGEST_USER")
            password = sys.env("INGEST_PASS")
          }
          tls_config {
            ca_file = "/etc/ingest-ca/ca.crt"
          }
        }
        external_labels = { cluster = "makmal-k3s" }
      }

  extraEnv:
    - name: INGEST_USER
      valueFrom: { secretKeyRef: { name: ingest-auth, key: username } }
    - name: INGEST_PASS
      valueFrom: { secretKeyRef: { name: ingest-auth, key: password } }
  mounts:
    varlog: false
    extra:
      - { name: ingest-ca, mountPath: /etc/ingest-ca, readOnly: true }
  resources:
    requests: { cpu: 50m, memory: 128Mi }
    limits: { memory: 512Mi }

controller:
  type: deployment
  replicas: 1
  volumes:
    extra:
      - { name: ingest-ca, secret: { secretName: ingest-ca } }
EOF

grep -n "url =" ~/monitoring/alloy-values.yaml
```

> **Untuk cluster besar (production):** jalankan Alloy sebagai **DaemonSet** (satu pod setiap node) yang membaca log pod pada node itu sahaja (`selectors { field = "spec.nodeName=..." }`), dan pod Alloy kedua untuk events. Satu pod yang membaca semua log melalui API tidak sesuai untuk ratusan pod.

### Langkah 12 [k3s01]: Pasang Alloy

```bash
helm -n monitoring upgrade --install alloy grafana/alloy \
  --version 1.16.0 -f ~/monitoring/alloy-values.yaml --wait --timeout 5m
kubectl -n monitoring get pods -l app.kubernetes.io/name=alloy
sleep 30
kubectl -n monitoring logs deploy/alloy -c alloy | grep -iE "error|401|x509" | tail -5 || true
```

**Dijangka:** pod `alloy-xxxxx` `Running` dengan `2/2` (Alloy + config-reloader), dan tiada ralat berulang.

## Bahagian E: Lihat hasil di Grafana

**Log** (Explore → Loki):

```text
{cluster="makmal-k3s"}
{cluster="makmal-k3s", namespace="kube-system"}
{cluster="makmal-k3s", job="loki.source.kubernetes_events"}
```

Label `job` ditetapkan secara automatik oleh Alloy: log pod menggunakan `job="loki.source.kubernetes.pods"`, dan events menggunakan `job="loki.source.kubernetes_events"`.

**Dashboard komuniti untuk Kubernetes** (Dashboards → New → Import):

| ID | Dashboard |
|---|---|
| 15757 | Kubernetes / Views / Global |
| 15758 | Kubernetes / Views / Namespaces |
| 15759 | Kubernetes / Views / Nodes |
| 15760 | Kubernetes / Views / Pods |

**Latihan:** cipta pod yang sentiasa gagal, kemudian siasat menggunakan metrik dan log:

```bash
kubectl create deployment rosak --image=busybox:1.36 -- sh -c 'echo "Aplikasi mula"; sleep 5; echo "ERROR: sambungan DB gagal"; exit 1'
```

- Metrik: `kube_pod_container_status_restarts_total{cluster="makmal-k3s", namespace="default"}` meningkat.
- Log: `{cluster="makmal-k3s", namespace="default"} |= "ERROR"`.
- Events: cari `BackOff` dalam `{cluster="makmal-k3s"} |= "BackOff"`.

Selepas selesai:

```bash
kubectl delete deployment rosak
```

## Membuang (rollback)

```sh
helm -n monitoring uninstall alloy kps
kubectl delete namespace monitoring
```

CRD Prometheus Operator kekal dalam cluster. Padam hanya jika tiada sistem lain yang menggunakannya.

---

✅ **Semakan bab 11**

- [ ] `up{cluster="makmal-k3s"}` ada data di Grafana
- [ ] `{cluster="makmal-k3s"}` memaparkan log pod
- [ ] Latihan pod `rosak`: restart dan log ERROR kelihatan

**Jika gagal:**

| Gejala dalam log | Punca dan penyelesaian |
|---|---|
| `401 Unauthorized` | Kata laluan dalam Secret `ingest-auth` salah. `kubectl -n monitoring delete secret ingest-auth`, ulang langkah 6, kemudian `kubectl -n monitoring rollout restart statefulset/prometheus-kps-prometheus deploy/alloy` |
| `x509: certificate signed by unknown authority` | Secret `ingest-ca` bukan CA monitor. Cipta semula (langkah 5). |
| `x509: certificate is valid for X, not Y` | `HUB_IP` dalam values tidak sama dengan SAN sijil monitor. |
| Pod `Pending` | Sumber node tidak cukup: `kubectl -n monitoring describe pod NAMA_POD` dan lihat bahagian *Events*. |

Seterusnya: [12-geoip.md](12-geoip.md)
