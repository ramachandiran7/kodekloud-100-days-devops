**🌟 Task 66 - Deploy MySQL on Kubernetes**

| | |
|---|---|
| **Day** | 66 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

MySQL must run on Kubernetes with persistent storage, Secrets for credentials and a NodePort service.

👉 **Your task:** Deploy MySQL with PV and PVC storage, three Secrets for the credentials, and a NodePort service.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<DB_NAME>` `<PASS>` `<ROOT_PASS>` `<USER>`

---

## 🔹 Step 1: Create the resources

```bash
kubectl create secret generic mysql-root-pass --from-literal=password=<ROOT_PASS>
kubectl create secret generic mysql-user-pass --from-literal=username=<USER> --from-literal=password=<PASS>
kubectl create secret generic mysql-db-url --from-literal=database=<DB_NAME>
```

**Purpose**: Creates a Secret object called `mysql-root-pass` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable.

---

## 🔹 Step 2: Check the result

```bash
kubectl get secrets
```

**Purpose**: Lists the current `secrets` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🔹 Step 3: Create `mysql-pv.yaml`

```bash
cat > mysql-pv.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  storageClassName: manual
  capacity:
    storage: 250Mi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/data
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 250Mi
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-deployment
  labels:
    app: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: mysql-pv-claim
      containers:
        - name: mysql-container
          image: mysql:5.7
          ports:
            - containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-root-pass
                  key: password
            - name: MYSQL_DATABASE
              valueFrom:
                secretKeyRef:
                  name: mysql-db-url
                  key: database
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef:
                  name: mysql-user-pass
                  key: username
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-user-pass
                  key: password
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  type: NodePort
  selector:
    app: mysql
  ports:
    - port: 3306
      targetPort: 3306
      nodePort: 30007
EOF
```

**Purpose**: creates `mysql-pv.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 4: Create the resources (recheck)

```bash
kubectl apply -f mysql.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `mysql.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 5: Check the result (recheck)

```bash
kubectl get pv,pvc,pods,svc             # PVC Bound, pod Running
```

**Purpose**: Lists the current `pv,pvc,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

> [!NOTE]
> **Expected Result:**
> - PVC Bound, pod Running.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pv,pvc,pods,svc
```

> [!NOTE]
> **Expected Result:**
> - The PVC is `Bound` and the MySQL pod is `Running`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Pod CrashLoopBackOff**
**Symptoms**: Pod `CrashLoopBackOff`.
**Solution**: Secrets are wrong:
```bash
kubectl logs <pod>
```

### **Issue 2: PVC Pending**
**Symptoms**: PVC `Pending`.
**Solution**: StorageClass `manual` must match the PV.

### **Issue 3: Service not reachable**
**Symptoms**: Service not reachable.
**Solution**: NodePort 30007 must match the task.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
kubectl create secret generic mysql-root-pass --from-literal=password=<ROOT_PASS>
kubectl create secret generic mysql-user-pass --from-literal=username=<USER> --from-literal=password=<PASS>
kubectl create secret generic mysql-db-url --from-literal=database=<DB_NAME>
kubectl get secrets
cat > mysql-pv.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  storageClassName: manual
  capacity:
    storage: 250Mi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/data
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 250Mi
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-deployment
  labels:
    app: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: mysql-pv-claim
      containers:
        - name: mysql-container
          image: mysql:5.7
          ports:
            - containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-root-pass
                  key: password
            - name: MYSQL_DATABASE
              valueFrom:
                secretKeyRef:
                  name: mysql-db-url
                  key: database
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef:
                  name: mysql-user-pass
                  key: username
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-user-pass
                  key: password
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  type: NodePort
  selector:
    app: mysql
  ports:
    - port: 3306
      targetPort: 3306
      nodePort: 30007
EOF
kubectl apply -f mysql.yaml
kubectl get pv,pvc,pods,svc             # PVC Bound, pod Running
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 65](../DAY65/task-65-deploy-redis-deployment-on-kubernetes.md) | [🏠 Home](../../README.md) | [Day 67 ➡️](../DAY67/task-67-deploy-guest-book-app-on-kubernetes.md)
