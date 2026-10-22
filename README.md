<div align="center">

# CasaOS · Backup · restic

**An interactive backup manager for a CasaOS home server — snapshots on the server, on your desktop, or a third host of your choosing.**

![Bash](https://img.shields.io/badge/Bash-interactive-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![restic](https://img.shields.io/badge/restic-snapshots%20%2B%20dedup-0175BC?style=flat-square)
![CasaOS](https://img.shields.io/badge/CasaOS-0.4-FF6F00?style=flat-square)
![Locking](https://img.shields.io/badge/overlaps-impossible-CR039B?style=flat-square)
![Setup](https://img.shields.io/badge/--apply-idempotent-51A2DA?style=flat-square)

</div>

One command. `casaos-backup` opens a menu that backs up, restores **any snapshot
version**, shows status, and configures the automatic schedule — per destination,
separately. No daemon to babysit: systemd timers on each machine do the nightly
work, and `--apply` (re)installs everything from the config file.

```
$ casaos-backup --status

== server  [ON, daily 03:30] ===========================
  repo: /DATA/Backups/casaos.restic
  size: 4.4G
  snapshots: 2   latest: 0bb1f748 2026-10-22 12:13:36

== desktop  [ON, daily 12:30] ==========================
  repo: /home/hanafi/.steam/casa-os-backup/home-internal.restic
  size: 4.4G
  snapshots: 3   latest: 0b769ec1 2026-10-22 15:16:21
```

## 📦 What a snapshot holds

Everything needed to rebuild the server on fresh hardware, and nothing that
docker can rebuild itself:

- `/DATA/AppData` — every app's config + database (gitea repos, jellyfin, navidrome…)
- `/var/lib/casaos` — all compose files **and Caddy's root CA**, so device-installed
  certificates keep working after a rebuild
- `/etc/casaos` and the named docker volumes (a rebuildable runner cache excluded)

Not backed up, on purpose: media libraries, the OS itself, docker images.
Snapshot mode is chunk-level dedup — the first run stores ~4.3 GiB compressed,
every later run adds only what actually changed.

## 🗺 Destinations

| Destination | Where snapshots live | Timer lives on |
|---|---|---|
| `server` | a restic repo on the server itself | the server — runs even if your desktop is off |
| `desktop` | a restic repo pulled over sshfs | your desktop (user timer + linger) |
| `extra` | any host reachable by SSH from the server | the server |

The server-local copy survives app mistakes and botched upgrades; the desktop
copy is the one that survives the server's disk dying. Keep both.

## 🔒 Overlap-proof by construction

Every run takes a lock on the server before pausing the three containers with
live sqlite databases (`gitea`, `gitea-act-runner`, `navidrome`), and the
runner's trap restarts them on *any* exit — including signals. A second run
finding the lock held refuses to start; a lock older than three hours is
recognised as stale and taken over. `--apply` installs the runner with this
behaviour; you never manage it by hand.

## 🔧 Install

```bash
git clone https://github.com/Jazzmedo/casaos-backup.git
cp casaos-backup/casaos-backup ~/.local/bin/
casaos-backup --apply     # installs restic on the server, the runner, both timers
```

`--apply` is idempotent — run it after editing `~/.config/casaos-backup/config.conf`
or from the menu after any change.

| Flag | What it does |
|---|---|
| `casaos-backup` | interactive menu |
| `casaos-backup --run server\|desktop\|extra` | one backup, no prompts (what the timers call) |
| `casaos-backup --apply` | install/refresh runners + timers from config |
| `casaos-backup --status` | snapshots, sizes, schedules, lock state |

## 📗 Docs

- **[RESTORE.md](RESTORE.md)** — the restore guide: menu flow, staging-first
  policy, full rebuild-on-fresh-hardware procedure
- **[AGENTS.md](AGENTS.md)** — the same operations without any interaction:
  exact commands, exit codes, lock rules and verification steps for an AI agent
  or a script

Restores never touch live data directly: snapshots land in staging
(`/DATA/RESTORE/<id>/` on the server) and are copied over only after you confirm.
