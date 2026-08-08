# k8s-set-up-note

Notes and configs for setting up Kubernetes nodes (kubeadm + CRI-O).

## File map

| Path | Purpose |
|---|---|
| [set-up.md](set-up.md) | Step-by-step guide to bootstrap a node: prereqs, CRI-O install, kubeadm/kubelet/kubectl, cluster init, Cilium CNI, verification. |
| `targets/<node-name>` | SSH connection info for a target machine (host, port, username, password). |
| `targets/<node-name>.kubeconfig` | Exported kubeconfig for that node's cluster — grants full cluster-admin access. |
| [tools/rancher/](tools/rancher/note.md) | Rancher-via-Helm install notes and values files for viewing/managing a target cluster's UI. |

Each target machine gets one `targets/<node-name>` file and, once its cluster is up, one `targets/<node-name>.kubeconfig` file alongside it.

⚠️ `targets/*` files contain live credentials (SSH passwords, cluster-admin kubeconfigs). Treat this repo as sensitive — do not push it to a shared/public remote without addressing that.
