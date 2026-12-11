**🌟 Task 64 - Fix Python App Deployed on Kubernetes Cluster**

| | |
|---|---|
| **Day** | 64 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

A Flask app deployed on Kubernetes is not reachable. Fix its Deployment and Service.

**Requirements:**
a. Image should be `poroko/flask-demo-app`.
b. Service port/targetPort `5000`.
c. Keep nodePort.

👉 **Your task:** Image should be `poroko/flask-demo-app` — and the rest of the checklist above.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Check the result

```bash
kubectl get deploy,pods,svc
kubectl describe pod <python-pod> | tail -15                 # ImagePullBackOff = wrong image
```

**Purpose**: Lists the current `deploy,pods,svc` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

> [!NOTE]
> **Expected Result:**
> - ImagePullBackOff = wrong image.

---

## 🔹 Step 2: Update the resources

```bash
kubectl edit deployment python-deployment-devops
#   image: poroko/flask-demo-app
```

**Purpose**: Opens the *live* definition of `python-deployment-devops` straight from the cluster in an editor, so you can change it directly — Kubernetes applies your edit the moment you save and exit.

---

## 🔹 Step 3: Update the resources (recheck)

```bash
kubectl edit svc python-service-devops
#   port: 5000
#   targetPort: 5000
#   nodePort: 32345  (leave unchanged)
```

**Purpose**: Opens the *live* definition of `python-service-devops` straight from the cluster in an editor, so you can change it directly — Kubernetes applies your edit the moment you save and exit.

---

## 🔹 Step 4: Update the resources (2)

```bash
kubectl rollout status deployment/python-deployment-devops
```

**Purpose**: Watches the `python-deployment-devops` Deployment's rollout and reports once every new Pod is up and healthy (or tells you if it's stuck).

---

## 🔹 Step 5: Check the result (recheck)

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
> - App button shows `Hello World ...`. Use the real names from `kubectl get`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: ImagePullBackOff**
**Symptoms**: `ImagePullBackOff`.
**Solution**: Use `poroko/flask-demo-app`.

### **Issue 2: Service not reachable**
**Symptoms**: Service not reachable.
**Solution**: `port` and `targetPort` must both be 5000.

### **Issue 3: Editing the wrong object**
**Symptoms**: Editing the wrong object.
**Solution**: Take the names from:

---:
```bash
kubectl get deploy,svc
```

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
kubectl get deploy,pods,svc
kubectl describe pod <python-pod> | tail -15                 # ImagePullBackOff = wrong image
kubectl edit deployment python-deployment-devops
#   image: poroko/flask-demo-app
kubectl edit svc python-service-devops
#   port: 5000
#   targetPort: 5000
#   nodePort: 32345  (leave unchanged)
kubectl rollout status deployment/python-deployment-devops
kubectl get pods,svc
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 63](../DAY63/task-63-deploy-iron-gallery-app-on-kubernetes.md) | [🏠 Home](../../README.md) | [Day 65 ➡️](../DAY65/task-65-deploy-redis-deployment-on-kubernetes.md)
