# ThornixOS Wiki

Operational documentation for ThornixOS fleet: NixOS hosts, internal services,
GitOps deployment, observability, recovery, and secret management.

## Start Here

- [Architecture and hosts](Architecture-and-Hosts)
- [Deployment](Deployment)
- [CI](CI)
- [Secrets](Secrets)

## Platform

- [Network boot](Network-Boot)
- [SOC and observability](Observability)
- [guildedthorn.com](Website)

## Internal Services

| Service | Purpose |
|---|---|
| [Atlas](Atlas) | NetBox infrastructure inventory and IPAM |
| [Anvil](Anvil) | ThornCloud internal certificate authority |
| [Sieve](Sieve) | Greenbone vulnerability management |
| [Hound](Hound) | Velociraptor endpoint visibility and response |
| [Lure](Lure) | OpenCanary deception sensor |
| [Casebook](Casebook) | TheHive incident response |
| [Oracle](Oracle) | OpenCTI threat intelligence |
| [Forge](Forge) | Hydra continuous delivery and production promotion |
| [Loom](Loom) | n8n workflow automation |
| [Vault](Vault) | Vaultwarden password management |
| [Herald](Herald) | ntfy notifications and SMTP routing |
| [Courier](Courier) | Stalwart mail and collaboration |

Repository: [GuildedThorn/ThornixOS](https://github.com/GuildedThorn/ThornixOS)
