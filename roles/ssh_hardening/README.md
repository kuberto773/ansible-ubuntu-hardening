# Role: ssh_hardening

SSH daemon hardening: cryptographic algorithms, authentication restrictions, DH moduli purge, forwarding disabled.

Reference: [How To Secure A Linux Server — SSH](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server#ssh)

---

## What it does

1. Removes the DSA host key (1024-bit, broken)
2. Purges weak Diffie-Hellman moduli (< 3072 bits) from `/etc/ssh/moduli`
3. Comments out all directives in the base `sshd_config` (preserving only `Include` and blank lines/comments), making the drop-in the sole authority
4. Deploys the hardened drop-in at `/etc/ssh/sshd_config.d/00-hardening.conf`
5. Validates the merged config with `sshd -t`
6. Ensures sshd is enabled and running, then reloads it (reload, not restart — active sessions are not dropped)

---

## Why SSH is hardened first (after updates)

SSH is the primary — and often only — remote access path to a Linux server. It is the most scanned service on the internet: automated bots attempt connections to port 22 within minutes of a new IP becoming reachable. Every weakness in SSH configuration is directly reachable by any attacker on the internet with no prior access needed.

---

## Host keys

| Key type | Status | Reason |
|---|---|---|
| Ed25519 | Primary | Curve25519-based, transparent design, constant-time, fast |
| RSA | Secondary | Compatibility fallback; `RequiredRSASize 3072` enforces minimum client key size |
| ECDSA | Third | NIST P-curves; kept for old-client fallback, listed last so modern clients never pick it |
| DSA | Removed | Fixed at 1024 bits by spec — broken since 2013 |

---

## Diffie-Hellman moduli hardening

Ubuntu ships `/etc/ssh/moduli` with DH groups as small as 1024 bits. The Logjam attack (2015) demonstrated that nation-state actors precomputed discrete logarithms for common 1024-bit groups, enabling passive decryption of captured sessions retroactively. All groups below 3072 bits are purged.

---

## Key exchange algorithms (KexAlgorithms)

| Algorithm | Decision | Reason |
|---|---|---|
| `curve25519-sha256` | Kept | Bernstein's X25519; transparent design, constant-time |
| `ecdh-sha2-nistp*` | Kept | NIST curves; included for client compatibility |
| `diffie-hellman-group-exchange-sha256` | Kept | Safe after moduli hardening |
| `*-sha1` variants | Removed | SHA-1 collision-broken (SHAttered, 2017) |
| `group1`, `group14` | Removed | 768–2048-bit groups; Logjam-vulnerable |

---

## Ciphers

| Cipher | Decision | Reason |
|---|---|---|
| `chacha20-poly1305`, `aes*-gcm` | Kept (preferred) | AEAD: encrypt+authenticate simultaneously, immune to padding oracle attacks |
| `aes*-ctr` | Kept (fallback) | Not AEAD but avoids CBC vulnerabilities; for older clients |
| `*-cbc` | Removed | Vulnerable to BEAST, Lucky13, and padding oracle attacks |

---

## MAC algorithms

ETM (Encrypt-then-MAC) computes the MAC over the ciphertext — verification failures reveal nothing about plaintext. MtE (MAC-then-Encrypt, the old default) computes it over plaintext, enabling Lucky13-style timing attacks.

| MAC | Decision | Reason |
|---|---|---|
| `hmac-sha2-*-etm` | Kept (preferred) | Encrypt-then-MAC; provably secure |
| `hmac-sha2-*`, `umac-128` | Kept (fallback) | MAC-then-Encrypt; kept for older clients |
| `*-sha1`, `*-md5` | Removed | Broken hash functions |

---

## Authentication settings

| Setting | Value | Protection |
|---|---|---|
| `PermitRootLogin no` | no | Root has no audit trail — you cannot tell *who* used it. Named accounts + sudo provide accountability. Also prevents direct brute-force of the most privileged account. |
| `PasswordAuthentication no` | no | Eliminates credential stuffing, brute-force, and password spray attacks entirely. SSH keys cannot be brute-forced in any practical sense. |
| `PermitEmptyPasswords no` | no | Accounts with empty passwords (common on misconfigured systems) cannot log in even if password auth were somehow re-enabled. |
| `MaxAuthTries 3` | 3 | A client testing many keys gets 3 attempts per connection then is disconnected. Limits the throughput of key-guessing attacks. |
| `LoginGraceTime 30` | 30s | Unauthenticated connections hold a sshd slot open. Limiting the grace period to 30s reduces the effectiveness of connection-slot exhaustion attacks. |
| `MaxSessions 2` | 2 | Limits the number of concurrent shell/tunnel/SFTP sessions per connection. Reduces the usefulness of a compromised session. |

---

## Forwarding — why everything is disabled

These are not paranoid hardening measures — they each have a concrete, well-documented abuse pattern:

| Feature | Why dangerous |
|---|---|
| `X11Forwarding` | A compromised server can capture keystrokes and screenshots from your *local* X session via the forwarded X11 socket |
| `AllowAgentForwarding` | If the server is compromised, the attacker can use your SSH agent socket to authenticate *as you* to other servers — classic lateral movement |
| `AllowTcpForwarding` | Turns your SSH server into a TCP proxy / SOCKS tunnel — bypasses firewalls, network monitoring, and egress controls |
| `AllowStreamLocalForwarding` | Unix domain socket forwarding — can be used to forward the Docker socket (`/var/run/docker.sock`), giving an attacker root-equivalent container control |
| `GatewayPorts` | Allows remote hosts to connect to locally forwarded ports — exposes internal services to the internet |
| `PermitTunnel` | Creates a full L3 VPN tunnel through SSH — complete network-level bypass of all perimeter controls |

If any of these are genuinely needed, enable them for a specific user via a `Match User` block rather than globally.

---

## Other settings

| Setting | Reason |
|---|---|
| `Compression no` | Compressing before encrypting leaks plaintext length — same class as CRIME/BREACH against HTTPS |
| `UseDNS no` | Disabled — reverse DNS lookup on every connection adds latency and can cause 30s login hangs if PTR records are missing. Zero security value since `IgnoreRhosts yes` is already set. |
| `RequiredRSASize 3072` | Rejects client RSA keys < 3072 bits (OpenSSH 9.1+, Ubuntu 24.04; ignored on older versions) |
| `LogLevel VERBOSE` | Logs accepted key fingerprint — the only way to determine which key authenticated a given session |
| `Subsystem sftp internal-sftp` | In-process SFTP with `-f AUTHPRIV -l INFO` — logs every file operation to syslog for a full audit trail |

---

## Drop-in config approach

The hardening config is deployed to `/etc/ssh/sshd_config.d/00-hardening.conf` rather than editing `/etc/ssh/sshd_config` directly.

**Why:**
- All effective settings live in one place; the base `sshd_config` is silenced so it can never conflict
- Config is validated with `sshd -t` after deployment — a syntax error aborts the play before sshd is reloaded

---

## Prerequisites

The `ssh_allowed_group` group and user membership must be configured on each target host **before** running this role. If the group does not exist or the connecting user is not a member, `AllowGroups` will lock everyone out of the host.

---

## Variables

| Variable | Default | Description |
|---|---|---|
| `ssh_port` | `22` | Port sshd listens on |
| `ssh_allowed_group` | `""` | Single group permitted to SSH in (empty = no AllowGroups restriction) |
| `ssh_password_auth` | `false` | Allow password authentication (false = disabled, keys only) |
| `ssh_max_auth_tries` | `3` | Max authentication attempts per connection |
| `ssh_max_sessions` | `2` | Max concurrent sessions per connection |
| `ssh_client_alive_interval` | `15` | Keepalive interval in seconds |
| `ssh_client_alive_count_max` | `3` | Missed keepalives before disconnect |
| `ssh_login_grace_time` | `30` | Seconds to wait for authentication before closing |

---

## How to run

```bash
# IMPORTANT: Open a second SSH session to your target BEFORE proceeding.
# If sshd fails to reload, you need a way back in.

# Dry run
ansible-playbook playbooks/ssh.yml --check

# Apply
ansible-playbook playbooks/ssh.yml

# Verify from your local machine
ssh -v user@host
# Should show: Ed25519 or RSA host key, no password prompt

# Check active sshd config on target
ansible hardened -a "sshd -T"

# Verify moduli were purged
ansible hardened -a "awk '{print $5}' /etc/ssh/moduli | sort -un | head -5"
# All values should be >= 3071
```
