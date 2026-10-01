# Layout

The flake is [flake-parts](https://github.com/hercules-ci/flake-parts) +
[import-tree](https://github.com/vic/import-tree) (the "dendritic" pattern):
`flake.nix` holds only inputs, and every `.nix` file under `modules/` is
auto-imported as a flake-parts module. Nothing is wired up by path — each file
contributes named pieces (`nixos.modules.<name>`) or whole hosts
(`flake.nixosConfigurations.<name>`), and hosts compose from those names.

```
flake.nix                  inputs only; outputs = import-tree ./modules
modules/
  computers/<host>.nix     one file per host: composes named modules + hosts/<host>/ files
  core/                    base config, thorn-core bundle, module plumbing
  desktop/  graphics/  hardware/  processor/  services/  home-manager/  users/
hosts/<host>/              per-host data: disko, networking,
                           secrets.nix + secrets.yaml (sops)
hosts/inventory.nix        authoritative production/deployment/monitoring membership
```

## Hosts

| Host | What it is |
|---|---|
| `nixos` | Main workstation — AMD, Hyprland, home-manager, the works |
| `websites` | Proxmox VM serving [guildedthorn.com](https://guildedthorn.com) — see below |
| `identity` | Proxmox VM running Authentik and PostgreSQL for internal SSO/MFA |
| `pixie` | Proxmox VM providing a locked ThornixOS rescue image plus iPXE/netboot.xyz |
| `atlas` | Proxmox VM running NetBox as the infrastructure inventory/IPAM source of truth |
| `anvil` | Proxmox VM running the online ThornCloud issuing CA and internal ACME endpoint |
| `sieve` | Proxmox VM running Greenbone vulnerability management and active assessment |
| `hound` | Proxmox VM running Velociraptor endpoint visibility and forensic response |
| `lure` | Proxmox VM running an OpenCanary internal deception sensor |
| `casebook` | Proxmox VM running TheHive incident-response and case management |
| `oracle` | Proxmox VM running OpenCTI threat-intelligence aggregation and enrichment |
| `forge` | Proxmox VM running Hydra CI, Cachix publication, and production promotion |
| `loom` | Proxmox VM running n8n workflow automation with isolated task runners |
| `herald` | Proxmox VM running ntfy push notifications and internal SMTP-to-topic routing |
| `courier` | Proxmox VM running Stalwart mailboxes, authenticated submission, and collaboration |
| `mac` | Intel/AMD-graphics machine, Hyprland desktop |
| `scout` | Intel laptop, Hyprland desktop |
| `deck` | LCD Steam Deck running Jovian Gaming Mode and a Wyoming voice satellite |
| `firewall` | Firewall box |
| `mitm` / `proxmox-mitm` | MITM lab machines (bare metal / Proxmox VM) |
| `voice-office` | Raspberry Pi 3B+ and Google AIY Voice HAT v1 satellite |
| `proxmox-guest` | General Proxmox VM, XFCE+i3 |
| `vmware-guest` / `vmware-test` | VMware VMs, XFCE+i3 |

Bootstrap a host once by hand; after that comin owns it (next section):

```sh
nixos-rebuild switch --flake github:GuildedThorn/ThornixOS/production#<host>
```
