# Private Hermes phone/browser access

Status: existing community WebUI restored and host-side checks passed on 2026-12-17 Pacific. Actual phone login/chat acceptance remains pending owner confirmation.

This is the personal assistant interface on the Mac, not an editor hosted on the development server. It uses the existing `nesquena/hermes-webui` installation and existing authentication/state. It is distinct from Hermes Agent's newer built-in `hermes webapp`; do not enable a second UI or migrate data as part of routine restart.

## Daily access from phone or laptop

1. Connect Tailscale to the owner's existing tailnet. No new account, hosted service or paid subscription is required by this restoration.
2. Open the HTTPS Tailscale Serve address recorded privately in the Mac's Obsidian note:

```text
https://<mac-tailnet-dns-name>/
```

3. Sign in with the existing WebUI password. It was not reset. Never paste passwords or session cookies into chat or Git.
4. On a phone, use the browser's Add to Home Screen / install option if available.
5. Send a short message and check the reply. Close/reopen the page and verify the intended conversation can be resumed.

A successful page load is not proof of model-provider access or complete cross-device conversation synchronization. Desktop and community-WebUI history parity has not been tested.

## Architecture and security

```text
phone/laptop with Tailscale
    -> private HTTPS Tailscale Serve
    -> Mac loopback HTTP, 127.0.0.1:8787
    -> existing WebUI + Hermes configuration/provider
```

The WebUI binds only to loopback. Tailscale Serve provides HTTPS within the tailnet; Funnel is not enabled. Application password protection remains active. No router port forwarding, public tunnel, Oracle rule change or migration to the development server was made.

The browser sends work to the existing assistant setup: adding a browser client does not create extra model allowance. Use a tiny acceptance message rather than a bulk task when testing.

## Supervision and configuration

A user LaunchAgent starts the existing Python bootstrap in foreground mode at Mac login and restarts it after exit. It is not a system-wide boot-before-login daemon. No full Mac reboot/login-cycle test has been performed.

Label: `com.parantoux.hermes-webui` (the installation's expected default supervisor label).

Installed plist: `~/Library/LaunchAgents/com.parantoux.hermes-webui.plist`.

The non-secret [versioned example](../config/hermes-webui.launchagent.plist.example) records the launch arguments and restart behavior. Before using it on another Mac, replace `__HOME__` and `__PYTHON__` with that machine's existing home and verified Hermes-capable Python interpreter. It assumes the existing WebUI checkout is under `~/repos/hermes-webui`; adjust if different. Do not install over unrelated files. The actual managed-runtime path is recorded privately and should be rechecked after agent/runtime updates.

The service preserves the existing Hermes home and WebUI state directory. Local-venv creation is disabled so a missing runtime fails rather than silently rebuilding an environment. No credentials belong in the plist or public example.

## Status, restart and stop (on the Mac)

```sh
launchctl print gui/$(id -u)/com.parantoux.hermes-webui
curl --fail --silent --show-error http://127.0.0.1:8787/health
/Applications/Tailscale.app/Contents/MacOS/tailscale serve status
```

Graceful restart, after checking for active work:

```sh
launchctl kill SIGTERM gui/$(id -u)/com.parantoux.hermes-webui
```

The supervisor restarts the server after it exits; an active-work drain may take time. Do not also run `ctl.sh start`, `start.sh` or a second bootstrap against the same port/state.

Stop/unload the job:

```sh
launchctl bootout gui/$(id -u) "$HOME/Library/LaunchAgents/com.parantoux.hermes-webui.plist"
```

Start/load it again (only when unloaded):

```sh
launchctl bootstrap gui/$(id -u) "$HOME/Library/LaunchAgents/com.parantoux.hermes-webui.plist"
```

To disable future login startup permanently, first unload the job, then move its plist outside `~/Library/LaunchAgents` while preserving a recovery copy. Do not delete the WebUI's state, keys or sessions.

## Troubleshooting

- **502 at the private HTTPS address:** check local `/health`, launchd state and local logs first. It means the proxy could not obtain the expected response, not that public exposure is needed.
- **Local health works but HTTPS fails:** check the existing Serve mapping still targets loopback port 8787. Do not enable Funnel or replace unrelated mappings.
- **Login appears:** use the existing password; do not disable authentication. Password recovery/reset is a separate explicit action.
- **Chat fails after login:** inspect agent/provider readiness and redacted errors; do not reinstall Hermes or print credential files.
- **Fails after an agent update:** check the configured Python interpreter still exists and imports the agent; update only the non-secret launch configuration if necessary.

Logs: `~/.hermes/webui/launchd-stdout.log` and `launchd-stderr.log`. These may contain private conversation or network metadata; do not upload raw logs to the public repo.

## Verification record

Before restoration, private HTTPS returned 502 and the target port had no listener. Existing source, static files, runtime, password configuration and state were present. The missing running server was the proxied failure component; the historical reason the prior unsupervised process stopped was not established.

After restoration:

- Existing runtime imported Hermes Agent and YAML successfully.
- Plist validation passed and launchd started the server.
- Local `/health`: HTTP 200.
- Private HTTPS root: login page loaded, HTTP 200 after redirect.
- Unauthenticated `/api/sessions`: HTTP 401.
- Listener confirmed on `127.0.0.1:8787`, not a public interface.
- Serve configuration confirmed Funnel disabled.
- A graceful termination was followed by a new supervised process; health and private HTTPS recovered.

Pending: owner phone sign-in, an actual chat reply, browser reconnect and a whole-Mac login/reboot test. Laptop SSH access to the development server and Tailscale setup on the new phone are owner-reported successes, not phone-WebUI acceptance.

## References

Maintainer documents are undated; the verification date above is the local execution date, not their publication date.

- [Existing WebUI supervisor guide](https://github.com/nesquena/hermes-webui/blob/eccc701b9acc73559d76a1baafc6142fd69d9dd6/docs/supervisor.md)
- [Existing WebUI onboarding safety checklist](https://github.com/nesquena/hermes-webui/blob/eccc701b9acc73559d76a1baafc6142fd69d9dd6/docs/onboarding-agent-checklist.md)
- [Official Hermes Desktop/Webapp documentation](https://hermes-agent.nousresearch.com/docs/user-guide/desktop), for the distinction from the native Webapp; commands must be checked against the installed CLI.
