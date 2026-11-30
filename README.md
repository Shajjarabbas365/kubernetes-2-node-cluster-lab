# Kubernetes 2-Node Cluster Lab (VirtualBox + kubeadm)

A hands-on lab where I built a real Kubernetes cluster from scratch on my own laptop using VirtualBox, Ubuntu Server and `kubeadm`, then deployed a web app on it and tested self-healing and scaling.

This is a **learning lab**, not a production setup.

## What I built

| Item | Value |
|---|---|
| Nodes | 1 control plane (`master`) + 1 worker (`worker1`) |
| OS | Ubuntu Server 26.04.1 LTS |
| Kubernetes | v1.37.3 (installed with `kubeadm`) |
| Container runtime | containerd 2.2.2 |
| Network plugin (CNI) | Flannel |
| Virtualization | Oracle VirtualBox |
| Each VM | 2 vCPU, 2 GB RAM, 10 GB disk |

## Architecture

```
Windows laptop (8 GB RAM)
 |
 +-- VirtualBox Host-only network 192.168.56.0/24
      |
      +-- master  (192.168.56.10)  control plane: API server, etcd, scheduler, controller manager
      |
      +-- worker1 (192.168.56.11)  runs the app pods

Each VM also has a NAT adapter for internet access.
Pod network: 10.244.0.0/16 (Flannel)
```

## Why two network adapters?

VirtualBox NAT gives every VM the same IP (`10.0.2.15`), which breaks a Kubernetes cluster. So each VM has:

- **Adapter 1 (NAT):** internet access only
- **Adapter 2 (Host-only):** fixed IP used by the cluster and by my laptop

## Steps I followed (summary)

1. **Create the VM** in VirtualBox and install Ubuntu Server. Add a Host-only adapter and set a fixed IP with netplan.
2. **Connect over SSH** from Windows PowerShell, so I can copy and paste commands.
3. **Prepare the node** (on every machine):
   ```bash
   sudo swapoff -a && sudo sed -i '/ swap / s/^/#/' /etc/fstab
   sudo modprobe overlay && sudo modprobe br_netfilter
   # enable ip_forward and bridge-nf-call settings with sysctl
   sudo apt install -y containerd
   # set SystemdCgroup = true in /etc/containerd/config.toml
   sudo apt install -y kubelet kubeadm kubectl
   sudo apt-mark hold kubelet kubeadm kubectl
   echo 'KUBELET_EXTRA_ARGS=--node-ip=<HOST_ONLY_IP>' | sudo tee /etc/default/kubelet
   ```
4. **Clone the master** (VirtualBox linked clone) to create `worker1`, then give the clone its own hostname, machine-id and IP.
5. **Initialize the control plane** (on master):
   ```bash
   sudo kubeadm init --apiserver-advertise-address=192.168.56.10 --pod-network-cidr=10.244.0.0/16
   mkdir -p $HOME/.kube && sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
   sudo chown $(id -u):$(id -g) $HOME/.kube/config
   ```
6. **Install the network plugin** (Flannel), forcing it to use the host-only interface with `--iface=enp0s8`.
7. **Join the worker** (on worker1):
   ```bash
   sudo kubeadm join 192.168.56.10:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
   ```
8. **Deploy an app** (on master):
   ```bash
   kubectl create deployment my-web --image=nginx --replicas=2
   kubectl expose deployment my-web --type=NodePort --port=80
   ```

## Results

Both nodes are `Ready`, all system pods are `Running`, and the nginx app opens in the browser from my laptop.

| | Screenshot |
|---|---|
| Both VMs running in VirtualBox | ![VMs](screenshots/01-virtualbox-vms.png) |
| Nodes Ready | ![Nodes](screenshots/02-nodes-ready.png) |
| Pods and services | ![Pods](screenshots/03-pods-and-services.png) |
| App in the browser (NodePort 30292) | ![nginx](screenshots/04-nginx-in-browser.png) |

### Tests I ran

- **Self-healing:** deleted one pod with `kubectl delete pod ...` and Kubernetes created a new one within a second.
- **Scaling:** scaled the deployment from 2 to 4 replicas with one command, then back to 2 (`kubectl scale deployment my-web --replicas=4`).
- **Access from outside the cluster:** a NodePort service made the app reachable on `http://192.168.56.10:30292`.

## Part 2: YAML, rolling update and rollback

After the first app worked, I redeployed it the proper way, with a YAML file (`web.yaml`) that holds a Deployment and a NodePort Service (port 30080).

```bash
kubectl apply -f web.yaml                       # create from the file
sed -i 's/replicas: 2/replicas: 3/' web.yaml    # change the file...
kubectl apply -f web.yaml                       # ...and Kubernetes fixes only the difference
```

- **Rolling update:** changed the image from `nginx` to `nginx:alpine` in the file and ran `kubectl apply`. Kubernetes replaced the pods one by one and the site stayed up (`kubectl rollout status deployment yaml-web`).
- **Rollback:** ran `kubectl rollout undo deployment yaml-web` and the previous version came back the same way.
- **Resource requests:** each pod asks for `cpu: 50m` and `memory: 64Mi`, so the scheduler can place pods properly on small VMs.

I also shut the cluster down and started it again after two days. Both nodes came back `Ready` and the app was running again without any extra work.

## Part 3: Core Kubernetes concepts (6 topics)

After Parts 1 and 2, I practised six core ideas, one small experiment each. All six ran on the same 2-node cluster. Every screenshot below is a real terminal from my master node. The YAML files are in the [`manifests/`](manifests/) folder.

### Topic 1: ConfigMap and Secret

**What it is:** a ConfigMap keeps normal settings outside the container image, and a Secret keeps sensitive values the same way.

```bash
kubectl apply -f manifests/config.yaml        # ConfigMap app-config + Secret app-secret
kubectl apply -f manifests/config-pod.yaml    # busybox pod that reads both
kubectl exec config-demo -- env               # check the environment variables
kubectl describe secret app-secret            # does NOT show the value
```

**What I saw:** the busybox pod read `APP_MODE=learning` and `APP_COLOR=blue` from the ConfigMap and `DB_PASSWORD` from the Secret as environment variables. `kubectl describe secret` shows only `DB_PASSWORD: 12 bytes`.

**Lesson:** a Secret is only base64, not encryption. Real protection comes from RBAC and from keeping secrets out of git. (`k8s-demo-123` is a demo value, not a real password.)

| | Screenshot |
|---|---|
| ConfigMap and Secret in a pod | ![ConfigMap and Secret](screenshots/t1-configmap-secret.png) |

### Topic 2: Namespaces

**What it is:** a namespace is a separate "room" inside one cluster, so the same names can be used twice.

```bash
kubectl create namespace dev
kubectl create namespace test
kubectl create deployment web --image=nginx -n dev
kubectl create deployment web --image=nginx -n test
kubectl get pods -n dev
kubectl delete namespace dev
```

**What I saw:** a Deployment called `web` ran in both `dev` and `test` with no clash. After `kubectl delete namespace dev`, everything inside it was gone (`No resources found in dev namespace`).

| | Screenshot |
|---|---|
| Same name in dev and test, then dev deleted | ![Namespaces](screenshots/t2-namespaces.png) |

### Topic 3: Health checks (readiness and liveness probes)

**What it is:** a readiness probe tells Kubernetes when a pod can receive traffic, and a liveness probe tells it when a container is stuck and must be restarted.

```bash
kubectl apply -f manifests/probe-pod.yaml
kubectl expose pod probe-demo --port=80 -n test
kubectl get pod,endpoints probe-demo -n test
kubectl exec probe-demo -n test -- touch /usr/share/nginx/html/ready       # make readiness pass
kubectl exec probe-demo -n test -- rm /usr/share/nginx/html/index.html     # make liveness fail
```

**What I saw:**

1. Readiness failed (`/ready` did not exist): the pod was `Running` but `0/1`, and the Service had no endpoints.
2. After I created the `/ready` file, the pod became `1/1` and an endpoint appeared (`10.244.1.33:80`).
3. After I deleted `index.html`, liveness failed and Kubernetes restarted the container (`RESTARTS 1`).

| | Screenshot |
|---|---|
| Readiness and liveness probes | ![Health checks](screenshots/t3-probes.png) |

### Topic 4: Resource limits and ResourceQuota

**What it is:** a limit caps what one container may use, and a ResourceQuota caps what a whole namespace may use.

```bash
kubectl apply -f manifests/limit-pod.yaml                    # memory limit 30Mi, app tries to use 60MB
kubectl describe pod limit-demo -n test                      # Last State: OOMKilled
kubectl create quota test-quota --hard=pods=3 -n test        # at most 3 pods in this namespace
kubectl scale deployment web --replicas=5 -n test
kubectl describe replicaset -n test                          # shows "exceeded quota"
```

**What I saw:**

- The pod with a 30Mi memory limit tried to use 60MB and was `OOMKilled` (Exit Code 137).
- With the quota set to 3 pods, scaling `web` to 5 replicas got stuck at `3/5`, with the error `exceeded quota: test-quota`.

| | Screenshot |
|---|---|
| OOMKilled and quota exceeded | ![Resource limits](screenshots/t4-limits.png) |

### Topic 5: Persistent storage (PV and PVC)

**What it is:** a PersistentVolume (PV) is a piece of storage, and a PersistentVolumeClaim (PVC) is a pod's request for it. The data stays when the pod is deleted.

```bash
kubectl apply -f manifests/storage.yaml        # PV (hostPath /mnt/k8s-demo, 1Gi) + PVC
kubectl get pv,pvc                             # both Bound
kubectl apply -f manifests/storage-pod.yaml    # writes /data/notes.txt
kubectl delete pod storage-demo
kubectl apply -f manifests/storage-pod.yaml    # new pod, same data
```

**What I saw:** the PV and PVC became `Bound`. The first pod wrote a line to `/data/notes.txt`. I deleted the pod and created a new one, and the old line was still there.

**Note:** `hostPath` stores data on one node's disk, so I pinned the pod to `worker1` with a `nodeSelector`. This is fine for learning, but it is not how real clusters store data.

| | Screenshot |
|---|---|
| Data still there after a new pod | ![Persistent storage](screenshots/t5-storage.png) |

### Topic 6: Ingress with Traefik

**What it is:** an Ingress lets one entry point send traffic to different Services based on the URL path.

`ingress-nginx` was retired by Kubernetes SIG Network in March 2026, so I used **Traefik v3.8.0**, installed with Helm:

```bash
helm install traefik traefik/traefik --namespace traefik --create-namespace \
  --set service.spec.type=NodePort --set ports.web.nodePort=30081

kubectl apply -f manifests/ingress-demo.yaml     # 2 apps + 2 Services + 1 Ingress
curl http://192.168.56.10:30081/app1             # Hello from app1
curl http://192.168.56.10:30081/app2             # Hello from app2
```

(The new chart rejects `service.type`. It needs `service.spec.type`.)

**What I saw:** two `hashicorp/http-echo` apps sit behind one Ingress. `/app1` answers `Hello from app1` and `/app2` answers `Hello from app2`, both through the single port `30081`.

| | Screenshot |
|---|---|
| One port (30081), two apps | ![Ingress with Traefik](screenshots/t6-ingress.png) |

### The `manifests/` folder

| File | What it does |
|---|---|
| `web.yaml` | Part 2: Deployment `yaml-web` (3 replicas, `nginx:alpine`, cpu 50m / memory 64Mi requests) and NodePort Service on 30080 |
| `config.yaml` | ConfigMap `app-config` and Secret `app-secret` (demo value only) |
| `config-pod.yaml` | busybox pod that reads the ConfigMap and the Secret as environment variables |
| `probe-pod.yaml` | nginx pod in `test` with a readiness probe (`/ready`) and a liveness probe (`/`) |
| `limit-pod.yaml` | pod in `test` with a 30Mi memory limit that tries to use 60MB (gets OOMKilled) |
| `storage.yaml` | PersistentVolume (hostPath `/mnt/k8s-demo`, 1Gi) and PersistentVolumeClaim |
| `storage-pod.yaml` | pod pinned to `worker1` that writes `/data/notes.txt` on the claimed volume |
| `ingress-demo.yaml` | two http-echo apps, two Services and one Ingress (`/app1`, `/app2`) for Traefik |

The namespaces (`dev`, `test`), the `web` Deployments and the `test-quota` ResourceQuota were created with `kubectl` commands, so they have no file here.

Copying the files from the master node to my laptop with `scp`:

| | Screenshot |
|---|---|
| The manifests folder on the master node | ![manifests folder](screenshots/t7-manifests.png) |

## Problems I ran into and how I fixed them

| Problem | Fix |
|---|---|
| Could not log in to the VM (unattended install, unknown password) | Booted into GRUB, added `init=/bin/bash` to the kernel line, and reset the password with `passwd` |
| Could not paste into the VirtualBox window | Installed OpenSSH server and connected from PowerShell with `ssh` |
| `kubeadm init` failed: RAM 1642 MB is less than the minimum 1700 MB | Re-ran with `--ignore-preflight-errors=Mem` (fine for a lab) |
| Both VMs have the same NAT IP (`10.0.2.15`) | Added a Host-only adapter with fixed IPs and set `--node-ip` for kubelet |
| Flannel could pick the wrong network interface | Added `--iface=enp0s8` to the Flannel DaemonSet arguments |
| Cloned VM looked identical to the master | Changed hostname, regenerated machine-id, set a new IP, and used new MAC addresses |
| `helm install traefik` failed with a schema error | The new chart rejects `service.type`. I used `--set service.spec.type=NodePort` instead |
| `curl` to Traefik failed right after install | The Traefik image pull took about 93 seconds on the 2 GB VMs. It worked once the pod was `Running` |

## What I learned

- What the control plane, worker nodes, kubelet, containerd and CNI each do
- How `kubeadm init` and `kubeadm join` build a cluster
- Why swap must be off and why `SystemdCgroup = true` matters
- Pods, Deployments and Services (NodePort), plus self-healing and scaling
- How to debug networking issues in a multi-VM lab
- A ConfigMap holds settings and a Secret holds sensitive values, but a Secret is only base64. RBAC and keeping secrets out of git are what protect it
- Namespaces let me reuse the same names, and deleting a namespace deletes everything inside it
- Readiness decides if a pod gets traffic, liveness decides if a container is restarted
- Limits stop one container from taking too much (OOMKilled), and a ResourceQuota stops a namespace from taking too much
- A PV and PVC keep data after a pod is deleted
- One Ingress can serve many apps through one port, and the tools around Kubernetes change fast (`ingress-nginx` was retired)

## Limitations

- This is a learning lab, **not production**
- One control plane node (no high availability)
- Tiny resources (2 GB RAM per node), so I ignored one RAM pre-flight check
- A Secret here is only base64. The password in the demo (`k8s-demo-123`) is a fake value
- `hostPath` storage lives on one node only
- No monitoring, autoscaling, RBAC or network policies yet

## Next steps

- Autoscaling (HPA)
- Monitoring (Prometheus and Grafana)
- RBAC and network policies
- Helm charts (writing my own)
- CI/CD
- Practice on a managed cluster (EKS, AKS or GKE)
