# Lure deception sensor

Lure runs OpenCanary at `172.16.25.58`. It has no administration UI and does
not impersonate any real ThornCloud hostname: the decoys identify themselves
as `nas01` and use a locally generated self-signed HTTPS certificate. Real
key-only SSH remains on TCP 22 and is admitted only from mac, nixos, and
Scout's VPN address. Instrumented FTP, Telnet, HTTP(S), proxy, SQL, alternate
SSH, Redis, RDP, VNC, MongoDB, Git, NTP, TFTP, and SIP ports are reachable
only from the trusted internal subnets. Nothing is exposed from WAN.

Provision it after `production` lands:

```sh
ssh -A root@172.16.25.3
thornix-provision lure
```

Do not health-probe Lure's decoy ports: a probe is intentionally
indistinguishable from an interaction. Once telemetry is enrolled, OpenCanary
emits structured JSON through Docker's journald driver and a critical Grafana
alert groups events by source and destination port. Inspect the service with
`lure-compose ps` or `journalctl -u docker.service` over the restricted SSH
recovery path.
