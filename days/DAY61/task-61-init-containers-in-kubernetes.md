**🌟 Task 61 - Init Containers in Kubernetes**

| | |
|---|---|
| **Day** | 61 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A Deployment needs an init container that prepares data before the main container starts.

👉 **Your task:** Create deployment `ic-deploy-datacenter` with an init container that writes a message to a shared volume, and a main container that reads it.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `ic-deploy-datacenter.yaml`

```bash
cat > ic-deploy-datacenter.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ic-deploy-datacenter
  labels:
    app: ic-datacenter
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ic-datacenter
  template:
    metadata:
      labels:
        app: ic-datacenter
    spec:
      volumes:
        - name: ic-volume-datacenter
          emptyDir: {}
      initContainers:
        - name: ic-msg-datacenter
          image: debian:latest
          command: ["/bin/bash", "-c", "echo Init Done - Welcome to xFusionCorp Industries > /ic/beta"]
          volumeMounts:
            - name: ic-volume-datacenter
              mountPath: /ic
      containers:
        - name: ic-main-datacenter
          image: debian:latest
          command: ["/bin/bash", "-c", "while true; do cat /ic/beta; sleep 5; done"]
          volumeMounts:
            - name: ic-volume-datacenter
              mountPath: /ic
EOF
```

**Purpose**: creates `ic-deploy-datacenter.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f ic-deploy.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `ic-deploy.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl get pods
kubectl logs -f deployment/ic-deploy-datacenter -c ic-main-datacenter
# Init Done - Welcome to xFusionCorp Industries
```

**Purpose**: Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl logs -f deployment/ic-deploy-datacenter -c ic-main-datacenter
```

> [!NOTE]
> **Expected Result:**
> - The log prints the init message again and again.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Cannot read logs**
**Symptoms**: Cannot read logs.
**Solution**: Add `-c ic-main-datacenter`.

### **Issue 2: Pod stuck at Init:**
**Symptoms**: Pod stuck at `Init:`.
**Solution**: and check the init command syntax:
```bash
kubectl describe pod
```

### **Issue 3: File missing in the main container**
**Symptoms**: File missing in the main container.
**Solution**: Both containers must mount the same volume path.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > ic-deploy-datacenter.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ic-deploy-datacenter
  labels:
    app: ic-datacenter
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ic-datacenter
  template:
    metadata:
      labels:
        app: ic-datacenter
    spec:
      volumes:
        - name: ic-volume-datacenter
          emptyDir: {}
      initContainers:
        - name: ic-msg-datacenter
          image: debian:latest
          command: ["/bin/bash", "-c", "echo Init Done - Welcome to xFusionCorp Industries > /ic/beta"]
          volumeMounts:
            - name: ic-volume-datacenter
              mountPath: /ic
      containers:
        - name: ic-main-datacenter
          image: debian:latest
          command: ["/bin/bash", "-c", "while true; do cat /ic/beta; sleep 5; done"]
          volumeMounts:
            - name: ic-volume-datacenter
              mountPath: /ic
EOF
kubectl apply -f ic-deploy.yaml
kubectl get pods
kubectl logs -f deployment/ic-deploy-datacenter -c ic-main-datacenter
# Init Done - Welcome to xFusionCorp Industries
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 60](../DAY60/task-60-persistent-volumes-in-kubernetes.md) | [🏠 Home](../../README.md) | [Day 62 ➡️](../DAY62/task-62-manage-secrets-in-kubernetes.md)
