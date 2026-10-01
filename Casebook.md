# Casebook incident response

Casebook runs TheHive at `https://casebook.guildedthorn.arpa/`. Cassandra,
Elasticsearch, attachments, and the application listener stay inside its
private Docker network or on loopback; nginx is the only network-facing
application edge. The upstream default administrator password is replaced
with a generated credential before nginx is allowed to serve the UI:

```sh
ssh -A root@172.16.25.3
thornix-provision casebook
ssh root@172.16.25.59 casebook-admin-password
```

Change that bootstrap password after logging in as `admin@thehive.local`.
TheHive starts with its upstream Platinum trial and becomes read-only when the
trial expires unless a free or paid license is activated in the UI. Add the
pfSense override `casebook.guildedthorn.arpa -> 172.16.25.59` before
provisioning so Anvil ACME renewal and browser access use the same name.
