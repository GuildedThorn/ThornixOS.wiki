# Forge continuous delivery

Forge runs Hydra behind ThornCloud TLS at
`https://forge.guildedthorn.arpa/`. Hydra evaluates the flake's `hydraJobs`:
each production host builds independently under `production`, while templates
and test machines build under `validation`. The promoter derives the required
production job names from `hosts/inventory.nix` and refuses promotion unless
every one succeeds. Forge builds locally today; additional Nix build machines
can be attached later without changing the promotion or comin design.

Provision VM 113 after the shared `production` branch exists:

```sh
ssh -A root@172.16.25.3
thornix-provision forge
```

Add the pfSense override `forge.guildedthorn.arpa -> 172.16.25.61`. Then verify
Forge's installed SSH key, derive its age recipient, add `&host_forge` and a
`hosts/forge/secrets.yaml` creation rule to `.sops.yaml`, and create this SOPS
file:

```yaml
cachix_auth_token: "..."
github_deploy_key: |
  -----BEGIN OPENSSH PRIVATE KEY-----
  ...
  -----END OPENSSH PRIVATE KEY-----
```

Generate a dedicated passwordless Ed25519 key on the workstation, not on
Forge, and add only its public half under **ThornixOS → Settings → Deploy
keys** with **Allow write access** enabled:

```sh
ssh-keygen -t ed25519 -N '' -C forge-production-promoter \
  -f /tmp/thornix-forge-deploy
```

Paste the complete private key block into SOPS as `github_deploy_key`; never
paste it into GitHub or plaintext Git. The key can access only this repository,
and Forge pins GitHub's published Ed25519 host key before using it. The Cachix
credential needs write access to `guildedthorn.cachix.org`. Both secrets reach
the promoter through systemd credentials rather than the Nix store. Remove the
temporary key files after confirming SOPS can decrypt the committed ciphertext.
Commit the SOPS ciphertext and let the current production deployment activate
the uploader and promoter before relying on Forge for the next promotion.

Create the first Hydra administrator:

```sh
ssh -t root@172.16.25.61 \
  'sudo -u hydra hydra-create-user thorn \
    --full-name Thorn --email-address admin@guildedthorn.com \
    --password-prompt --role admin'
```

In Hydra, create project `thornixos`, then jobset `main` with type **Flake**,
flake URI `github:GuildedThorn/ThornixOS/main`, a 60-second check interval, and
five retained evaluations. Do not add deployment credentials to Hydra itself:
the separate, sandboxed `thornix-promote-production` service only accepts an
exact-revision aggregate already present in Forge's Nix store, synchronously
confirms its closure in Cachix, and performs a fast-forward-only production
push with the repository-scoped deploy key. The revision stamp lets the
promoter identify completed Hydra results without re-evaluating the fleet.
Forge runs at most two four-core local builds, updates Hydra's retained GC
roots twice daily, and collects unreferenced build paths daily so the 200 GiB
store does not fill with transient artifacts.

After every `production.<host>` job succeeds, verify the handoff:

```sh
systemctl status thornix-promote-production.timer
journalctl -u thornix-promote-production.service -n 100 --no-pager
git ls-remote https://github.com/GuildedThorn/ThornixOS.git \
  refs/heads/main refs/heads/production
```

Once those refs match and at least one host has activated through comin, the
handoff is complete. GitHub performs lightweight flake evaluation on pushes
and pull requests; Forge exclusively owns fleet builds, Cachix publication,
and production promotion.
