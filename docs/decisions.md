# Decisions and research

## Adopted boundaries

- Development host: existing free Oracle instance.
- Personal assistant services: remain on the Mac mini.
- Dell batch compute: deferred, not a prerequisite.
- Access: private Tailscale path; do not open public SSH.
- Reuse installed tools; no new paid services or unnecessary reinstalls.
- Preserve credentials and unique work. Explicit maintenance authorization allowed termination of currently running processes through reboot, not deletion of files.
- User control: document manual access, operation, recovery and why changes were made.

## Documentation implemented

The owner authorized publication on their GitHub account. The public main branch begins with a reviewed, cleaned runbook. The earlier detailed audit commit is retained only on a local private-history branch and must not be pushed. Public documentation and future non-secret configuration live here; private inventory remains in the existing vault and local private records. Credentials belong outside both. Publication of this runbook does not expose or change server network access.

## Browser assistant access implemented

Restored the existing community Hermes WebUI on the personal-service Mac with private Tailscale HTTPS, unchanged application authentication/state, and a login-started, restart-supervised LaunchAgent. No replacement UI, new provider, package reinstall or development-host change. Host-side restart/auth-boundary checks passed; actual phone login/chat remains pending. See [browser UI runbook](hermes-browser-ui.md).

## Open proposals

- Choose one daily editor/client and one persistent-session workflow after reviewing existing tools and the owner's candidate list.
- Establish tested encrypted backups using existing capacity.
- Add repeatable non-secret setup recipes incrementally.

No editor, multiplexer replacement, container platform, model router or extra agent service has been selected or installed by this documentation step.

## Tool research intake

The owner will supply tools and concepts they have heard about. For each, record:

- What problem it solves and what overlaps with existing tools.
- Fit now, later, or not needed; recommendation is distinct from adoption.
- Official source and source-displayed date, or "undated".
- Actual cost/entitlement and privacy/authentication boundaries.
- ARM/Linux compatibility and installation/reversal impact.
- A small real acceptance test before adopting it.

Initial candidates have now been researched: Ponytail, OmniRoute, Graphify, Addy Osmani's agent-skills (assumed identity), gstack, pstack, Matt Pocock's skills and the unresolved Karpathy/astack attribution. See [tool research](tool-research.md). Recommendations are proposals; none of these candidates was installed by this research step.

## Evidence

Source: owner's current Hermes desktop conversation, 2026-12-17 Pacific (session link unavailable), including live SSH audit, package-manager output and post-reboot checks. Local operational observations are not external research citations.
