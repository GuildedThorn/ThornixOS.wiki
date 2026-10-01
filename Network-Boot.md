# Pixie network boot

Pixie serves only TFTP bootstrap firmware on UDP 69 and immutable HTTP boot
assets on TCP 80. It never runs DHCP or DNS: pfSense remains authoritative.
The embedded BIOS (`undionly.kpxe`) and x86_64 UEFI (`ipxe.efi`, with
`snp.efi` as a firmware-compatibility alternative) loaders chain to
`http://172.16.25.53/boot.ipxe`. The menu defaults back to the local disk after
ten seconds and provides:

- a local, reproducible ThornixOS rescue/NixOS installer built from this
  flake's locked nixpkgs, with key-only root SSH access;
- the upstream netboot.xyz menu for additional installers and diagnostics;
- an iPXE shell and firmware reboot/local-boot actions.

Add a pfSense DNS override for `pixie.guildedthorn.arpa` at `172.16.25.53`.
On each pfSense DHCP interface where PXE should work, set the next-server/TFTP
server to `172.16.25.53` and choose the boot filename by client architecture:
`undionly.kpxe` for legacy BIOS or `ipxe.efi` for x86_64 UEFI. Do not enable a
second DHCP server. TFTP and HTTP are firewall-limited to `192.168.1.0/24` and
`172.16.25.0/24`; they are bootstrap protocols, not authenticated transport,
so enable network boot only for trusted clients. These locally-built iPXE
executables are not Secure Boot signed; disable Secure Boot on a client before
using them. The local ThornixOS target is flake-locked, while choosing
netboot.xyz intentionally trusts that upstream service and requires Internet
access.
