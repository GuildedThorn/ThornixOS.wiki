# Atlas infrastructure inventory

Atlas runs NetBox behind nginx at `https://atlas.guildedthorn.arpa/`.
PostgreSQL, Redis, and the NetBox application communicate through local Unix
sockets; no database password is exposed on the network. NetBox's secret key
and API pepper are generated into persistent service state on first boot.

nginx serves a ThornCloud_CA certificate for `atlas.guildedthorn.arpa`; its
private key is decrypted from SOPS directly to a `0400` nginx-owned runtime
file. Add a pfSense DNS override for `atlas.guildedthorn.arpa` at
`172.16.25.54`, then create the first account if one does not already exist:

```sh
ssh -t root@172.16.25.54 netbox-manage createsuperuser
```

Atlas's SSH host-key age recipient permits unattended SOPS decryption. The SOC
scrapes its node, comin, and native NetBox application metrics; Alloy ships its
journal and audit records to Loki, including the end-to-end detection canary.
Authentik OIDC remains an optional follow-up enrollment step.
