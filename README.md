# Shared development environment

Status: baseline audited and maintained; development workflow not yet complete.
Documentation started 2026-12-17 (America/Los_Angeles).

## Purpose and boundaries

One authoritative Linux development host, accessed from multiple devices. Keep personal assistant services on the personal-service Mac. Batch compute on the spare Dell is deferred. No new paid services, unnecessary reinstalls, or public SSH exposure.

This repository contains public documentation and will hold approved non-secret setup configuration. Publication was authorized by the owner. Detailed private audit history is excluded from the public branch. Review every change and the history being pushed before publishing; never push private audit branches or use an indiscriminate all-branches push.

## Read first

- [Access](docs/access.md): connect manually and diagnose access problems.
- [Hermes phone/browser UI](docs/hermes-browser-ui.md): private assistant access on the Mac, sign-in, restart and recovery.
- [Operations and verification](docs/operations.md): observed baseline, maintenance, remaining recovery and workflow checks.
- [Decisions](docs/decisions.md): adopted boundaries and proposals.
- [Tool research](docs/tool-research.md): candidate repositories, overlap, budget/privacy gates and initial recommendations.

Private device/account inventory belongs in the owner's existing Obsidian vault, not this repository. Credentials, private keys, tokens, backup keys and recovery codes belong outside both repositories. Ignore patterns are a guardrail, not a secret scanner.

## Documentation rules

Label information **observed**, **user-reported**, **proposed**, **implemented**, or **verified**. Record the actual test and client used. Research findings are not installation decisions. When tools are researched, record the official source and its displayed date (or "undated"), costs, compatibility, credential boundaries and a small acceptance test.

Prefer manual commands and explanations before automation. Once configuration is approved, version only the non-secret recipe and document its effects and rollback. Do not treat this documentation as an executable setup or proof of a completed environment.

## Next acceptance milestones

1. Choose the daily editing/client and persistent-session workflow after discussing candidate tools.
2. Establish a shared project directory and deliberate interactive/noninteractive tool paths.
3. Configure backup and independently test recovery.
4. Switch between actual devices, see the same host files/tools and resume a harmless persistent job.

No setup scripts or project runtime configuration have been implemented yet.
