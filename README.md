# Ubuntu Linux Hardening — Ansible

Incremental security hardening for Ubuntu 22.04/24.04 servers, implemented as composable Ansible roles. Each step is an independent playbook so you can apply, test, and review them one at a time.

Primary reference: [How To Secure A Linux Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server)

---

## Project structure

```
.
├── ansible.cfg                  # Ansible project config (inventory, SSH, become)
├── inventory/
│   ├── hosts.ini                # Target hosts — add your servers here
│   ├── group_vars/
│   │   ├── all.yml              # Global variables (SSH port, timezone, NTP)
│   │   └── hardened.yml        # Per-group overrides
│   └── host_vars/               # Per-host overrides (e.g. staggered timer schedules)
├── playbooks/
│   ├── hardening.yml            # Master playbook — runs all implemented steps
│   ├── updates.yml              # patching + unattended upgrades
│   ├── ntp.yml                  # NTP clock synchronisation
│   ├── ssh.yml                  # SSH daemon hardening
│   └── ufw.yml                  # UFW firewall
└── roles/
    ├── updates/                 # see roles/updates/README.md
    ├── ntp/                     # see roles/ntp/README.md
    ├── ssh_hardening/           # see roles/ssh_hardening/README.md
    └── ufw/                     # see roles/ufw/README.md
```

---

## Implemented roles

| Playbook | Role | Description |
|---|---|---|
| `updates.yml` | `updates` | Full patching, unattended security upgrades |
| `ntp.yml` | `ntp` | Clock synchronisation via systemd-timesyncd |
| `ssh.yml` | `ssh_hardening` | SSH crypto hardening, auth restrictions, moduli purge, forwarding disabled |
| `ufw.yml` | `ufw` | Default-deny inbound, k3s/etcd/MetalLB/Flannel ports allowed |

---

## Prerequisites

- Ansible 2.12+
- Python 3 on target hosts
- SSH key already deployed to target hosts (password auth is disabled by the SSH role)
- `community.general` collection: `ansible-galaxy collection install community.general`

---

## Quick start

```bash
# 1. Copy example configs and fill in your values
cp ansible.cfg.example ansible.cfg
cp inventory/hosts.ini.example inventory/hosts.ini
vim ansible.cfg          # set remote_user and private_key_file
vim inventory/hosts.ini  # add your server IPs

# 2. Override defaults if needed (e.g. SSH port, timezone)
vim inventory/group_vars/all.yml

# 3. Test connectivity
ansible hardened -m ping

# 4. Always dry-run first
ansible-playbook playbooks/updates.yml --check

# 5. Apply step by step
ansible-playbook playbooks/updates.yml
ansible-playbook playbooks/ntp.yml
ansible-playbook playbooks/ssh.yml     # keep a second SSH session open!
ansible-playbook playbooks/ufw.yml

# 6. Or run everything at once (after individual steps are verified)
ansible-playbook playbooks/hardening.yml
```

---

## Safety rules

1. **SSH playbook**: always keep a second active SSH session open before running `ssh.yml`. If sshd fails to reload you still have a way in.
2. **Dry-run first**: every playbook supports `--check` mode — use it.
3. **Step by step**: run `hardening.yml` only after every individual playbook has been verified on your target.
4. **Keys before passwords**: do not run `ssh.yml` until your public key is in `~/.ssh/authorized_keys` on the target. The role will abort if no key is detected, but verify manually first.
