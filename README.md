# Observability Tutorial

> **In English:** a step-by-step, beginner-friendly guide (written in Bahasa Malaysia) to building a complete observability stack, metrics, logs and alerts, starting from an empty Ubuntu server. There are no automation scripts: every config file is written by hand, and each service is started and verified before moving on.
>
> | # | Chapter | # | Chapter |
> |---|---|---|---|
> | 1 | Preparing the server | 8 | Alertmanager |
> | 2 | Installing Docker | 9 | NGINX with HTTPS and basic auth |
> | 3 | Prometheus | 10 | Monitoring other servers (MariaDB) |
> | 4 | node-exporter | 11 | Kubernetes (k3s) |
> | 5 | Grafana | 12 | GeoIP maps |
> | 6 | Loki | 13 | Consolidating with Docker Compose |
> | 7 | Grafana Alloy | 14 | Troubleshooting |
>
> Start at [Grafana/README.md](Grafana/README.md).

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
