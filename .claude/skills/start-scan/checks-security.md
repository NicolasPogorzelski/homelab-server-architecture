# Start scan: IT security and DevSecOps checks

One row per check: what is measured, and when the result is a finding. A check whose
measurement cannot run is reported as "could not be measured", never as clean.

## IT security

| Check | Measurement | Finding when |
|---|---|---|
| Exposure | `ss -ltnp` per node against the access model of its node document | a listener on a LAN or wildcard address that the document does not name |
| Tailnet devices | `tailscale status --json`: tags, key expiry, last seen | a device absent from `tailscale-acl.md`, key expiry off on a client, a device offline for 30 days |
| Accounts and keys | `authorized_keys` per user, `sshd -T`, sudoers | an unknown key, a key type below ed25519 or RSA 3072, NOPASSWD outside the documented automation user |
| Secrets at rest | `find` for `.env`, `*.sqlite`, `*.db`, `*.key`, `*.pem` under `/opt`, `/etc`, `/var/lib` and the data mounts, with mode and owner | any such file readable by other users |
| Application tokens | token lists where an API or database can be read without new credentials | a token without expiry, unused for 90 days, or created for a finished task |
| Patch level | pending security updates, `/var/run/reboot-required`, running kernel against installed | a security update older than 7 days, a pending reboot older than 14 days |
| Lifecycle | OS and service versions against vendor end-of-support | support ending within 6 months and no remediation item for it |
| Certificates | expiry of every TLS endpoint the fleet serves | under 21 days |
| Authentication logs | `journalctl -u ssh` and service login logs, last 7 days | failed logins from an address outside the tailnet |
| C1 data | `data-classification.md` against where each C1 dataset lives | C1 data unencrypted at rest on a disk without a disposal decision |
| Copies an attacker cannot delete | backup targets and their write paths | no copy of C1 data out of reach of the root account of its source |

## DevSecOps

| Check | Measurement | Finding when |
|---|---|---|
| Image pinning | every `image:` in `docker/*/docker-compose.yml`, and `docker inspect` of the running containers | an image without digest, or a running digest that differs from the pinned one |
| Container hardening | `docker inspect` per running container: user, `Privileged`, capabilities, `no-new-privileges`, read-only root, mounted Docker socket | privileged, the Docker socket mounted, or root with full capabilities where the image supports a user |
| Image vulnerabilities | newest `image-scan` run (`gh run list`), open code-scanning alerts (`gh api`) | a high or critical alert open for 14 days |
| Secrets in Git | newest `secret-scan` run | a failed run, or a finding without a recorded decision |
| Workflows | `.github/workflows/*.yml` | an action not pinned by SHA, a job without minimal `permissions:`, `pull_request_target` |
| Dependency updates | open Dependabot pull requests | one open for 14 days |
| SBOM | newest `sbom` artifact | older than the newest image change |
| Configuration drift | drift report on lxc250, playbooks excluded from the sweep | drift older than one day, an exclusion without a reason in `drift-sweep.conf` |
| State set by hand | documents that say "by hand" or "set manually", against the roles | configuration with no role that rebuilds it; listed as toil with a role candidate |
| Policy as code | Tailnet policy, firewall and access rules: where each is defined | a security rule that lives only in an admin console |
