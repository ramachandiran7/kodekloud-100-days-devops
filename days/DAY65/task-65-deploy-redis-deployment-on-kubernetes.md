**🌟 Task 65 - Deploy Redis Deployment on Kubernetes**

| | |
|---|---|
| **Day** | 65 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

Redis must run with settings from a ConfigMap and the specified volumes and resources.

👉 **Your task:** Deploy Redis as `redis-deployment` with a ConfigMap-based config, an emptyDir data volume and a CPU request.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `my-redis-config.yaml`

```bash
cat > my-redis-config.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-redis-config
data:
  redis-config: |
    maxmemory 2mb
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      volumes:
        - name: data
          emptyDir: {}
        - name: redis-config
          configMap:
            name: my-redis-config
      containers:
        - name: redis-container
          image: redis:alpine
          ports:
            - containerPort: 6379
          resources:
            requests:
              cpu: "1"
          volumeMounts:
            - name: data
              mountPath: /redis-master-data
            - name: redis-config
              mountPath: /redis-master
EOF
```

**Purpose**: creates `my-redis-config.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f redis.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `redis.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl get pods                        # Running
kubectl exec deploy/redis-deployment -- ls /redis-master
```

**Purpose**: Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pods
kubectl exec deploy/redis-deployment -- ls /redis-master
```

> [!NOTE]
> **Expected Result:**
> - The pod is `Running` and the config file is listed.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: configmap not found**
**Symptoms**: `configmap not found`.
**Solution**: Create the ConfigMap first or keep it in the same file.

### **Issue 2: Pod Pending**
**Symptoms**: Pod `Pending`.
**Solution**: The CPU request of `1` may exceed the node. Use the task's value.

### **Issue 3: Config not mounted**
**Symptoms**: Config not mounted.
**Solution**: `mountPath: /redis-master`.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > my-redis-config.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-redis-config
data:
  redis-config: |
    maxmemory 2mb
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      volumes:
        - name: data
          emptyDir: {}
        - name: redis-config
          configMap:
            name: my-redis-config
      containers:
        - name: redis-container
          image: redis:alpine
          ports:
            - containerPort: 6379
          resources:
            requests:
              cpu: "1"
          volumeMounts:
            - name: data
              mountPath: /redis-master-data
            - name: redis-config
              mountPath: /redis-master
EOF
kubectl apply -f redis.yaml
kubectl get pods                        # Running
kubectl exec deploy/redis-deployment -- ls /redis-master
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 64](../DAY64/task-64-fix-python-app-deployed-on-kubernetes-cluster.md) | [🏠 Home](../../README.md) | [Day 66 ➡️](../DAY66/task-66-deploy-mysql-on-kubernetes.md)
