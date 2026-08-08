# Kubernetes node setup (kubeadm + CRI-O)

Single-node kubeadm cluster using **CRI-O** as the container runtime (podman-family, OCI-compliant — podman itself doesn't implement the CRI, so CRI-O is used to satisfy that requirement).

Verified on: Debian GNU/Linux 13 (trixie), amd64, 6 cores / 39GB RAM. Example target: `lab-pc` (see [targets/lab-pc](targets/lab-pc)).

- Kubernetes: v1.36.3
- CRI-O: v1.36.2
- CNI: Cilium 1.19.5 (via cilium-cli v0.19.7)

## 1. Prereqs — disable swap, kernel modules, sysctl

```bash
sudo swapoff -a
sudo sed -i.bak '/\sswap\s/ s/^/#/' /etc/fstab

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

## 2. CRI-O — install from static binary, NOT apt

> CRI-O's `pkgs.k8s.io` apt repo (`addons:/cri-o:/stable:/...`) is currently signed with a v3 OpenPGP signature that Debian 13's stricter `sqv` verifier rejects:
> `Policy rejected packet type ... Signature Packet v3 is not considered secure since 2026-02-01`.
> Kubernetes' own `core` repo is unaffected — only the `addons:/cri-o` repo is broken. Workaround: install CRI-O from its static release bundle (published on GCS, not GitHub release assets — check the release notes body on the GitHub release page for the download links).

```bash
curl -fsSLO https://storage.googleapis.com/cri-o/artifacts/cri-o.amd64.v1.36.2.tar.gz
curl -fsSLO https://storage.googleapis.com/cri-o/artifacts/cri-o.amd64.v1.36.2.tar.gz.sha256sum
sha256sum -c cri-o.amd64.v1.36.2.tar.gz.sha256sum
tar xzf cri-o.amd64.v1.36.2.tar.gz && cd cri-o

# must run with bash — its shebang breaks under dash/sh
sudo bash ./install

sudo systemctl daemon-reload
sudo systemctl enable --now crio
```

## 3. kubeadm / kubelet / kubectl

The `pkgs.k8s.io/core` apt repo works fine (signature issue above is limited to the `addons` repo).

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.36/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update && sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

echo 'KUBELET_EXTRA_ARGS=--container-runtime-endpoint=unix:///var/run/crio/crio.sock' | sudo tee /etc/default/kubelet
sudo systemctl enable kubelet
```

## 4. Bootstrap the cluster

```bash
sudo kubeadm init \
  --cri-socket unix:///var/run/crio/crio.sock \
  --apiserver-advertise-address=<NODE_IP> \
  --pod-network-cidr=10.244.0.0/16 \
  --node-name <NODE_NAME>

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## 5. Install CNI (Cilium)

```bash
curl -fsSLO https://github.com/cilium/cilium-cli/releases/download/v0.19.7/cilium-linux-amd64.tar.gz
sudo tar xzvfC cilium-linux-amd64.tar.gz /usr/local/bin

cilium install --set ipam.mode=kubernetes --set kubeProxyReplacement=false
cilium status --wait
```

## 6. Allow scheduling on the single node

kubeadm taints the control-plane node `NoSchedule` by default. For a single-node lab cluster, remove it so workloads can run:

```bash
kubectl taint nodes <NODE_NAME> node-role.kubernetes.io/control-plane:NoSchedule-
```

## 7. Verify

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl run test-nginx --image=nginx:alpine --restart=Never
kubectl get pod test-nginx -o wide
kubectl delete pod test-nginx
```

## Export kubeconfig for remote use

```bash
scp <user>@<NODE_IP>:.kube/config ./targets/<node-name>.kubeconfig
```

The `server:` field in `admin.conf` already points at `--apiserver-advertise-address`, so it works as-is from another machine on the same network. This file grants full cluster-admin access — treat it like a credential (see [targets/lab-pc.kubeconfig](targets/lab-pc.kubeconfig)).
