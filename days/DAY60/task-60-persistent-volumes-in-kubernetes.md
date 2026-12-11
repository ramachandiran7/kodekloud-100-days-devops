**🌟 Task 60 - Persistent Volumes in Kubernetes**

| | |
|---|---|
| **Day** | 60 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Web content must live on persistent storage, using a PV, a PVC, a pod and a service.

👉 **Your task:** Create PV `pv-nautilus`, PVC `pvc-nautilus`, pod `pod-nautilus` and NodePort service `web-nautilus` so the web app serves its content from persistent storage.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `pv-nautilus.yaml`

```bash
cat > pv-nautilus.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nautilus
spec:
  storageClassName: manual
  capacity:
    storage: 3Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/devops
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-nautilus
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
apiVersion: v1
kind: Pod
metadata:
  name: pod-nautilus
  labels:
    app: web-nautilus
spec:
  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: pvc-nautilus
  containers:
    - name: container-nautilus
      image: httpd:latest
      volumeMounts:
        - name: storage
          mountPath: /usr/local/apache2/htdocs
apiVersion: v1
kind: Service
metadata:
  name: web-nautilus
spec:
  type: NodePort
  selector:
    app: web-nautilus
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30008
EOF
```

**Purpose**: creates `pv-nautilus.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f web-app.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `web-app.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl get pv,pvc,pod,svc              # PVC STATUS = Bound
```

**Purpose**: Lists the current `pv,pvc,pod,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

> [!NOTE]
> **Expected Result:**
> - PVC STATUS = Bound.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pv,pvc,pod,svc
```

> [!NOTE]
> **Expected Result:**
> - The PVC shows `Bound`, the pod is `Running`, and the app opens from the lab's website button.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: PVC stays Pending**
**Symptoms**: PVC stays `Pending`.
**Solution**: StorageClass or size does not match the PV.

### **Issue 2: Pod Pending**
**Symptoms**: Pod `Pending`.
**Solution**: The PVC is not bound yet:
```bash
kubectl describe pvc
```

### **Issue 3: Service unreachable**
**Symptoms**: Service unreachable.
**Solution**: Pod labels must match the service selector.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > pv-nautilus.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nautilus
spec:
  storageClassName: manual
  capacity:
    storage: 3Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/devops
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-nautilus
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
apiVersion: v1
kind: Pod
metadata:
  name: pod-nautilus
  labels:
    app: web-nautilus
spec:
  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: pvc-nautilus
  containers:
    - name: container-nautilus
      image: httpd:latest
      volumeMounts:
        - name: storage
          mountPath: /usr/local/apache2/htdocs
apiVersion: v1
kind: Service
metadata:
  name: web-nautilus
spec:
  type: NodePort
  selector:
    app: web-nautilus
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30008
EOF
kubectl apply -f web-app.yaml
kubectl get pv,pvc,pod,svc              # PVC STATUS = Bound
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 59](../DAY59/task-59-troubleshoot-deployment-issues-in-kubernetes.md) | [🏠 Home](../../README.md) | [Day 61 ➡️](../DAY61/task-61-init-containers-in-kubernetes.md)
