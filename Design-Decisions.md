# Design Decisions

This project was intentionally designed to resemble how small operational tools are built and evolved in real production environments.

Rather than optimizing for minimal code, UDAMonitor optimizes for **clarity, safety, and repeatability**.

---

## Separation of concerns

The `monitor/` directory is structured to clearly separate responsibilities:

- **bin/**  
  User-facing and cron-facing entrypoints

- **lib/**  
  Reusable logic and helper functions

- **config/**  
  User-editable configuration (URLs and intervals)

- **logs/**  
  Runtime output

- **tmp/**  
  Temporary files (cron manipulation, intermediate state)

This mirrors common Unix and DevOps conventions and makes the system easier to reason about.

---

## Install-time vs runtime behavior

A key design decision was separating **installation logic** from **runtime execution**:

- `start_monitor.sh`
  - Sets permissions
  - Verifies runtime directories
  - Resets and recreates cron jobs

- `run_monitor.sh`
  - Executes monitoring logic only
  - Contains no setup or mutation logic

This prevents cron jobs from performing unsafe or unnecessary setup steps on every run.

---

## Idempotent cron management

Cron jobs are treated as **derived state**, not permanent configuration.

- All UDAMonitor cron jobs are removed at install time
- Cron jobs are recreated based entirely on `config/urls.txt`
- Running `start_monitor.sh` multiple times is safe and deterministic

This simplifies handling:

- URL removals
- Interval changes
- Environment differences (local vs EC2)

---

## Config-driven monitoring

Monitoring behavior is driven entirely by `config/urls.txt`.

Benefits:

- No code changes required to add or remove endpoints
- Configuration is explicit and version-controlled
- Behavior is reproducible across machines

This pattern mirrors infrastructure-as-code principles at a small scale.

---

## Permissions and runtime safety

Rather than assuming a clean environment:

- Script permissions are explicitly set during installation
- Required runtime directories are created and verified
- Failures happen early and visibly

This avoids silent cron failures and improves portability.

---

## Incremental evolution

The project was built and evolved incrementally:

- [x] Local Bash script
- [x] Structured refactor into `bin/`, `lib/`, and `config/`
- [x] Cron-based scheduling
- [ ] Deployment to EC2 
- [ ] Integration with centralized logging (CloudWatch)

Each step is reflected in git history and documentation.

---

## Why this matters

These decisions reflect how production systems are typically approached:

- Explicit over implicit behavior
- Safe defaults
- Clear ownership of operational state
- Documentation as part of the system

UDAMonitor is intentionally small in scope, but deliberate in execution.
