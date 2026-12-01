# Multi CP

### Create Server Template Experimental

```bash

multipass launch --name flowgrait-k8s-lb --memory 2GB --cpus 2 --disk 20GB devel

multipass launch --name flowgrait-k8s-template --memory 4GB --cpus 2 --disk 20GB devel

multipass shell flowgrait-k8s-template

```

#### Install Prerequisites 

##### Set alt-version

```bash

ALT_VERSION="yes"

```


```bash
if [ "$ALT_VERSION" = "yes" ]; then
    read -p "Version: " K8S_VERSION
else
    K8S_VERSION=$(curl -fsSL https://dl.k8s.io/release/stable.txt | sed 's/^v//; s/\.[0-9]*$//')
fi



sudo apt update && sudo apt upgrade -y

sudo apt install tree -y

cat << EOF | sudo tee /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF

cat << EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab

sudo modprobe overlay
sudo modprobe br_netfilter
sudo sysctl --system


for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove -y ; done

sudo apt-get install -y ca-certificates curl gpg apt-transport-https

sudo mkdir -p -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc


echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu noble stable" | sudo tee /etc/apt/sources.list.d/docker.list


sudo apt-get update

sudo apt-get install -y containerd.io

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd


curl -fsSL https://pkgs.k8s.io/core:/stable:/v${K8S_VERSION}/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v${K8S_VERSION}/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update

sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl


curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh

echo "source <(helm completion bash)" >> ~/.bashrc
source ~/.bashrc

sudo systemctl enable --now kubelet
sudo kubeadm config images pull


exit

```

### Stop Template

```bash

multipass stop flowgrait-k8s-template

```

### Create Servers from Template

```bash

multipass info worker1-flowgrait-k8s >/dev/null 2>&1 && multipass delete worker1-flowgrait-k8s --purge
multipass info control-plane1-flowgrait-k8s >/dev/null 2>&1 && multipass delete control-plane1-flowgrait-k8s --purge
multipass info control-plane2-flowgrait-k8s >/dev/null 2>&1 && multipass delete control-plane2-flowgrait-k8s --purge
multipass info control-plane3-flowgrait-k8s >/dev/null 2>&1 && multipass delete control-plane3-flowgrait-k8s --purge


multipass clone --name control-plane1-flowgrait-k8s flowgrait-k8s-template
multipass clone --name control-plane2-flowgrait-k8s flowgrait-k8s-template
multipass clone --name control-plane3-flowgrait-k8s flowgrait-k8s-template

multipass clone --name worker1-flowgrait-k8s flowgrait-k8s-template

multipass set local.control-plane1-flowgrait-k8s.memory=2G
multipass set local.control-plane2-flowgrait-k8s.memory=2G
multipass set local.control-plane3-flowgrait-k8s.memory=2G

multipass set local.worker1-flowgrait-k8s.memory=6G

multipass start control-plane1-flowgrait-k8s control-plane2-flowgrait-k8s control-plane3-flowgrait-k8s worker1-flowgrait-k8s


```

### Take snapshot

```bash
multipass stop worker1-flowgrait-k8s control-plane1-flowgrait-k8s control-plane2-flowgrait-k8s control-plane3-flowgrait-k8s flowgrait-k8s-lb

multipass info control-plane1-flowgrait-k8s.clean >/dev/null 2>&1 && multipass delete control-plane1-flowgrait-k8s.clean --purge
multipass info control-plane2-flowgrait-k8s.clean >/dev/null 2>&1 && multipass delete control-plane2-flowgrait-k8s.clean --purge
multipass info control-plane3-flowgrait-k8s.clean >/dev/null 2>&1 && multipass delete control-plane3-flowgrait-k8s.clean --purge
multipass info flowgrait-k8s-lb.clean >/dev/null 2>&1 && multipass delete flowgrait-k8s-lb.clean --purge

multipass info worker1-flowgrait-k8s.clean >/dev/null 2>&1 && multipass delete worker1-flowgrait-k8s.clean --purge

multipass snapshot --name clean control-plane1-flowgrait-k8s
multipass snapshot --name clean control-plane2-flowgrait-k8s
multipass snapshot --name clean control-plane3-flowgrait-k8s
multipass snapshot --name clean flowgrait-k8s-lb

multipass snapshot --name clean worker1-flowgrait-k8s

multipass start control-plane1-flowgrait-k8s control-plane2-flowgrait-k8s control-plane3-flowgrait-k8s worker1-flowgrait-k8s flowgrait-k8s-lb

```

### Restore snapshot

```bash
multipass stop worker1-flowgrait-k8s control-plane1-flowgrait-k8s control-plane2-flowgrait-k8s control-plane3-flowgrait-k8s flowgrait-k8s-lb

multipass restore --destructive control-plane1-flowgrait-k8s.clean
multipass restore --destructive control-plane2-flowgrait-k8s.clean
multipass restore --destructive control-plane3-flowgrait-k8s.clean
multipass restore --destructive worker1-flowgrait-k8s.clean
multipass restore --destructive flowgrait-k8s-lb.clean

multipass start control-plane1-flowgrait-k8s control-plane2-flowgrait-k8s control-plane3-flowgrait-k8s worker1-flowgrait-k8s flowgrait-k8s-lb

```

#### Restore LB only

```bash
multipass stop flowgrait-k8s-lb

multipass restore --destructive flowgrait-k8s-lb.clean

multipass start flowgrait-k8s-lb

```

### Setup LB

```bash
multipass shell flowgrait-k8s-lb

```

### 

```bash
set -euo pipefail

sudo apt-get update
sudo apt-get install -y haproxy

sudo cp -n /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.original

(
    set -e

    read -rp 'Control plane 1 IP: ' cp1
    read -rp 'Control plane 2 IP: ' cp2
    read -rp 'Control plane 3 IP: ' cp3

    octet='(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])'
    for ip in "$cp1" "$cp2" "$cp3"; do
        if [[ ! $ip =~ ^($octet\.){3}$octet$ ]]; then
            printf 'Invalid IPv4 address: %s\n' "$ip" >&2
            exit 1
        fi
    done

    sudo tee /etc/haproxy/haproxy.cfg.new >/dev/null <<HAPROXY
global
    user haproxy
    group haproxy

defaults
    mode tcp
    timeout connect 5s
    timeout client 1h
    timeout server 1h

frontend kubernetes_api
    bind *:6443
    default_backend control_planes

backend control_planes
    balance roundrobin
    option tcp-check
    server cp1 ${cp1}:6443 check
    server cp2 ${cp2}:6443 check
    server cp3 ${cp3}:6443 check
HAPROXY

    sudo haproxy -c -f /etc/haproxy/haproxy.cfg.new
    sudo mv /etc/haproxy/haproxy.cfg.new /etc/haproxy/haproxy.cfg
    sudo systemctl restart haproxy
    sudo ss -ltnp 'sport = :6443'
)

```


### Setup CP1

#### Enter

```bash
multipass shell control-plane1-flowgrait-k8s

```

#### Init vars

```bash
read -rp 'Control plane 1 IP: ' CP1_IP
read -rp 'LB IP: ' LB_IP

POD_CIDR="192.168.0.0/16"
SERVICE_CIDR="10.96.0.0/12"
K8S_VERSION=$(kubeadm version -o short)

```

#### Init

```bash
cat > kubeadm-init.yaml <<EOF
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: "${CP1_IP}"
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: "${K8S_VERSION}"
controlPlaneEndpoint: "${LB_IP}:6443"
networking:
  podSubnet: "${POD_CIDR}"
  serviceSubnet: "${SERVICE_CIDR}"
EOF

sudo kubeadm config validate --config kubeadm-init.yaml &&
sudo kubeadm init --config kubeadm-init.yaml --upload-certs

```

### Configure kubectl

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# kubectl get nodes

## Completion
sudo apt-get install -y bash-completion
echo "source <(kubectl completion bash)" >> ~/.bashrc
source ~/.bashrc

```

### Install Calico Network

```bash
CALICO_VERSION=$(curl -fsSL https://api.github.com/repos/projectcalico/calico/releases/latest \
  | grep '"tag_name"' \
  | sed -E 's/.*"([^"]+)".*/\1/')

CALICO_URL="https://raw.githubusercontent.com/projectcalico/calico/${CALICO_VERSION}/manifests"

kubectl create -f "${CALICO_URL}/v3_projectcalico_org.yaml"
kubectl create -f "${CALICO_URL}/tigera-operator.yaml"

kubectl wait --for=condition=Established --timeout=120s \
    crd/installations.operator.tigera.io

cat > calico-installation.yaml <<EOF
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    bgp: Disabled
    ipPools:
      - cidr: "${POD_CIDR}"
        encapsulation: VXLAN
        natOutgoing: Enabled
        nodeSelector: all()
EOF

kubectl create -f calico-installation.yaml

```

### Print join commands for CP2,3 and Worker1

```bash
(
    set -euo pipefail

    read -rp 'Control plane 2 IP: ' CP2_IP
    read -rp 'Control plane 3 IP: ' CP3_IP

    CERT_KEY=$(sudo kubeadm certs certificate-key)

    sudo kubeadm init phase upload-certs --upload-certs \
        --certificate-key "$CERT_KEY" \
        --skip-certificate-key-print

    CP_JOIN=$(sudo kubeadm token create --ttl 30m \
        --print-join-command --certificate-key "$CERT_KEY")

    WORKER_JOIN=$(sudo kubeadm token create --ttl 30m \
        --print-join-command)

    printf '\nRun on CP2:\nsudo %s --apiserver-advertise-address %s --cri-socket unix:///run/containerd/containerd.sock\n' \
        "$CP_JOIN" "$CP2_IP"

    printf '\nRun on CP3:\nsudo %s --apiserver-advertise-address %s --cri-socket unix:///run/containerd/containerd.sock\n' \
        "$CP_JOIN" "$CP3_IP"

    printf '\nRun on worker1:\nsudo %s --cri-socket unix:///run/containerd/containerd.sock\n' \
        "$WORKER_JOIN"
)

```

### Checks

#### On CP1

```bash
kubectl config view --minify \
    -o jsonpath='{.clusters[0].cluster.server}{"\n"}'

kubectl get --raw='/readyz'
printf '\n'

kubectl -n kube-system rollout status deployment/coredns --timeout=2m

```

#### ETCD

```bash
kubectl -n kube-system exec etcd-control-plane1-flowgrait-k8s -- \
    etcdctl \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
    --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
    endpoint health --cluster

```

### Configure kubectl on parent server

```bash
multipass exec control-plane1-flowgrait-k8s -- sudo cat /etc/kubernetes/admin.conf > ./.kube/config

```

#### Stop cp1

```bash
multipass stop control-plane1-flowgrait-k8s

```

#### Check LB

```bash
multipass exec flowgrait-k8s-lb -- sudo journalctl -u haproxy -f

```


#### Start cp1

```bash
multipass start control-plane1-flowgrait-k8s

```

#### Debug pod

```bash

kubectl create namespace debug
kubectl run --namespace debug debug --image nginx


kubectl exec -it --namespace debug debug -- bash


kubectl delete namespace debug


```

### Cleanup

```bash

multipass delete --all --purge


```