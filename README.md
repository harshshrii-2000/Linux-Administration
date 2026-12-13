# 🐧 Linux Administration

### L&T EduTech — Consolidated Linux System Administration & Shell Scripting (Projects 1–5)

![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-Scripting-4EAA25?logo=gnubash&logoColor=white)
![LVM](https://img.shields.io/badge/Storage-LVM-blue)
![systemd](https://img.shields.io/badge/systemd-GRUB%20%7C%20journald%20%7C%20rsyslog-orange)

---

## 📚 Academic & Submission Details

| Detail | Information |
|---|---|
| **Student Name** | Harshit Shrivastava |
| **Admission Number** | 25SCSE1290020 |
| **Institute / University** | Galgotias University |
| **Department** | School of Computing Science and Engineering (SCSE) |
| **Session / Semester** | 2025–2029 / 2026–27, Semester 3 |
| **Faculty Guide** | Dr. Dikhi T |
| **Repository** | [github.com/harshshrii-2000/Linux-Administration](http://github.com/harshshrii-2000/Linux-Administration) |

---

## 📑 Table of Contents

1. [Portfolio Overview](#-portfolio-overview)
2. [Project 1 — Automated User Management Script](#-project-1--automated-user-management-script)
3. [Project 2 — Network Troubleshooting Toolkit v2.0](#-project-2--network-troubleshooting-toolkit-v20)
4. [Project 3 — Custom Backup & Restore System (Cron)](#-project-3--custom-backup-and-restore-system-using-cron-jobs)
5. [Project 4 — Disk Partitioning & LVM Setup](#-project-4--disk-partitioning-and-lvm-setup)
6. [Project 5 — Customized Linux Boot & Logging System](#-project-5--customized-linux-boot-and-logging-system)
7. [Suggested Repository Structure](#-suggested-repository-structure)
8. [Conclusion](#-conclusion)

---

## 🗂 Portfolio Overview

| # | Project | Core Focus & Key Utilities |
|---|---|---|
| 1 | **Automated User Management Script** | Interactive CLI for user/group lifecycle, permissions and dual audit logging (`useradd`, `userdel`, `groupadd`, `chmod`, `chown`, `logger`, `grep`) |
| 2 | **Network Troubleshooting Toolkit v2.0** | Cross-platform ICMP, DNS, routing, TCP socket and firewall diagnostics with persistent session reports (`ping`, `traceroute`, `dig`, `ip`, `ss`, `nc`, `nft`) |
| 3 | **Custom Backup & Restore System using Cron Jobs** | Full/incremental GNU `tar` snapshots, GZIP, SHA-256 verification, chain restoration, automated `crontab` scheduling |
| 4 | **Disk Partitioning and LVM Setup** | MBR partitioning, PV/VG/LV management, online/offline resizing, extent migration, MD5 verification (`fdisk`, `pvcreate`, `vgcreate`, `lvextend`, `lvreduce`, `pvmove`) |
| 5 | **Customized Linux Boot and Logging System** | GRUB 2 and kernel parameters, persistent `journald`, severity-based `rsyslog` routing, `logrotate`, `systemd` service recovery |

---

## 👤 Project 1 — Automated User Management Script

**Script:** `user_mgmt.sh`

An interactive, menu-driven Bash utility that wraps `useradd`, `userdel`, `groupadd`, `chmod`, `chown`, `who`, `last` and `logger` in a continuous CLI loop. Every outcome is written to both `user_mgmt.log` and `syslog`.

### Problem Statement
Manual account administration is prone to syntax errors, omitted home directories and inconsistent audit records. This script enforces guided workflows with pre-execution validation (`id` and file-existence checks), post-action verification (`ls -ld`), dual audit logging and quick log filtering.

### Menu Options

| Option | Function | Underlying Behavior |
|---|---|---|
| 1 | Create user | `id` check → `useradd -m` → interactive `passwd` → log |
| 2 | Delete user | `id` check → `userdel -r` (removes home) → log |
| 3 | Create group | `groupadd` + exit-status (`$?`) evaluation |
| 4 | Set file permissions | `chmod` + `chown` + `ls -ld` verification |
| 5 | System & log report | `who`, `last -n 5`, `ip addr show`, `wc -l`, full log |
| 6 | Search log | Case-insensitive `grep -i` on `user_mgmt.log` |
| 7 | Exit | Logs exit event and terminates with `exit 0` |

### Prerequisites
- GNU/Linux (Ubuntu, Debian, CentOS, RHEL) — physical host or VMware/VirtualBox VM
- Root / `sudo` privileges and write access to the working directory

### Usage
```bash
chmod +x user_mgmt.sh
sudo ./user_mgmt.sh
```

**Tested on:** VMware Workstation — all seven menu branches and error cases (duplicate user, missing file, invalid owner) verified.

---

## 🌐 Project 2 — Network Troubleshooting Toolkit v2.0

**Script:** `toolkit.sh`

Consolidates common Linux and macOS network diagnostics into one interactive Bash menu and saves concise summaries plus raw outputs to a timestamped report at `logs/report_YYYY-MM-DD_HH-MM-SS_<pid>.txt`.

### Startup Architecture
- `umask 077` for restrictive file permissions
- Creates `logs/` and mirrors stdout/stderr via `exec > >(tee -a "$LOG") 2>&1`
- Detects OS and package manager (`apt`, `pacman`, `dnf`, `yum`, `zypper`, Homebrew)
- Verifies dependencies using `command -v`

### Menu Features

| Option | Feature | Details |
|---|---|---|
| 1 | Network Connectivity | 4 ICMP probes + numeric `traceroute`; packet loss, RTT, hop count |
| 2 | DNS Diagnostics | `nslookup` + `dig` A-record; status, resolver, query time, IPv4 answers |
| 3 | IP Configuration & Routing | Interfaces, link states, addresses, default gateway |
| 4 | Port Availability | `ss` socket summary, common-port check, `nc` TCP probe |
| 5 | Firewall Diagnostics | Read-only inspection of UFW, firewalld, nftables (PF on macOS) |
| 6 | Full Diagnostics | Runs options 1–5 sequentially with PASS/REVIEW summary |
| 7 | Diagnostic Reports | Shows report path, lists recent logs, optional snapshot |
| 8 | Dependency Check | Re-verifies tools, offers package installation |
| 0 | Exit | Prints session end time and report path |

### Verification (Debian GNU/Linux 13 "trixie", kernel 6.12.117, Bash 5.2.37)

| Scenario | Result |
|---|---|
| Initialization | All 11 required tools detected |
| Connectivity (8.8.8.8) | 4/4 replies, 0% loss, avg RTT 2.532 ms |
| DNS (google.com) | `NOERROR`, 5 IPv4 A records |
| TCP port refusal (127.0.0.1:80) | Correctly reported connection refused |
| Firewall | UFW inactive, nftables detected (6 tables, 23 chains) |
| Input validation | Invalid host / port 65536 rejected |

### Usage
```bash
bash toolkit.sh
```

> **Limitations:** ICMP may be filtered on some networks; DNS validation covers IPv4 A records only; the TCP probe checks reachability without TLS/HTTP handshake inspection; firewall inspection is strictly read-only.

---

## 💾 Project 3 — Custom Backup and Restore System using Cron Jobs

**Script:** `backup_restore.sh` (~560 lines)

A menu-driven backup utility supporting full and incremental backups with GNU `tar` snapshots, GZIP compression, SHA-256 integrity checks, guided chain restoration and automated cron scheduling.

### Objectives
- Automate protection of important files and directories
- Reduce storage and time via incremental backups
- Guarantee backup integrity before trusting it for recovery
- Make restore simple, guided and safe across many incrementals
- Maintain a full audit trail using standard Linux tools

### Tools Used
`bash` (`set -o pipefail`), GNU `tar` (`--listed-incremental`), `gzip`, `sha256sum`, `flock`, `cron`/`crontab`, `logger`, `mail` (optional)

### Directory Layout (`~/custom_backup_system` by default)

| Path | Contents |
|---|---|
| `backup/` | `.tar.gz` archives and `.sha256` files |
| `snapshots/` | `current.snar` used by GNU tar |
| `logs/backup.log` | Timestamped activity log |
| `backup_sources.conf` | Absolute paths to back up, one per line |
| `backup.lock` | `flock` lock file |

### Run Modes

| Invocation | Behavior |
|---|---|
| *(no argument)* | Interactive 13-option menu |
| `--cron-incremental` | Incremental backup (daily job) |
| `--cron-weekly` / `--cron-monthly` | Full backup (weekly / monthly jobs) |

### Menu (13 options)
Add / remove / view sources · Create full backup · Create incremental backup · List backups · Verify backup · Restore backup · Install / view / remove cron schedules · View recent logs · Exit

### Cron Schedule (installed via Option 9, no duplicates)
| Job | Schedule |
|---|---|
| Daily incremental | 02:00 every day |
| Weekly full | Sunday 03:00 |
| Monthly full | 1st of month 04:00 |

### Security Measures
`umask 077` with `chmod 700` (dirs) / `600` (files) · `flock` concurrency lock · mandatory SHA-256 and archive-path verification before extraction · basename-only archive selection · rejection of backup-directory sources/destinations · strict variable quoting

### Usage
```bash
chmod +x backup_restore.sh
./backup_restore.sh

# Custom storage location
BACKUP_BASE_DIR="$HOME/my_backups" ./backup_restore.sh

# Enable email notifications
ADMIN_EMAIL="admin@example.com" ./backup_restore.sh
```

### Future Improvements
Automated retention pruning · per-chain snapshot files · remote replication (`rsync`/`scp`) · GPG/OpenSSL encryption · selective single-file restore

---

## 🗄 Project 4 — Disk Partitioning and LVM Setup

Design a partitioning scheme with `fdisk` and implement **LVM** on NVMe devices: create PVs, VGs and LVs, format/mount ext4, resize online and offline, migrate extents with `pvmove`, and prove zero corruption using MD5 checksums.

### Storage Lifecycle

| Phase | Commands | Outcome |
|---|---|---|
| 1. Device discovery | `lsblk`, `lsblk -e 7` | Found `nvme0n1` (80G), `nvme0n2` (5G), `nvme0n3` (3G) |
| 2. Partitioning | `fdisk /dev/nvme0n2` (`n`, `+2G`, `t` → `8e`, `w`) | Two 2 GiB MBR partitions, type Linux LVM |
| 3. PV / VG / LV | `pvcreate`, `vgcreate myvg`, `lvcreate -L 1G -n lv_data` | VG `myvg` (3.99 GiB), LV `lv_data` (1 GiB) |
| 4. Format & mount | `mkfs.ext4`, `mount /dev/myvg/lv_data /mnt/data` | ext4 mounted, baseline checksum recorded |
| 5. Online extend | `lvextend -L +500M` + `resize2fs` | 1.00 GiB → 1.49 GiB without unmounting |
| 6. Offline shrink | `umount`, `e2fsck -f`, `resize2fs 800M`, `lvreduce -L 800M` | LV reduced to 800 MiB |
| 7. VG expansion | `pvcreate`, `vgextend`, `lvextend -r -l +100%FREE` | VG grown to 6.99 GiB, LV to 6.9G |
| 8. Live migration | `pvmove`, `vgreduce`, `pvremove` | 100% of extents moved off `nvme0n2p1` live |

### Data Integrity
Data in `/mnt/data/bigfile` and `/mnt/data/test.txt` was verified against a stored MD5 baseline before and after every resize, shrink, extension and `pvmove`.

```bash
md5sum /mnt/data/bigfile
# 11c0a025562e98db71d4419d0b832042  /mnt/data/bigfile
```

### Core Command Reference
```bash
sudo pvcreate /dev/nvme0n2p1 /dev/nvme0n2p2
sudo vgcreate myvg /dev/nvme0n2p1 /dev/nvme0n2p2
sudo lvcreate -L 1G -n lv_data myvg
sudo mkfs.ext4 /dev/myvg/lv_data
sudo mount /dev/myvg/lv_data /mnt/data

# Online grow
sudo lvextend -L +500M /dev/myvg/lv_data && sudo resize2fs /dev/myvg/lv_data

# Offline shrink
sudo umount /mnt/data
sudo e2fsck -f /dev/myvg/lv_data
sudo resize2fs /dev/myvg/lv_data 800M && sudo lvreduce -L 800M /dev/myvg/lv_data

# Live migration
sudo pvmove /dev/nvme0n2p1 /dev/nvme0n3
sudo vgreduce myvg /dev/nvme0n2p1 && sudo pvremove /dev/nvme0n2p1
```

> ⚠️ Always run `resize2fs` to shrink **before** `lvreduce`, and always back up data first.

---

## 🚀 Project 5 — Customized Linux Boot and Logging System

**Environment:** Lubuntu VM (Ubuntu 26.04 LTS, kernel 7.0.0-14-generic, QEMU/KVM Q35, 2.8 GiB RAM, 20 GiB disk)

### Objectives
- Replace silent boot with diagnostic kernel visibility
- Persist the journal across reboots (`journalctl -b -1`)
- Route general vs. high-priority application logs into separate rotated files
- Diagnose and repair a failed systemd boot service
- Measure startup performance with `systemd-analyze`

### 5.1 GRUB 2 Customization (`/etc/default/grub`)

| Setting | Original | Configured |
|---|---|---|
| `GRUB_TIMEOUT_STYLE` | `hidden` | `menu` |
| `GRUB_TIMEOUT` | `0` | `15` |
| `GRUB_DISTRIBUTOR` | `Ubuntu` | `Project 5 - Lubuntu` |
| `GRUB_CMDLINE_LINUX_DEFAULT` | `quiet splash` | `loglevel=7 systemd.show_status=1` |

```bash
sudo update-grub          # runs grub-mkconfig
grub-script-check /boot/grub/grub.cfg
```
A one-time `systemd.unit=multi-user.target` override booted to a text console; a normal reboot restored `graphical.target`.

### 5.2 Persistent Journal (`90-project5.conf`)
```ini
[Journal]
Storage=persistent
Compress=yes
SystemMaxUse=200M
SystemKeepFree=500M
MaxRetentionSec=7day
ForwardToSyslog=yes
```
```bash
logger -t Project5 "Persistent logging test before reboot"
sudo journalctl -b -1 -t Project5 --no-pager   # after reboot
```

### 5.3 Severity Routing with rsyslog (`10-project5.conf`)
- `local0.*` → `/var/log/project5.log` (all events)
- `local0.err` → `/var/log/project5-errors.log` (error and above)

Five test messages (`info`, `notice`, `warning`, `err`, `crit`) produced 5 lines in `project5.log` and only the 2 high-priority entries in `project5-errors.log`.

### 5.4 Log Rotation (`logrotate`)
`daily` · `rotate 7` · `compress` · `delaycompress` · `missingok` · `notifempty` · `create 0640 syslog adm` · `sharedscripts` with
`postrotate: /usr/bin/systemctl kill -s HUP rsyslog.service`

### 5.5 Service Failure Recovery
`project5-demo.service` initially failed (`exit 1/FAILURE`). After fixing the unit (`ExecStart=/usr/bin/true`, `RemainAfterExit=yes`, `WantedBy=multi-user.target`):

```bash
sudo systemctl daemon-reload
sudo systemctl reset-failed project5-demo.service
sudo systemctl restart project5-demo.service
systemctl --failed        # 0 loaded units listed
```
The unit stayed `active (exited)` across two further reboots.

### 5.6 Boot Timing

| Boot | Kernel | Initrd | Userspace | Total |
|---|---|---|---|---|
| Previous (22:32) | 538 ms | 1.533 s | 2.524 s | 4.597 s |
| Current (22:33) | 732 ms | 1.827 s | 2.985 s | 5.546 s |

`systemd-analyze blame` identified `dev-rfkill.device` (3.983 s) and virtio port devices (3.126 s) as the slowest units.

---

## 📁 Suggested Repository Structure

```text
Linux-Administration/
├── README.md
├── Linux_Administration_Harshit_Shrivastav.pdf
├── Project1-User-Management/
│   └── user_mgmt.sh
├── Project2-Network-Toolkit/
│   └── toolkit.sh
├── Project3-Backup-Restore/
│   └── backup_restore.sh
├── Project4-LVM-Setup/
│   └── commands.md
└── Project5-Boot-Logging/
    ├── grub/
    ├── journald/
    ├── rsyslog/
    ├── logrotate/
    └── systemd/
```

> Adjust folder names to match your actual repository layout.

---

## ✅ Conclusion

Across all five projects, standard Linux administrative primitives — Bash automation, network diagnostics, incremental GNU `tar` backups with cron scheduling, LVM volume management, and GRUB / `systemd` / `rsyslog` service engineering — were integrated, tested and verified for **reliability, auditability and data integrity**.

---

<p align="center">
  <b>Harshit Shrivastava</b> · 25SCSE1290020 · Galgotias University<br>
  Faculty Guide: Dr. Dikhi T
</p>
