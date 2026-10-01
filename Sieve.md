# Sieve vulnerability management

Sieve runs Greenbone Community Edition at
`https://sieve.guildedthorn.arpa/`. NixOS nginx is the only network-facing
listener and obtains its certificate from Anvil. Greenbone's own generated
TLS listener is published only on loopback. Executable container images are
pinned to reviewed linux/amd64 manifests; a daily timer refreshes only the
rolling Community Feed data images.

Push the configuration and wait for `production`, add
a pfSense host override for `sieve.guildedthorn.arpa` at `172.16.25.56`, then
provision from the hypervisor:

```sh
ssh -A root@172.16.25.3
thornix-provision sieve
```

The first boot may spend tens of minutes downloading images and importing the
initial feed, so Sieve's profile has a one-hour readiness window. The upstream
`admin/admin` credential is replaced before the UI can answer remotely. Read
the generated bootstrap credential and change it after the first login:

```sh
ssh root@172.16.25.56 sieve-admin-password
```

Deployment does not start an active scan. The explicitly authorized owner-run
scope is available with `sieve-authorized-scope`; create targets and schedules
in GSA only after reviewing it. OPT1 targets are directly reachable. LAN scans
are denied by the zone firewall by default. For a reviewed scan window, add
only the approved LAN targets and protocols to the firewall's explicit forward
allowlist, deploy it, and remove the exception afterward. Never add a WAN
inbound rule or authorize public ranges as scan targets. Container status and
manual feed refreshes are available through `sieve-compose ps` and
`sieve-update-feeds`.

Sieve telemetry is encrypted to its SSH-derived age recipient. The dedicated
`hosts/sieve/telemetry.nix` enrollment marker enables Alloy, the detection
canary, SOC node and comin targets, the HTTPS blackbox probe, and log-silence
monitoring atomically. If Sieve's SSH host key is ever replaced, update its
recipient in `.sops.yaml` and rewrap `hosts/shared/telemetry-secrets.yaml`
before deploying the new key. Rerun `thornix-netbox-seed` on Atlas after
deployment to add Sieve to the authoritative inventory.
