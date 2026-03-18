# Role: ntp

NTP clock synchronisation via systemd-timesyncd.

---

## What it does

1. Sets the system timezone
2. Enables NTP synchronisation via `timedatectl`
3. Ensures `systemd-timesyncd` is enabled and running

---

## Why accurate time matters for security

Accurate system time is a silent dependency of several security mechanisms:

| Mechanism | Effect of clock skew |
|---|---|
| TLS certificate validation | Certificates appear expired or not-yet-valid → connection refused |
| Log correlation | Cannot reconstruct incident timeline across multiple hosts |
| Audit timestamps (auditd) | Forensic evidence becomes unreliable |
| Kerberos / GSSAPI | Auth fails if skew exceeds 5 minutes |
| Fail2ban / rate limiting | Time-window counting becomes inaccurate |
| JWT / TOTP (2FA) | Token validation fails with large skew |

An attacker who can manipulate system time can also obscure their activity by making log entries appear at wrong times.

---

## Why systemd-timesyncd

`systemd-timesyncd` is part of systemd, which is the init system and service manager shipped by default on Ubuntu. It requires no additional packages, is maintained as part of the core OS, and receives security updates through the standard `systemd` package. It does not open any listening network port, adding zero additional attack surface. For a server that only needs to *consume* time (not serve it), this is the correct choice.

---

## NTP servers

No custom NTP configuration is deployed — Ubuntu's compiled-in defaults are used (`ntp.ubuntu.com` with `*.ubuntu.pool.ntp.org` as fallback), maintained by Canonical and sufficient for most deployments.

---

## Variables

| Variable | Where defined | Description |
|---|---|---|
| `hardening_timezone` | `inventory/group_vars/all.yml` | Timezone to set (e.g. `UTC`, `Europe/Prague`) |

---

## How to run

```bash
# Dry run
ansible-playbook playbooks/ntp.yml --check

# Apply
ansible-playbook playbooks/ntp.yml

# Verify
ansible hardened -a "timedatectl status"
ansible hardened -a "timedatectl timesync-status"
```
