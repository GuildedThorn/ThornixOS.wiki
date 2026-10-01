# Oracle threat intelligence

Oracle runs the OpenCTI Community platform at `https://oracle.guildedthorn.arpa/`
with two workers plus the OpenCTI datasets and MITRE ATT&CK connectors. Redis,
Elasticsearch, MinIO, RabbitMQ, and all worker traffic remain on a private
Docker network; only nginx HTTPS is reachable from the trusted internal
subnets. Container executables are pinned to reviewed linux/amd64 manifests.
Oracle deliberately uses a pinned non-LTS Community Edition release: OpenCTI's
LTS image channel requires a separate Filigran LTS license key.
API tokens, the encryption key, service passwords, connector UUIDs, and the
initial administrator credential are generated into mode-0700 VM state on
first boot, never placed in Git or the Nix store.

```sh
ssh -A root@172.16.25.3
thornix-provision oracle
ssh root@172.16.25.60 oracle-admin-password
```

Log in as `admin@guildedthorn.com`, change the generated password, and add the
pfSense override `oracle.guildedthorn.arpa -> 172.16.25.60`. The initial
connector imports can make first boot take substantially longer than an
ordinary VM deployment; `oracle-compose ps` shows every component.

For each of Lure, Casebook, and Oracle, finish telemetry only after guarded
provisioning reveals the installed SSH host key. Verify its fingerprint, add
the SSH-derived age recipient to `.sops.yaml`, rewrap
`hosts/shared/telemetry-secrets.yaml`, and create the host's
`hosts/<name>/telemetry.nix` enrollment module following the existing Hound
and Sieve pattern. That single marker atomically adds
Alloy, the detection canary, SOC node/comin/log-silence monitoring, and—for
Casebook and Oracle—the HTTPS blackbox probe. Then rerun
`thornix-netbox-seed` on Atlas to materialize VMs 110–112 and their services.
