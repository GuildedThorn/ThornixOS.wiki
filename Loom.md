# Loom workflow automation

Loom runs the flake-pinned native n8n package behind nginx and a rotating
ThornCloud certificate at `https://loom.guildedthorn.arpa/`. PostgreSQL uses
only a local Unix socket with peer authentication. n8n's encryption key and
task-runner token are generated into mode-0700 state on first boot and reach
the services through systemd credentials, so there is no bootstrap secret to
put in Git or SOPS. JavaScript and Python Code nodes use external task
runners; environment access, arbitrary host-command execution, unreviewed
community packages, and private-IP HTTP requests are disabled. Controlled
`*.guildedthorn.arpa` destinations remain available for internal automation.

After Loom has been promoted into `production`, provision it from Mac:

```sh
ssh -A root@172.16.25.3
thornix-provision loom
```

Add the pfSense host override
`loom.guildedthorn.arpa -> 172.16.25.62`, then open the HTTPS URL and create
the first n8n owner account with a unique password and enable two-factor
authentication. The restricted workflow file exchange directory is
`/var/lib/n8n-files`; normal API credentials belong in n8n's encrypted
credential store. Do not expose port 5678 or PostgreSQL—nginx on 443 is the
only application edge.

The local PostgreSQL dump protects against a bad migration, not loss of the
VM disk. Treat `/var/lib/loom-n8n-secrets/encryption-key` and the n8n database
as one recovery set: without that exact key, restored credential rows cannot
be decrypted. Before Loom carries irreplaceable workflows, copy both to the
planned off-host/NAS backup path or import the existing key into Loom's SOPS
file after host-key enrollment; never replace it with a newly generated key.

Telemetry enrollment intentionally waits for the installed machine identity.
Verify Loom's Ed25519 SSH host-key fingerprint, derive its age recipient, add
`&host_loom` to the shared telemetry creation rule in `.sops.yaml`, run
`sops updatekeys hosts/shared/telemetry-secrets.yaml`, and create
`hosts/loom/telemetry.nix` following another enrolled headless VM. That marker
atomically enables Alloy journal shipping, the audit canary, node/comin and
n8n Prometheus scrapes, log-silence rules, and the HTTPS blackbox probe. Run
`thornix-netbox-seed` on Atlas afterward to add VM 114 and its services.
