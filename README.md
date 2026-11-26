# Security Homelab

A low-cost home lab built on a £50 used ThinkPad X230. I'm a second-year cybersecurity student, and this repo documents what I build, why I made each decision, what broke, and how I fixed it.

> **Status:** In progress. See the [progress log](#progress-log) for the latest.

## Why I'm building this

My coursework covers the theory, but I have no hands-on projects to show. This lab is where I:

- practise Linux administration, networking and Docker on real hardware
- build a small detection lab (SIEM, IDS) and test it with simulated attacks
- document everything the way I would in a SOC or security team: scope, method, evidence, lessons

**Goal:** by the end I want 3-4 documented security projects I can discuss in an internship interview.

## Hardware

| Role | Machine | Notes |
|---|---|---|
| Lab server | Lenovo ThinkPad X230 (used, £50) | i5-3320M (VT-x), 8GB RAM (16GB upgrade planned), 240GB SATA SSD, wired Ethernet |
| Control machine | Acer Nitro V15 | 16GB RAM, Windows 11; SSH client, VS Code Remote-SSH, WSL2 and heavier VMs |
| Network | Home router (192.168.x.x) | Both machines on the same LAN |

## Key decisions and why

| Decision | Why |
|---|---|
| **Debian 13 "trixie" (stable)**, not Debian 12 or 14 | 13 is the current stable release with the longest support window. 12 is oldstable, and 14 is still testing. |
| **Server install, no desktop** | Less attack surface, less RAM use, and it's closer to how real servers are run. |
| **netinst ISO, checksum verified** | Small download, always current packages, and I confirm the file isn't corrupt or tampered with before using it. |
| **Wired Ethernet for install** | Intel Centrino 6205 Wi-Fi needs non-free firmware, and wired avoids that problem entirely. |
| **Remote work over SSH** | Matches real-world admin work. The server stays headless, and I work from the Nitro. |
| **No router port forwarding** | Remote access will go through Tailscale/WireGuard instead of exposing services to the internet. |

## Setup log

### 1. Prepare the install media
- [ ] Download `debian-13.x.0-amd64-netinst.iso` from [debian.org](https://www.debian.org/download)
- [ ] Verify SHA512 checksum (`Get-FileHash <iso> -Algorithm SHA512`, compared against `SHA512SUMS`)
- [ ] Write the ISO to USB with Rufus (GPT, UEFI, DD mode)

### 2. Install Debian
- [ ] Back up anything needed from the previous Arch install (the disk is wiped)
- [ ] Install options: no desktop environment, SSH server and standard system utilities only
- [ ] Record: partitioning choice, hostname, anything that went wrong

### 3. First-boot hardening
- [ ] Fixed IP (router DHCP reservation)
- [ ] SSH key login from the Nitro, password login disabled
- [ ] `ufw` firewall: default deny incoming, allow SSH only
- [ ] Automatic security updates (`unattended-upgrades`)
- [ ] Lid-close does not suspend (`HandleLidSwitch=ignore`)
- [ ] Run Lynis and record the score **before and after** hardening: `TODO`
- [ ] Intrusion prevention (`fail2ban` or CrowdSec)

### 4. Base services
- [ ] Docker from the official Docker apt repository
- [ ] Tailscale for remote access
- [ ] Configs tracked in this repo

## Lessons learned so far

Problems I hit on the way here (previous Arch install), kept so I don't repeat them:

- **Corrupt package database during `archinstall`:** a bad mirror caused a PGP signature error. Fix: use a known-good mirror and enter the full URL with `https://` and `/$repo/os/$arch`.
- **SSH "connection failed" was not a password problem:** my VPN was blocking LAN traffic. Fix: enable "Allow LAN connections" or disconnect the VPN when working locally.
- **Wi-Fi failed on the home router but worked on a phone hotspot:** likely router settings or password. Decision: use Ethernet for the server.
- **Always unmount USB drives in Linux before removing them.**

## Planned projects

Each project gets its own folder with a README covering **goal, scope, setup, method, evidence, result, lessons**.

| # | Project | Status |
|---|---|---|
| 1 | Hardened, monitored Debian baseline (Lynis before/after) | ⬜ |
| 2 | SIEM detection lab: Wazuh + Sysmon, custom rules, MITRE ATT&CK mapping, tuning log | ⬜ |
| 3 | Attack → detect → fix → re-test (Kali vs vulnerable VM, Suricata) | ⬜ |
| 4 | Python security tool (threat-intel feed → blocklist, or phishing triage) | ⬜ |

## Safety and scope

- All attack testing happens **only against machines I own**, on an isolated host-only network.
- Vulnerable VMs are never bridged to my home LAN or exposed to the internet.
- No secrets, keys or real public IPs are committed to this repo.

## Progress log

| Date | What I did | What I learned |
|---|---|---|
| 2026-11-26 | Configured Git + SSH auth, expanded .gitignore, scaffolded project folders | How SSH keys and
    .gitignore patterns prevent credential and artifact leaks |

## Tools

Debian 13 · OpenSSH · ufw · Docker · Tailscale · Lynis · Wazuh · Sysmon · Suricata · Kali Linux · Git
