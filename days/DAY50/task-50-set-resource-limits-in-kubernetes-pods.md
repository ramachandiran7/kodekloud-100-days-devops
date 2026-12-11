**🌟 Task 50 - Set Resource Limits in Kubernetes Pods**

| | |
|---|---|
| **Day** | 50 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A pod must be created with specific CPU and memory requests and limits.

👉 **Your task:** Pod `httpd-pod`, container `httpd-container` (`httpd:latest`), requests memory 15Mi / cpu 100m, limits memory 20Mi / cpu 100m.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `httpd-pod.yaml`

```bash
cat > httpd-pod.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: httpd-pod
spec:
  containers:
    - name: httpd-container
      image: httpd:latest
      resources:
        requests:
          memory: "15Mi"
          cpu: "100m"
        limits:
          memory: "20Mi"
          cpu: "100m"
EOF
```

**Purpose**: creates `httpd-pod.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f httpd-pod.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `httpd-pod.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl describe pod httpd-pod | grep -A6 -i -E 'limits|requests'
```

**Purpose**: Shows the full definition, current status, *and* recent events for one specific pod called `httpd-pod` — this is almost always where the real reason something is broken shows up, in the Events section at the bottom.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pod httpd-pod
kubectl describe pod httpd-pod
```

> [!NOTE]
> **Expected Result:**
> - The pod is `Running` and the describe output shows the requests and limits from the task.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Pod OOMKilled**
**Symptoms**: Pod `OOMKilled`.
**Solution**: The limit is too low for the image. Keep the values from the task.

### **Issue 2: Pod Pending**
**Symptoms**: Pod `Pending`.
**Solution**: Requests larger than node capacity:
```bash
kubectl describe pod
```

### **Issue 3: Field rejected**
**Symptoms**: Field rejected.
**Solution**: Memory units are `Mi` and CPU is `100m`.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > httpd-pod.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: httpd-pod
spec:
  containers:
    - name: httpd-container
      image: httpd:latest
      resources:
        requests:
          memory: "15Mi"
          cpu: "100m"
        limits:
          memory: "20Mi"
          cpu: "100m"
EOF
kubectl apply -f httpd-pod.yaml
kubectl describe pod httpd-pod | grep -A6 -i -E 'limits|requests'
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 49](../DAY49/task-49-deploy-applications-with-kubernetes-deployments.md) | [🏠 Home](../../README.md) | [Day 51 ➡️](../DAY51/task-51-execute-rolling-updates-in-kubernetes.md)
