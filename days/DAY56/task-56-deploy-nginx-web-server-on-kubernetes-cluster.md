**🌟 Task 56 - Deploy Nginx Web Server on Kubernetes Cluster**

| | |
|---|---|
| **Day** | 56 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Nginx must be deployed with several replicas and exposed outside the cluster through a NodePort service.

👉 **Your task:** Deployment `nginx-deployment` (3 replicas, `nginx:latest`, container `nginx-container`, label `app: nginx`) and NodePort service `nginx-service` on `<NODEPORT>`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<NODEPORT>`

---

## 🔹 Step 1: Create `nginx-deployment.yaml`

```bash
cat > nginx-deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx-container
          image: nginx:latest
          ports:
            - containerPort: 80
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30011
EOF
```

**Purpose**: creates `nginx-deployment.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f nginx.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `nginx.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl get deploy,pods,svc
```

**Purpose**: Lists the current `deploy,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get deploy,pods,svc
```

> [!NOTE]
> **Expected Result:**
> - Lab **App** button shows the Nginx welcome page.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: nodePort out of range**
**Symptoms**: `nodePort` out of range.
**Solution**: The allowed range is 30000 to 32767.

### **Issue 2: The service has no endpoints**
**Symptoms**: The service has no endpoints.
**Solution**: The selector must match the pod labels (`app: nginx`).

### **Issue 3: Port already allocated**
**Symptoms**: Port already allocated.
**Solution**: Use the task's nodePort and delete any old service.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > nginx-deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx-container
          image: nginx:latest
          ports:
            - containerPort: 80
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30011
EOF
kubectl apply -f nginx.yaml
kubectl get deploy,pods,svc
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 55](../DAY55/task-55-kubernetes-sidecar-containers.md) | [🏠 Home](../../README.md) | [Day 57 ➡️](../DAY57/task-57-print-environment-variables.md)
