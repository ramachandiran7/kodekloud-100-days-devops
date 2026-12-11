**🌟 Task 63 - Deploy Iron Gallery App on Kubernetes**

| | |
|---|---|
| **Day** | 63 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

The Iron Gallery app and its database must run in a dedicated namespace and be exposed through services.

👉 **Your task:** Deploy the Iron Gallery app in its own namespace: a gallery deployment, a MariaDB deployment, a ClusterIP service for the database and a NodePort service for the app.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<DB_USER>` `<NODEPORT>` `<ROOT_PASSWORD>` `<USER_PASSWORD>`

---

## 🔹 Step 1: Create `iron-namespace-datacenter.yaml`

```bash
cat > iron-namespace-datacenter.yaml << 'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: iron-namespace-datacenter
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-gallery-deployment-datacenter
  namespace: iron-namespace-datacenter
  labels:
    run: iron-gallery
spec:
  replicas: 1
  selector:
    matchLabels:
      run: iron-gallery
  template:
    metadata:
      labels:
        run: iron-gallery
    spec:
      volumes:
        - name: config
          emptyDir: {}
        - name: images
          emptyDir: {}
      containers:
        - name: iron-gallery-container-datacenter
          image: kodekloud/irongallery:2.0
          resources:
            limits:
              memory: "100Mi"
              cpu: "50m"
          volumeMounts:
            - name: config
              mountPath: /usr/share/nginx/html/data
            - name: images
              mountPath: /usr/share/nginx/html/uploads
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-db-deployment-datacenter
  namespace: iron-namespace-datacenter
  labels:
    db: mariadb
spec:
  replicas: 1
  selector:
    matchLabels:
      db: mariadb
  template:
    metadata:
      labels:
        db: mariadb
    spec:
      volumes:
        - name: db
          emptyDir: {}
      containers:
        - name: iron-db-container-datacenter
          image: kodekloud/irondb:2.0
          env:
            - name: MYSQL_DATABASE
              value: database_web
            - name: MYSQL_ROOT_PASSWORD
              value: "<ROOT_PASSWORD>"
            - name: MYSQL_PASSWORD
              value: "<USER_PASSWORD>"
            - name: MYSQL_USER
              value: "<DB_USER>"
          volumeMounts:
            - name: db
              mountPath: /var/lib/mysql
apiVersion: v1
kind: Service
metadata:
  name: iron-db-service-datacenter
  namespace: iron-namespace-datacenter
spec:
  type: ClusterIP
  selector:
    db: mariadb
  ports:
    - protocol: TCP
      port: 3306
      targetPort: 3306
apiVersion: v1
kind: Service
metadata:
  name: iron-gallery-service-datacenter
  namespace: iron-namespace-datacenter
spec:
  type: NodePort
  selector:
    run: iron-gallery
  ports:
    - port: 80
      targetPort: 80
      nodePort: <NODEPORT>               # from your task
EOF
```

**Purpose**: creates `iron-namespace-datacenter.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

> [!NOTE]
> **Expected Result:**
> - From your task.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f iron-gallery.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `iron-gallery.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl get all -n iron-namespace-datacenter
```

**Purpose**: Lists the current `all` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get all -n iron-namespace-datacenter
```

> [!NOTE]
> **Expected Result:**
> - Lab website button shows the Iron Gallery installer page.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Resources not found**
**Symptoms**: Resources not found.
**Solution**: Add `-n iron-namespace-datacenter` to kubectl.

### **Issue 2: DB pod CrashLoopBackOff**
**Symptoms**: DB pod `CrashLoopBackOff`.
**Solution**: Environment values missing. Read:
```bash
kubectl logs
```

### **Issue 3: App page not reachable**
**Symptoms**: App page not reachable.
**Solution**: The `nodePort` must match the task's value.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > iron-namespace-datacenter.yaml << 'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: iron-namespace-datacenter
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-gallery-deployment-datacenter
  namespace: iron-namespace-datacenter
  labels:
    run: iron-gallery
spec:
  replicas: 1
  selector:
    matchLabels:
      run: iron-gallery
  template:
    metadata:
      labels:
        run: iron-gallery
    spec:
      volumes:
        - name: config
          emptyDir: {}
        - name: images
          emptyDir: {}
      containers:
        - name: iron-gallery-container-datacenter
          image: kodekloud/irongallery:2.0
          resources:
            limits:
              memory: "100Mi"
              cpu: "50m"
          volumeMounts:
            - name: config
              mountPath: /usr/share/nginx/html/data
            - name: images
              mountPath: /usr/share/nginx/html/uploads
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-db-deployment-datacenter
  namespace: iron-namespace-datacenter
  labels:
    db: mariadb
spec:
  replicas: 1
  selector:
    matchLabels:
      db: mariadb
  template:
    metadata:
      labels:
        db: mariadb
    spec:
      volumes:
        - name: db
          emptyDir: {}
      containers:
        - name: iron-db-container-datacenter
          image: kodekloud/irondb:2.0
          env:
            - name: MYSQL_DATABASE
              value: database_web
            - name: MYSQL_ROOT_PASSWORD
              value: "<ROOT_PASSWORD>"
            - name: MYSQL_PASSWORD
              value: "<USER_PASSWORD>"
            - name: MYSQL_USER
              value: "<DB_USER>"
          volumeMounts:
            - name: db
              mountPath: /var/lib/mysql
apiVersion: v1
kind: Service
metadata:
  name: iron-db-service-datacenter
  namespace: iron-namespace-datacenter
spec:
  type: ClusterIP
  selector:
    db: mariadb
  ports:
    - protocol: TCP
      port: 3306
      targetPort: 3306
apiVersion: v1
kind: Service
metadata:
  name: iron-gallery-service-datacenter
  namespace: iron-namespace-datacenter
spec:
  type: NodePort
  selector:
    run: iron-gallery
  ports:
    - port: 80
      targetPort: 80
      nodePort: <NODEPORT>               # from your task
EOF
kubectl apply -f iron-gallery.yaml
kubectl get all -n iron-namespace-datacenter
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 62](../DAY62/task-62-manage-secrets-in-kubernetes.md) | [🏠 Home](../../README.md) | [Day 64 ➡️](../DAY64/task-64-fix-python-app-deployed-on-kubernetes-cluster.md)
