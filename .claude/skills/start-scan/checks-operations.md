# Start scan: checks across the seats, DevOps and OT security

One row per check: what is measured, and when the result is a finding. A check whose
measurement cannot run is reported as "could not be measured", never as clean.

## Across the seats

These combine facts from several documents and measurements; no single file shows them.

| Check | Measurement | Finding when |
|---|---|---|
| Failure domains | per physical disk: SMART health and trend, fill, and what lives on it (live data, backups, caches), from `pvesm status`, `lvs`, `df` and the node documents | live data and its own backups on one device; every copy of a C1 dataset on one site |
| Decision premises | the measured facts in the Context of every Accepted or Implemented decision, against today | a premise no longer true, so the decision may have a better answer now |
| Recovery targets | backup cadence and retention per data class against its recovery point and recovery time targets in `data-classification.md` | a data class without targets, or a cadence coarser than its target |
| Restore evidence | the newest recorded restore per backup chain: database dumps, guest archives, application archives, Backup-Archive, off-site | a chain with no restore in 90 days, or never |
| Single points of failure | components whose loss stops more than one service: disks, the host, lxc200, lxc250, `tailscaled` | one without a documented recovery path in `docs/` or `runbooks/` |

## DevOps

| Check | Measurement | Finding when |
|---|---|---|
| Capacity | 30-day slope of thin pools, root disks, mergerfs branches and backup targets in Prometheus | full within 90 days at that slope; a thin pool whose virtual sizes exceed its size |
| Disk wear | SMART pending, reallocated and uncorrectable counts; NVMe `Percentage Used` per month | any growth in the error counts; wear that ends the drive's life within two years |
| Monitoring coverage | services in `docs/services/` against scrape targets and alert rules | a service without a target or without an alert |
| Alert hygiene | alerts firing and silences in Alertmanager | an alert firing for 7 days, a silence without an end date |
| Timers | every backup and maintenance timer: last trigger and result | a missed or failed slot |
| Runbooks | `Last exercised` of runbooks for restore, replacement and rebuild | never, or more than 12 months ago |
| Image age | build date of each pinned image | older than 90 days with a newer release available |
| Toil | steps the documents describe as repeated by hand | a weekly or more frequent manual step |

## OT security

| Check | Measurement | Finding when |
|---|---|---|
| Power path | UPS status and last runtime test, shutdown on battery; KE-14 and KE-36 counters on the host | no runtime test recorded, or transport faults growing |
| Environment | host temperatures and fan speeds from the host read script | a sensor near its limit under normal load |
| Physical controls | `physical-controls.md` | not measurable remotely; reported as "could not be measured" |
