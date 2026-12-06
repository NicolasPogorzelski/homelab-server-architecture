# Runbook: Move vm100's live data to a new disk on the NVMe

- **Use when:** vm100's live data leaves the qcow2 on the aux-disk, which stays attached as the
  backup disk ([decision](../../docs/decisions/live-data-off-the-aux-disk.md)).
- **Duration:** about 60 minutes; Jellyfin, Audiobookshelf and `llama-server` are down during the
  copy.
- **Risk:** unreadable sectors during the copy ([KE-13](../../docs/platform/known-errors.md#ke-13));
  a backup directory left on the new disk, which would put archives beside the data they protect.
- **Last exercised:** never.

Host commands run as root on the Proxmox host, the others as root on vm100.

## Preconditions

- The code changes listed in the decision are merged and not yet applied to vm100:
  `app_backup` and `backup_mirror` point at `/mnt/vm-backup/app/<service>`,
  `docker_mount_ordering` requires `/mnt/vm-backup`, and the Jellyfin stack binds `JF_BACKUP_DIR`.
  The `app_backup` assertion fails until step 7 has mounted `/mnt/vm-backup`.
- Today's `app-backup.service` run passed: `AppBackupStale` is not firing.
- The data fits:
  ```bash
  du -xsh --exclude=/mnt/vm-data/backups --exclude=/mnt/vm-data/jellyfin-pre12-20261013 /mnt/vm-data
  ```
  Check: below 56 GiB, 70 % of the new 80 GiB disk.

## Steps

1. Host: save the VM configuration. This makes step 2 reversible.
   ```bash
   qm config 100 > /root/vm100.conf.pre-move
   ```
   Check: the file lists `scsi1` on the aux-disk storage.

2. Host: add the new disk.
   ```bash
   qm set 100 --scsi3 local-lvm:80,discard=on,iothread=1,ssd=1,backup=0
   ```
   Check on vm100: `ls -l /dev/disk/by-id/ | grep drive-scsi3` shows the new device.

3. Create the filesystem and mount it beside the old one.
   ```bash
   NEW=$(readlink -f /dev/disk/by-id/*drive-scsi3)
   mkfs.ext4 -q "$NEW"
   mkdir -p /mnt/vm-data-new && mount "$NEW" /mnt/vm-data-new
   ```
   Check: `findmnt /mnt/vm-data-new` shows `$NEW`. The device is addressed by its SCSI slot
   because a label could match the old disk as well.

4. Stop the writers.
   ```bash
   systemctl stop app-backup.timer jellyfin-cuda-watchdog.timer
   systemctl stop docker docker.socket containerd
   ```
   Check: `systemctl is-active docker containerd` prints `inactive` twice.

5. Copy everything except the backups and the pre-12 copy.
   ```bash
   rsync -aHAX --numeric-ids \
     --exclude=/backups/ --exclude=/jellyfin/config/data/backups/ \
     --exclude=/jellyfin-pre12-20261013/ --exclude=/lost+found/ \
     /mnt/vm-data/ /mnt/vm-data-new/ 2> /root/vm-data-rsync.err
   ```
   Check: the error file is empty; a second run with `-n --itemize-changes` prints nothing.

6. Gather the archives on the old disk in their new layout. `mv` on one filesystem is a rename.
   ```bash
   mkdir -p /mnt/vm-data/app
   mv /mnt/vm-data/backups/audiobookshelf /mnt/vm-data/app/audiobookshelf
   mv /mnt/vm-data/jellyfin/config/data/backups /mnt/vm-data/app/jellyfin
   ```
   Check: both directories under `/mnt/vm-data/app` hold the archives of the last seven days.

7. Swap the mounts. Back up `/etc/fstab` first; it is the rollback for this step.
   ```bash
   cp /etc/fstab /etc/fstab.pre-move
   blkid -s UUID -o value "$NEW"
   ```
   In `/etc/fstab`, give the `/mnt/vm-data` line the new UUID, and add the old disk's UUID at
   `/mnt/vm-backup` with the same options.
   ```bash
   umount /mnt/vm-data-new /mnt/vm-data
   mkdir -p /mnt/vm-backup && systemctl daemon-reload && mount -a
   ```
   Check: `findmnt /mnt/vm-data` shows the new device, `findmnt /mnt/vm-backup` the old one.

8. Set the two backup targets in the live `.env` files, then apply the merged roles from lxc250
   for vm100 (`app_backup`, `backup_mirror`, `docker_mount_ordering`, the Compose stacks), after
   their `--check --diff`.
   ```bash
   sed -i 's|^ABS_BACKUP_ROOT=.*|ABS_BACKUP_ROOT=/mnt/vm-backup/app/audiobookshelf|' /opt/docker/audiobookshelf/.env
   echo 'JF_BACKUP_DIR=/mnt/vm-backup/app/jellyfin' >> /opt/docker/jellyfin/.env
   ```
   Check: `systemctl cat docker.service | grep RequiresMountsFor` names `/mnt/vm-backup`.

9. Start the stacks and the timers.
   ```bash
   systemctl start containerd docker
   systemctl start app-backup.timer jellyfin-cuda-watchdog.timer
   ```
   Check: `docker ps` lists Jellyfin, Audiobookshelf and `llama-server` `Up`.

## Verification

- `docker info --format '{{.DockerRootDir}}'` is on `/mnt/vm-data`, and `df /mnt/vm-data` names
  the new device.
- Jellyfin plays a title; Audiobookshelf lists its earlier archives under Settings, Backups.
- `systemctl start app-backup.service` writes one new archive per service below
  `/mnt/vm-backup/app/`, and nothing below `/mnt/vm-data`.
- The next `backup-mirror` run finds both sources (`journalctl -u backup-mirror`).

## Failure modes

| Symptom | Cause | Action |
|---|---|---|
| `Input/output error` in the rsync log | Unreadable sectors (KE-13) | Record the files; models and images can be pulled again, configuration comes from the newest archive |
| `docker.service` does not start | A required mount is missing | `findmnt /mnt/vm-data /mnt/vm-backup`; check the fstab lines |
| Jellyfin backup lands in `/mnt/vm-data` | Backup bind not applied | Check `docker inspect jellyfin` for the bind of `/config/data/backups` |
| No `drive-scsi3` device | Hot-plug of disks off | Shut vm100 down, start it again, repeat step 3 |

## Rollback

Before the cleanup, on vm100:

```bash
systemctl stop docker docker.socket containerd
umount /mnt/vm-backup /mnt/vm-data
cp /etc/fstab.pre-move /etc/fstab && systemctl daemon-reload && mount -a
mv /mnt/vm-data/app/audiobookshelf /mnt/vm-data/backups/audiobookshelf
mv /mnt/vm-data/app/jellyfin /mnt/vm-data/jellyfin/config/data/backups
```

Revert the code changes, apply the roles, start Docker. On the host, detach the new disk with
`qm set 100 --delete scsi3`; it stays as an unused disk until `qm disk unlink` removes it.

## Cleanup

After seven days of passing `app_backup` runs on the new layout:

1. Move the old live data aside on the backup disk: `mkdir /mnt/vm-backup/old-live`, then `mv`
   every top-level entry except `app` and `lost+found` into it.
2. After one more week, `rm -rf /mnt/vm-backup/old-live`.
3. Host: `qm set 100 --scsi1 <current volume>,backup=0,discard=on`, restart vm100, then
   `fstrim /mnt/vm-backup` returns the freed space of the qcow2 to the aux-disk.

## Background

`/mnt/vm-data` keeps its path, so the Compose `.env` files of the live data stay as they are; only
the backup targets move. The backups stay on the aux-disk because that disk is a different device
from the live data. `docker_mount_ordering` requires both mounts, so a missing backup disk stops
Docker instead of letting Audiobookshelf write archives into an empty directory on the root disk
([KE-7](../../docs/platform/known-errors.md#ke-7) class).
