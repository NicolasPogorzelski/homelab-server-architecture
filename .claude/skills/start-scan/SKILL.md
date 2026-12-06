---
name: start-scan
description: Full scan of this repository and the live fleet from four seats (IT security, OT security, DevSecOps, DevOps) plus checks across them, followed by a ranked to-do list. Started only by hand, with /start-scan.
disable-model-invocation: true
---

# Start scan

A routine a person starts with `/start-scan` at the start of a session, so the assignment
needs no restating. The four seats are those of the `devsecops` role in the `dotfiles` repository.

## Assignment

Pick up where the last work stopped. Scan the whole repository and the live fleet from four
seats - **IT security, OT security, DevSecOps, DevOps** - completely, not by sample, with the
checks in [`checks-security.md`](checks-security.md) and [`checks-operations.md`](checks-operations.md).
Then write a to-do list in this order:

1. **Top three** - the three findings with the highest risk, whatever their section.
2. **Known open items** (handover, remediation plan, known errors, open points from memory),
   each marked new, persisting or resolved against the previous scan's list.
3. **Findings across the seats** - failure domains, decision premises, recovery targets: facts
   that no single document holds and that only a combination of measurements shows.
4. **Findings of the four seats**, grouped as adjustments (best practices not met), errors
   (configuration and documentation) and missing information.
5. **Also advisable** - established technologies, company practice, developing trends that
   widen the view. IT security has the highest priority here.

Each finding carries: seat, risk (high, medium, low: impact times likelihood), the evidence
(command and output, or file and line), the principle behind it with a primary source (BSI,
NIST, CIS, OWASP, IEC 62443, vendor documentation), and the next step as a task the person
builds: goal, acceptance check, effort (hours, a day, more). No finished solution in the list.

## Procedure

1. Read the newest `.claude/handover-*.md` (local, untracked), `git status` / `git log`,
   `./scripts/validate-repo.sh`.
2. Live, read-only (every write is a person's step), through lxc250 only: `ssh agent-devops`,
   `export PATH=$HOME/.local/bin:$PATH`, `cd ~/git/homelab-server-architecture/ansible`.
   - Host and guests: one read script each (`ansible proxmox -m script`, `ansible guests -b -m
     script`), covering the rows of both catalogues.
   - Prometheus on lxc200 (`ansible lxc200 -m script -a "executable=/usr/bin/python3 ..."`):
     alerts, targets, SMART and capacity history, backup, restore, drift and offsite metrics.
   - Drift report `/var/lib/fleet-drift/report.txt` on lxc250; GitHub state with `gh`, read-only.
3. Repository: remediation plan, known-error status, `security-controls.md`, the present-tense
   claims of the node, service and platform documents against the measurement (agent
   `state-claims`), writing against `docs/CONVENTIONS.md` (agent `prose-tics`), compose stacks,
   workflows, role defaults. CLAUDE.md holds no facts and is not checked against the measurement.
4. Per remediation item, ask whether a smaller step lowers the risk before the planned next step
   is done. The plan's framing of an item is checked like any other claim.
5. A finding open across three scans moves into the top three, asking why it stays open.
6. Back every statement with a measurement. Report "measured and clean" apart from "could not be
   measured". Say plainly what was not read.
7. End with the finding list in the form above, for the next scan to compare against.

## Form

German in the chat; repository content stays English. Never print Tailscale IPs, the tailnet ID,
secrets or key material; name the file and the shape of a value instead. No change to the fleet
without explicit approval; dry runs are run by the assistant itself.
