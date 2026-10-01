# Hound endpoint visibility and response

Hound runs Velociraptor at `https://hound.guildedthorn.arpa/`. The browser GUI
is loopback-only behind nginx and a short-lived ThornCloud_CA certificate;
firewall rules and a second nginx ACL admit only OPT1, LAN, and ThornVPN. The
separate encrypted endpoint frontend listens on TCP 8000 for enrolled clients.
Prometheus metrics on TCP 8003 accept only SOC as a source.

The checked-in Nix configuration contains policy but no Velociraptor secrets.
At first boot Hound generates its internal CA, frontend keys, gateway keys,
datastore, and a high-entropy `admin` password directly under mode-0700,
service-owned VM state. Rebuilds reapply declarative listener/resource policy
while preserving that generated trust. The service runs as an unprivileged
user under systemd hardening; nginx stays fail-closed until the administrator
record exists. First boot reissues only the generated frontend and gateway
certificates to match the internal CA's ten-year lifetime; the health timer
warns through systemd/SOC if that client-facing certificate ever falls below
30 days. Anvil's separate browser certificate still renews every 24 hours.

After CI promotes `production`, add a pfSense host override
for `hound.guildedthorn.arpa` at `172.16.25.57`, then provision it from mac:

```sh
ssh -A root@172.16.25.3
thornix-provision hound
```

Read the generated credential and change it immediately after the first login:

```sh
ssh root@172.16.25.57 hound-admin-password
```

The `nixos` workstation is the initial declarative canary endpoint. Its
deployment-specific client configuration is stored only as
`hosts/nixos/velociraptor-client.sops`, encrypted to the administrator PGP key
and that machine's installed SSH-derived age key. At activation sops-nix
decrypts it into `/run`; systemd copies it into the service's private
credential directory, and no plaintext enrollment material enters a Nix store
path. The client runs as root because host-wide forensic collection and
response require it, but receives only process-level hardening that does not
hide files, devices, processes, or network state from investigations.

No hunt or response action starts automatically, and no other endpoint is
enrolled yet. Verify the canary after its first deployment with:

```sh
systemctl status velociraptor-client
journalctl -u velociraptor-client -b
```

It should then appear as `nixos` on Hound's Clients screen. The persistent
client identity lives at `/etc/velociraptor.writeback.yaml`; never commit it,
and preserve it when rebuilding the same endpoint to avoid creating a second
client identity. When ready to onboard another platform, export its
deployment-specific client config to a new root-only file and follow the
platform-specific installer workflow in Velociraptor:

```sh
ssh root@172.16.25.57 \
  hound-export-client-config /root/hound-client.config.yaml
scp root@172.16.25.57:/root/hound-client.config.yaml ./
```

Treat plaintext client config as enrollment material and do not commit it. More
critically, `/var/lib/velociraptor/server.config.yaml` contains the internal CA
private key that existing clients trust. Preserve it with the Hound datastore
in a root-only encrypted NAS backup before enrolling important endpoints; a
newly generated replacement config is a different deployment and existing
clients will not trust it.

Hound telemetry is encrypted to its SSH-derived age recipient. The dedicated
`hosts/hound/telemetry.nix` enrollment marker atomically enables Alloy, the
audit canary, node/comin/Velociraptor scrapes, HTTPS probing, and missing-log
alerts. If Hound's SSH host key is ever replaced, update its recipient in
`.sops.yaml` and rewrap `hosts/shared/telemetry-secrets.yaml` before deploying
the new key. Rerun `thornix-netbox-seed` on Atlas to materialize VM 109 and its
services in NetBox.
