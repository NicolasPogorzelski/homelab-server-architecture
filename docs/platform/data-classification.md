# Data Classification and Recovery Objectives

What data this platform holds, how much its loss would cost, how it is protected today, and the
recovery objectives the backups are measured against. The class of each dataset sets the scope of
the [off-site backup](remediation-plan.md#off-site-backup).

## Classification scheme

| Level | Definition | Consequence of loss |
|---|---|---|
| **C1 - Critical** | Unrecoverable by any means, or contains personal data of identifiable people | Permanent; cannot be recreated by effort |
| **C2 - Important** | Recreatable at a cost of days of work | Restorable, at the cost of days of disruption |
| **C3 - Replaceable** | Reacquirable, regenerable, or of historical interest only | Inconvenient |

Disclosure and loss share one axis: with no external data sharing, the same datasets rank highest
for both, Paperless and Nextcloud first.

## What this platform holds

| Dataset | Where it lives | Class | Personal data | Protection today |
|---|---|---|---|---|
| Ansible vault password, real inventory, Ansible SSH key | lxc250 home directory, on the boot NVMe | C1 | No | Escrowed off site; never restored from ([drill](../../runbooks/platform/escrow-restore-drill.md)) |
| Paperless documents (originals and archive) | `/mnt/smb/paperless` on the archive pool | C1 | Yes - identity documents, contracts, invoices | SnapRAID parity only |
| Nextcloud user files | `/mnt/smb/nextcloud` on the archive pool | C1 | Yes | SnapRAID parity only |
| Nextcloud MariaDB | Inside lxc210, on the boot NVMe | C1 | Yes | Daily verified dump to the `DB-Backups` share on vm102, monthly restore test (`mariadb_backup`, `mariadb_restore_test`) |
| Documents open in Collabora Online | Transient, in the CODE process's jails under `/tmp` in lxc210 | C1 while open | Yes | None needed; the durable original is the Nextcloud row. The process runs without seccomp and capability jailing ([service document](../services/nextcloud.md)) |
| Paperless metadata (`paperless_db`) | PostgreSQL on lxc260 | C2 | Yes, indirectly | Daily verified dump, monthly restore test (`postgresql_backup`, `postgresql_restore_test`) |
| Other application databases (`openwebui_db` and peers) | PostgreSQL on lxc260 | C2 | Minimal | Same dump |
| Guest root disks (search indexes, dashboards, application configuration) | `pve/data` thin pool on the boot NVMe | C2 | Indirectly | Daily `vzdump` of all nine guests to the aux-disk, seven kept (`guest_backup`); newest copied monthly to the Backup-Archive (`backup_mirror`) |
| Platform configuration and documentation | This repository on GitHub and two workstations | C2 | No | Git; the only dataset with a running off-site copy |
| Monitoring history | Prometheus on lxc200 | C3 | No | None |
| Media library | Archive pool on vm102 | C3 | No | SnapRAID parity |
| Container images and Docker data roots | aux-disk | C3 | No | None; rebuilt from the compose files |

Dumps are kept for seven days (`RETENTION_DAYS=7` in
[`pg-backup.sh`](../../snippets/postgres/pg-backup.sh) and
[`mariadb-backup.sh`](../../snippets/mariadb/mariadb-backup.sh)); `find -mtime +7` deletes a dump
only once it is more than eight full days old.

**Parity:** SnapRAID protects against the loss of a disk. Deletion, corruption and
encryption by ransomware are legitimate writes to the array, and the next `snapraid sync` copies
them into the parity. Paperless documents and Nextcloud files have that protection and no other.

Nextcloud is split across two disks. Its files sit on the archive pool, its database on the
boot disk. Without the database the files are blobs in Nextcloud's
storage layout with no owner, share or name, so the database's RPO must not exceed the files'.

## Recovery objectives

RPO (Recovery Point Objective) is how much data may be lost, measured in time; it is set by backup
frequency. RTO (Recovery Time Objective) is how long restoration may take; it is set by procedure
and hardware availability. "Of uptime" means the host's powered-on hours: the host is off every
night, and a job missed while it is off runs at the next boot.

| Dataset | RPO today | RPO target | RTO target | Note |
|---|---|---|---|---|
| Vault password and automation credentials | Escrow; the content changes rarely | Effectively zero | Immediate | The objective is availability; the escrow drill is its only test |
| Paperless documents | No backup | 24 h | 24 h | Parity only, on site |
| Nextcloud files | No backup | 24 h | 24 h | Parity only, on site |
| Nextcloud MariaDB | 24 h of uptime | 24 h | 8 h | Must not exceed the files' RPO |
| PostgreSQL cluster | 24 h of uptime | 24 h of uptime | 8 h | The staleness alert cannot see a period in which the host is off, because Prometheus runs on it |
| Guest root disks | One week | One week | 24 h | Restore per [`guest-backup-restore.md`](../../runbooks/platform/guest-backup-restore.md) |
| Platform configuration | Minutes | Keep | 1 h | Met by git |
| Media library | Not applicable | - | Best effort | Reacquired from the original source; no backup |

No platform-level RTO is stated. This is a single host without high availability; a hardware
loss is bounded by procurement, with lead times measured in weeks. The per-dataset objectives
assume working hardware. An outage of days is accepted for a small, closed set of users in return
for a simple, cheap platform.

## Data protection assessment

The platform processes personal data: identity documents and correspondence in Paperless, files and
contacts in Nextcloud, and the viewing and listening activity of the people who use the media
services.

Article 2(2)(c) GDPR exempts processing "by a natural person in the course of a purely personal or
household activity". Recital 18 counts correspondence and online activity within that context. The
Court of Justice drew the edge in C-101/01 (Lindqvist), where data made accessible to an
indefinite number of people left the exemption, and in C-212/13 (Rynes), where a camera covering a
public space did.

Jellyfin, Audiobookshelf, Nextcloud and, for one of them, Calibre-Web are reached by two household
accounts outside this tailnet, through machine sharing
([Rule 13](tailscale-acl.md#rule-13---household-accounts-through-machine-sharing)). The data of those
accounts processed here:

| Service | Data about the household accounts | Retention |
|---|---|---|
| Jellyfin | Account, playback history, activity log entries with device and address | Activity log 30 days; playback history until deleted |
| Audiobookshelf | Account, listening sessions and progress | Until deleted |
| Calibre-Web | Account and download history | Until deleted |
| Nextcloud | Account, files, Talk messages and call metadata with the owner | Until deleted |

The access is granted to two people of the household, known personally and by name, with no
payment and no organisational purpose, and the content is not reachable by anyone outside the
tailnets involved. That stays within a purely personal activity, so the exemption holds for these
services. It ends
when access goes to a group that is not closed and known, when the platform serves an
organisation, or when a service is published beyond the tailnet; each of those requires the
assessment to be redone before the change.

The exemption never covers the security obligation in substance: the data belongs to identifiable
people. The C1 rows are therefore handled as though Article 32 applied, which their loss
consequences demand independently.

Verified 2026-11-18: `ActivityLogRetentionDays` is 30 in Jellyfin's `system.xml` on vm100, by
`grep` on that file.

## Retention and deletion

Periods in force, as configured:

| Data | Period | Set by |
|---|---|---|
| PostgreSQL and MariaDB dumps | 7 days | `RETENTION_DAYS=7` in the backup scripts |
| Guest backups (`vzdump`) | 7 archives | `guest_backup` |
| Backup-Archive copies | 3 months | `backup_mirror` |
| Monitoring history | 30 days | `--storage.tsdb.retention.time` on Prometheus |
| System journals | Size only: 512 MiB per node, which holds two to six months | `journald` |
| Jellyfin activity log | 30 days | Jellyfin default |
| Nextcloud trash and file versions | `auto`: at least 30 days, then deleted as space is needed | Nextcloud default, no key set |
| Paperless documents, Nextcloud files, Talk messages, playback and listening history | None; kept until deleted by a person | - |

No deletion procedure exists for media leaving the site, and the next one is due: the aux-disk
holds C1 application data and cannot be assumed erasable by software, since thousands of its
sectors are unreadable ([KE-13](known-errors.md#ke-13)). Periods for the rows without one are
proposed in [`retention-periods.md`](../decisions/retention-periods.md).

Verified 2026-11-18: Prometheus runs with `--storage.tsdb.retention.time=30d`, by `docker inspect`
on lxc200; `trashbin_retention_obligation` and `versions_retention_obligation` are unset, by
`occ config:system:get` on lxc210; the oldest journal on each node dates from 2026-05-15 to
2026-09-24, by `journalctl --list-boots`.

## Off-site scope

The off-site backup copies the C1 rows that live on this platform: Paperless documents, Nextcloud
files and the two dump sets. C2 is either already off site through git or reconstructible from C1
plus this repository. C3 is excluded; copying the media archive would dominate the cost and
protect nothing that matters. The target is decided in
[`offsite-backup-target.md`](../decisions/offsite-backup-target.md).

## Point-in-time copies off site

No running job copies anything off site. Two point-in-time copies exist:

| Copy | Location | Taken | What it covers |
|---|---|---|---|
| Auxiliary disk rescue | Encrypted storage on an admin workstation, in a different building from the server | 2026-06-25 | The failing aux-disk's contents at that date |
| Mirror disk | A second site, air-gapped | May 2026 | The guest root filesystems, and the databases inside them; not the archive pool, so no Nextcloud file, Paperless document or dump set |

Neither has been restored from, and neither can be given a cadence. They do not close the off-site
item.

## Review

Revisited with the weekly fleet audit. A new service adds its datasets to the table above in the
same pull request as its service document. The protection and RPO columns are the ones that change.
