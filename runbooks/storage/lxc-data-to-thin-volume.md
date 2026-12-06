# Runbook: Move an LXC's data from an aux-disk bind mount to a thin volume

- **Use when:** an LXC binds a directory of the aux-disk and that data moves to its own volume in
  `pve/data` ([decision](../../docs/decisions/live-data-off-the-aux-disk.md)).
- **Duration:** 10-30 minutes per LXC, mostly copy time; the guest is down for all of it.
- **Risk:** a copy that misses files on unreadable sectors ([KE-13](../../docs/platform/known-errors.md#ke-13));
  an overcommitted pool if the sizes drift from the decision.
- **Last exercised:** never.

All commands run as root on the Proxmox host. The source stays untouched until the cleanup step,
so every step before it is reversed by restoring the saved configuration.

| CTID | Key | Path in the guest | Source under `/mnt/aux-disk` | Size |
|---|---|---|---|---|
| 220 | `mp1` | `/var/lib/calibreweb` | `calibreweb` | 8G |
| 200 | `mp0` | `/data` | `monitoring` | 24G |
| 260 | `mp0` | `/var/lib/postgresql` | `postgres` | 4G |
| 211 | `mp1` | `/var/lib/paperless` | `paperless` | 32G |
| 230 | `mp1` | `/var/lib/openwebui` | `openwebui` | 16G |

Order: lxc220 first as the pilot. lxc260 serves lxc211 and lxc230, so those two are shut down
before lxc260 and moved after it. While lxc200 is down, no alert is sent.

## Preconditions

- Today's vzdump of the guest exists: `ls -t /mnt/vzdump/dump/vzdump-lxc-<ctid>-*.zst | head -1`.
- For lxc260, the nightly dump passed: `PostgreSQLBackupStale` is not firing.
- The pool stays free of overcommit after the allocation:
  ```bash
  lvs pve --units g -o lv_name,lv_size,pool_lv | awk '$3=="data"{s+=$2} END{print s}'
  lvs pve/data --units g -o lv_size
  ```
  Check: the first number plus the size from the table stays below the second.
- The data fits: `du -xsh /mnt/aux-disk/<source>` is below 70 % of the size from the table.

## Steps

1. Save the configuration. This makes steps 6 and 7 reversible.
   ```bash
   cp /etc/pve/lxc/<ctid>.conf /root/<ctid>.conf.pre-move
   pct config <ctid> | grep '^mp'
   ```
   Check: the line for `<key>` names `/mnt/aux-disk/<source>`.

2. Shut the guest down.
   ```bash
   pct shutdown <ctid> --timeout 120
   ```
   Check: `pct status <ctid>` prints `status: stopped`.

3. Allocate the volume. Take the next free disk number from `lvs pve | grep vm-<ctid>-disk`.
   ```bash
   pvesm alloc local-lvm <ctid> vm-<ctid>-disk-<n> <size>
   mkfs.ext4 -q /dev/pve/vm-<ctid>-disk-<n>
   ```
   Check: `lvs pve/vm-<ctid>-disk-<n>` shows the size; `blkid` on the device prints `TYPE="ext4"`.

4. Mount it on the host and copy.
   ```bash
   mkdir -p /mnt/migrate
   mount /dev/pve/vm-<ctid>-disk-<n> /mnt/migrate
   rsync -aHAX --numeric-ids /mnt/aux-disk/<source>/ /mnt/migrate/ 2> /root/<ctid>-rsync.err
   ```
   Check: `/root/<ctid>-rsync.err` is empty, and a second run with `-n --itemize-changes` prints
   nothing.

5. Compare and unmount.
   ```bash
   du -s --apparent-size /mnt/aux-disk/<source> /mnt/migrate
   stat -c '%u:%g %a' /mnt/aux-disk/<source> /mnt/migrate
   umount /mnt/migrate
   ```
   Check: sizes match within the `lost+found` directory; owner and mode of both top directories
   are identical.

6. Point the mount point at the volume.
   ```bash
   pct set <ctid> -<key> local-lvm:vm-<ctid>-disk-<n>,mp=<path>,backup=1
   ```
   Check: `pct config <ctid> | grep '^<key>'` names `local-lvm:vm-<ctid>-disk-<n>`.

7. Start the guest.
   ```bash
   pct start <ctid>
   pct exec <ctid> -- findmnt -no SOURCE,FSTYPE <path>
   ```
   Check: the source is `/dev/mapper/pve-vm--<ctid>--disk--<n>` with `ext4`.

## Verification

- lxc200: Grafana shows the history from before the window; `up` is 1 for every target.
- lxc211: the document list and the full-text search work.
- lxc220: Calibre-Web lists the library.
- lxc230: earlier chats open.
- lxc260: `pct exec 260 -- su postgres -c "psql -Atc 'select datname from pg_database'"` lists
  every tenant; Paperless and Open WebUI are up after their own move.
- Docker guests: `pct exec <ctid> -- docker ps` lists every container `Up`, none restarting, for
  five minutes.
- The next guest backup includes the volume: `grep 'mount point' ` on the newest
  `vzdump-lxc-<ctid>-*.log` names `<key>` as included.

## Failure modes

| Symptom | Cause | Action |
|---|---|---|
| `Input/output error` in the rsync log | Unreadable sectors (KE-13) | Record the files; restore them from the vzdump or the Backup-Archive; do not delete the source |
| `pvesm alloc` refuses | Name taken or size syntax | `pvesm list local-lvm --vmid <ctid>`; see [pvesm(1)](https://pve.proxmox.com/pve-docs/pvesm.1.html) |
| Guest starts, service fails with `permission denied` | Ownership lost in the copy | Roll back; rerun step 4 with `--numeric-ids` |
| `LvmThinPoolDataHigh` fires | Sizes beyond the decision | Stop; compare with the decision before the next guest |

## Rollback

```bash
pct shutdown <ctid> --timeout 120
cp /root/<ctid>.conf.pre-move /etc/pve/lxc/<ctid>.conf
pct start <ctid>
```

The guest runs from the aux-disk again. The new volume is no longer referenced; remove it with
`pvesm free local-lvm:vm-<ctid>-disk-<n>` once the cause is clear.

## Cleanup

After seven days of passing guest backups that include the volume:

1. Rename the source, which keeps it restorable:
   `mv /mnt/aux-disk/<source> /mnt/aux-disk/<source>.moved`.
2. After one more week without a fault, delete it: `rm -rf /mnt/aux-disk/<source>.moved`.

## Background

The copy runs on the host so it sees the same numeric owners as the bind mount did: an
unprivileged LXC stores files with UIDs shifted into the host's subordinate range, and a Proxmox
volume stores them the same way. `rsync` with a trailing slash also copies the top directory's
owner and mode, which the guest needs for its mount point. A bind mount is never part of vzdump;
a volume with `backup=1` is, and the snapshot mode keeps working because `local-lvm` supports
snapshots. A fixed-size volume shows its fill in the guest's `df`, so growth that once filled
the pool unseen ([KE-7](../../docs/platform/known-errors.md#ke-7)) fills only the volume.
