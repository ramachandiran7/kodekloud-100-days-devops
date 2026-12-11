**🌟 Task 51 - Execute Rolling Updates in Kubernetes**

| | |
|---|---|
| **Day** | 51 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A running Deployment must be moved to a newer image version with a rolling update.

**Requirements:**
a. Update `nginx-deployment` to `nginx:1.19`.
b. Container name `nginx-container`.

👉 **Your task:** Update `nginx-deployment` to `nginx:1.19` — and the rest of the checklist above.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Check the result

```bash
kubectl get deployment nginx-deployment -o wide                       # note container name
```

**Purpose**: Lists the current `deployment` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

> [!NOTE]
> **Expected Result:**
> - Note container name.

---

## 🔹 Step 2: Update the resources

```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.19
kubectl rollout status deployment/nginx-deployment
```

**Purpose**: Tells the `nginx-deployment` Deployment to use a new container image (nginx-container=nginx:1.19) and triggers a rolling update straight away, without you having to edit and re-apply the whole YAML file.

---

## 🔹 Step 3: Check the result (recheck)

```bash
kubectl get pods
kubectl describe deployment nginx-deployment | grep -i image
```

**Purpose**: Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl rollout status deployment/nginx-deployment
kubectl describe deployment nginx-deployment
```

> [!NOTE]
> **Expected Result:**
> - The image shows `nginx:1.19` and every pod is `Running`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: unable to find container named**
**Symptoms**: `unable to find container named`.
**Solution**: Wrong container name:
```bash
kubectl get deploy nginx-deployment -o wide
```

### **Issue 2: Rollout stuck**
**Symptoms**: Rollout stuck.
**Solution**: and check the image tag exists:
```bash
kubectl describe pods
```

### **Issue 3: Old image still shown**
**Symptoms**: Old image still shown.
**Solution**: Wait for , then describe again:

---:
```bash
kubectl rollout status
```

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
kubectl get deployment nginx-deployment -o wide                       # note container name
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.19
kubectl rollout status deployment/nginx-deployment
kubectl get pods
kubectl describe deployment nginx-deployment | grep -i image
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 50](../DAY50/task-50-set-resource-limits-in-kubernetes-pods.md) | [🏠 Home](../../README.md) | [Day 52 ➡️](../DAY52/task-52-revert-deployment-to-previous-version-in-kubernetes.md)
