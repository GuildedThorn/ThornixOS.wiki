# Deployment (GitOps via comin)

Every production host runs [comin](https://github.com/nlewo/comin) watching
the shared `production` branch. `main` is never deployed directly: Forge's
Hydra jobset first builds every production `nixosConfiguration`, the complete
aggregate closure is confirmed in Cachix, and only then does Forge
fast-forward `production` to that exact commit. Each machine substitutes its
prebuilt closure and activates locally — no push-based deploys and no
fleet-wide SSH credential on Forge. Offline hosts converge when they return;
a failed activation leaves the previous generation running.

`hosts/inventory.nix` is the single membership source for Hydra jobs, the
promotion gate, comin branch selection, static managed-host DNS, the mac
topology graph, and SOC fleet monitoring. Templates and tests are still Hydra
validation jobs, but are deliberately excluded from the production aggregate.

### One-shot VM installs from `mac`

Once CI has promoted `production`, open an
agent-forwarded session to the hypervisor and run the mac-only provisioner:

```sh
ssh -A root@172.16.25.3
thornix-provision identity
# or
thornix-provision pixie
# or
thornix-provision atlas
# or
thornix-provision anvil
# or
thornix-provision sieve
# or
thornix-provision hound
# or
thornix-provision lure
# or
thornix-provision casebook
# or
thornix-provision oracle
# or
thornix-provision forge
# or
thornix-provision loom
# or
thornix-provision herald
# or
thornix-provision courier
```

The currently declared profiles are soc (VM 103, `172.16.25.51`, 60 GiB),
identity (VM 104, `172.16.25.52`, 40 GiB), pixie (VM 105,
`172.16.25.53`, 20 GiB), atlas (VM 106, `172.16.25.54`, 40 GiB), anvil
(VM 107, `172.16.25.55`, 40 GiB), sieve (VM 108, `172.16.25.56`, 60 GiB),
hound (VM 109, `172.16.25.57`, 80 GiB), lure (VM 110,
`172.16.25.58`, 40 GiB), casebook (VM 111, `172.16.25.59`, 100 GiB),
oracle (VM 112, `172.16.25.60`, 150 GiB), Forge (VM 113,
`172.16.25.61`, 200 GiB), Loom (VM 114, `172.16.25.62`, 40 GiB),
Herald (VM 115, `172.16.25.63`, 20 GiB), and Courier (VM 116,
`172.16.25.64`, 80 GiB).
The utility prebuilds the promoted closure,
boots a key-only static-IP installer, verifies the Proxmox ownership marker,
NIC MAC, ISO label, disk serial and disk size, and then runs Disko plus
`nixos-anywhere`. Type `<profile>/<vmid>` at its destructive confirmation. If
an install is interrupted, inspect the VM and resume it explicitly with
`thornix-provision <profile> --resume`; the utility never deletes a VM, and a
post-install resume cannot run Disko again.

Profiles are data-driven. Any `hosts/<name>/proxmox.nix` file is discovered
automatically when `mac` evaluates; it declares the VMID, static address,
resources, disk serial, admin keys, and optional readiness probes. The
provisioner validates that VMIDs, addresses, and disk serials are unique and
generates the installer and `thornix-provision <name>` entry without a shell
code change. The host must also expose `nixosConfigurations.<name>` with a
Disko script targeting `/dev/sda`; the default deploy source is
`production#<name>`.
