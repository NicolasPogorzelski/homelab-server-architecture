# Live Service Data Moves to the Boot NVMe, the aux-disk Keeps Backups Only

## Status
Accepted 2026-12-06. Supersedes / superseded by: -.

## Context
The aux-disk ([KE-13](../platform/known-errors.md#ke-13)) holds live data and the short-term
backups of the same data. Losing it costs both at once; only the weekly copy in the Backup-Archive
on vm102 would remain ([backup flow](../architecture/backup-flow.md)).

Live data on the aux-disk:

| Guest | Path in the guest | Content | In use |
|---|---|---|---|
| lxc200 | `/data` | Docker data root: Prometheus, Grafana, Alertmanager | 13 GiB |
| lxc211 | `/var/lib/paperless` | Docker data root, Paperless volumes | 16 GiB |
| lxc220 | `/var/lib/calibreweb` | Docker data root | 3.3 GiB |
| lxc230 | `/var/lib/openwebui` | Docker data root | 7.0 GiB |
| lxc260 | `/var/lib/postgresql` | PostgreSQL data directory | 0.3 GiB |
| vm100 | `/mnt/vm-data` | Docker data root, Jellyfin config and metadata, models | 54 GiB, 6.7 GiB of it the pre-12 Jellyfin copy |

Verified 2026-12-06: sizes by `du -xsh` per directory on the host and `df -h /mnt/vm-data` on vm100.

The same disk holds `/mnt/vzdump`, the host-config archive and, inside vm100's data disk, the
Jellyfin and Audiobookshelf archives of `app_backup`.

The boot NVMe has room. The `pve/data` thin pool is 362.5 GiB with 14 % data used, the volume
group has 60 GiB unallocated, and the virtual sizes of all guest volumes in the pool add up to
153 GiB.

Verified 2026-12-06: by `pvesm status` and `lvs pve` on the host.

The drive arrived with prior use: at 9,036 power-on hours it has run far longer than the weeks
since it became the boot disk. No SMART baseline was recorded at installation.

Verified 2026-12-06: `Percentage Used` 27 %, 21.6 TB written, `Media and Data Integrity Errors`
0, `Available Spare` 100 %, by `smartctl -a` on the host.

The Docker data roots left the guests' root disks in April because their growth filled the thin
pool unseen by the guests ([KE-7](../platform/known-errors.md#ke-7),
[migration runbook](../../runbooks/platform/docker-data-root-migration.md)).

## Options
- **Wait for the aux-disk replacement.** Live data and its backups share a failing disk until
  then, and the replacement has no date.
- **Data roots back onto the guests' root disks.** Brings back the KE-7 pattern: a data root
  growing inside the root disk.
- **The former boot SSD.** Worn and on the HBA port with transport faults; the
  [scratch decision](scratch-pool-on-former-boot-ssd.md) keeps it for losable data.
- **A new disk for live data.** Not in the budget.
- **One fixed-size volume per guest in `pve/data`, mounted at the path the guest already uses.**
  Chosen.

## Decision
Each bind mount from the aux-disk in the table above becomes a volume of its own on `local-lvm`,
mounted at the same path. vm100 gets a new data disk on `local-lvm` at `/mnt/vm-data`; its
current qcow2 on the aux-disk stays attached, mounted at `/mnt/vm-backup`, and holds only the
`app_backup` archives. The pre-12 Jellyfin copy is not carried over. The volume sizes keep the
pool free of overcommit:

| Guest | Volume | `backup` |
|---|---|---|
| lxc200 | 24 GiB | 1 |
| lxc211 | 32 GiB | 1 |
| lxc220 | 8 GiB | 1 |
| lxc230 | 16 GiB | 1 |
| lxc260 | 4 GiB | 1 |
| vm100 | 80 GiB | 0 |

With 164 GiB added, the virtual sizes total 317 GiB of the 362.5 GiB pool. The aux-disk keeps
`/mnt/vzdump`, the host-config archive and vm100's backup disk until its replacement
([remediation plan](../platform/remediation-plan.md#aux-disk-replacement-and-disposal)).

Procedures: [LXC data to a thin volume](../../runbooks/storage/lxc-data-to-thin-volume.md),
[vm100 data disk to the NVMe](../../runbooks/storage/vm100-data-disk-to-nvme.md).

## Consequences
- **Failure domains.** A boot NVMe loss takes these services' data with it; recovery is the daily
  vzdump from the aux-disk or the monthly archive on vm102. The aux-disk replacement stays ranked,
  because the short-term restore path still runs over that disk.
- **Backup coverage.** vzdump never included bind mounts. With `backup=1` the five LXC volumes enter
  the daily guest backup; vzdump grows by their compressed size, measured after the first run.
  vm100's new disk stays `backup=0`: `app_backup` covers the configuration, and images and models
  can be pulled again.
- **KE-7 class.** A full data root fills its own volume and shows in the guest's `df`; it cannot
  fill the pool while the virtual sizes stay below the pool size. `lxc-fstrim` trims the new
  volumes with the root disks. The `LvmThinPool*` alerts cover the pool.
- **Backups stay on the aux-disk.** Until its replacement, a loss of the aux-disk costs at most a
  week of guest and application backups, because `backup_mirror` copies the newest of each to the
  array weekly. That risk is accepted; the data is restorable from the array and this repository.
- **NVMe wear.** Prometheus and image pulls move their writes to the NVMe. No alert reads NVMe
  `Percentage Used` yet; the values above are the baseline.
- **Code changes before vm100's window.** `app_backup` (paths, the mountpoint assertion,
  `RequiresMountsFor`), vm100's host_vars (`docker_mount_ordering` mounts, `backup_mirror`
  sources), `ABS_BACKUP_ROOT` in the Audiobookshelf `.env`, and a bind of Jellyfin's backup
  directory in `docker/jellyfin/`.
- **Rollback.** Per guest, the old configuration line points back at the untouched source on the
  aux-disk until the source is deleted after a week of passing backups.
