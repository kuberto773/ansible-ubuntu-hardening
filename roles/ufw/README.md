# Role: ufw

UFW firewall configuration: default-deny inbound, allow configured ports from any source.

---

## What it does

1. Installs the `ufw` package if not present
2. Resets UFW to defaults, removing any pre-existing rules
3. Sets default policies: deny incoming, allow outgoing, deny routed
4. Opens each port defined in `ufw_rules` (allowed from any source)
5. Enables UFW so rules survive reboot

---

## Why this matters

A default-deny firewall ensures that only explicitly declared services are reachable. Without it, any process that binds to a port — a misconfigured daemon, a leftover development server, a compromised dependency — is immediately reachable from the network.

The reset-before-apply step solves the stale rule problem: rules accumulated from previous runs, manual changes, or earlier playbook versions are wiped before the declared set is applied. The firewall state always matches the playbook, with no hidden residue.

---

## Variables

| Variable | Default | Description |
|---|---|---|
| `ufw_rules` | see below | List of ports to allow; each entry is opened from any source |

---

## ufw_rules structure

| Key | Required | Description |
|---|---|---|
| `port` | yes | Port number or range (e.g. `"8000:8080"`) |
| `proto` | yes | `tcp` or `udp` |
| `comment` | yes | Label visible in `ufw status` |

Default rules:

| Port | Protocol | Service |
|---|---|---|
| 22 | tcp | SSH |
| 80 | tcp | HTTP |
| 443 | tcp | HTTPS |
| 6443 | tcp | k3s API |
| 2379 | tcp | etcd |
| 2380 | tcp | etcd |
| 10250 | tcp | kubelet |
| 10256 | tcp | kube-proxy |
| 10257 | tcp | kube-controller-manager |
| 10259 | tcp | kube-scheduler |
| 10260 | tcp | k3s metrics |
| 9100 | tcp | node_exporter |
| 5432 | tcp | PostgreSQL |
| 3306 | tcp | MySQL |
| 5672 | tcp | RabbitMQ AMQP |
| 15672 | tcp | RabbitMQ Management UI |
| 30901 | tcp | MinIO Console |
| 631 | tcp | CUPS |
| 7946 | tcp+udp | MetalLB speaker |
| 7472 | tcp | MetalLB BGP |
| 8472 | udp | Flannel VXLAN |

---

## How to run

```bash
# Dry run
ansible-playbook playbooks/ufw.yml --check

# Apply
ansible-playbook playbooks/ufw.yml

# Verify on target
ansible hardened -b -a "ufw status verbose"
# Should show: Status: active, default incoming deny, each declared port listed
```
