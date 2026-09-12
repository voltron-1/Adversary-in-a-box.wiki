# Adversary-in-a-Box

A self-contained, Docker-composed red team / blue team / PKI lab for **Security+
SY0-701 Domains 1-3** — run realistic MITRE ATT&CK campaigns against intentionally
vulnerable targets, watch detections fire in an ELK + Suricata + Zeek SIEM stack, and
practice incident-response playbooks with quarantine-network containment. Fully
air-gapped: `lab-net` is Docker `internal: true`, so nothing reaches the real internet.

- **Repo:** [voltron-1/Adversary-in-a-box](https://github.com/voltron-1/Adversary-in-a-box)
- **Start here:** [README](https://github.com/voltron-1/Adversary-in-a-box/blob/main/README.md) · [Setup Guide](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/setup-guide.md) · [Master Command List](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/master_command_list.md)
- **How it's built:** [Threat Model](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/THREAT_MODEL.md) · [Implementation Plan](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/IMPLEMENTATION_PLAN.md) (phase-by-phase backlog, A through G)
- **Exercises by domain:** [Domain 1](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/domain-1-objectives.md) · [Domain 2](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/domain-2-objectives.md) · [Domain 3](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/domain-3-objectives.md) · [Domain 4](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/domain-4-objectives.md) · [Domain 5](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/domain-5-objectives.md)
- **Contributing:** [CONTRIBUTING.md](https://github.com/voltron-1/Adversary-in-a-box/blob/main/CONTRIBUTING.md) · [SECURITY.md](https://github.com/voltron-1/Adversary-in-a-box/blob/main/SECURITY.md)
- **Project board:** [Adversary-in-a-box Agile Project](https://github.com/users/voltron-1/projects/8)

## Status

**All 13 milestones are complete — 133 issues closed, 0 open.** See
[milestones](https://github.com/voltron-1/Adversary-in-a-box/milestones?state=closed)
and the [project board](https://github.com/users/voltron-1/projects/8).

| Milestones | Scope | State |
|---|---|---|
| M1–M6 | Lab infrastructure, red-team campaigns, blue-team detection, IR playbooks, PKI lab, forensic scoreboard | Complete |
| M7–M12 | Five post-release hardening / quality / project-ops phases (A–F) | Complete |
| **M13** | **Phase G — security & measurement remediation** | **Complete 2026-08-30** |

### Phase G — what it fixed

A 2026-08-13 full-repo security audit plus a purple-team gap analysis compared 39
attacker technique/infrastructure findings against the lab's actual detection coverage
and scored it **1 Covered / 14 Partial / 24 Blind**. The resulting 32-issue backlog
shipped across **35 merged PRs**
([#202–#243](https://github.com/voltron-1/Adversary-in-a-box/pulls?q=is%3Apr+is%3Amerged+head%3Aphase-g)):

- **Measurement trust chain** — the scoreboard previously trusted unauthenticated
  LAN traffic and the operator dashboard rendered no data. Ports are now bound to
  loopback by default, Elasticsearch auto-create-index is allowlisted, syslog events
  carry provenance stamps the scorer verifies, and every award is written to an audit
  trail.
- **Containment verification** — a compose-config regression test, a live
  containment probe script, a hardened `egress_test.sh`, a durable preflight-bypass
  audit artifact, and a Suricata tripwire that alerts if a lab host reaches a non-lab
  address.
- **Sensor tier** — Zeek moved to `network_mode: host` with a capture healthcheck,
  plus port-scan and DNS-exfil script tuning.
- **Detection quality** — a pcap-replay regression harness, rewrites of
  structurally-dead rules, own-campaign matching coverage, and false-positive /
  alert-storm cleanup.
- **Behavioural detection** — a Falco eBPF host telemetry collector, giving real
  coverage for T1053.003, T1548.001, T1098.004, and T1486.
- **IR playbooks** — idempotent isolate/restore, symmetric restore steps, a CWE-88
  `$TARGET` injection fix with an infra-service denylist, real operator attribution,
  and a CI test enforcing that every isolate has a matching restore.
- **PKI** — a reserved-basename guard on `issue_cert.sh` and a real `openssl ca`
  issuance ledger.

Reference material:

- [Remediation plan](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/20260813-remediation-plan.md) — full technical detail and the phase-gating rationale.
- [Implementation Plan → Phase G](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/IMPLEMENTATION_PLAN.md#phase-g--security--measurement-remediation) — tracking table, one row per issue.
- [`findings/`](https://github.com/voltron-1/Adversary-in-a-box/tree/main/findings) — the raw per-module audit reports and the purple-team gap analysis.
- [`planned_execution.md`](https://github.com/voltron-1/Adversary-in-a-box/blob/main/planned_execution.md) — sequenced execution view.

### Next

No backlog is currently open. New work starts by creating milestone **M14** and filing
issues against it.

## Educational use only

This lab intentionally ships vulnerable targets (`target-env/`) for training purposes.
See the [LICENSE](https://github.com/voltron-1/Adversary-in-a-box/blob/main/LICENSE)
educational-use disclaimer before running it anywhere other than an isolated lab
environment.
