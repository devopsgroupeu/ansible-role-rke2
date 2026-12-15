# Ansible Role - RKE2

[![CI](https://github.com/devopsgroupeu/ansible-role-rke2/actions/workflows/ci.yml/badge.svg)](https://github.com/devopsgroupeu/ansible-role-rke2/actions/workflows/ci.yml)
[![Ansible Galaxy](https://img.shields.io/badge/Ansible%20Galaxy-devopsgroupeu.rke2-blue?logo=ansible)](https://galaxy.ansible.com/ui/standalone/roles/devopsgroupeu/rke2/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
![GitHub Forks](https://img.shields.io/github/forks/devopsgroupeu/ansible-role-rke2)
![GitHub Stars](https://img.shields.io/github/stars/devopsgroupeu/ansible-role-rke2)
![GitHub Issues](https://img.shields.io/github/issues/devopsgroupeu/ansible-role-rke2)

[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/devopsgroup8/)
![RKE2](https://img.shields.io/badge/RKE2-0075A8?logo=rancher&logoColor=fff&style=for-the-badge)

Ansible role for installing and configuring [RKE2](https://docs.rke2.io/) - Rancher's next-generation Kubernetes distribution. Supports single-node, server+agent, and 3-server HA deployments with kube-vip or keepalived VIP management, air-gapped installs, kube-vip LoadBalancer cloud provider, rolling upgrades, custom CA certificates, and automatic certificate rotation.

---

## Table of Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
  - [Single Node](#single-node)
  - [Server + Agent Nodes](#server--agent-nodes)
  - [HA Cluster with kube-vip](#ha-cluster-with-kube-vip)
  - [HA Cluster with keepalived](#ha-cluster-with-keepalived)
- [Inventory Structure](#inventory-structure)
- [Task tags](#task-tags)
- [Variables](#variables)
- [VIP Architecture](#vip-architecture)
- [Cloud Floating IP Failover](#cloud-floating-ip-failover)
- [kube-vip LoadBalancer Cloud Provider](#kube-vip-loadbalancer-cloud-provider)
- [Air-Gapped Install](#air-gapped-install)
- [Rolling Upgrades](#rolling-upgrades)
- [Separate Agent Token](#separate-agent-token)
- [Kubeconfig](#kubeconfig)
- [Helm Addons](#helm-addons)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Requirements

- ansible-core >= 2.19 on the controller, which needs Python >= 3.11 (2.19),
  >= 3.12 (2.20, 2.21) or >= 3.13 (2.22)
- The `netaddr` Python library on the controller when `rke2_vip_enabled` is
  true (`pip install netaddr`): the role checks the VIP and the LoadBalancer
  IP range with `ansible.utils`
- Target nodes: Ubuntu 22.04 / 24.04, Debian 12 / 13, Rocky Linux 9
- `become: true` (root access required)
- For HA: odd number of server nodes (3 recommended), reachable by each other on ports 9345 (join) and 6443 (API)

---

## Installation

Install from Ansible Galaxy:

```bash
ansible-galaxy role install devopsgroupeu.rke2
```

Or pin a specific version via `requirements.yml`:

```yaml
roles:
  - name: devopsgroupeu.rke2
    src: https://github.com/devopsgroupeu/ansible-role-rke2
    version: "v2.1.0"
    scm: git
```

```bash
ansible-galaxy role install -r requirements.yml
```

---

## Quick Start

### Single Node

```yaml
# examples/inventory/single-node.yml (or adapt the ready-made file directly)
all:
  children:
    server_nodes:
      hosts:
        rke2-server:
          ansible_host: 10.0.0.10
```

```yaml
# playbook.yaml
- name: Install RKE2
  hosts: all
  become: true
  vars:
    rke2_version: v1.37.3+rke2r1
    rke2_tls_san:
      - "10.0.0.10"
  roles:
    - role: devopsgroupeu.rke2
```

```bash
ansible-playbook -i examples/inventory/single-node.yml playbook.yaml
```

---

### Server + Agent Nodes

```yaml
# inventory.yaml (illustrative)
all:
  children:
    server_nodes:
      hosts:
        rke2-server:
          ansible_host: 10.0.0.10
    agent_nodes:
      hosts:
        rke2-worker1:
          ansible_host: 10.0.0.21
        rke2-worker2:
          ansible_host: 10.0.0.22
```

```yaml
# playbook.yaml
- name: Install RKE2
  hosts: all
  become: true
  vars:
    rke2_version: v1.37.3+rke2r1
  roles:
    - role: devopsgroupeu.rke2
```

---

### HA Cluster with kube-vip

Three server nodes with a floating VIP managed by [kube-vip](https://kube-vip.io/) running as a DaemonSet on every control plane node. No external load balancer required.

```yaml
# examples/inventory/ha-kubevip.yml (or adapt the ready-made file directly)
all:
  children:
    server_nodes:
      hosts:
        rke2-server1:
          ansible_host: 10.0.0.11
        rke2-server2:
          ansible_host: 10.0.0.12
        rke2-server3:
          ansible_host: 10.0.0.13
    agent_nodes:
      hosts:
        rke2-worker1:
          ansible_host: 10.0.0.21
```

```yaml
# playbook.yaml
- name: Install RKE2 HA
  hosts: all
  become: true
  vars:
    rke2_version: v1.37.3+rke2r1
    rke2_vip_enabled: true
    rke2_vip_address: "10.0.0.100"
    rke2_vip_interface: "eth0"
    rke2_vip_manager: "kubevip"
    rke2_tls_san:
      - "rke2.example.com"
      # VIP is added to tls-san automatically
  roles:
    - role: devopsgroupeu.rke2
```

---

### HA Cluster with keepalived

keepalived manages the VIP via VRRP directly on the server nodes. Health checks verify the API server and RKE2 registration port before failing over. **Unicast VRRP** is used - works on cloud SDN networks (Hetzner, AWS VPC, GCP) where multicast `224.0.0.18` is filtered.

**Inventory requirement:** each server node must have a `private_ip` host variable set to its LAN/private IP. keepalived uses it to build the unicast peer list. If omitted, `ansible_host` (or else the inventory name) is used as fallback.

```yaml
# examples/inventory/ha-keepalived.yml (or adapt the ready-made file directly,
# adding private_ip per host for unicast VRRP peer discovery)
all:
  children:
    server_nodes:
      hosts:
        rke2-server1:
          ansible_host: 10.0.0.11
          private_ip: 10.0.0.11
        rke2-server2:
          ansible_host: 10.0.0.12
          private_ip: 10.0.0.12
        rke2-server3:
          ansible_host: 10.0.0.13
          private_ip: 10.0.0.13
```

```yaml
# group_vars/all.yml
rke2_vip_enabled: true
rke2_vip_address: "10.0.0.100"
rke2_vip_interface: "eth0"
rke2_vip_manager: "keepalived"
rke2_keepalived_router_id: 51
rke2_keepalived_auth_pass: "{{ vault_rke2_keepalived_auth_pass }}"  # max 8 chars
```

keepalived deploys two health check scripts on each server node:
- `/etc/keepalived/check-apiserver.sh` - queries the authenticated `/readyz`
  endpoint on port 6443 with the node's kubectl and admin kubeconfig
- `/etc/keepalived/check-rke2server.sh` - queries the RKE2 supervisor `/ping`
  on port 9345

A failing check puts that node's VRRP instance into FAULT and releases the VIP;
another healthy server takes it over. While the bootstrap server starts, no
node holds the VIP until its API server is ready (agents already wait for
`VIP:9345`, and servers join through the bootstrap server's address).

---

## Inventory Structure

The role uses two inventory groups:

| Group | Purpose |
|-------|---------|
| `server_nodes` | RKE2 control plane nodes (etcd + API server). One of them, the bootstrap server, initialises the cluster. |
| `agent_nodes` | RKE2 worker nodes. Optional - omit for control-plane-only clusters. |

The **bootstrap server** initialises the cluster; all other servers and agents
join through it, at its node IP (`node-ip` of its `rke2_server_nodes` entry,
else `rke2_node_ip`; first address, IPv6 in brackets), else its
`ansible_host`, unless `rke2_server_join_address` is set. The role picks it
once per playbook run (the same one for every `serial` batch and play), so the
order of `server_nodes` does not matter:

1. `rke2_bootstrap_server`, when set;
2. else the first server in `server_nodes` that already holds etcd data
   (`<rke2_data_dir>/server/db/etcd/member/wal`, RKE2's own test; the empty
   `server/db/etcd` a failed join leaves behind does not count), so a rebuilt
   or reordered server joins the running cluster;
3. else, on a new cluster, the first server in `server_nodes`.

The role refuses to go on when the bootstrap server has no etcd data while
another server holds data (only with `rke2_bootstrap_server` set), or when no
reachable server holds etcd data but a server could not be checked
(unreachable): that server may run the cluster, and the bootstrap server
would initialise a second, independent one.

After a server is rebuilt, the bootstrap server moves to a server that holds
data, and on the next run it moves back to the first server (which holds data
again). Each move changes the `server:` key, so the servers (and agents
without a VIP or join address) restart one at a time once. Set
`rke2_bootstrap_server` to pin it. A rebuilt server that keeps its node name
needs its old node removed first: see
[Rejoin a rebuilt server](docs/TROUBLESHOOTING.md#rejoin-a-rebuilt-server).

---

## Task tags

Run subsets with `--tags`:

| Tag | Covers |
|-----|--------|
| `rke2_setup` | prereqs, air-gap staging, install, server/agent config |
| `rke2_proxy` | `/etc/default/rke2-*` proxy env |
| `rke2_certs` | custom CA + certificate rotation |
| `rke2_vip` | kube-vip / keepalived VIP |
| `rke2_addons` | Raw manifests, HelmChart addons + HelmChartConfig overrides |

---

## Variables

All variables are defined in [`defaults/main.yml`](defaults/main.yml) with inline documentation. Full type and constraint information is in [`meta/argument_specs.yml`](meta/argument_specs.yml), and [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md) describes every variable.

### Core

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_version` | `v1.37.3+rke2r1` | RKE2 version to install |
| `rke2_cluster_token` | `""` | Pre-shared cluster token. Auto-generated when empty. |
| `rke2_agent_token` | `""` | Separate token for agent nodes (less privileged than server token) |
| `rke2_allow_downgrade` | `false` | Allow installing a version older than currently installed |
| `rke2_allow_minor_skip` | `false` | Allow an upgrade that skips a Kubernetes minor version (e.g. v1.35 to v1.37); by default the role refuses it |
| `rke2_channel` | `""` | Channel used only when `rke2_version` is empty; resolved on the controller via `rke2_channel_url` |
| `rke2_install_method` | `""` | `INSTALL_RKE2_METHOD` for get.rke2.io: `""` (installer default), `rpm` or `tar` |
| `rke2_airgapped` | `false` | Enable air-gapped installation mode |
| `rke2_airgapped_artifacts_dir` | `""` | Path on controller to pre-downloaded artifacts |
| `rke2_architecture` | node CPU (`amd64`/`arm64`) | Architecture suffix of the air-gap artifacts |
| `rke2_airgapped_additional_image_tarballs` | `[]` | Extra `rke2-images-*.linux-<arch>.tar.zst` files from the artifacts dir to stage |

### VIP / HA

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_vip_enabled` | `false` | Enable VIP for HA control plane |
| `rke2_vip_address` | `""` | The VIP: a free IPv4 address, no node address (`ansible_host`, `rke2_node_ip` or `node-ip` of a server or agent), outside `rke2_kubevip_load_balancer_ip_range` |
| `rke2_vip_interface` | `""` | Network interface for the VIP. Empty = the interface that holds the node IP (`rke2_node_ip`, or `node-ip` of the node in `rke2_server_nodes`/`rke2_agent_nodes`) (the role fails when none does), else the one of the default IPv4 route. kube-vip is one DaemonSet, so the role fails when the servers end up with different interface names |
| `rke2_vip_manager` | `kubevip` | VIP manager: `kubevip` or `keepalived` |
| `rke2_kubevip_version` | `v1.3.2` | kube-vip image tag. Since v1.3.0 shared service VIPs are restricted to Services in the same lease |
| `rke2_kubevip_image_repository` | `ghcr.io/kube-vip/kube-vip` | kube-vip image repository (e.g. an internal mirror) |
| `rke2_kubevip_svc_enable` | `false` | Enable kube-vip watching of LoadBalancer Services |
| `rke2_kubevip_service_election_enable` | `false` | Per-service leader election |
| `rke2_kubevip_metrics_port` | `0` | Prometheus metrics port (0 = disabled) |
| `rke2_kubevip_cloud_provider_enabled` | `false` | Deploy kube-vip cloud provider for LoadBalancer Services |
| `rke2_kubevip_cloud_provider_image` | `ghcr.io/kube-vip/kube-vip-cloud-provider:v0.0.13` | Cloud provider image |
| `rke2_external_ccm_deployed` | `false` | A third-party CCM initialises nodes; allows the kube-vip cloud provider with `rke2_disable_cloud_controller: true` |
| `rke2_kubevip_load_balancer_ip_range` | `""` | IP pool: IPv4 CIDR (`192.168.0.200/29`) or range (`192.168.0.200-192.168.0.250`, first address not above the last); must not hold the VIP |
| `rke2_keepalived_router_id` | `51` | VRRP virtual router ID (1-255, unique per subnet) |
| `rke2_keepalived_priority_master` | `101` | VRRP priority for first server (MASTER) |
| `rke2_keepalived_priority_backup` | `100` | VRRP priority for additional servers (BACKUP) |
| `rke2_keepalived_auth_pass` | `rke2vip` | VRRP authentication password (max 8 chars). Store with Ansible Vault |
| `rke2_keepalived_require_custom_auth_pass` | `false` | Fail when `rke2_keepalived_auth_pass` is still the default |
| `rke2_keepalived_failover_enabled` | `false` | Enable cloud floating IP failover via `notify_master` hook |
| `rke2_keepalived_failover_script` | `/etc/keepalived/notify-master.sh` | Path on target nodes for the notify script |
| `rke2_keepalived_failover_script_content` | `""` | Shell script body executed when this node becomes MASTER |
| `rke2_keepalived_failover_env` | `{}` | Key/value pairs written to a protected env file (mode 0600) |
| `rke2_agent_server_address` | `""` | Override server address in agent config (useful on cloud SDN networks) |
| `rke2_server_join_address` | `""` | Fixed registration address for additional servers and agents (load balancer, DNS name). Joining while the bootstrap server is down needs `rke2_cluster_token`. Empty = the bootstrap server's node IP, else its `ansible_host` |
| `rke2_bootstrap_server` | `""` | Server that initialises the cluster and that the others join. Empty = the first server holding etcd data, else the first server (see [Inventory Structure](#inventory-structure)) |

### Networking

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_tls_san` | `[]` | Additional SANs for the API server TLS certificate |
| `rke2_cluster_cidr` | `""` | Pod network CIDR (RKE2 default: `10.42.0.0/16`) |
| `rke2_service_cidr` | `""` | Service network CIDR (RKE2 default: `10.43.0.0/16`) |
| `rke2_cluster_domain` | `""` | Cluster domain (default: `cluster.local`) |
| `rke2_cni` | `default` | CNI plugin: `canal`, `cilium`, `calico`, `flannel`, `default`. With `canal` and a node IP set, flannel uses the bootstrap server's interface that holds the node IP unless `rke2_cni_configs.canal.flannel.iface` is set (the value is cluster-wide: the role fails when a node holds its node IP on another interface name). `default` also runs canal but gets no `flannel.iface`: set `rke2_cni: canal` for it |
| `rke2_disable_kube_proxy` | `false` | Disable kube-proxy (for Cilium kube-proxy replacement) |

> **NetworkManager:** when NetworkManager runs on a node (the EL9 default),
> the role writes `/etc/NetworkManager/conf.d/rke2-canal.conf`, so
> NetworkManager leaves the CNI interfaces (`flannel*`, `cali*`, `tunl*`,
> `vxlan.calico`, ...) alone, and reloads NetworkManager before RKE2 starts,
> as the [RKE2 known issues](https://docs.rke2.io/known_issues) ask. It also
> stops and disables `nm-cloud-setup.service` and `nm-cloud-setup.timer` when
> they are installed. The rke2 RPM does not ship the file. Nodes without
> NetworkManager are left alone; there is no variable to turn this off. When
> the file first lands on a node where RKE2 already runs, reboot the node to
> apply it.

### Proxy

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_http_proxy` | `""` | HTTP proxy for RKE2 and containerd |
| `rke2_https_proxy` | `""` | HTTPS proxy for RKE2 and containerd |
| `rke2_no_proxy` | `""` | Comma-separated no-proxy list |
| `rke2_containerd_http_proxy` / `_https_proxy` / `_no_proxy` | `""` | containerd-only proxy settings (image pulls) |

Any of these writes `/etc/default/rke2-server` or `/etc/default/rke2-agent`
(mode 0600, since proxy URLs may carry credentials); with none set the file is
removed if this role wrote it (marker line), and a file managed elsewhere is
left alone.

### Cloud Provider

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_disable_cloud_controller` | `false` | Disable built-in cloud controller manager |
| `rke2_cloud_provider_name` | `""` | Cloud provider name (e.g. `external`, `aws`, `azure`) |

### Rolling Upgrades

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_drain_node_during_upgrade` | `false` | Cordon and drain nodes before restarting during upgrades |
| `rke2_drain_additional_args` | `--timeout=120s` | Extra arguments passed to `kubectl drain` |
| `rke2_wait_for_all_pods_to_be_ready` | `false` | Wait for all pods to be Running/Succeeded after uncordon |
| `rke2_handler_wait_for_ready` | `true` | Restart handlers wait for the supervisor `/ping` and node Ready (servers) or the kubelet port (agents) before the next node restarts; a server does not restart while another server's `/ping` fails |
| `rke2_agent_restart_throttle` | `1` | Maximum number of agents restarted (or upgraded) at the same time |

### Kubeconfig

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_kubeconfig_download` | `false` | Fetch kubeconfig to Ansible controller after install |
| `rke2_kubeconfig_output_path` | `{{ playbook_dir }}/rke2.yaml` | Local path on controller to write kubeconfig |
| `rke2_kubeconfig_server` | `""` | API server address in the downloaded kubeconfig (default: VIP, else the bootstrap server's `ansible_host`) |

### Certificates

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_cert_rotation_enabled` | `false` | Enable automatic certificate rotation via cron |
| `rke2_cert_rotation_expiry_threshold_days` | `20` | Rotate when cert expires within N days |
| `rke2_cert_rotation_schedule_type` | `weekly` | Schedule type: `daily`, `weekly`, `monthly` |
| `rke2_cert_rotation_stagger_minutes` | `30` | Minutes between the rotation jobs of consecutive nodes (servers first, then agents) |

RKE2 already renews certificates that expire within 120 days every time it
starts. The rotation cron job covers nodes that run longer than that without a
restart. It stops RKE2 while it rotates, so each node runs it
`rke2_cert_rotation_stagger_minutes` after the previous one. The role installs
`cron` (`cronie` on EL) when rotation is enabled.

### etcd Snapshots

RKE2 takes local etcd snapshots by default; set `rke2_etcd_disable_snapshots: true` to turn them off.

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_etcd_disable_snapshots` | `false` | Disable RKE2's built-in etcd snapshots (snapshots are ON by default) |
| `rke2_etcd_snapshot_schedule` | `""` | Cron expression, e.g. `"0 */6 * * *"`. Ignored when snapshots are disabled |
| `rke2_etcd_snapshot_retention` | `5` | Number of local etcd snapshots to retain |
| `rke2_etcd_s3_enabled` | `false` | Enable off-cluster S3-compatible etcd snapshot upload |
| `rke2_etcd_s3_endpoint` | `""` | S3 endpoint host (e.g. `s3.amazonaws.com` or `minio.example.com:9000`) |
| `rke2_etcd_s3_bucket` | `""` | S3 bucket name for etcd snapshots |
| `rke2_etcd_s3_region` | `""` | S3 region (defaults to `us-east-1` in RKE2 when empty) |
| `rke2_etcd_s3_folder` | `""` | Optional path prefix inside the S3 bucket |
| `rke2_etcd_s3_access_key` | `""` | S3 access key. Source from Vault; rendered with `no_log` |
| `rke2_etcd_s3_secret_key` | `""` | S3 secret key. Source from Vault; rendered with `no_log` |
| `rke2_etcd_s3_endpoint_ca` | `""` | Optional CA for a private S3 endpoint: a PEM bundle (written to `/etc/rancher/rke2/etcd-s3-endpoint-ca.pem`, mode 0600), a CA file path on the servers, or base64-encoded PEM |
| `rke2_etcd_s3_skip_ssl_verify` | `false` | Skip TLS verification of the S3 endpoint (lab/self-signed only) |

### Storage

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_longhorn_prerequisites` | `false` | Install the Longhorn node prerequisites on servers and agents: `open-iscsi` + `nfs-common` (Debian/Ubuntu) or `iscsi-initiator-utils` + `nfs-utils` (EL), `iscsid` enabled and started, `iscsi_tcp` loaded at boot, `multipathd` kept off `sd*` devices (Longhorn volumes) by `/etc/multipath/conf.d/longhorn.conf`. Hosts that need multipath on `sd*` disks (SAN) must leave this off. `false` touches none of it |

### Hardening

| Variable | Default | Description |
|----------|---------|-------------|
| `rke2_cis_profile` | `""` | Hardening profile for servers and agents: `cis` (kernel parameters + etcd user) or `etcd` (etcd user only) |
| `rke2_selinux` | `false` | Enable SELinux mode for RKE2 and containerd on RHEL-family nodes; ignored on Ubuntu and Debian |
| `rke2_pod_security_admission_config` | `""` | Pod Security admission config (an `AdmissionConfiguration`, mapping or YAML string), e.g. namespace exemptions from the restricted standard of `rke2_cis_profile: cis`. Written to `/etc/rancher/rke2/pod-security-admission-config.yaml` (0600) on the servers and set as `pod-security-admission-config-file`; replaces RKE2's own config |

> **Swap:** RKE2 runs the kubelet with `failSwapOn: false` (from K3s), so it
> starts on a node with swap on, and pods do not use swap unless you configure
> the kubelet's `memorySwap`. The role leaves swap alone; turn it off yourself
> if your policy needs it.

> **SELinux on EL:** with `rke2_selinux: false` (the default) the role sets
> SELinux to permissive on RHEL-family nodes. `rke2_selinux: true` keeps the
> host in its current SELinux mode, installs `container-selinux` and renders
> `selinux: true` for RKE2 and containerd. The RPM install (the get.rke2.io
> default on EL) brings the `rke2-selinux` policy, which also carries the
> `iscsid_t` fix Longhorn needs; with `rke2_install_method: tar` or
> `rke2_airgapped`, install `rke2-selinux` yourself (RKE2 docs, SELinux).
> Switching from `false` to `true` does not restore enforcing: run
> `setenforce 1` and set `SELINUX=enforcing` in `/etc/selinux/config` yourself.
> Ubuntu and Debian have no SELinux: there the role ignores `rke2_selinux`.

> **Secrets encryption at rest:** RKE2 enables secrets encryption (aescbc) by
> default; no role variable is needed to turn it on.

---

## Cloud Floating IP Failover

When using `rke2_vip_manager: keepalived`, the role can automatically reassign a cloud provider floating IP to whichever node becomes the keepalived MASTER. This combines the internal VRRP VIP (for private traffic) with an external floating IP (for public traffic) so both always point to the same active node.

The mechanism is provider-agnostic - you supply the script and credentials, the role deploys and wires them into keepalived's `notify_master` directive.

```yaml
rke2_keepalived_failover_enabled: true

# Path where the script is deployed on each server node
rke2_keepalived_failover_script: /etc/keepalived/notify-master.sh

# Environment variables written to /etc/keepalived/failover.env (mode 0600)
rke2_keepalived_failover_env:
  API_TOKEN: "{{ lookup('env', 'CLOUD_API_TOKEN') }}"
  FLOATING_IP_ID: "{{ lookup('env', 'FLOATING_IP_ID') }}"
  CLOUD_API: "https://api.your-cloud.example/v1"   # your provider's API base URL
  METADATA_URL: "http://169.254.169.254/metadata"  # provider metadata service

# Script body - executed when this node becomes MASTER
# Sources failover.env automatically (same directory as the script).
# This is an example for a generic cloud floating-IP API; adapt the metadata
# lookup and the reassign call to your provider.
rke2_keepalived_failover_script_content: |
  #!/bin/bash
  set -e
  source "$(dirname "$0")/failover.env"
  SERVER_ID=$(curl -sf "${METADATA_URL}/instance-id")
  curl -sf -X POST \
    "${CLOUD_API}/floating_ips/${FLOATING_IP_ID}/actions/assign" \
    -H "Authorization: Bearer ${API_TOKEN}" \
    -H "Content-Type: application/json" \
    -d "{\"server\": ${SERVER_ID}}" -o /dev/null
  echo "$(date -u): floating IP ${FLOATING_IP_ID} assigned to server ${SERVER_ID}" \
    >> /var/log/keepalived-failover.log
```

**Failover sequence:**
1. A server node fails its health checks (API server or port 9345 unreachable)
2. keepalived VRRP elects a new MASTER - internal VIP moves automatically
3. `notify_master` fires the script on the new MASTER
4. Script calls the cloud API to reassign the floating IP
5. Both the private VIP and the public floating IP now point to the same node

**The env file** (`failover.env`) is deployed with `mode: 0600`, owned by root - API tokens are never written to the script body or visible in process listings.

---

## VIP Architecture

### kube-vip (recommended for on-prem / bare-metal)

kube-vip runs as a **DaemonSet** on every control plane node and uses ARP + leader election to own the VIP. Deployed via RKE2's auto-manifest directory (`server/manifests/`) which grants it a proper ServiceAccount token.

```mermaid
graph TD
    client(["kubectl / API clients"])

    subgraph cp["Control Plane - kube-vip leader election"]
        vip["VIP 10.0.0.100:6443"]
        s1["server1\nbootstrap"]
        s2["server2"]
        s3["server3"]
    end

    subgraph workers["Workers"]
        w1["worker1"]
        w2["worker2"]
    end

    client -->|":6443"| vip
    vip --> s1
    vip --> s2
    vip --> s3
    s1 <-->|"etcd"| s2
    s2 <-->|"etcd"| s3
    s1 <-->|"etcd"| s3
    w1 & w2 -->|":9345 join"| vip
```

### keepalived (VRRP)

keepalived manages the VIP directly via VRRP. The role installs keepalived, deploys the configuration, and places health check scripts (`/etc/keepalived/check-apiserver.sh`, `check-rke2server.sh`) that probe the API server and RKE2 registration port before triggering failover.

```mermaid
graph TD
    client(["kubectl / API clients"])

    subgraph cp["Control Plane - keepalived VRRP"]
        vip["VIP 10.0.0.100"]
        s1["server1\nMASTER"]
        s2["server2\nBACKUP"]
        s3["server3\nBACKUP"]
        vip --> s1
    end

    client -->|":6443"| vip
    s1 <-->|"etcd"| s2
    s2 <-->|"etcd"| s3
```

> **Cloud SDN note:** Gratuitous ARP-based VIPs are not routable across many cloud private networks (e.g. Hetzner). Set `rke2_agent_server_address` to a directly reachable server IP or load balancer address to bypass the VIP for agent registration.

---

## kube-vip LoadBalancer Cloud Provider

The kube-vip cloud provider assigns IPs from a configured pool to `type: LoadBalancer` Services, enabling on-prem load balancer functionality without a cloud provider.

```yaml
vars:
  rke2_vip_enabled: true
  rke2_vip_address: "10.0.0.100"
  rke2_vip_manager: "kubevip"

  # Enable cloud provider
  rke2_kubevip_cloud_provider_enabled: true
  rke2_kubevip_load_balancer_ip_range: "10.0.0.200-10.0.0.250"
```

Keep the built-in RKE2 cloud controller enabled (the default,
`rke2_disable_cloud_controller: false`). kube-vip-cloud-provider only
implements LoadBalancer Services and does not initialise nodes: with the
built-in CCM disabled and no other CCM, every node keeps the
`node.cloudprovider.kubernetes.io/uninitialized` taint and nothing schedules.
The role refuses that combination unless `rke2_external_ccm_deployed: true`
says a third-party CCM (e.g. the hcloud CCM, with
`rke2_cloud_provider_name: external`) initialises the nodes.

The role automatically enables `svc_enable=true` on the kube-vip DaemonSet when the cloud provider is enabled. Accepts CIDR notation (`192.168.0.200/29`) or a range (`192.168.0.200-192.168.0.250`).

---

## Air-Gapped Install

Set `rke2_airgapped: true` and point `rke2_airgapped_artifacts_dir` to a directory on the **Ansible controller** containing the pre-downloaded artifacts:

```
rke2-artifacts/
  rke2-install.sh           # from https://get.rke2.io
  rke2.linux-amd64.tar.gz   # from GitHub releases
  sha256sum-amd64.txt        # from GitHub releases
  rke2-images.linux-amd64.tar.zst  # optional - for fully offline image loading
  rke2-images-ingress-nginx.linux-amd64.tar.zst  # optional extra tarball
```

```yaml
vars:
  rke2_airgapped: true
  rke2_airgapped_artifacts_dir: "{{ playbook_dir }}/rke2-artifacts"
  # Optional: images that are not in rke2-images.linux-<arch>.tar.zst
  rke2_airgapped_additional_image_tarballs:
    - rke2-images-ingress-nginx.linux-amd64.tar.zst
  # Optional: pull kube-vip from an internal mirror
  rke2_kubevip_image_repository: registry.example.com/kube-vip/kube-vip
```

The artifact names follow `rke2_architecture`, which defaults to the node's CPU
architecture (`amd64` on x86_64, `arm64` on aarch64). get.rke2.io installs the
additional tarballs only when they are named `rke2-images-*.linux-<arch>.tar.zst`
(or `.tar.gz`) and the full `rke2-images.linux-<arch>.tar.zst` is staged too;
the role fails early otherwise.

The role copies all artifacts to the target nodes and runs the install script locally - no outbound internet required from the nodes.

---

## Rolling Upgrades

When a run changes `config.yaml` (or another file RKE2 reads at start), the
restart handlers restart **servers one at a time**: each restart waits for the supervisor
(`https://127.0.0.1:9345/ping`) and for the node to report Ready before the
next server restarts. Before it restarts, each server checks that every
other server in `server_nodes` answers `https://<private_ip or ansible_host>:9345/ping` and
refuses to restart otherwise, so a server that did not come back (or was
already down) stops the remaining server restarts instead of breaking the
etcd quorum. It checks the servers that held etcd data (or could not be
checked) when the batch started and the servers of the batch, so with
`serial: 1` a server of a later batch that is not installed yet does not
stop a new cluster or a rebuilt server. A server whose etcd member leads the
cluster then hands the leadership to another started member (`etcdctl
move-leader` in its etcd pod), so its restart costs no leader election, which
stalls every API server for seconds; when the handover fails, the restart goes
ahead. Agents restart `rke2_agent_restart_throttle` at a time
(default `1`) and wait for the kubelet port. Set
`rke2_handler_wait_for_ready: false` only for nodes that cannot answer these
probes.

When a run changes the RKE2 version of a node that is already installed, the
role upgrades it in one task with the same checks: install, restart (unless
the install restarted it), wait. The RPM install (the default on yum/dnf
hosts) restarts a running service inside the package transaction, so the role
never installs on more than one server, or more than
`rke2_agent_restart_throttle` agents, at a time. Within one play every server
upgrades before the first agent. The upgrade runs after every config change of
the run, so the node restarts once and the handler skips it. A new node is
installed in parallel and started once, with its final config; the handler
skips it too.

The handlers and the upgrade only serialise the restarts: a server that comes
back with its supervisor up but stays NotReady, or an agent that fails its
restart, fails only that host, and the remaining nodes still restart. To stop
at the first failure, run the role with `serial: 1` as in the upgrade example
below.

**Upgrading the role to the bootstrap server choice:** without
`rke2_server_join_address`, servers and agents (without a VIP or
`rke2_agent_server_address`) now join at the bootstrap server's node IP
instead of the first server's `ansible_host`. Where a node IP is set, the
first run after the upgrade changes `config.yaml` on every node except the
bootstrap server, so each of them restarts once (servers one at a time). Set
`rke2_server_join_address` to the old address to avoid that.

RKE2 upstream: "Upgrade the server nodes first, one at a time. Once all servers
have been upgraded, you may then upgrade agent nodes." One play over all nodes
does that (linear strategy). To stop at the first failed node, run the **full
role** with `serial: 1`, servers in the first play and agents in the second:

```yaml
- name: Upgrade RKE2 servers
  hosts: server_nodes
  become: true
  serial: 1
  vars:
    rke2_version: v1.37.3+rke2r1
  roles:
    - devopsgroupeu.rke2

- name: Upgrade RKE2 agents
  hosts: agent_nodes
  become: true
  serial: 1
  vars:
    rke2_version: v1.37.3+rke2r1
  roles:
    - devopsgroupeu.rke2
```

The `rolling_restart` entry point does **not** install anything: it only
cordons, drains, restarts the node's RKE2 service, waits for Ready and
uncordons. Use it to restart nodes without changing the installed version
(certificate change, kernel update, manual config change). Set
`rke2_drain_node_during_upgrade: true` to cordon and drain each node first.

```yaml
- name: Rolling restart RKE2 servers
  hosts: server_nodes
  become: true
  serial: 1
  vars:
    rke2_drain_node_during_upgrade: true
    rke2_drain_additional_args: "--timeout=180s --delete-emptydir-data"
    rke2_wait_for_all_pods_to_be_ready: true
  tasks:
    - ansible.builtin.import_role:
        name: devopsgroupeu.rke2
        tasks_from: rolling_restart
```

> **Note:** `serial: 1` is required at the play level for `rolling_restart`.
> Without it all nodes restart simultaneously.

For a rolling restart of **agent (worker)** nodes, run the same `rolling_restart`
entry point against `hosts: agent_nodes` with `serial: 1`. The task auto-detects
the node type and restarts `rke2-agent`; cordon/drain still run when
`rke2_drain_node_during_upgrade: true`, delegated to a healthy server node.

```yaml
- name: Rolling restart RKE2 agents
  hosts: agent_nodes
  become: true
  serial: 1
  vars:
    rke2_drain_node_during_upgrade: true
  tasks:
    - ansible.builtin.import_role:
        name: devopsgroupeu.rke2
        tasks_from: rolling_restart
```

> `rolling_restart` always restarts the node's RKE2 service. It is a
> deliberate force-restart entry point, not gated on a version change. Run it
> only when you intend to restart.

---

## Disaster recovery / etcd restore

RKE2 stores etcd snapshots on each server under
`{{ rke2_data_dir }}/server/db/snapshots/` (default-on; tune with
`rke2_etcd_disable_snapshots`, `rke2_etcd_snapshot_schedule`,
`rke2_etcd_snapshot_retention`). For off-cluster durability, enable the S3
target (`rke2_etcd_s3_*`).

**Take an on-demand snapshot:**

```bash
rke2 etcd-snapshot save --name pre-upgrade
```

**Restore on the FIRST server node (cluster down):**

```bash
systemctl stop rke2-server                 # on ALL servers
rke2 server \
  --cluster-reset \
  --cluster-reset-restore-path=/var/lib/rancher/rke2/server/db/snapshots/<snapshot>
# then on the OTHER servers: delete their db dir and restart rke2-server to rejoin
```

See the upstream RKE2 backup/restore docs for the full multi-server procedure.
Restoring from S3 uses the same flags plus `--etcd-s3` and the S3 flags.

---

## Separate Agent Token

RKE2 supports a dedicated agent token that gives worker nodes less cluster
access than server nodes. Anyone with the server token essentially has full
administrator access, so agents should only ever get the agent token. Define
both tokens for all hosts:

```yaml
# group_vars/all.yml
rke2_cluster_token: "{{ vault_rke2_cluster_token }}"
rke2_agent_token: "{{ vault_rke2_agent_token }}"
```

The role writes `agent-token` into the server config and uses
`rke2_agent_token` as the `token` in the agent config. A `rke2_agent_token`
defined only for `server_nodes` is still read from the bootstrap server's host vars
for the agents, so agents never fall back to the server token by accident.

---

## Kubeconfig

After install, kubeconfig is available on the bootstrap server at `/etc/rancher/rke2/rke2.yaml` and copied to `~/.kube/config` for the Ansible user.

To also download it to the machine running Ansible:

```yaml
vars:
  rke2_kubeconfig_download: true
  rke2_kubeconfig_output_path: "~/.kube/rke2.yaml"
```

The role writes the file with mode 0600 and replaces `127.0.0.1` with
`rke2_kubeconfig_server`, or with `rke2_vip_address` when the VIP is enabled,
otherwise with the bootstrap server's `ansible_host` (or inventory name).

---

## Ingress controller

From RKE2 v1.36 the default ingress for new clusters is **Traefik**
(`rke2-traefik`). `rke2-ingress-nginx` is retired upstream: RKE2 v1.37 no
longer accepts it as the only controller and keeps it only in dual mode for
migration. The role renders the RKE2 `ingress-controller` key from
`rke2_ingress_controller` (RKE2 deploys only the listed controllers, the first
one is the default ingress class):

| Value | `ingress-controller` | Effect |
|-------|----------------------|--------|
| `traefik` (default) | `[traefik]` | Traefik only; applies `rke2_traefik_config` |
| `ingress-nginx` | `[ingress-nginx]` | nginx only; RKE2 < v1.37 (the role fails fast on a v1.37+ target); applies `rke2_ingress_nginx_config` |
| `ingress-nginx+traefik` | `[ingress-nginx, traefik]` | Dual mode for migrating off nginx (nginx stays the default class); applies both configs |
| `none` | `[none]` | No bundled ingress controller (bring your own) |

Migration: use `ingress-nginx+traefik` while you move Ingresses to Traefik
(see https://docs.rke2.io/reference/ingress_migration), then switch to
`traefik` and keep custom values in `rke2_traefik_config`.

Air-gapped clusters that select ingress-nginx must stage the
`rke2-images-ingress-nginx` image tarball themselves.

---

## Helm Addons

RKE2 has a built-in [HelmChart CRD](https://docs.rke2.io/helm) that applies manifests placed in `/var/lib/rancher/rke2/server/manifests/` automatically. This role uses that mechanism to deploy optional addons on the bootstrap server.

```yaml
rke2_addons:
  - name: argocd
    enabled: true
    repo: "https://argoproj.github.io/argo-helm"
    chart: argo-cd
    version: "7.7.11"
    namespace: argocd
    values:
      server:
        service:
          type: ClusterIP

  - name: cert-manager
    enabled: true
    repo: "https://charts.jetstack.io"
    chart: cert-manager
    version: "v1.16.2"
    namespace: cert-manager
    values:
      crds:
        enabled: true
```

| Key | Required | Description |
|-----|----------|-------------|
| `name` | yes | Unique name - used for the manifest filename |
| `enabled` | yes | `false` removes the manifest file. The running release is NOT uninstalled unless `rke2_addons_delete_on_disable: true` |
| `repo` | yes, unless `chart` is `oci://...` or a chart URL | Helm chart repository URL. Leave it out for OCI charts: helm-controller runs `helm repo add` whenever it is set. The role fails before writing anything when an enabled addon has neither |
| `version` | yes | Chart version to pin |
| `namespace` | yes | Kubernetes namespace to deploy into |
| `chart` | no | Chart name inside the repo (defaults to `name`) |
| `values` | no | Dict of Helm values merged into the HelmChart spec |
| `valuesSecrets` | no | List of `{name, keys, ignoreUpdates}`: Secrets in `kube-system` whose keys hold Helm values files (e.g. written with `rke2_manifests`), rendered as `spec.valuesSecrets` |
| `timeout` | no | Helm operation timeout as a duration string with a unit (`10m`, `90s`); a bare number such as `600` fails the role. helm-controller default is `300s` |
| `bootstrap` | no | Apply during cluster bootstrap (before kube-apiserver is ready) |
| `set` | no | Dict of scalar Helm overrides rendered under `spec.set` |
| `repoCA` | no | PEM CA certificate(s) for the chart repo (air-gap). A value without `BEGIN CERTIFICATE` is treated as a ConfigMap name and rendered as `repoCAConfigMap` (compatibility) |
| `repoCAConfigMap` | no | Name of a ConfigMap in `kube-system` holding CA certificates for the chart repo |
| `authSecret` | no | Name of an existing Secret with repo credentials (air-gap Nexus/Harbor) |
| `failurePolicy` | no | `reinstall` or `abort` on chart failure |

Addon and HelmChartConfig files (`rke2_addons`, `rke2_helmchartconfigs`, and
the `rke2_traefik_config` and `rke2_ingress_nginx_config` overrides) are written
mode `0600`, and their content is never logged or shown in `--diff` (values may
carry secrets).

An OCI chart whose values come from a Secret:

```yaml
rke2_addons:
  - name: hcloud-ccm
    enabled: true
    chart: oci://registry.example.com/charts/hcloud-cloud-controller-manager
    version: "1.39.3"
    namespace: kube-system
    bootstrap: true
    timeout: 10m
    valuesSecrets:
      - name: hcloud-ccm-values
        keys:
          - values.yaml
```

### Raw manifests

`rke2_manifests` writes Kubernetes manifests as-is to
`<rke2_data_dir>/server/manifests/manifest-<name>.yml` on the bootstrap server,
for the Secrets and ConfigMaps addons need (repository credentials,
`valuesSecrets`, CA bundles). Files are mode `0600` and their content is never
logged or shown in `--diff`.

```yaml
rke2_manifests:
  - name: hcloud-ccm-values
    content: |
      apiVersion: v1
      kind: Secret
      metadata:
        name: hcloud-ccm-values
        namespace: kube-system
      stringData:
        values.yaml: |
          env:
            HCLOUD_TOKEN:
              value: "{{ vault_hcloud_token }}"
```

| Key | Required | Description |
|-----|----------|-------------|
| `name` | yes | Unique; lowercase letters, digits, `.` and `-`; used for the file name |
| `content` | yes, unless `state: absent` | A YAML string (several documents allowed), a mapping, or a non-empty list of documents (mappings) |
| `state` | no | `present` (default) or `absent`, which removes `manifest-<name>.yml` |

The role checks names, `state` and `content` before writing anything and names
the offending entries (never their content). Removing an entry from the list
leaves its file in place, and RKE2 re-applies that file on every server
restart. Set `state: absent` instead, so a stale Secret cannot come back, and
keep the entry until every server has run. Deleting a file does not delete the
resources from the cluster (RKE2 behaviour).

> **HelmChart vs HelmChartConfig:** use `rke2_addons` to deploy a **new** chart
> (HelmChart CRD); use `rke2_helmchartconfigs` to override values of a chart
> RKE2 already bundles (HelmChartConfig CRD), e.g. `rke2-coredns`, `rke2-traefik`.

---

## Testing

The role ships four [Molecule](https://molecule.readthedocs.io/) scenarios:

| Scenario | Driver | Validates |
|----------|--------|-----------|
| `config-render` | docker | Single-node config/template rendering (proxy, CNI, etcd, CIS, kube-vip, VIP input checks, node interface detection, Pod Security config, audit, raw manifests, addons, HelmChartConfigs, no secret in --diff output, Longhorn prerequisites). NOT a running cluster. |
| `config-render-ha` | docker | HA kube-vip manifest rendering - DaemonSet kind, svc_enable, RBAC endpointslices, cloud provider, agent token. NOT a running cluster. |
| `config-render-keepalived` | docker | keepalived.conf VRRP path - unicast, state BACKUP, nopreempt, health scripts, failover.env, kube-vip cleanup. NOT a running cluster. |
| `cluster` | VM (delegated) | Real RKE2 cluster end-to-end - all nodes Ready, /healthz ok, etcd member count, VIP ports, etcd snapshot key. |

The `config-render*` scenarios use a mock rke2 binary and only assert that the
role generates correct files. They run on every PR on Debian 12 / 13 and
Ubuntu 22.04 / 24.04 (`config-render` also on Rocky Linux 9, and once with
ansible-core 2.22 on Python 3.13), with injected fact variables turned off.
The `cluster` scenario installs a real cluster and is run manually or nightly with dedicated VMs.

```bash
# Install dependencies
pip install -r requirements.txt

# Run comprehensive render scenario (fast, Docker)
molecule test -s config-render

# Run HA kube-vip render scenario
molecule test -s config-render-ha

# Run keepalived render scenario
molecule test -s config-render-keepalived

# Run real cluster scenario (requires VMs - NOT run in PR CI)
# Provide hosts via delegated inventory and set cluster variables:
#   MOLECULE_CLUSTER_VIP=10.0.0.100 \
#   MOLECULE_CLUSTER_VIP_IFACE=eth0 \
#   molecule test -s cluster
```

> The `cluster` scenario uses Molecule's `delegated` driver and runs a real
> install. Provide reachable hosts via a delegated inventory (any cloud or
> local libvirt/vagrant) and set `rke2_cluster_vip` / `rke2_cluster_vip_interface`.
> It is NOT run on every PR - it requires dedicated infrastructure.

---

## Troubleshooting

See [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for common issues.

**Quick checks:**

```bash
# Service status
systemctl status rke2-server
journalctl -u rke2-server -f

# Node status (on server node)
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
/var/lib/rancher/rke2/bin/kubectl get nodes

# Check cluster token
cat /var/lib/rancher/rke2/server/node-token

# kube-vip DaemonSet status
/var/lib/rancher/rke2/bin/kubectl -n kube-system get ds kube-vip
```

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](.github/CONTRIBUTING.md) to get started.

## Code of Conduct

Read our [Code of Conduct](.github/CODE_OF_CONDUCT.md).

## Changelog

See the [GitHub Releases](https://github.com/devopsgroupeu/ansible-role-rke2/releases) page for release history.

## License

```
Copyright 2025 DevOpsGroup

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

> For more information or support, please refer to the official documentation or contact us at info@devopsgroup.sk
