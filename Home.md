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

Milestones **M1-M12** (lab infrastructure, red-team campaigns, blue-team detection, IR
playbooks, PKI lab, forensic scoreboard, plus five post-release hardening/quality
phases) are **complete** — see [milestones](https://github.com/voltron-1/Adversary-in-a-box/milestones?state=closed).

**In progress:** a 2026-08-13 full-repo security audit + purple-team gap analysis
found 39 attacker technique/infrastructure findings against actual detection coverage
(1 Covered / 14 Partial / 24 Blind). The resulting remediation backlog is tracked as
**Phase G** under milestone **M13**:

- [Remediation plan](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/20260813-remediation-plan.md) — full technical detail, phase-gated (Phase 0 confirms
  runtime behavior before Phases 1/3/5 touch anything dependent on it).
- [Implementation Plan → Phase G](https://github.com/voltron-1/Adversary-in-a-box/blob/main/docs/IMPLEMENTATION_PLAN.md#phase-g--security--measurement-remediation) — tracking table, one row per issue.

Nothing in Phase G has landed yet — it is planning-only until each phase gets an
explicit go-ahead and its own PR.

## Educational use only

This lab intentionally ships vulnerable targets (`target-env/`) for training purposes.
See the [LICENSE](https://github.com/voltron-1/Adversary-in-a-box/blob/main/LICENSE)
educational-use disclaimer before running it anywhere other than an isolated lab
environment.
