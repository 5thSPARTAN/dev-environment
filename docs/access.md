# Manual access

## Current access design

Use Tailscale for private connectivity and ordinary OpenSSH with authorized client keys. Keep public SSH blocked at the cloud boundary. Actual network addresses, account details and access-policy inventory are maintained privately.

## Connect

1. Connect the client device to the existing Tailscale network.
2. Use a client whose SSH public key has been authorized on the host.
3. Open Terminal and substitute the actual private address from the private device inventory:

```sh
ssh <server-user>@<server-private-address>
```

Angle-bracket values are placeholders; do not paste the example unchanged. The real private-IP command was successfully tested from the Mac before and after maintenance. Laptop and phone SSH access were not exercised by the assistant; the owner subsequently reported successful laptop SSH access.

An IP address and a DNS alias may need separate known-hosts entries. Verify identity for the exact name you use; do not disable host-key checking to bypass a missing or changed entry.

On a new client or hostname, compare the displayed SSH host-key fingerprint with one obtained through an already-trusted connection before accepting it. The trusted host's ED25519 public-key fingerprint can be inspected there with:

```sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Never copy a private key into this repository. Device onboarding and revocation are not yet implemented or tested as a documented workflow.

## Leave

```sh
exit
```

Logging out closes that SSH connection. A tested multiplexer workflow is still pending; do not assume an ordinary foreground command will survive disconnection.

## If access fails

- Timeout: check client Tailscale connectivity and host availability first.
- Permission denied (publickey): check the login name and authorized client key; do not enable password login as a workaround.
- Host-key warning: stop and verify the fingerprint through a trusted path. Do not delete known-host entries blindly.
- Tailscale unavailable: the Oracle console recovery route still needs to be documented and tested. Do not open public SSH as an automatic workaround.
