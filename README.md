<p align="center"><img src="assets/banner.svg" alt="casaos-backup: daily restic snapshots of a CasaOS server to the server, your desktop and a third host" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Bash-script-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/restic-snapshots-0175BC?style=flat-square" alt="restic">
  <img src="https://img.shields.io/badge/systemd-timers-30D475?style=flat-square" alt="systemd timers">
  <img src="https://img.shields.io/badge/CasaOS-home%20server-FF6F00?style=flat-square" alt="CasaOS">
</p>

`casaos-backup` is one Bash script that backs up a CasaOS home server with
[restic](https://restic.net). It keeps versioned, deduplicated snapshots in up to three
places, runs them every day on systemd timers, and restores any version through a menu.

## How it works

1. **What gets saved:** app configs and databases (`/DATA/AppData`), every compose file and
   Caddy's root CA (`/var/lib/casaos`), `/etc/casaos`, and the named Docker volumes. Media,
   the OS and Docker images are left out, because they can be rebuilt or re-downloaded.
2. **Where it goes:** each destination is its own restic repository.

   | Destination | Where the snapshots live | Who runs it |
   |---|---|---|
   | `server` | a repo on the server itself | a systemd timer on the server |
   | `desktop` | a repo on your desktop, read from the server over sshfs | a systemd user timer on your desktop |
   | `extra` | any host the server can reach over SSH (`sftp:`) | a systemd timer on the server |

3. **A consistent copy:** before each run the script takes a lock on the server and pauses the
   containers with live SQLite databases (`gitea`, `gitea-act-runner`, `navidrome`). It starts
   them again on any exit, even after an error. A second run refuses to start while the lock is
   held, and a lock older than 3 hours counts as stale.
4. **Only changes are stored:** restic splits files into chunks and saves each chunk once. The
   first snapshot holds everything (about 4.3 GiB compressed here), and later ones add only what changed.
5. **Old snapshots are pruned:** after each run it keeps 14 daily, 8 weekly and
   6 monthly snapshots and deletes the rest.

## Install

Requirements on your desktop: `restic`, `sshfs`, and SSH key access as root to the server.

```bash
git clone https://github.com/Jazzmedo/casaos-backup.git
cp casaos-backup/casaos-backup ~/.local/bin/
casaos-backup --apply
```

The server address is `SERVER_HOST` at the top of the script (`root@home.internal` by default).
Change it before the first run if your server has another name.

## Commands

| Command | What it does |
|---|---|
| `casaos-backup` | Opens the menu: back up now, restore, status, and configure automatic backups. |
| `casaos-backup --run server` | Takes one snapshot into the repo on the server. |
| `casaos-backup --run desktop` | Mounts the server read-only and takes one snapshot into the repo on your desktop. |
| `casaos-backup --run extra` | Takes one snapshot into the third (SSH) destination, run from the server. |
| `casaos-backup --apply` | Installs restic and the runner on the server, creates the repo passwords, and writes the systemd timers from your config. Safe to run again. |
| `casaos-backup --status` | Shows each destination's schedule, repo size, number of snapshots, the latest one, and the lock state. |

Menu → **Configure automatic backups** turns each destination on or off, sets its time, adds
the extra destination, clears a stale lock, and re-applies the config.

## Daily snapshots

Every enabled destination gets a systemd timer that takes one snapshot a day.

1. **Pick the times.** Use the menu (Configure automatic backups), or edit
   `~/.config/casaos-backup/config.conf`:

   ```ini
   [server]
   enabled=1
   time=03:30

   [desktop]
   enabled=1
   time=12:30

   [extra]
   enabled=0
   repo=sftp:root@otherhost:/backups/casaos.restic
   time=04:15
   ```

2. **Apply it.** `casaos-backup --apply` writes the timers (`OnCalendar=*-*-* HH:MM:00`) and
   enables them. It also turns on systemd *linger* for your user, so the desktop timer runs
   even before you log in.
3. **Check that they're scheduled.**

   ```bash
   systemctl --user list-timers 'casaos-*'                 # desktop timer
   ssh root@home.internal systemctl list-timers 'casaos-*'  # server and extra timers
   casaos-backup --status                                  # snapshots taken so far
   ```

The timers use `Persistent=true`, so a run missed while a machine was off happens as soon as
it is back on. Keep both `server` and `desktop` on: the server copy covers bad upgrades and app
mistakes, and the desktop copy survives the server's disk dying.

## Restore

Pick **Restore** in the menu, choose a destination and any snapshot. Files go to a staging
folder on the server (`/DATA/RESTORE/<id>/`) first, and nothing replaces live data until you
confirm. The full guide, including a rebuild on new hardware, is in [RESTORE.md](RESTORE.md).
[AGENTS.md](AGENTS.md) has the same operations as plain commands for scripts and AI agents.
