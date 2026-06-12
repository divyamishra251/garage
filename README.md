# Ansible Role: garage

Production-grade Ansible role for deploying [Garage](https://garagehq.deuxfleurs.fr/) — a lightweight, self-hosted, S3-compatible distributed object storage system.

The role is **fully variablized** for reuse across environments and workload sizes, **single-node by default** with a one-flag toggle to **multi-node HA**, fronted by an external **Envoy Gateway** (TLS termination, rate limiting, retries, circuit breaking — handled outside this role), with **metrics-only observability** for handoff to an Observability/Olly team.

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Role Structure](#role-structure)
- [Architecture Overview](#architecture-overview)
- [Variables](#variables)
  - [Mandatory Variables](#mandatory-variables)
  - [Workload Classification & Sizing](#workload-classification--sizing)
  - [Networking & Connectivity](#networking--connectivity)
  - [TLS](#tls)
  - [Firewall & Access Control](#firewall--access-control)
  - [Secrets Management](#secrets-management)
  - [Buckets & Access Keys](#buckets--access-keys)
  - [Scaling & HA](#scaling--ha)
  - [Backup](#backup)
  - [Observability](#observability)
- [Single-Node Usage](#single-node-usage)
- [Switching to HA / Multi-Node](#switching-to-ha--multi-node)
- [Envoy Gateway Handoff](#envoy-gateway-handoff)
- [Tags](#tags)
- [SSO Note](#sso-note)
- [Testing](#testing)
- [Caveats & Things to Verify](#caveats--things-to-verify)
- [License](#license)

---

## Features

- Idempotent installation of the Garage binary (with optional checksum verification)
- Fully templated `garage.toml` and systemd unit with hardening (`NoNewPrivileges`, `ProtectSystem`, etc.)
- Single-node by default, **HA-ready via flags** — no structural rewrite needed to scale to 3+ nodes
- Cluster layout, bucket creation, quotas, and access-key provisioning automated via `garage` CLI
- Secrets sourced from **HashiCorp Vault** (pluggable backend)
- Firewall rules scoped to Envoy Gateway IPs and cluster peer IPs only
- Metrics endpoint (`/metrics`) exposed for the Observability team — no bundled dashboards/log shipping
- Auto-generated **Envoy Gateway reference config** (clusters, routes, rate limiting, retries, circuit breaking) for handoff
- No hardcoded inventory group names or `localhost` delegation for cluster operations — portable across inventories

---

## Requirements

- Ansible >= 2.15
- Target OS: Ubuntu 20.04/22.04/24.04 or RHEL/Rocky/Alma 8/9
- Collections:
  ```bash
  ansible-galaxy collection install community.general community.hashi_vault ansible.posix
  ```
- A reachable HashiCorp Vault instance (or adjust `garage_secret_backend`)
- Company-provided DNS domain (see [Mandatory Variables](#mandatory-variables))
- An Envoy Gateway server (separate, not managed by this role)

---

## Role Structure

```
roles/garage/
├── defaults/main.yml
├── tasks/
│   ├── main.yml
│   ├── prereq.yml
│   ├── secrets.yml
│   ├── install.yml
│   ├── config.yml
│   ├── cluster.yml
│   ├── security.yml
│   ├── firewall.yml
│   ├── ha.yml
│   ├── backup.yml
│   ├── observability.yml
│   └── envoy_snippet.yml
├── templates/
│   ├── garage.toml.j2
│   ├── garage.service.j2
│   └── envoy-cluster-snippet.yaml.j2
├── handlers/main.yml
└── meta/main.yml
```

---

## Architecture Overview

```
                ┌─────────────────────┐
   Clients ───► │   Envoy Gateway      │  (external, separate server)
                │  - TLS termination   │
                │  - Rate limiting     │
                │  - Retries / CB      │
                │  - SSO/OIDC (admin)  │
                └─────────┬───────────┘
                          │ plaintext HTTP (private network)
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │  garage-1  │  │  garage-2  │  │  garage-3  │   (HA mode: 3+ nodes)
   │ S3:3900    │  │ S3:3900    │  │ S3:3900    │
   │ RPC:3901   │◄─┼──RPC:3901──┼─►│ RPC:3901   │
   │ Admin:3903 │  │ Admin:3903 │  │ Admin:3903 │
   └────────────┘  └────────────┘  └────────────┘
        ▲ /metrics scraped via Envoy by Olly team's Prometheus
```

Single-node mode is identical minus the RPC mesh — one node, `replication_factor = 1`.

---

## Variables

### Mandatory Variables

These have **no defaults** and must be set per environment:

| Variable | Description |
|---|---|
| `garage_domain` | Company-provided domain, e.g. `garage.company.com`. Used for `root_domain`, S3 virtual-hosted bucket addressing (`*.s3.<domain>`), and the Envoy reference config. |
| `garage_envoy_gateway_ips` | List of IP(s) of the Envoy Gateway server(s). Used to scope firewall rules for S3/admin/metrics ports. |

### Workload Classification & Sizing

| Variable | Default | Description |
|---|---|---|
| `garage_workload_type` | `stateful` | Informational/documentation tag |
| `garage_access_tier` | `private` | `public` \| `private` \| `protected` |
| `garage_io_pattern` | `mixed` | `read-heavy` \| `write-heavy` \| `iops` \| `mixed` |
| `garage_tshirt_size` | `M` | `S` \| `M` \| `L` \| `XL` — maps to `garage_tshirt_profiles` (cpu/ram/iops/disk/users) |
| `garage_tshirt_profiles` | (see defaults) | Resource profile table per size — used for docs and as default capacity source |

### Networking & Connectivity

| Variable | Default | Description |
|---|---|---|
| `garage_rpc_bind_addr` | `[::]:3901` | Inter-node RPC bind address |
| `garage_rpc_public_addr` | `{{ ansible_default_ipv4.address }}:3901` | Advertised RPC address |
| `garage_s3_api_bind_addr` | `[::]:3900` | S3 API bind address |
| `garage_s3_api_region` | `garage` | S3 region name clients must use |
| `garage_s3_root_domain` | `.s3.{{ garage_domain }}` | Root domain for virtual-hosted-style buckets |
| `garage_admin_api_bind_addr` | `0.0.0.0:3903` | Admin/metrics API bind address (firewalled to Envoy only) |
| `garage_web_enabled` | `false` | Enable static website serving from buckets |
| `garage_dns_wildcard_required` | `true` | Reminder: `*.s3.<domain>` DNS record needed |

### TLS

TLS is **terminated at Envoy Gateway**, not on the Garage host.

| Variable | Default | Description |
|---|---|---|
| `garage_tls_enabled` | `false` | Garage serves plaintext HTTP internally |
| `garage_tls_terminated_at` | `envoy` | Informational only |

### Firewall & Access Control

| Variable | Default | Description |
|---|---|---|
| `garage_firewall_enabled` | `true` | Enable UFW management |
| `garage_firewall_default_policy` | `deny` | Default-deny inbound |
| `garage_firewall_allowed_rules` | (see defaults) | Port/proto/source list — S3 (3900) and Admin (3903) restricted to `garage_envoy_gateway_ips`; RPC (3901) restricted to `garage_cluster_peer_ips` |

### Secrets Management

| Variable | Default | Description |
|---|---|---|
| `garage_secret_backend` | `hashicorp_vault` | `hashicorp_vault` \| `ansible_vault` \| `aws_secrets_manager` |
| `garage_vault_addr` | `https://vault.example.com:8200` | Vault address |
| `garage_vault_path` | `secret/data/garage` | KV path containing `rpc_secret`, `admin_api_token`, `metrics_token` |
| `garage_vault_auth_method` | `approle` | Vault auth method |
| `garage_secret_rotation_enabled` | `true` | Emits a reminder during runs |
| `garage_secret_rotation_frequency_days` | `90` | Rotation SLA reference |

Expected Vault KV2 keys at `garage_vault_path`:
```
rpc_secret
admin_api_token
metrics_token
```

### Buckets & Access Keys

```yaml
garage_buckets:
  - name: "app-data"
    quota_max_size: "100GB"
    quota_max_objects: 1000000
  - name: "backups"
    quota_max_size: "500GB"
    quota_max_objects: 500000

garage_access_keys:
  - name: "app-rw-key"
    buckets: ["app-data"]
    permissions: ["read", "write", "owner"]
  - name: "backup-ro-key"
    buckets: ["backups"]
    permissions: ["read"]
```

Each key is created via `garage key create` and granted minimal permissions via `garage bucket allow` — idempotent, safe to re-run.

### Scaling & HA

| Variable | Default | Description |
|---|---|---|
| `garage_ha_enabled` | `false` | Set `true` to switch to multi-node HA |
| `garage_replication_factor` | `1` | Must be `1` for single-node, `>=3` for HA |
| `garage_ha_min_quorum` | `2` | Must be `<= garage_replication_factor` |
| `garage_node_zone` | `dc1` | Per-host zone — override in inventory for HA |
| `garage_node_capacity` | `{{ garage_tshirt_profiles[size].disk }}` | Per-host capacity — override in inventory for HA |
| `garage_cluster_peer_ips` | `[]` | RPC firewall allow-list — populate for HA |

> **Topology is derived from the Ansible play's host list (`ansible_play_hosts_all`)** — there is no separate "cluster nodes" variable to keep in sync. Single-node = play targets 1 host; HA = play targets ≥3 hosts.

### Backup

| Variable | Default | Description |
|---|---|---|
| `garage_backup_enabled` | `true` | Enable metadata snapshot cron |
| `garage_backup_schedule_cron` | `0 2 * * *` | Cron schedule (min hour fields used) |
| `garage_backup_retention_days` | `30` | Local cleanup retention |
| `garage_backup_dest` | `/var/backups/garage-meta` | Local path for single-node; point to shared/remote mount for HA |

> Single-node has **no data redundancy** (`replication_factor: 1`) — backups are the only recovery mechanism until switched to HA.

### Observability

Metrics-only — no bundled log shipping or dashboards (owned by the Olly team).

| Variable | Default | Description |
|---|---|---|
| `garage_metrics_enabled` | `true` | Exposes `/metrics` on the admin API port |
| `garage_metrics_path` | `/metrics` | Prometheus-format metrics endpoint |
| `garage_metrics_token` | (from Vault) | Bearer token for scraping — handed to Olly team |
| `garage_sli_uptime_target` | `99.9` | Documentation/reference SLO |
| `garage_sli_response_time_ms_target` | `300` | Documentation/reference SLO |

---

## Single-Node Usage

**`inventory.ini`**
```ini
[garage]
garage-test-01 ansible_host=10.0.1.21
```

**`group_vars/garage.yml`**
```yaml
garage_domain: "garage.company.com"
garage_envoy_gateway_ips: ["10.0.5.10"]

garage_ha_enabled: false
garage_replication_factor: 1
garage_tshirt_size: "S"

garage_vault_addr: "https://vault.company.com:8200"
garage_vault_role_id: "{{ lookup('env','VAULT_ROLE_ID') }}"
garage_vault_secret_id: "{{ lookup('env','VAULT_SECRET_ID') }}"
```

**`site.yml`**
```yaml
- hosts: garage
  become: true
  roles:
    - role: garage
```

**Run:**
```bash
ansible-playbook -i inventory.ini site.yml
```

---

## Switching to HA / Multi-Node

1. Add ≥2 more hosts to the `garage` group with per-host zone/capacity:

   ```ini
   [garage]
   garage-node1 ansible_host=10.0.1.11 garage_node_zone=dc1 garage_node_capacity=2T
   garage-node2 ansible_host=10.0.1.12 garage_node_zone=dc1 garage_node_capacity=2T
   garage-node3 ansible_host=10.0.1.13 garage_node_zone=dc2 garage_node_capacity=2T
   ```

2. Update `group_vars/garage.yml`:

   ```yaml
   garage_ha_enabled: true
   garage_replication_factor: 3
   garage_ha_min_quorum: 2
   garage_tshirt_size: "L"
   garage_backup_dest: "/mnt/shared-backup/garage-meta"
   garage_cluster_peer_ips:
     - "10.0.1.11"
     - "10.0.1.12"
     - "10.0.1.13"
   ```

3. Re-run the playbook against the full group:

   ```bash
   ansible-playbook -i inventory.ini site.yml
   ```

The role validates topology (`ansible_play_hosts_all | length >= 3` when `garage_ha_enabled: true`), assigns/applies cluster layout once from the primary node (`ansible_play_hosts_all[0]`), and re-generates the Envoy reference snippet to include all nodes.

> **Warning**: `garage layout apply` is version-sensitive — never call it twice with the same `--version`. The role computes the next version from `garage layout show` automatically; avoid running `--tags cluster` concurrently from multiple pipelines.

---

## Envoy Gateway Handoff

After a run, a reference config is fetched to the control node:

```
./artifacts/garage-envoy-cluster-snippet.yaml
```

This contains:
- Upstream cluster definitions (all current Garage node IPs:ports)
- Routes for `{{ garage_domain }}`, `*.s3.{{ garage_domain }}`, and `/metrics`
- Reference rate limiting, retry, and circuit breaker values
- Notes on required DNS records and wildcard TLS cert

Hand this file to the Envoy/platform team to wire up the actual gateway config. Re-run with `--tags envoy` after adding/removing nodes to regenerate it.

**DNS records required** (company-managed):
| Record | Target |
|---|---|
| `{{ garage_domain }}` | Envoy Gateway VIP |
| `*.s3.{{ garage_domain }}` | Envoy Gateway VIP |

---

## Tags

| Tag | Scope |
|---|---|
| `validation` | Pre-flight assertions (domain, sizing, HA topology) |
| `prereq` | User/group/directories |
| `secrets` | Vault secret retrieval |
| `install` | Binary download + systemd unit |
| `config` | `garage.toml` deployment + service start |
| `cluster` | Layout assignment, buckets, quotas |
| `security` | Access keys + bucket permissions |
| `firewall` | UFW rules |
| `ha` | HA-only: cluster status check, shared backup cron |
| `backup` | Single-node-only: local backup cron |
| `observability` | Metrics endpoint verification |
| `envoy` | Envoy reference snippet generation |

Example — re-apply config and regenerate Envoy snippet only:
```bash
ansible-playbook -i inventory.ini site.yml --tags config,envoy
```

---

## SSO Note

Garage has **no native SSO/OIDC** — application access is via S3 access keys (see [Buckets & Access Keys](#buckets--access-keys)).

SSO/OIDC for **human access** to the admin API and `/metrics` (e.g., dashboards) is enforced at the **Envoy Gateway layer** by the platform/Olly team, per company SSO policy. This role only exposes the endpoints and documents the requirement (`garage_sso_note` in defaults).

---

## Testing

A minimal Molecule-style inventory is provided under `tests/`:

```ini
[garage]
garage-test-01 ansible_host=10.0.1.21
```

```bash
ansible-playbook -i tests/inventory tests/test.yml --check
```

---

## Caveats & Things to Verify

- **Garage version**: pinned to `garage_version: "2.2.0"` (latest confirmed stable at time of writing). Check the [releases page](https://git.deuxfleurs.fr/Deuxfleurs/garage/releases) before bumping in production — v2.3.0+ adds `--single-node` and `--default-bucket` auto-bootstrap flags not used by this role (manual CLI steps are used instead for cross-version consistency).
- **Binary checksum**: `garage_binary_checksum` is empty by default — set it per release for supply-chain verification.
- **Layout version parsing**: `garage_layout_current_version` is extracted via regex from `garage layout show` output. Verify this matches your installed version's exact output format before running `--tags cluster` in production.
- **UFW assumed**: firewall tasks use `community.general.ufw`. If your hosts use `firewalld` or cloud security groups instead, replace `tasks/firewall.yml` accordingly.
- **No native TLS/SSO**: both are delegated to Envoy Gateway — this role does not configure either on the Garage host itself.

---

## License

MIT
