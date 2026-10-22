# AGENTS.md — operating casaos-backup without any interaction

This is the non-interactive playbook: every backup and restore operation an AI
agent (or script/cron) can perform directly, with no menus, no prompts, no
human input. Read this whole file before touching anything.

## The system in one paragraph

`casaos-backup` (deployed at `~/.local/bin/casaos-backup`) backs up a CasaOS
server (`root@home.internal` over SSH, key auth) to restic repositories:
**server** = `/DATA/Backups/casaos.restic` on the server itself, **desktop** =
`~/.steam/casa-os-backup/home-internal.restic` on this machine, **extra** =
optional sftp repo, executed from the server. Config: `~/.config/casaos-backup/config.conf`.
Repo passwords: `~/.config/casaos-backup/{server,desktop,extra}.pass` (server-side
copies in `/etc/casaos-backup/`). Timers: `casaos-backup-server.timer` (+`-extra`)
on the server via systemd, `casaos-backup-desktop.timer` as a **user** unit on
this machine. Scope of every snapshot: `/DATA/AppData`, `/var/lib/casaos`,
`/etc/casaos`, `/var/lib/docker/volumes` (minus `act-toolcache`).
Retention: 14 daily / 8 weekly / 6 monthly, pruned automatically.

## Pre-flight (always)

```bash
~/.local/bin/casaos-backup --status          # lock must be "free"; note snapshot counts
ssh root@home.internal 'docker ps --format "{{.Names}}"'   # baseline container state
```

## Backup (non-interactive)

```bash
~/.local/bin/casaos-backup --run server     # snapshot into the server-local repo (~3 min full)
~/.local/bin/casaos-backup --run desktop    # pull snapshot to this machine (~2 min full)
```

- Each command is one complete run: lock → pause `gitea gitea-act-runner navidrome`
  → restic backup → restart containers → retention → unlock.
- Exit code 0 = success. The desktop run tolerates restic rc 3 internally
  (four known sshfs symlink-metadata warnings on junk paths — not a failure).
- **If a run refuses with "another backup is already running"** — that is the lock
  working. Do not force it; re-check later with `--status`.

## Lock rules

- Lock = `/run/casaos-backup.lock` on the server (a directory). `free` / `held Ns` / `stale Ns` (stale = older than 3 h).
- A refused run must NEVER delete the existing lock (the runner only removes a lock it took — preserve that invariant in any edit).
- Cleaning a stale lock is allowed only after verifying no restic process runs:
  ```bash
  ssh root@home.internal 'pgrep -a restic || rmdir /run/casaos-backup.lock'
  ```
- Never kill a running backup mid-flight; if you must stop one, expect the trap
  to restart containers, then verify with `docker ps`.

## Restore (non-interactive, no menu)

Policy: **staging-first**. Restore to a staging directory, verify, and only then
overlay live paths — with rsync and **never `--delete`**.

### From the server repo (paths in snapshots are the native server paths)

```bash
# 1. pick a snapshot
ssh root@home.internal 'RESTIC_REPOSITORY=/DATA/Backups/casaos.restic \
  RESTIC_PASSWORD_FILE=/etc/casaos-backup/server.pass restic snapshots --compact'

# 2. restore to staging (whole set, or --include a single app path)
ssh root@home.internal 'RESTIC_REPOSITORY=/DATA/Backups/casaos.restic \
  RESTIC_PASSWORD_FILE=/etc/casaos-backup/server.pass \
  restic restore <ID> --target /DATA/RESTORE/<ID> --include /DATA/AppData/<app>'

# 3. verify, then overlay live (example: single app)
ssh root@home.internal 'docker stop <app> 2>/dev/null; rsync -a /DATA/RESTORE/<ID>/DATA/AppData/<app>/ /DATA/AppData/<app>/'

# 4. restart the app's container
ssh root@home.internal 'cd /var/lib/casaos/apps/<app> && docker compose up -d'
```

### From the desktop repo

Snapshot paths carry the old mount prefix `/home/hanafi/Backups/home-internal-mnt` —
strip it when mapping to server paths.

```bash
export RESTIC_REPOSITORY=$HOME/.steam/casa-os-backup/home-internal.restic
export RESTIC_PASSWORD_FILE=$HOME/.config/casaos-backup/desktop.pass
restic snapshots --compact
mkdir -p ~/restore-staging && restic restore <ID> --target ~/restore-staging
# server paths are under ~/restore-staging/home/hanafi/Backups/home-internal-mnt/
rsync -a ~/restore-staging/home/hanafi/Backups/home-internal-mnt/DATA/AppData/<app>/ \
    root@home.internal:/DATA/AppData/<app>/
rm -rf ~/restore-staging
```

### After any restore — verify

```bash
ssh root@home.internal 'docker ps --format "{{.Names}} {{.Status}}"'        # expected containers up
# spot-check a restored sqlite db:
ssh root@home.internal 'python3 -c "import sqlite3; print(sqlite3.connect(\"/DATA/AppData/gitea/data/gitea/gitea.db\").execute(\"PRAGMA integrity_check\").fetchone())"'
```

Expect `ok`. Clean staging when done: `ssh root@home.internal 'rm -rf /DATA/RESTORE'`.

## Apply / reconfigure (non-interactive)

```bash
~/.local/bin/casaos-backup --apply
```

Idempotent. Installs restic on the server if missing, (re)writes the server
runner `/usr/local/bin/casaos-backup-run.sh`, pass files, both server timers,
the desktop user unit, and attempts linger (one sudo GUI prompt — the only
interactive moment anywhere in the system; it degrades gracefully if declined).
Edit schedules by editing `~/.config/casaos-backup/config.conf` (`time=HH:MM`,
`enabled=0|1`) then running `--apply`.

## Verify integrity

```bash
# desktop repo
RESTIC_REPOSITORY=$HOME/.steam/casa-os-backup/home-internal.restic \
RESTIC_PASSWORD_FILE=$HOME/.config/casaos-backup/desktop.pass restic check
# server repo
ssh root@home.internal 'RESTIC_REPOSITORY=/DATA/Backups/casaos.restic \
  RESTIC_PASSWORD_FILE=/etc/casaos-backup/server.pass restic check'
```

## Known gotchas

- **apt on the server can hang on a conffile prompt** (`systemd-resolved`,
  locally modified by AdGuard). Any apt install must use
  `-o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold"`
  to keep the local config. The script already does.
- Desktop pulls over sshfs print four `error: incomplete metadata … readlink …
  operation not permitted` lines (junk paths) — expected, tolerated, snapshot saved.
- The desktop timer is a **user** unit: `systemctl --user list-timers 'casaos-*'`.
  Server timers are system units: `ssh root@home.internal "systemctl list-timers 'casaos-*'"`.
- `/DATA/Media` and the USB Passport media library are **not** in any snapshot.
