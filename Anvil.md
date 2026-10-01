# Anvil internal certificate authority

Anvil runs `step-ca` at `https://anvil.guildedthorn.arpa/` and publishes the
ACME directory at
`https://anvil.guildedthorn.arpa/acme/thorncloud/directory`. The ThornCloud
root private key is deliberately offline and must never be copied to Anvil or
put in SOPS. Anvil receives only an encrypted, pathLen=0 issuing intermediate;
its ACME provisioner issues only `*.guildedthorn.arpa` hostnames, rejects
literal wildcard and IP certificates, and defaults to 24-hour certificates
with a seven-day maximum.

Onboarding is intentionally two-stage because the final SOPS recipient is
derived from the installed VM's real SSH host key:

1. Commit and push the bootstrap configuration, wait for `production`, then
   run `thornix-provision anvil` from an agent-forwarded
   root session on mac. The first closure contains no CA private material and
   leaves `step-ca` disabled.
2. From the workstation, capture the installed ed25519 host key. Compare the
   `ssh-keygen` SHA256 fingerprint with the pinned fingerprint printed by
   `thornix-provision` before accepting the age recipient:

   ```sh
   anvil_host_key=$(mktemp)
   ssh-keyscan -t ed25519 172.16.25.55 > "$anvil_host_key"
   ssh-keygen -lf "$anvil_host_key"
   ssh-to-age < "$anvil_host_key"
   ```

3. Add that age value as `&host_anvil` in `.sops.yaml`, add it to the shared
   telemetry rule, and add a `hosts/anvil/secrets.yaml` creation rule. Then
   rewrap the existing fleet writer identity:

   ```sh
   sops updatekeys hosts/shared/telemetry-secrets.yaml
   ```

4. On the machine where the offline root key is available, create the
   encrypted EC P-256 issuing key and public five-year intermediate. Replace
   only the `/path/to/offline/ThornCloud_CA.key` placeholder; an encrypted root
   key prompts for its own password interactively.

   ```sh
   umask 077
   anvil_work=$(mktemp -d)
   nix shell .#nixosConfigurations.anvil.pkgs.openssl -c \
     openssl rand -base64 48 > "$anvil_work/intermediate.pass"
   nix shell .#nixosConfigurations.anvil.pkgs.step-cli -c \
     step certificate create "ThornCloud Anvil Intermediate CA" \
       certs/anvil-intermediate.crt "$anvil_work/intermediate.key" \
       --profile intermediate-ca \
       --ca certs/ThornCloud_CA.crt \
       --ca-key /path/to/offline/ThornCloud_CA.key \
       --password-file "$anvil_work/intermediate.pass" \
       --kty EC --curve P-256 --not-after 43800h
   ```

5. Run `sops hosts/anvil/secrets.yaml` and add the encrypted private-key PEM
   and its generated password under these exact keys:

   ```yaml
   step_ca_intermediate_key: |-
     -----BEGIN ENCRYPTED PRIVATE KEY-----
     ...
     -----END ENCRYPTED PRIVATE KEY-----
   step_ca_intermediate_password: "..."
   ```

   Commit only `.sops.yaml`, the rewrapped shared telemetry file, the SOPS
   ciphertext, and the public intermediate certificate. Delete the temporary
   plaintext password and encrypted-key working copy after confirming SOPS can
   decrypt it. CI verifies the chain, expiry, and pathLen before promoting
   `production`; comin then activates `step-ca` on the bootstrap VM.

Add a pfSense DNS override for `anvil.guildedthorn.arpa` at `172.16.25.55`.
Only the trusted internal subnets can reach SSH or the CA, while node/comin
metrics remain source-limited to SOC. Confirm activation with:

```sh
curl --cacert certs/ThornCloud_CA.crt \
  https://anvil.guildedthorn.arpa/health
curl --cacert certs/ThornCloud_CA.crt \
  https://anvil.guildedthorn.arpa/acme/thorncloud/directory
```
