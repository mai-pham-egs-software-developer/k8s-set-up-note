# Rancher on lab-pc (via Helm)

Rancher deployed onto the lab-pc kubeadm+CRI-O cluster (see [../../set-up.md](../../set-up.md)) to provide a UI for viewing/managing it.

- Rancher: v2.14.3
- cert-manager: v1.21.1
- ingress-nginx: chart default (NodePort, not hostNetwork — see below)
- Access: `https://rancher.192-168-100-245.sslip.io:30443/` (bootstrap password set at install time, not recorded here — see [helm/rancher-values.yaml](helm/rancher-values.yaml))

## Prerequisite: Rancher requires k8s < 1.36

The Rancher chart (even latest, 2.14.3) hard-blocks via `kubeVersion: < 1.36.0-0`. lab-pc was originally built on k8s v1.36.3 (see [set-up.md](../../set-up.md)) — had to reset and rebuild the cluster on **v1.35.7** (the newest version Rancher's chart allows) before Rancher would install at all.

```bash
# on lab-pc, as root
kubeadm reset -f --cri-socket unix:///var/run/crio/crio.sock
rm -rf /etc/cni/net.d /var/lib/cni /var/lib/etcd

apt-mark unhold kubelet kubeadm kubectl
apt-get install -y --allow-downgrades --allow-change-held-packages \
  kubelet=1.35.7-1.1 kubeadm=1.35.7-1.1 kubectl=1.35.7-1.1
apt-mark hold kubelet kubeadm kubectl
# NOTE: apt-get install without pinned version numbers will NOT downgrade
# already-installed newer packages even with --allow-downgrades — you must
# pin the exact version string as above.

kubeadm init --cri-socket unix:///var/run/crio/crio.sock \
  --apiserver-advertise-address=<NODE_IP> --pod-network-cidr=10.244.0.0/16 --node-name lab-pc
# ...then re-run the kubeconfig export + cilium install + untaint steps from set-up.md
```

**Gotcha:** after `rm -rf /etc/cni/net.d`, CRI-O keeps a stale inotify watch on the deleted directory inode and never notices the new CNI conflist Cilium writes into the recreated directory — the node sits `NotReady` forever with `no CNI configuration file in /etc/cni/net.d`. Fix: `systemctl restart crio` after Cilium is installed. Restarting kubelet alone does NOT fix it (kubelet just relays CRI-O's own reported network status for CRI runtimes).

## Install steps

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update

# 1. ingress-nginx (NodePort — see gotcha below)
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  -f helm/ingress-nginx-values.yaml --wait

# 2. cert-manager
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  -f helm/cert-manager-values.yaml --wait

# 3. rancher
helm install rancher rancher-stable/rancher \
  --namespace cattle-system --create-namespace \
  -f helm/rancher-values.yaml \
  --set bootstrapPassword=<your-password> --wait

# 4. fix ingress class + MKNOD (see gotchas below)
kubectl patch ingressclass nginx -p \
  '{"metadata":{"annotations":{"ingressclass.kubernetes.io/is-default-class":"true"}}}'
kubectl -n cattle-system patch ingress rancher --type=merge -p '{"spec":{"ingressClassName":"nginx"}}'
kubectl -n cattle-system patch deployment rancher --type=json -p "$(cat helm/rancher-mknod-patch.json)"
```

## Gotchas hit along the way

1. **hostNetwork port conflict** — lab-pc already runs the untouched Debian-default Apache2 on port 80 (enabled at boot, nobody's using it, just never removed). ingress-nginx's usual `controller.hostNetwork=true` single-node pattern collides with it (`port 80 is already in use`). Fixed by using `NodePort` instead (30080/30443) — see [helm/ingress-nginx-values.yaml](helm/ingress-nginx-values.yaml). Didn't touch Apache2 since it wasn't ours to remove without asking.

2. **Ingress not routing (404)** — the rancher chart's Ingress object is created with no `ingressClassName`, and ingress-nginx 1.9+ ignores Ingresses without a matching class by default. Fixed by marking `nginx` as the cluster-default IngressClass and patching the existing Ingress object directly (see step 4 above).

3. **`sslip.io` wildcard hostname doesn't resolve on this LAN** — the router (`AP-AX3000CV2-8617.lan`) has DNS-rebinding protection that silently drops DNS answers pointing at private/RFC1918 addresses. `sslip.io` itself resolves fine; `rancher.192-168-100-245.sslip.io` (which resolves to the private IP `192.168.100.245`) does not. **Workaround: add a hosts-file entry on your client machine** (requires admin):
   ```
   192.168.100.245  rancher.192-168-100-245.sslip.io
   ```
   On Windows: `C:\Windows\System32\drivers\etc\hosts`, edited via Notepad "Run as administrator". Without this, only `curl --resolve rancher.192-168-100-245.sslip.io:30443:192.168.100.245 ...` (or another DNS-override trick) reaches it.

4. **Rancher crash-loops with `[FATAL] error running the jail command: exit status 2`** — this is the real Rancher-on-CRI-O incompatibility, distinct from the k8s version gate. Rancher's startup (`/usr/bin/jailer.sh`) uses `tar`/`mknod` to populate a jail directory with device nodes (`/dev/null`, `/dev/zero`, etc.) for its embedded kubectl-shell/node-driver sandbox. This needs `CAP_MKNOD`. **CRI-O's default container capability set does not include `MKNOD`** (Docker's default set does, which is why this isn't an issue on the Docker/RKE2 installs Rancher is normally validated against). Diagnosed by exec'ing a debug pod running the same image and manually invoking `jailer.sh` with different `securityContext` combos — AppArmor-unconfined and seccomp-unconfined did *not* fix it; adding just `capabilities.add: [MKNOD]` did (confirmed exit 0). Chart has no values.yaml knob for this, so it's applied as a direct Deployment patch (see [helm/rancher-mknod-patch.json](helm/rancher-mknod-patch.json)) rather than a `--set`.

## Access

- URL: `https://rancher.192-168-100-245.sslip.io:30443/` (add the hosts-file entry above first, or use `curl --resolve` for one-off checks)
- First-login password: the `bootstrapPassword` value passed at install time (not stored in this repo — see the warning in [helm/rancher-values.yaml](helm/rancher-values.yaml))
