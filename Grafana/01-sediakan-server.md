# 01. Sediakan Server `monitor`

**Tujuan:** server Ubuntu yang dikemas kini, dengan nama, masa dan firewall yang betul.
**Masa:** 15 minit.

---

## Langkah 1: Log masuk ke server

Dari komputer anda (Windows: PowerShell atau Windows Terminal; macOS/Linux: Terminal):

```sh
ssh NAMA_PENGGUNA@192.168.1.10
```

Gantikan `NAMA_PENGGUNA` dan IP dengan nilai server anda. Kali pertama, taip `yes` untuk menerima kunci server.

## Langkah 2: Kemas kini sistem

```bash
sudo NEEDRESTART_SUSPEND=1 apt-get update
sudo NEEDRESTART_SUSPEND=1 apt-get -y upgrade
sudo NEEDRESTART_SUSPEND=1 apt-get install -y curl jq tmux ca-certificates
```

**Apa itu `NEEDRESTART_SUSPEND=1`?** Selepas `apt`, Ubuntu menjalankan `needrestart`, yang boleh memaparkan menu ungu bertanya servis mana untuk dimulakan semula, atau memulakan semula servis secara automatik. Ada kes di mana servis keselamatan (antivirus/EDR) dimulakan semula dan memutuskan sesi SSH anda. Pemboleh ubah ini menangguhkan langkah itu supaya anda kekal dalam kawalan.

Semak sama ada server perlu dimulakan semula:

```bash
cat /var/run/reboot-required 2>/dev/null || echo "Tidak perlu reboot"
```

Jika memaparkan `*** System restart required ***`, jalankan `sudo reboot`, tunggu satu minit, dan log masuk semula.

## Langkah 3: Nama server dan zon masa

```bash
sudo hostnamectl set-hostname monitor
sudo timedatectl set-timezone Asia/Kuala_Lumpur
timedatectl
```

**Dijangka:**

```text
               Local time: Thu 2026-12-17 10:15:02 +08
           Time zone: Asia/Kuala_Lumpur (+08, +0800)
System clock synchronized: yes
              NTP service: active
```

**Kenapa masa penting:** metrik dan log disusun mengikut masa. Jika jam server salah, graf akan kosong atau log akan ditolak oleh Loki. `System clock synchronized` **mesti** `yes`.

## Langkah 4: Catat IP server (HUB_IP)

```bash
hostname -I
```

Nombor pertama ialah IP server, contohnya `192.168.1.10`. Simpan dalam pemboleh ubah `HUB_IP` supaya boleh digunakan dalam bab seterusnya. **Gantikan IP di bawah dengan IP anda:**

```bash
echo 'export HUB_IP=192.168.1.10' >> ~/.bashrc
source ~/.bashrc
echo "HUB_IP ialah $HUB_IP"
```

> Setiap kali anda log masuk semula, `HUB_IP` dimuatkan secara automatik. Semak dengan `echo $HUB_IP` jika ragu-ragu.

## Langkah 5: Firewall asas (ufw)

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw --force enable
sudo ufw status
```

> ⚠️ **Wajib benarkan `OpenSSH` dahulu** sebelum `enable`. Jika tidak, anda akan terkunci di luar server.

> **Perhatian penting:** port yang dibuka oleh Docker (`-p 9090:9090` dan lain-lain) **memintas ufw**, kerana Docker menulis peraturan iptables sendiri. Bab 09 menunjukkan cara sebenar menutup port tersebut.

## Langkah 6: Belajar tmux (sangat disyorkan)

`tmux` memastikan kerja anda terus berjalan walaupun sambungan SSH terputus.

```sh
tmux new -s makmal        # mula sesi baharu bernama "makmal"
# ... buat kerja seperti biasa ...
# Jika SSH terputus, log masuk semula dan sambung:
tmux attach -t makmal
```

Kekunci berguna: `Ctrl+b` kemudian `d` untuk keluar dari tmux tanpa menutup sesi.

---

✅ **Semakan bab 01**

- [ ] `timedatectl` memaparkan `System clock synchronized: yes`
- [ ] `echo $HUB_IP` memaparkan IP server
- [ ] `sudo ufw status` memaparkan `Status: active` dengan OpenSSH dibenarkan

Seterusnya: [02-pasang-docker.md](02-pasang-docker.md)
