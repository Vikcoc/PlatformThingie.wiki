# Install Kubernetes
I used [Kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/).

## Take care
The container runtime is separate.\
I used [Containered](https://github.com/containerd/containerd/blob/main/docs/getting-started.md).

## If you only have one node
kubectl taint node <control-plane-node-name> node-role.kubernetes.io/control-plane:NoSchedule-
