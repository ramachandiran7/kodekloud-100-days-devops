**🌟 Task 49 - Deploy Applications with Kubernetes Deployments**

| | |
|---|---|
| **Day** | 49 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

An application must be run as a Kubernetes Deployment.

👉 **Your task:** Deployment `nginx`, image `nginx:latest` (tag explicit).

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create the resources

```bash
kubectl create deployment nginx --image=nginx:latest
```

**Purpose**: Creates a Deployment called `nginx` running the image `nginx:latest`, as a quick one-liner alternative to writing a full YAML file.

---

## 🔹 Step 2: Check the result

```bash
kubectl get deployments
kubectl get pods
```

**Purpose**: Lists the current `deployments` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🔹 Step 3: Create `nginx.yaml`

```bash
cat > nginx.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 1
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
EOF
```

**Purpose**: creates `nginx.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get deployments
kubectl get pods
```

> [!NOTE]
> **Expected Result:**
> - The deployment `nginx` shows READY `1/1` and its pod is `Running`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: ImagePullBackOff**
**Symptoms**: `ImagePullBackOff`.
**Solution**: Use exactly `nginx:latest`.

### **Issue 2: Wrong object name**
**Symptoms**: Wrong object name.
**Solution**: The deployment is named `nginx`.

### **Issue 3: AlreadyExists**
**Symptoms**: `AlreadyExists`.
**Solution**: then recreate:

---:
```bash
kubectl delete deployment nginx
```

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
kubectl create deployment nginx --image=nginx:latest
kubectl get deployments
kubectl get pods
cat > nginx.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 1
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
EOF
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 48](../DAY48/task-48-deploy-pods-in-kubernetes-cluster.md) | [🏠 Home](../../README.md) | [Day 50 ➡️](../DAY50/task-50-set-resource-limits-in-kubernetes-pods.md)
