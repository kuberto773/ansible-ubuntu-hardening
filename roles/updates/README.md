# Role: updates

System patching and unattended security upgrades.

---

## What it does

1. Installs and configures `unattended-upgrades` for automatic daily security patches
2. Configures `apt-daily.timer` to refresh the package index at `updates_index_time`
3. Configures `apt-daily-upgrade.timer` to install upgrades at `updates_upgrade_time`

---

## Why this is the first step

Every subsequent hardening measure assumes the OS and its libraries are fully patched. A system with outdated packages has known, public CVEs — attackers scan for and exploit these within hours of disclosure. There is no point hardening SSH configuration if the `openssh-server` package itself has a known remote code execution vulnerability.

---

## Unattended upgrades

### What gets upgraded automatically

Only packages from the `*-security` origin are applied automatically:

```
"${distro_id}:${distro_codename}-security"
```

These origins contain exclusively **backported CVE fixes** — Ubuntu's security team takes the upstream patch, backports it to the exact version already on the system, and publishes it. No version bumps, no new features, no API changes. The package name and version string stay the same; only the binary changes.

### Real-world examples of what flows through automatically

| Package | Example CVE | Impact if unpatched |
|---|---|---|
| `linux-image-*` | CVE-2022-0847 (Dirty Pipe) | Any local user can overwrite read-only files → root |
| `openssh-server` | CVE-2023-38408 (ssh-agent RCE) | Remote code execution via forwarded agent |
| `sudo` | CVE-2021-3156 (Baron Samedit) | Any local user → root via heap overflow |
| `openssl` / `libssl3` | CVE-2022-0778 (infinite loop) | Remote DoS against any TLS service |
| `glibc` | CVE-2023-4911 (Looney Tunables) | Local privilege escalation via `GLIBC_TUNABLES` |
| `curl` / `libcurl4` | CVE-2023-38545 (SOCKS5 overflow) | RCE in applications using libcurl |
| `systemd` | CVE-2021-33910 (OOM via mount) | Local DoS, system crash |

### Downtime risk

**Very low.** Security patches:
- Touch minimal code — one bug fix, not a feature release
- Keep the same package version string (backport model)
- Do not change APIs, config file formats, or service behaviour

The only case that may require downtime is a **kernel update**, because the new kernel is only active after a reboot. This is controlled by:

```yaml
updates_automatic_reboot: false   # default — you control the reboot window
updates_automatic_reboot_time: "02:00"
```

### Key configuration decisions

| Setting | Value | Reason |
|---|---|---|
| `MinimalSteps "true"` | true | If one package fails, others still upgrade — limits blast radius of a bad patch |
| `AutoFixInterruptedDpkg "true"` | true | Survives power loss or OOM kill during upgrade |
| `Remove-Unused-Kernel-Packages "true"` | true | Old kernels accumulate in `/boot` and can fill the partition |
| `InstallOnShutdown "false"` | false | Shutdown-time upgrades extend downtime unpredictably |
| `SyslogEnable "true"` | true | All upgrade activity logged to syslog for audit trail |

---

## Variables

| Variable | Default | Description |
|---|---|---|
| `updates_index_time` | `"*-*-* 20:36"` | When to refresh the package index (`apt-daily.timer`) |
| `updates_upgrade_time` | `"*-*-* 20:40"` | When to install security upgrades (`apt-daily-upgrade.timer`) |
| `updates_automatic_reboot` | `false` | Reboot automatically after kernel updates |
| `updates_automatic_reboot_time` | `"02:00"` | Time of day for automatic reboots (24h format) |
| `updates_reboot_with_users` | `false` | Allow reboot even when users are logged in |
| `updates_mail_on_error` | `""` | Email address for upgrade error notifications (empty = disabled) |
| `updates_remove_unused_dependencies` | `true` | Auto-remove unused packages after upgrades |

---

## Rolling upgrade strategy

Applying upgrades to all servers simultaneously risks a bad patch taking down the entire fleet at once. `playbooks/updates.yml` has `serial: 1` and `max_fail_percentage: 0` available but commented out by default — uncomment them to process one host at a time and halt immediately on failure so no further hosts are touched.

Upgrade windows can be staggered using `host_vars` so each server runs its timers at a different time. Set these in `inventory/host_vars/<ip_or_hostname>/updates.yml`:

```yaml
updates_index_time: "Mon *-*-* 01:00"
updates_upgrade_time: "Mon *-*-* 02:00"
```

The directory name under `host_vars/` must match the hostname or IP exactly as it appears in `inventory/hosts.ini`.

---

## How to run

```bash
# Dry run
ansible-playbook playbooks/updates.yml --check

# Apply
ansible-playbook playbooks/updates.yml
```
