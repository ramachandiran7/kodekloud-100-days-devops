**🌟 Task 58 - Deploy Grafana on Kubernetes Cluster**

| | |
|---|---|
| **Day** | 58 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Grafana must be deployed in the cluster and exposed with a NodePort service.

👉 **Your task:** Deployment `grafana-deployment-nautilus` and a NodePort service on `<NODEPORT>`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<NODEPORT>`

---

## 🔹 Step 1: Create `grafana-deployment-nautilus.yaml`

```bash
cat > grafana-deployment-nautilus.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana-deployment-nautilus
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
        - name: grafana
          image: grafana/grafana:latest
          ports:
            - containerPort: 3000
apiVersion: v1
kind: Service
metadata:
  name: grafana-service-nautilus
spec:
  type: NodePort
  selector:
    app: grafana
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 32000
EOF
```

**Purpose**: creates `grafana-deployment-nautilus.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f grafana.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `grafana.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl get pods,svc
```

**Purpose**: Lists the current `pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pods,svc
```

> [!NOTE]
> **Expected Result:**
> - The Grafana login page opens via the lab's website button.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Service not reachable**
**Symptoms**: Service not reachable.
**Solution**: The `nodePort` must match the task:
```bash
kubectl get svc
```

### **Issue 2: ImagePullBackOff**
**Symptoms**: `ImagePullBackOff`.
**Solution**: Check the spelling of `grafana/grafana:latest`.

### **Issue 3: Selector mismatch**
**Symptoms**: Selector mismatch.
**Solution**: The deployment and service must share the same label.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > grafana-deployment-nautilus.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana-deployment-nautilus
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
        - name: grafana
          image: grafana/grafana:latest
          ports:
            - containerPort: 3000
apiVersion: v1
kind: Service
metadata:
  name: grafana-service-nautilus
spec:
  type: NodePort
  selector:
    app: grafana
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 32000
EOF
kubectl apply -f grafana.yaml
kubectl get pods,svc
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 57](../DAY57/task-57-print-environment-variables.md) | [🏠 Home](../../README.md) | [Day 59 ➡️](../DAY59/task-59-troubleshoot-deployment-issues-in-kubernetes.md)
