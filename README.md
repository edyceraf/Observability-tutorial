# Observability Tutorial

Tutorial langkah demi langkah untuk membina sistem observability (metrik, log dan alert) dari server kosong. Ditulis untuk pemula: setiap arahan boleh disalin dan ditampal satu persatu, dengan penerangan dan semakan selepas setiap langkah.

| Folder | Isi |
|---|---|
| [Grafana/](Grafana/README.md) | Docker, Prometheus, node-exporter, Grafana, Loki, Alloy, Alertmanager dan NGINX (HTTPS), dipasang satu persatu. Kemudian memantau server MariaDB, cluster Kubernetes (k3s), peta GeoIP, dan menyatukan semuanya dengan Docker Compose. |

## Keperluan

- Ubuntu Server 24.04 LTS (VM di VirtualBox, VMware, Proxmox atau cloud)
- Akses internet dari server
- Asas menggunakan terminal (SSH)

## Lesen data pihak ketiga

Bab GeoIP menggunakan pangkalan data **DB-IP City Lite**: *IP Geolocation by [DB-IP](https://db-ip.com)*, lesen [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
