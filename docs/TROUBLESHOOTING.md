# Troubleshooting

Common issues and how to resolve them.

---

## Table of Contents

- [Quick diagnosis flowchart](#quick-diagnosis-flowchart)
- [Service fails to start](#service-fails-to-start)
- [Additional server nodes fail to join](#additional-server-nodes-fail-to-join)
- [Rejoin a rebuilt server](#rejoin-a-rebuilt-server)
- [Agent nodes fail to join](#agent-nodes-fail-to-join)
- [kube-vip VIP not reachable](#kube-vip-vip-not-reachable)
- [kubectl cannot connect to API server](#kubectl-cannot-connect-to-api-server)
- [Certificate errors](#certificate-errors)
- [Air-gapped install fails](#air-gapped-install-fails)
- [Nodes stuck in NotReady](#nodes-stuck-in-notready)
- [Useful commands reference](#useful-commands-reference)

---

## Quick diagnosis flowchart

```mermaid
flowchart TD
    start([Node fails to join or is NotReady])

    start --> q1{Is it a\nserver or agent?}

    q1 -->|joining server| q2{Can reach the bootstrap\nserver on port 9345?}
    q1 -->|agent| q3{Can reach server / VIP\non port 9345?}

    q2 -->|No| fix1["Open firewall port 9345\nbetween server nodes"]
    q2 -->|Yes| q4{Token matches the bootstrap\nserver node-token?}

    q4 -->|No| fix2["Re-run playbook\nto resync token"]
    q4 -->|Yes| q5{bootstrap server\nfully started?}

    q5 -->|No| fix3["journalctl -u rke2-server -f\non the bootstrap server - wait or fix"]
    q5 -->|Yes| fix4["Check config.yaml server URL\nverify rke2_node_ip / ansible_host\nor rke2_server_join_address"]

    q3 -->|No| fix5["Check rke2_vip_address and\nrke2_vip_interface are correct\nCheck firewall port 9345"]
    q3 -->|Yes| q6{Token matches the bootstrap\nserver node-token?}

    q6 -->|No| fix6["Re-run playbook\nto resync token on agent"]
    q6 -->|Yes| fix7["journalctl -u rke2-agent -f\ncheck for x509 or timeout errors"]
```

---

## Service fails to start

**Symptom:** `systemctl status rke2-server` shows `failed` or `activating` indefinitely.

**Steps:**

```bash
# View live logs
journalctl -u rke2-server -f

# View last 100 lines
journalctl -u rke2-server -n 100 --no-pager
```

**Common causes:**

| Error in logs | Cause | Fix |
|---------------|-------|-----|
| `address already in use :6443` | Another process is using port 6443 | `ss -tlnp \| grep 6443` - stop the conflicting process |
| `failed to find memory cgroup` | cgroups v2 not enabled | Add `systemd.unified_cgroup_hierarchy=1` to kernel cmdline or use a supported OS image |
| `etcd cluster is unavailable` | etcd failed to start | Check disk space: `df -h /var/lib/rancher` - etcd requires fast storage |
| `x509: certificate signed by unknown authority` | Custom CA not trusted | Re-run with `rke2_custom_root_ca_cert` set correctly |

---

## Additional server nodes fail to join

**Symptom:** `rke2-server2` or `rke2-server3` fails with connection refused or token mismatch.

**Steps:**

```bash
# On the FIRST server node - verify the token
cat /var/lib/rancher/rke2/server/node-token

# On the FAILING node - check the config
cat /etc/rancher/rke2/config.yaml

# Verify the bootstrap server is reachable on port 9345 (cluster join port):
# the server: URL in config.yaml, by default the bootstrap server's node IP
curl -k https://<bootstrap-server-node-ip>:9345/ping
```

**Common causes:**

- `server` URL in config points to wrong IP - nodes join at
  `rke2_server_join_address` when set, else at the bootstrap server's node IP
  (`node-ip` of its `rke2_server_nodes` entry, else `rke2_node_ip`), else its
  `ansible_host`; verify the one that applies
- Token mismatch - the token in `config.yaml` on additional nodes must match `node-token` on bootstrap server
- Firewall blocking port 9345 - ensure this port is open between server nodes

---

## Rejoin a rebuilt server

**Symptom:** a server was rebuilt (new disk or VM, same node name) and the
role run fails on it: `Enable and start RKE2 server (additional nodes)`
reports `Job for rke2-server.service failed`, or the restart handler reports
`node <node> did not become Ready after the restart`. `rke2-server` on the
rebuilt server keeps restarting, and its journal shows
`etcd cluster join failed: duplicate node name found, please use a unique name for this node`.
The cluster lists the old node as NotReady.

The role picks a server that holds etcd data as bootstrap server, so the
rebuilt server joins the running cluster. The cluster still knows the old
node, though, and its old etcd member blocks the join: RKE2 refuses a new
member whose node name an existing member already has. The old node password
secret (`<node>.node-password.rke2` in `kube-system`) does not block a
server: RKE2 only logs a `NodePasswordValidationFailed` warning event
(`hash does not match`) and keeps the stale secret. Remove the old node
first, from a healthy server:

```bash
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml PATH=$PATH:/var/lib/rancher/rke2/bin

# 1. Delete the old node. RKE2 then deletes its node password secret and
#    removes its etcd member, within seconds.
kubectl delete node <node>

# 2. Check the node password secret is gone ("NotFound"); delete it if not.
kubectl -n kube-system get secret <node>.node-password.rke2
kubectl -n kube-system delete secret <node>.node-password.rke2

# 3. Check the old etcd member is gone (etcdctl in the etcd pod of this
#    server, etcd-<node name of this server>).
kubectl -n kube-system exec etcd-<healthy-server> -- etcdctl \
  --cacert /var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert /var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key /var/lib/rancher/rke2/server/tls/etcd/server-client.key \
  member list
# If the old node is still listed, run the same command with
# "member remove <id>" (the ID in the first column) instead of "member list".
```

Then run the role again. Once the old member is gone, a rebuilt server
whose `rke2-server` kept restarting joins by itself; the role run still
finishes its setup. A failed join leaves an empty `server/db/etcd` on the
rebuilt server; the role does not count it as etcd data (only
`server/db/etcd/member/wal`), so the rebuilt server does not become the
bootstrap server.

When the rebuilt server was the bootstrap server (the first server in
`server_nodes` that holds data), the run that rejoins it picks another
server, which loses its `server:` key and restarts once; the rebuilt server
starts and restarts once. The next run moves the bootstrap server back to the
rebuilt server, which restarts those two servers once more, one at a time
(see the README, "bootstrap server"). Set `rke2_bootstrap_server` to a server
that was not rebuilt to keep it in place.

The paths assume the default `rke2_data_dir` (`/var/lib/rancher/rke2`).
Remove one server at a time: a three-server cluster keeps its etcd quorum
with one server missing, not with two.

---

## Agent nodes fail to join

**Symptom:** Agent service starts but node does not appear in `kubectl get nodes`.

```bash
# On agent node
journalctl -u rke2-agent -f
cat /etc/rancher/rke2/config.yaml
```

**Common causes:**

- Port 9345 blocked between agent and server nodes
- Wrong VIP address in `server` URL - if using VIP, ensure it is reachable from agents
- Token mismatch - token must match the bootstrap server's `node-token`

---

## kube-vip VIP not reachable

**Symptom:** VIP address (`rke2_vip_address`) does not respond to ping or API requests.

**Steps:**

```bash
# Check kube-vip pod is running (run on a server node)
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
/var/lib/rancher/rke2/bin/kubectl get pods -n kube-system -l app.kubernetes.io/name=kube-vip

# Check kube-vip logs
/var/lib/rancher/rke2/bin/kubectl logs -n kube-system -l app.kubernetes.io/name=kube-vip

# Verify kube-vip manifest exists
ls -la /var/lib/rancher/rke2/server/manifests/kube-vip.yml

# Check which node owns the VIP
ip addr show | grep <vip-address>
```

**Common causes:**

- Wrong `rke2_vip_interface` - must match the interface name on server nodes (check with `ip link`)
- VIP address already in use on the network - choose a free IP in the same subnet
- kube-vip manifest not deployed - the role writes it on every server node in `server_nodes`; check that the node is in that group and that `rke2_vip_manager` is `kubevip`

---

## kubectl cannot connect to API server

**Symptom:** `kubectl get nodes` returns `connection refused` or `i/o timeout`.

```bash
# Verify API server is listening
ss -tlnp | grep 6443

# Test locally on server node
curl -k https://127.0.0.1:6443/version

# Test via VIP (if HA)
curl -k https://<vip-address>:6443/version
```

**If using downloaded kubeconfig**, update the server address:

```bash
kubectl config set-cluster default \
  --server=https://<vip-or-server-ip>:6443 \
  --kubeconfig ~/.kube/rke2.yaml
```

---

## Certificate errors

**Symptom:** `x509: certificate is valid for ..., not <your-address>` when connecting.

**Cause:** The IP or hostname you are connecting through is not in the TLS SAN list.

**Fix:** Add the address to `rke2_tls_san` and re-run the playbook:

```yaml
rke2_tls_san:
  - "10.0.0.100"       # VIP
  - "rke2.example.com" # DNS name
```

> The VIP is added automatically when `rke2_vip_enabled: true` - no need to list it manually.

**Symptom:** Certificates are expiring.

```bash
# Check cert expiry on server node
for cert in /var/lib/rancher/rke2/server/tls/*.crt; do
  echo "$cert: $(openssl x509 -in $cert -noout -enddate 2>/dev/null)"
done
```

Enable automatic rotation: set `rke2_cert_rotation_enabled: true` and re-run.

---

## Air-gapped install fails

**Symptom:** Install script not found or download fails on target nodes.

**Check:**

```bash
# Verify script was copied
ls -la /tmp/rke2-install.sh
```

**Common causes:**

- Controller has no internet access and `rke2_airgapped: true` - pre-download the script:
  ```bash
  mkdir -p rke2-airgap-files
  curl -sfL https://get.rke2.io -o rke2-airgap-files/rke2-install.sh
  chmod +x rke2-airgap-files/rke2-install.sh
  ```
- The install script requires RKE2 artifacts - configure a private registry via `rke2_private_registries_config`

---

## Nodes stuck in NotReady

**Symptom:** `kubectl get nodes` shows nodes in `NotReady` state.

```bash
# Check node conditions
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
/var/lib/rancher/rke2/bin/kubectl describe node <node-name>

# Check CNI pods
/var/lib/rancher/rke2/bin/kubectl get pods -n kube-system
```

**Common causes:**

- CNI not initialized yet - wait 2-3 minutes after first start
- Wrong CNI configured - verify `rke2_cni` matches what was specified at cluster init (changing CNI requires full cluster re-install)
- Network interface issue - check `rke2_vip_interface` is correct

---

## Useful commands reference

```bash
# --- Service management ---
systemctl status rke2-server
systemctl status rke2-agent
journalctl -u rke2-server -f
journalctl -u rke2-agent -f

# --- Cluster access (on server node) ---
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
alias kubectl=/var/lib/rancher/rke2/bin/kubectl

kubectl get nodes
kubectl get pods -A
kubectl get events -A --sort-by='.lastTimestamp'

# --- etcd health ---
/var/lib/rancher/rke2/bin/kubectl -n kube-system exec etcd-<server-name> -- \
  etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key

# --- RKE2 data directories ---
# Logs:    /var/log/pods/
# Config:  /etc/rancher/rke2/
# Data:    /var/lib/rancher/rke2/
# Token:   /var/lib/rancher/rke2/server/node-token
```
