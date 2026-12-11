**🌟 Task 59 - Troubleshoot Deployment issues in Kubernetes**

| | |
|---|---|
| **Day** | 59 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A Redis Deployment is failing. Troubleshoot the cause and fix it.

👉 **Your task:** `redis-deployment` is down: wrong image tag (`redis:alpin`) and wrong ConfigMap name (`redis-cofig`).

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Check the result

```bash
kubectl get pods
kubectl describe pod <redis-pod> | tail -20       # ImagePullBackOff / ConfigMap not found
kubectl get configmap                              # real ConfigMap name
```

**Purpose**: Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

> [!NOTE]
> **Expected Result:**
> - ImagePullBackOff / ConfigMap not found.
> - Real ConfigMap name.

---

## 🔹 Step 2: Update the resources

```bash
kubectl edit deployment redis-deployment
#   image: redis:alpine
#   configMap: name: redis-config
```

**Purpose**: Opens the *live* definition of `redis-deployment` straight from the cluster in an editor, so you can change it directly — Kubernetes applies your edit the moment you save and exit.

---

## 🔹 Step 3: Update the resources (recheck)

```bash
kubectl rollout status deployment/redis-deployment
```

**Purpose**: Watches the `redis-deployment` Deployment's rollout and reports once every new Pod is up and healthy (or tells you if it's stuck).

---

## 🔹 Step 4: Check the result (recheck)

```bash
kubectl get pods                                   # Running
```

**Purpose**: Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pods
kubectl rollout status deployment/redis-deployment
```

> [!NOTE]
> **Expected Result:**
> - The Redis pod is `Running` and the rollout completes.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Pod ImagePullBackOff**
**Symptoms**: Pod `ImagePullBackOff`.
**Solution**: Fix the image tag (`redis:alpine`).

### **Issue 2: configmap not found**
**Symptoms**: `configmap not found`.
**Solution**: and use the real name:
```bash
kubectl get configmap
```

### **Issue 3: The edit was not applied**
**Symptoms**: The edit was not applied.
**Solution**: After `kubectl edit`, check:

---:
```bash
kubectl rollout status
```

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
kubectl get pods
kubectl describe pod <redis-pod> | tail -20       # ImagePullBackOff / ConfigMap not found
kubectl get configmap                              # real ConfigMap name
kubectl edit deployment redis-deployment
#   image: redis:alpine
#   configMap: name: redis-config
kubectl rollout status deployment/redis-deployment
kubectl get pods                                   # Running
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 58](../DAY58/task-58-deploy-grafana-on-kubernetes-cluster.md) | [🏠 Home](../../README.md) | [Day 60 ➡️](../DAY60/task-60-persistent-volumes-in-kubernetes.md)
