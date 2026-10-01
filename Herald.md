# Herald notifications

Herald runs the flake-pinned ntfy server behind nginx and a rotating
ThornCloud certificate at `https://herald.guildedthorn.arpa/`. It is private
by default: self-registration is disabled and unauthenticated callers cannot
read or publish any topic. A generated installation-specific administrator
credential is stored only in Herald's mode-0700 state directory.

After promotion, provision it and add the pfSense override
`herald.guildedthorn.arpa -> 172.16.25.63`:

```sh
ssh -A root@172.16.25.3
thornix-provision herald
ssh root@172.16.25.63 herald-initial-password
```

Log in as `thorn`, change the generated password, reserve the notification
topics, and issue a separate token for each publishing integration. HTTPS is
the preferred publishing path. Legacy applications can instead send local
SMTP to `172.16.25.63:25` with a recipient of the form
`ntfy-TOPIC+TOKEN@herald.guildedthorn.arpa`; the SMTP listener is firewall
limited to OPT1 and never serves as a mailbox or outbound relay.

Herald has a dormant Courier relay file in private runtime state. After a
dedicated Courier SMTP account and STARTTLS submission listener on port 587
exist, connect outgoing ntfy e-mail notifications without committing the
credential:

```sh
ssh -t root@172.16.25.63 herald-configure-courier-relay
```
