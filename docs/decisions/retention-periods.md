# Retention Periods for Data Kept Without One

## Status
Proposed 2026-11-18. Supersedes / superseded by: -.

## Context
[`data-classification.md`](../platform/data-classification.md#retention-and-deletion) lists the
periods in force. Backups, dumps, monitoring history and the Jellyfin activity log have one. System
journals are bounded by size only, and documents, Nextcloud files, Talk messages and the media
services' histories are kept until a person deletes them. Annex A.8.10 asks that information be
deleted when it is no longer required.

The data without a period splits into three kinds:

- logs that hold addresses, account names and commands, kept for incident analysis;
- the owner's own documents and files, whose need only the owner can judge;
- the household accounts' data in Jellyfin, Audiobookshelf, Calibre-Web and Nextcloud, whose
  purpose ends when that account's access ends.

## Options
- **Keep everything until deleted by hand.** No work, but logs grow to whatever the size cap holds,
  and an ended access leaves the account's data behind.
- **One period for all data.** Simple, but a period short enough for logs deletes documents the
  owner still needs, and one long enough for documents keeps logs for years.
- **A period per kind of data, with deletion tied to the end of a purpose.**

## Decision
- System journals: 90 days, through `MaxRetentionSec=90day` in the `journald` drop-in, beside the
  size cap that stays as a ceiling. The monitoring history keeps its 30 days.
- The owner's documents and files: no fixed period. Paperless documents and Nextcloud files are
  reviewed once a year, and what is no longer needed is deleted; Nextcloud's trash and versions
  keep their `auto` setting.
- A household account's data is deleted within 30 days after that account's access ends, in every
  service it used, together with its machine shares and its grant in
  [Rule 13](../platform/tailscale-acl.md#rule-13---household-accounts-through-machine-sharing).
  Talk conversations with the owner go with the account.
- Media leaving the site: the disposal method is decided per device before it leaves, as the
  aux-disk item in the [remediation plan](../platform/remediation-plan.md) does.

## Consequences
- Logs older than 90 days are gone; an incident found later than that has no journal to read. The
  guest backups do not extend this, because they keep seven days.
- The yearly document review is a task for a person; no timer or alert enforces it.
- Ending a household account's access touches each of its services and the tailnet policy, so it
  needs a runbook, which is not written yet.
- Applying the journal period is one variable in the `journald` role and a run of its playbook.
