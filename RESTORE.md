# Restore guide — home.internal (CasaOS server)

Managed by `casaos-backup` on the Dell (`~/.local/bin/casaos-backup`). Run it and
pick **Restore** — it lists snapshots from any destination, restores to staging on
the server (`/DATA/RESTORE/<id>/`), and asks before copying anything over live paths.

## Destinations

| Destination | Repo | Schedule |
|---|---|---|
| server | `/DATA/Backups/casaos.restic` ON home.internal | daily 03:30 (server timer) |
| desktop | `~/.steam/casa-os-backup/home-internal.restic` (this machine) | daily 12:30 (user timer + linger) |
| extra | optional 3rd host via sftp from the server — add in menu → Configure | configurable |

Config: `~/.config/casaos-backup/config.conf`. Passwords: `~/.config/casaos-backup/{server,desktop,extra}.pass`
(copies of the server/extra passwords live in `/etc/casaos-backup/` on the server).
Server-side runner: `/usr/local/bin/casaos-backup-run.sh`; timers on the server:
`casaos-backup-server.timer`, `casaos-backup-extra.timer`.

## What's in every snapshot

`/DATA/AppData` (all app configs + DBs incl. gitea repos) · `/var/lib/casaos` (25 compose
files + **Caddy's root CA** — restored CA keeps device-installed certs valid) · `/etc/casaos` ·
`/var/lib/docker/volumes` (named volumes; act-toolcache excluded).

**Not backed up:** docker images (compose re-pulls), `/DATA/Media` (21G Music), Films/TV on
the 931G USB Passport (single point of failure — no destination yet), `/home/home`, the OS.

## Rebuild on fresh hardware (no scripts needed)

1. New machine: install Ubuntu + Docker + CasaOS v0.4. Don't create apps.
2. On this desktop:
   ```
   export RESTIC_REPOSITORY=~/.steam/casa-os-backup/home-internal.restic
   export RESTIC_PASSWORD_FILE=~/.config/casaos-backup/desktop.pass
   mkdir -p ~/restore-staging && restic restore latest --target ~/restore-staging
   ```
   Paths land under `~/restore-staging/home/hanafi/Backups/home-internal-mnt/`.
3. Copy to the new server:
   ```
   S=~/restore-staging/home/hanafi/Backups/home-internal-mnt
   rsync -aHv $S/DATA/AppData/            root@new:/DATA/AppData/
   rsync -aHv $S/etc/casaos/              root@new:/etc/casaos/
   rsync -aHv $S/var/lib/casaos/          root@new:/var/lib/casaos/
   rsync -aHv $S/var/lib/docker/volumes/  root@new:/var/lib/docker/volumes/
   ```
4. Start apps: `for d in /var/lib/casaos/apps/*/; do docker compose -f "$d/docker-compose.yml" up -d; done`
5. Re-run `casaos-backup --apply` on the Dell to reinstall the backup stack.

## Notes

- Two backups can never overlap: all runs take `/run/casaos-backup.lock` on the server;
  gitea/gitea-act-runner/navidrome are paused inside that lock for consistent sqlite copies.
- Server-local repo shares the server's disk — survives mistakes, not disk death.
  The desktop repo is the disk-failure copy.
- Verify any snapshot: `casaos-backup` → Status, or `restic check` against a repo.
