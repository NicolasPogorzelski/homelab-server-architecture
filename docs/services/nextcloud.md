# Nextcloud

File sync, sharing and Talk on lxc210, as a native Debian stack. User data is on vm102. Node
details: [lxc210](../nodes/lxc210.md).

## Components

- Apache 2.4 with PHP 8.4 as `mod_php` (Debian packages); application in `/var/www/nextcloud`, owned by
  `www-data` ([KE-25](../platform/known-errors.md#ke-25))
- MariaDB in the container (`dbhost=localhost`, database `nextcloud`), not on the PostgreSQL
  platform: Nextcloud predates lxc260 and upstream recommends MariaDB. No migration is planned.
- Redis on `127.0.0.1:6379` for file locking, APCu as local cache
- Collabora Online in a container for document editing (below)
- Nextcloud 34; 35 follows in its own window ([remediation plan](../platform/remediation-plan.md#open-items))

## Storage

- User data: `/mnt/nextcloud`, the vm102 `[Nextcloud]` share mounted by the host and bind-mounted
  into the container, owned by `www-data` through the mount's UID mapping
- MariaDB data on the container's root disk; nightly verified dumps go to the `[DB-Backups]` share
- No database on CIFS; Redis handles locking.

## Collabora Online

Collabora Online runs as the `collabora/code` container from
[`docker/collabora/docker-compose.yml`](../../docker/collabora/docker-compose.yml), published on
`127.0.0.1:9980` only ([decision](../decisions/collabora-container.md)).

- Apache proxies `/browser`, `/hosting/*` and `/cool` on the Nextcloud name to it, the WebSocket
  path included ([`snippets/apache/collabora-proxy.conf`](../../snippets/apache/collabora-proxy.conf),
  included in both virtual hosts).
- `richdocuments` uses the Nextcloud URL for `wopi_url` and `public_wopi_url`, so the browser and
  Nextcloud reach Collabora through the same proxy; Collabora calls back to the same name.
  `aliasgroup1` in the container names that origin as an escaped regular expression.
- The container's sandbox runs (`seccomp` and capabilities report ok); bind-mounting the jail tree
  is unavailable in the unprivileged LXC, so jails are copied.
- vm102's `snapraid.conf` excludes `/Nextcloud/appdata_*/richdocuments/remoteData/`.
- The `richdocumentscode` and `onlyoffice` apps are disabled; editing runs through `richdocuments`
  alone.

## Access Model

- Reached over the tailnet only, at `https://nextcloud.<tailnet-id>.ts.net`. Apache terminates TLS
  with the certificate from `tailscale cert`, renewed by the `tailscale_cert` role
  ([KE-16](../platform/known-errors.md#ke-16)).
- No LAN access: `lan_guard` drops new inbound LAN connections, including to Apache's wildcard bind
  ([media over the tailnet](../decisions/media-over-the-tailnet.md)).
- No public reverse proxy, no port forwarding.
- Grants: admin workstations, admin phone, household devices, household accounts through machine
  sharing, the monitoring probe ([tailscale-acl.md](../platform/tailscale-acl.md)).
- Apache binds `*:80` and `*:443` instead of the Tailscale address; tracked in the
  [remediation plan](../platform/remediation-plan.md#open-items).

## External Storage (Paperless Integration)

The `files_external` app gives two users an upload path into Paperless-ngx:

| Mount ID | Nextcloud user | SMB share | Target on vm102 |
|---|---|---|---|
| 4 | user1 | `Paperless-ingest-user1` | `/mnt/mergerfs/Paperless/consumption/user1` |
| 5 | user2 | `Paperless-ingest-user2` | `/mnt/mergerfs/Paperless/consumption/user2` |

- Host: `storage.<tailnet-id>.ts.net`, the full MagicDNS name, over the tailnet. The short name
  `storage` also resolves on the LAN, where `smb_guard` refuses lxc210
  ([KE-29](../platform/known-errors.md#ke-29)). The path needs the
  `nextcloud` grant to `tag:storage:445` in [tailscale-acl.md](../platform/tailscale-acl.md).
- SMB user `paperless-ingest`; login and password are stored on each mount
  (`password::password`).
- Paperless consumes and deletes uploaded files within about 30 s.
- `paperless-inbox-scan.timer` (role `paperless_inbox_scan`) runs `occ files:scan` on each user's
  "Paperless Inbox" hourly, so the file cache drops consumed files. The same run writes
  `paperless_ingest_storage_up` per mount from `occ files_external:verify`;
  `PaperlessIngestStorageDown` fires after two hours of failure.

Repair procedures: [ingestion runbook](../../runbooks/integration/nextcloud-paperless.md).

## Failure Impact

- lxc210 down: no sync, no Talk, no upload path into Paperless. Data on vm102 is unaffected.
- CIFS mount missing: Nextcloud starts but cannot read user data.
- MariaDB lost: restore from the dump ([MariaDB restore](../../runbooks/database/mariadb-restore.md)).

## Related Documents

- [lxc210](../nodes/lxc210.md)
- [Paperless-ngx](./paperless.md)
- [Storage design](../platform/storage-design.md)
