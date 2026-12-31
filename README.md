# Debian 13 server installer, CIS Level 1, Linux 7.3

Builds a bootable ISO from the official Debian 13.8 (trixie) netinst image. The installer sets
up Debian to the CIS Debian Linux 13 Benchmark v1.1.0, Level 1 - Server, with the Linux 7.3
kernel from trixie-backports. The disc holds every package it needs, so installation works
without a network.

## Get the ISO

Download the ISO and its `.sha256` file from the
[latest release](https://github.com/richardjenniss/Debian_Server_Trixie_Kernel7.3_CIS_L1/releases/latest),
or build it yourself with the steps under "Build". Check the download before you use it. The
result must match the `.sha256` file.

Windows (Command Prompt):

    certutil -hashfile debian-13.8.0-amd64-cis-l1-server-backports-kernel.iso SHA256

Linux:

    sha256sum -c debian-13.8.0-amd64-cis-l1-server-backports-kernel.iso.sha256

The ISO is for amd64 and about 800 MB, so it needs a DVD or USB stick; it does not fit on a
700 MB CD.

## Install

1. Write the ISO to a DVD or USB stick, or attach it to a virtual machine (20 GB
   disk or larger, amd64, BIOS or UEFI).
2. Choose "Install Debian with CIS Level 1 Server hardening".
3. Answer the questions: hostname, admin user and password, boot loader password,
   and the confirmation before the disk is erased.

Use an admin password of at least 14 characters with three character types. The
installer itself does not enforce this, but the installed system does at the next
password change. The name "admin" is reserved by Debian.

## After installation

- Log in as the admin user and use `sudo`. The root account is locked.
- SSH is open and limited to the group `sshusers`. The admin user is a member. Add others
  with `sudo usermod -aG sshusers NAME`.
- `su` is blocked for everyone until you add users to the group `sugroup`.
- The boot loader user is `root`, with the password you chose. It is only needed to edit
  boot entries. Because root is locked, single-user and emergency mode cannot be used; boot
  the disc in rescue mode instead.
- The first boot builds the AIDE file integrity database in the background.
- To apply the settings again later, for example after a big upgrade: `sudo cis-harden`.
- If the server had no internet access during installation, run
  `sudo apt update && sudo apt full-upgrade` once it does.

## Backports kernel

The kernel does not come from the stable release of Debian 13:

- It installs `linux-image-amd64` and `linux-headers-amd64` from trixie-backports, version
  7.3.8 when this was written. A build takes the newest version available there at that time.
  Debian's own 6.12 kernel is not installed. The headers bring Debian's C compiler packages
  with them.
- It adds `/etc/apt/sources.list.d/debian-backports.sources`, with `https` because Level 1
  requires it (1.2.1.11). `apt upgrade` then keeps the
  kernel current from backports. Other packages stay on stable unless you ask for a newer one
  with `sudo apt install -t trixie-backports NAME`.
- The installer itself still runs on 6.12, so very new hardware that needs Linux 7 may not be
  seen during installation.

Backports are maintained separately from Debian's stable security updates, so kernel fixes may
arrive on a different schedule. Update regularly, and see https://backports.debian.org for the
support terms.

## If lvm2-monitor.service shows as failed

Debian starts this service and the `/run/lock` mount at the same moment, so now and then it
fails at start-up. It only watches LVM mirrors and snapshots, which this layout does not use,
so it does no harm. To stop it from happening:

    sudo mkdir -p /etc/systemd/system/lvm2-monitor.service.d
    printf '[Unit]\nAfter=run-lock.mount\n' | sudo tee /etc/systemd/system/lvm2-monitor.service.d/lock.conf

## Build

On Debian or Ubuntu (amd64), no root needed for the build itself:

    sudo apt install xorriso curl gpg gpgv apt-utils jigdo-file \
        debian-archive-keyring debian-keyring
    ./build.sh                       # Linux 7.3 from trixie-backports
    KERNEL=stable ./build.sh         # Debian 13's own Linux 6.12

The result is in `out/`, with its SHA-256 checksum. The script checks Debian's
signature on the original image.

| File | Purpose |
| --- | --- |
| `config.env` | Debian version, level, kernel, file name, extra packages |
| `packages.txt`, `packages-level2.txt`, `packages-backports.txt` | Packages the hardening needs |
| `files/preseed.cfg` | Installer answers and disk layout |
| `files/debian-backports.sources` | The backports package source |
| `files/cis/harden.sh` | The CIS settings, with control numbers |

The scripts are shared with a Level 2 version of this installer, which is why they contain
Level 2 settings. These are not used unless you build with `CIS_LEVEL=2`.

Language is US English, US keyboard, and the clock is UTC. Change these in
`files/preseed.cfg` and in the `ARGS` line of `build.sh`.

## What still needs your decision

These controls cannot be settled by an installer, or are deliberate exceptions.

| Control | Status |
| --- | --- |
| 1.1.1.11, 3.2.7 Unused file system and network modules | Manual. Only the modules the benchmark names are blocked. Review the rest for your site. |
| 1.2.2.1 Updates | Installed during setup only if the server can reach deb.debian.org. |
| 2.1.23 Listening services | Manual. A new install listens on SSH only; chrony is local, plus the DHCP client. |
| 2.3.3.1 Time servers | Uses Debian's public pool. Put your own in `/etc/chrony/sources.d/` if policy says so. |
| 3.1.1 IPv6 | Left enabled, with router advertisements refused as required. IPv6 addresses therefore need DHCPv6 or manual set-up. |
| 6.1.1.1.4, 6.1.1.1.5, 6.1.2.4, 6.1.2.7 Log access, rules and rotation | Debian defaults plus size limits. Compare with your site policy. |
| 6.1.2.5 Remote log host | Not configured. Needs the address of your log server. |
| 7.1.5 - 7.1.8 Shadow files | Owned by `root:shadow`, mode 0640. The audit tool wants `root:root`, which would break Debian's password checking for normal users. |
| 7.1.13 SUID and SGID files | Manual review. |

Side effects worth knowing: USB storage is disabled on the installed system (1.1.1.10),
idle shells close after 15 minutes (5.4.3.2), passwords expire after 365 days (5.4.1.1),
SSH forwarding is off (5.1.9), and five wrong passwords lock an account for 15 minutes
(5.3.3.1).

"CIS Level 1" here means the settings were written to match the benchmark and checked with
third-party audit tools. It is not a certification by CIS. For formal evidence, run CIS-CAT
or your own scanner on an installed server.
