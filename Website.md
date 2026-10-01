# guildedthorn.com

The website (ASP.NET Core + React) lives in its own repo,
[GuildedThorn.com](https://github.com/GuildedThorn/GuildedThorn.com), and
enters this flake as the `guildedthorn-com` input, which also provides the
NixOS module (`services.guildedthorn`). The `websites` VM fronts the app with
a Cloudflare Tunnel (outbound-only; nothing but SSH is exposed), plus Owncast
for the live stream and RabbitMQ for the guestbook publisher.

Deploying a new site version is a lock bump:

```sh
nix flake update guildedthorn-com
git commit flake.lock -m "chore: bump guildedthorn-com"
git push   # comin on the VM picks it up within ~a minute
```

Only `guildedthorn.service` restarts (a few seconds); other services on the
VM are untouched.
