# SOC / observability

The `soc` VM (172.16.25.51) is the fleet's monitoring and SIEM hub. Every
installed/enrolled host ships logs to it, and it pulls metrics back.

**What runs where:**

- **soc**: Loki (logs, chunks in the NAS's SeaweedFS S3 `loki` bucket, 90d
  retention), Prometheus (metrics, 90d local, backed up nightly to the NAS
  via restic), and Grafana (`https://soc.guildedthorn.arpa:3000`). Loki and
  Prometheus listen on loopback only. nginx preserves the external `:3100`
  and `:9090` endpoints behind ThornCloud_CA mTLS, source-network ACLs, and
  an exact API allowlist: the fleet certificate can only ingest, while the
  workstation certificate can only query.
- **every host** (via `services-observability`, `services-audit`, and
  `services-audit-stack`, all in `thorn-core`): `node_exporter` exposes
  metrics on :9100 only to the SOC, auditd adds a baseline of security rules
  (identity/sudoers/sshd changes, module loads, privilege exec, and
  `execve`), and audit-stack emits structured journal events for local RPC,
  short-lived IPC/eBPF activity, and remote-session activity. The auditors
  are observe-only; Alloy ships their journal output on enrolled hosts.
- **nixos, mac, scout, soc, websites, atlas, anvil, sieve, hound** (`thorn.telemetry.enable = true`):
  Grafana Alloy tails the systemd journal and pushes it to Loki using the
  fleet writer certificate. Enrollment is explicit because a host must be a
  recipient of `hosts/shared/telemetry-secrets.yaml`; there is no plaintext
  fallback for lab configurations that lack an age identity.
  `thorn.audit.execScope` controls how much `execve` is
  recorded: desktops use `"sessions"` (auid >= 1000 — real user activity
  only, since unfiltered execve on a desktop is mostly systemd churn),
  while headless hosts set `"all"`. That distinction matters — under
  `"sessions"` a server with no interactive logins records *nothing*, which
  is precisely where a compromised service would run.
- **mac, soc, websites, atlas, anvil, sieve, hound** (via
  `services-canary`): a uniquely-named
  probe runs every 10 minutes, and an alert fires if its `execve` record
  doesn't reach Loki. This is the only check that tests the detection pipeline
  instead of reporting through it — the probe emits no log output of its own, so it can
  only appear if auditd → journal → Alloy → Loki → query all work. It exists
  because a wrong LogQL filter once left every audit panel silently empty
  for weeks, indistinguishable from a quiet fleet. Requires
  `execScope = "all"` (asserted at build time).
- **nixos, soc, websites**: additionally run CrowdSec (detect-only, no
  bouncer — nothing is ever blocked), reading the journal's syslog
  transport.
- **websites**: additionally runs Suricata (af-packet IDS on `lo`+`eth0` —
  `lo` because real ingress is the Cloudflare tunnel, readable only on
  loopback). Suricata's EVE JSON ships to Loki via a second Alloy file
  source.
- **mac**: additionally runs Zeek as a passive sensor on the Proxmox `vmbr0`
  bridge. This sees guest-to-guest traffic that never reaches pfSense and
  records connection, DNS, HTTP, TLS, SSH, asset, capture-loss, and sensor
  health metadata as JSON. Alloy ships the current logs to Loki; Zeek rotates
  them daily and keeps seven local days for recovery. The sensor is capped at
  two CPUs and 4 GiB and is not inline, so stopping it cannot interrupt VM
  networking. Its high-signal policies detect SSH password guessing,
  Heartbleed activity, and observable TLS certificate failures against both
  public roots and ThornCloud_CA. Grafana inventories observed hosts/services
  and pivots matching Zeek and Suricata evidence by Community ID; selected
  notices page Discord.

**How a log becomes a graph:** journal line → Alloy (`loki.source.journal`)
→ Loki on soc → Grafana panel / alert rule. Metrics are the reverse pull:
Prometheus on soc scrapes each host's `:9100`. Both directions depend on
`<host>.guildedthorn.arpa` resolving — static hosts are pinned in
`modules/core/lan-hosts.nix`; DHCP hosts (the laptops) need a pfSense static
reservation or their Prometheus target shows down.

**audit-stack source integration:** upstream currently provides three plain
NixOS modules rather than a flake interface, and this checkout cannot publish
the required sensor revision there. The exact runtime sources are therefore
vendored under `vendor/audit-stack`; `modules/services/audit-stack.nix`
imports those local modules. ThornixOS builds are self-contained and do not
fetch audit-stack from GitHub.

Once the upstream flake PR exposes `nixosModules.default`, add this input to
`flake.nix`:

```nix
audit-stack.url = "github:Kalanik0a/audit-stack";
```

Then replace the local wrapper with:

```nix
{ inputs, ... }:
{
  nixos.modules.services-audit-stack.imports = [
    inputs.audit-stack.nixosModules.default
  ];
}
```

Run `nix flake update audit-stack`, validate both workstation and SOC builds,
and remove `vendor/audit-stack`. That migration changes only how the same
modules are sourced; it does not replace the SOC or its telemetry path.

The two telemetry client private keys are separate from the SOC server key:

- `thornix-telemetry-writer` is shared by Alloy through
  `hosts/shared/telemetry-secrets.yaml`, encrypted to every installed host.
- `thornix-telemetry-reader` exists only in `hosts/nixos/secrets.yaml` for the
  CRT's direct read-only queries.

Both certificates must use the `clientAuth` EKU from
`certs/telemetry-client.ext`. Public certificates live at
`certs/telemetry-{writer,reader}.crt`; plaintext private keys never enter Git.
Before enrolling another host, add its age recipient to the shared creation
rule in `.sops.yaml`, run `sops updatekeys` on the shared file, and only then
set `thorn.telemetry.enable = true` in that host's secrets module.

**Dashboards & alerts** are provisioned from the repo, so they survive
rebuilds and aren't hand-clicked:

- Dashboards: `hosts/soc/dashboards/*.json` (SOC Overview, Fleet Health,
  Fleet Capacity & Performance, Service & Monitoring Health, Authentication
  & Access, Endpoint Activity, Audit Stack — Observation, Network Visibility,
  Log Pipeline Health, Fleet Deploys), wired in via
  `services.grafana.provision.dashboards` — the whole directory is provisioned,
  so a new file needs no other edit.
- Alert rules: inline in `modules/computers/soc.nix` under
  `provision.alerting` (host down, unit failed, SSH brute force, Suricata
  alert, CrowdSec scenario, Loki down, disk/inode pressure, read-only roots,
  OOM kills, clock sync, stale backups, endpoint/TLS failures, comin state,
  Zeek sensor silence/capture loss, SSH password guessing, Heartbleed, local
  certificate failures, audit-stack observation detections, plus one
  log-silence rule generated per always-on host). Paging rules deliver to
  Discord via a webhook held in sops.
- Each rule carries a `severity` label (`critical` / `warning`). The
  notification policy routes both to the same Discord webhook but gives
  `critical` faster grouping and hourly re-notification, so an IDS hit
  doesn't sit behind a once-failed systemd unit.

**Audit-stack observation stage:** the rules for `container_exec`,
`tunnel_listener_new`, SSH `auth_failure`, `rpc_listener_new`, audit sensor
error events, and inactive auditor units carry `delivery=record-only`.
Grafana evaluates them every minute and retains their state/history, but the
first notification-policy route matches that label and applies the all-week
`audit-stack-record-only` mute timing without continuing to Discord or
TheHive. This is a delivery guarantee, not a UI convention: a firing rule is
visible in Grafana while it is unable to page.

The Audit Stack dashboard is the tuning workbench. It keeps the unfiltered
RPC/IPC/session stream available, while its egress review panels exclude
destination-port-zero route/source-address probes observed heavily on the
`nixos` workstation. The vendored sensor drops the same no-packet probes at
source after the next rebuild; the dashboard also filters historical records
and hosts not yet rebuilt. Real routable TCP/UDP destinations with nonzero
ports remain recorded. There is deliberately no alert for generic `kernel_connect`,
`kernel_accept`, or egress warnings.

Promote one detection at a time after reviewing at least a representative
work week: confirm expected hosts/actors, decide its threshold and `for`
duration, then remove `recordOnly = true` only from that rule. Leave the mute
timing and record-only route in place for every rule still being tuned. Sensor
health should graduate first once the fleet is clean; never promote all IPC
warnings as a group.

**Deploy visibility:** Prometheus scrapes comin's metrics endpoint (`:4243`,
opened fleet-wide by `services-observability`) alongside node metrics.
`comin_deployment_info` carries the deployed commit id per host, so "is
every host running what I pushed?" is the Fleet Deploys dashboard rather
than an SSH session. Roaming hosts push the same job over remote-write.
This matters because a failed deploy is otherwise invisible — the host
stays up, keeps shipping logs, and looks healthy on every other panel
while running its previous generation.

**Outside-in failure detection:** soc cannot report its own outage, so a
five-minute `soc-deadman` timer verifies Loki, Prometheus, Grafana, Alloy,
and syslog locally before pinging Healthchecks.io. The absence of that ping
covers VM, hypervisor, power, LAN, and internet failures that Grafana cannot
observe from inside the SOC. Blackbox probes complement it with HTTP/TLS and
certificate-expiry telemetry for the public site and critical LAN services.

**Adding a new detection** is usually two edits: a Loki/Prometheus query as
a new dashboard panel, and a matching entry in the `alerting` rules list
(copy an existing `(rule { … })` block — they share a helper that builds the
Grafana instant-query + threshold shape). If it needs a new data source
(e.g. a new sensor's logs), add an Alloy file source on the emitting host
the way `services-suricata` does.
