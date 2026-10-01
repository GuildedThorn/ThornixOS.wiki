# Vault passwords

Vault runs Vaultwarden behind nginx and a rotating ThornCloud certificate at
`https://vault.guildedthorn.arpa/`. The application listens only on loopback;
the host and routed firewall expose HTTPS only to trusted internal networks.
Vaultwarden authentication stays independent from Authentik so an identity
outage cannot lock away its own recovery credentials.

After promotion, provision VM 117 from Mac:

```sh
ssh -A root@172.16.25.3
thornix-provision vault
```

Retrieve the generated installation-specific admin token with
`ssh root@172.16.25.65 vault-admin-token`, open
`https://vault.guildedthorn.arpa/admin`, and invite the first account. Use a
unique master password and enroll two WebAuthn devices before storing recovery
credentials. Public signup remains disabled, and the admin route accepts only
fixed administrator endpoints.

Vault's installed SSH host key is already enrolled as `&host_vault` in
`.sops.yaml`. Complete off-host backup enrollment by creating
`hosts/vault/backup-secrets.yaml` with the three standard `thorn_backup_*`
values. Presence of that file enables nightly quiesced SQLite backups and
weekly integrity-tested restores. The `vault-state` recovery contract already
exists in `hosts/backup-catalog.nix`, so SOC freshness alerts remain active
until the encrypted credentials enable those jobs.
