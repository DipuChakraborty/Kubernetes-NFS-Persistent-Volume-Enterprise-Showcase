# 🚀 Kubernetes NFS Persistent Volume Enterprise Showcase

Production-style Kubernetes storage infrastructure project demonstrating shared persistent storage using NFS Server, PersistentVolume (PV), PersistentVolumeClaim (PVC), multi-replica NGINX deployment, and NodePort networking.


# 📌 Project Highlights

✅ Shared RWX Storage using NFS
✅ PersistentVolume + PersistentVolumeClaim
✅ Multi-Replica Kubernetes Deployment
✅ NodePort Networking
✅ Infrastructure-as-Code Manifests
✅ Kubernetes Troubleshooting Workflow
✅ Readiness & Liveness Probes
✅ Resource Requests & Limits
✅ Namespace Isolation



# Infrastructure Architecture

                                ┌──────────────────────────┐
                                │      NFS SERVER          │
                                │ 192.168.40.134           │
                                │ /srv/nfs/kubedata        │
                                └────────────┬─────────────┘
                                             │
                           Shared RWX Storage│
                                             │
                    ┌────────────────────────┴────────────────────────┐
                    │                                                 │
          ┌─────────▼──────────┐                          ┌───────────▼──────────┐
          │ Kubernetes Pod 1   │                          │ Kubernetes Pod 2     │
          │ NGINX Container    │                          │ NGINX Container      │
          │ Mounted NFS Volume │                          │ Mounted NFS Volume   │
          └─────────┬──────────┘                          └───────────┬──────────┘
                    │                                                 │
                    └─────────────────┬───────────────────────────────┘
                                      │
                          PersistentVolumeClaim
                                      │
                              PersistentVolume
                                      │
                               Kubernetes Cluster


#Repository Structure


kubernetes-nfs-persistent-volume-showcase/
│
├── README.md
│
├── manifests/
│   ├── namespace.yaml
│   ├── pv-nfs.yaml
│   ├── pvc-nfs.yaml
│   ├── deployment-nginx.yaml
│   └── service-nodeport.yaml
│
├── scripts/
│   ├── install-nfs-server.sh
│   ├── install-nfs-client.sh
│   ├── deploy.sh
│   └── validation.sh
│
├── docs/
│   ├── setup-guide.md
│   ├── architecture.md
│   ├── troubleshooting.md
│   └── validation-checks.md
│
├── screenshots/
│   ├── cluster-nodes.png
│   ├── pv-created.png
│   ├── pvc-bound.png
│   ├── deployment-running.png
│   ├── service-created.png
│   └── browser-output.png
│
└── diagrams/
    └── kubernetes-nfs-architecture.png
```

---

# Environment

| Component         | Version           |
| ----------------- | ----------------- |
| Ubuntu            | 22.04             |
| Kubernetes        | v1.30+            |
| Container Runtime | containerd        |
| NGINX             | latest            |
| NFS Server        | nfs-kernel-server |


# Step 1 — Configure NFS Server

## Install NFS Server

```bash
sudo apt update
sudo apt install nfs-kernel-server -y
```

## Create Shared Directory

```bash
sudo mkdir -p /srv/nfs/kubedata
sudo chown nobody:nogroup /srv/nfs/kubedata
sudo chmod 777 /srv/nfs/kubedata
```

## Configure NFS Export

Edit:

bash
sudo vim /etc/exports


Add:

bash
/srv/nfs/kubedata 192.168.40.0/24(rw,sync,no_subtree_check,no_root_squash)


Apply configuration:

bash
sudo exportfs -rav
sudo systemctl restart nfs-kernel-server
sudo systemctl enable nfs-kernel-server



# Step 2 — Install NFS Client on Kubernetes Nodes

Run on all Kubernetes nodes:

bash
sudo apt update
sudo apt install nfs-common -y



# Step 3 — Create Namespace

## manifests/namespace.yaml

yaml
apiVersion: v1
kind: Namespace

metadata:
  name: storage-demo


Apply:
kubectl apply -f manifests/namespace.yaml


Step 4 — Create PersistentVolume

## manifests/pv-nfs.yaml

yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: nfs-pv

spec:
  capacity:
    storage: 5Gi

  accessModes:
    - ReadWriteMany

  persistentVolumeReclaimPolicy: Retain

  nfs:
    server: 192.168.40.134
    path: /srv/nfs/kubedata

Apply:


kubectl apply -f manifests/pv-nfs.yaml


#Step 5 — Create PersistentVolumeClaim

## manifests/pvc-nfs.yaml


apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: nfs-pvc
  namespace: storage-demo

spec:
  accessModes:
    - ReadWriteMany

  resources:
    requests:
      storage: 5Gi


Apply:
kubectl apply -f manifests/pvc-nfs.yaml




#Step 6 — Deploy Application

## manifests/deployment-nginx.yaml

apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment
  namespace: storage-demo

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
      - name: nginx
        image: nginx:latest

        ports:
        - containerPort: 80

        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"

          limits:
            memory: "256Mi"
            cpu: "500m"

        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10

        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 15
          periodSeconds: 20

        volumeMounts:
        - name: nfs-storage
          mountPath: /usr/share/nginx/html

      volumes:
      - name: nfs-storage
        persistentVolumeClaim:
          claimName: nfs-pvc

Apply:
kubectl apply -f manifests/deployment-nginx.yaml



#Step 7 — Create NodePort Service

## manifests/service-nodeport.yaml


apiVersion: v1
kind: Service

metadata:
  name: nginx-nodeport-svc
  namespace: storage-demo

spec:
  type: NodePort

  selector:
    app: nginx

  ports:
    - port: 8020
      targetPort: 80
      nodePort: 32060

Apply:


kubectl apply -f manifests/service-nodeport.yaml


#Step 8 — Create Shared Content

On the NFS server:


cd /srv/nfs/kubedata


Create index file:


echo "Welcome to Kubernetes NFS Persistent Volume from 192.168.40.134" > index.html


Verify:
cat index.html
Welcome to Kubernetes NFS Persistent Volume from 192.168.40.134


#Access Application


http://192.168.40.131:32747
```

Expected Output:

```text
Welcome to Kubernetes NFS Persistent Volume from 192.168.40.134


#  Validation Commands

## Verify Nodes


kubectl get nodes


## Verify PV


kubectl get pv


## Verify PVC


kubectl get pvc -n storage-demo


## Verify Pods

kubectl get pods -n storage-demo -o wide


## Verify Services


kubectl get svc -n storage-demo

#Troubleshooting

## PVC Pending


kubectl describe pvc nfs-pvc -n storage-demo


## Pod Mount Issues


kubectl describe pod <pod-name> -n storage-demo


## NodePort Not Accessible


sudo ufw allow 30000:32767/tcp

#Skills Demonstrated

* Kubernetes Storage Engineering
* PersistentVolume Management
* PersistentVolumeClaim Binding
* Kubernetes Networking
* Linux Administration
* NFS Administration
* Multi-Pod Shared Storage
* Infrastructure-as-Code
* Kubernetes Troubleshooting

---

#Real-World Use Cases

* Shared application storage
* Stateful Kubernetes workloads
* Shared media hosting
* CI/CD artifact persistence
* Multi-container synchronization

---

#Author

Dipu Chakraborty

DevOps • Kubernetes • Linux • Infrastructure Engineering
