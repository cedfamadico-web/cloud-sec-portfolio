# Lab 1: Harden and Observe a Linux Web Server

## Goal
Build, serve, secure, attack, and observe a Linux web server using only local VMs. No cloud cost.

## Environment
- Host OS / hypervisor:
- VMs: `web` (Ubuntu ___), `client` (Ubuntu ___)
- Network mode:

## 1. Network design
Diagram and CIDR plan (e.g. 10.10.0.0/16 -> web 10.10.1.0/24, db 10.10.2.0/24). Show the subnet math and the python `ipaddress` verification.

## 2. Build
- nginx installed, listening on 80 (`ss -tulpn` output)
- `curl -v`, `dig`, and a short `tcpdump` capture from `client`

## 3. TLS
- Self-signed cert creation commands
- 80 -> 443 redirect
- `openssl s_client` output
- Why the browser warns, and what a CA changes

## 4. Hardening
- SSH: key auth only, root login off (sshd_config diff)
- ufw: default deny, allow 22 from client only, allow 80/443
- How is ufw stateful here? Why do replies work without a rule?
- Planted weaknesses (777 file, SUID oddity) found with `find`, then fixed

## 5. Attack and detect
- Failed-login generation
- Pipeline output: top offending IPs from auth.log
- Script `top_offenders.sh` (committed)
- top/free -m under load

## 6. Crypto proof
- Symmetric encryption of a file; RSA-wrapped key
- 4-5 sentences: how this combination is what TLS and KMS envelope encryption do

## What I learned / what I'd change
