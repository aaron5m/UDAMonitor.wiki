# DevOps Rationale

UDAMonitor is intentionally small in scope, but it reflects how production systems are **designed, deployed, and operated**.

This project focuses on demonstrating *how* DevOps problems are approached, not just that they can be solved.

---

## Incremental delivery

The project was built iteratively, with each step adding operational realism:

- [x] Started as a local Bash script
- [x] Refactored into a structured layout (`bin/`, `lib/`, `config/`)
- [x] Introduced cron-based scheduling
- [ ] Deployed to an EC2 instance
- [ ] Integrated centralized logging via CloudWatch

Each phase builds on the previous one and is reflected in git history, changelogs, and documentation.

---

## Operational thinking

Design choices prioritize operational correctness and maintainability:

- Explicit installation steps instead of implicit assumptions
- Idempotent scripts that can be safely rerun
- Clear ownership and cleanup of cron jobs
- Predictable logging behavior

These are the same concerns that arise in real-world production and on-call environments.

---

## Portability

The same codebase runs consistently across environments:

- Local macOS and Linux machines
- EC2 instances using cron
- With logs available locally or shipped to CloudWatch

No environment-specific forks or rewrites are required.

---

## Safety and observability

The project favors safe defaults and visibility:

- Setup logic is separated from runtime logic
- Failures occur early and visibly
- Logs are written deterministically to known locations

This improves debuggability and reduces operational surprises.

---

## Signal over size

Rather than building a large or complex system, UDAMonitor emphasizes **signal**:

- Clear structure
- Thoughtful automation
- Defensive scripting practices
- Strong documentation

The goal is not novelty, but demonstrating how DevOps work is approached in practice.

---

## Closing note

This project is intentionally simple in scope, but deliberate in execution.

It reflects how I approach reliability, automation, and operational safety when building and operating systems.
