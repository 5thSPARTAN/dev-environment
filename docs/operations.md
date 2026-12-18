# Operations and verification

## Baseline status

The existing Linux development host was audited and maintained. The public runbook intentionally omits private addresses, detailed security findings, credential locations, exact software patch inventory and account identifiers. Those remain in private records.

Existing tooling includes Git, Python, Node/npm, coding CLIs and terminal multiplexers. Reuse installed tools before adding replacements. Interactive and noninteractive shell tool resolution must be tested separately.

## Maintenance performed

On 2026-12-17 Pacific (2026-12-18 UTC), with explicit owner authorization:

1. Refreshed package indexes and reviewed a simulated upgrade.
2. Updated existing packages while preserving existing configuration.
3. Checked package consistency and access-service boot readiness.
4. Rebooted and verified a changed boot ID.
5. Reconnected from the Mac over the private network with strict SSH host-key checking.
6. Verified no failed systemd units, pending apt upgrades or reboot-required marker at that time.

This is a point-in-time record, not a permanent update or security guarantee. Private cloud access rules were not changed. Provider sign-in validity, a complete development workflow and multi-device acceptance have not been established by these maintenance checks.

## Maintenance procedure

Before any future update or reboot:

- Obtain authorization for disruption; preserve unique work and credentials.
- Confirm recovery access and boot activation for SSH and private networking.
- Review available updates and package removals before applying changes.
- Keep long updates independent of the SSH connection when the network client itself is being updated.
- Verify the package manager completed before rebooting.
- After reboot, check the boot ID, services, package consistency and an actual new private SSH connection.

## Backup and recovery

The backup/restore workflow remains pending. The intended design uses existing storage, encryption, explicit retention and isolated restore tests. Keep repositories and uncommitted work, non-secret configuration, application state and credentials within an explicit recovery scope. Keep backup encryption keys separately recoverable and outside Git.

Do not treat this page or the Git repository as evidence that a usable backup exists. The private inventory must record actual destinations and recovery prerequisites.

## Remaining acceptance tests

- Laptop and second-device access with separately authorized keys.
- Shared host files and tools visible from both clients.
- Detach, disconnect, reconnect and resume a harmless persistent job.
- Restore a backup into an isolated destination and verify recovered files.
- Provider-console recovery and lost-device/key revocation workflow.
- Repeatable rebuild recipe with architecture compatibility and out-of-band secret provisioning.

The development environment is not complete until its agreed acceptance tests pass.
