**🌟 Task 52 - Revert Deployment to Previous Version in Kubernetes**

| | |
|---|---|
| **Day** | 52 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

A bad release must be rolled back to the previous Deployment revision.

👉 **Your task:** Revert `nginx-deployment` to its previous revision.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Update the resources

```bash
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
kubectl rollout status deployment/nginx-deployment
```

**Purpose**: Lists the past revisions Kubernetes has kept for this Deployment, so you can see what's available to roll back to.

---

## 🔹 Step 2: Check the result

```bash
kubectl get pods
kubectl describe deployment nginx-deployment | grep -i image          # previous image back
```

**Purpose**: Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

> [!NOTE]
> **Expected Result:**
> - Previous image back.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl rollout status deployment/nginx-deployment
kubectl describe deployment nginx-deployment
```

> [!NOTE]
> **Expected Result:**
> - The previous image is back and the rollout reports success.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: no rollout history found**
**Symptoms**: `no rollout history found`.
**Solution**: Only one revision exists. Update first.

### **Issue 2: Same image after undo**
**Symptoms**: Same image after undo.
**Solution**: then use `--to-revision=<N>`:
```bash
kubectl rollout history
```

### **Issue 3: Pods still terminating**
**Symptoms**: Pods still terminating.
**Solution**: Wait for:

---:
```bash
kubectl rollout status
```

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
kubectl rollout status deployment/nginx-deployment
kubectl get pods
kubectl describe deployment nginx-deployment | grep -i image          # previous image back
```

---

## 💡 Additional Tips

- to go to a specific revision: `kubectl rollout undo deployment/nginx-deployment --to-revision=<N>`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 51](../DAY51/task-51-execute-rolling-updates-in-kubernetes.md) | [🏠 Home](../../README.md) | [Day 53 ➡️](../DAY53/task-53-resolve-volumemounts-issue-in-kubernetes.md)
