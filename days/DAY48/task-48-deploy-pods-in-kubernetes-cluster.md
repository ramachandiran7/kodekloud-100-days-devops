**🌟 Task 48 - Deploy Pods in Kubernetes Cluster**

| | |
|---|---|
| **Day** | 48 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

A Pod must be created in the cluster with a given image, container name and label.

👉 **Your task:** Pod `pod-httpd`, image `httpd:latest`, container `httpd-container`, label `app: httpd_app`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `pod-httpd.yaml`

```bash
cat > pod-httpd.yaml << 'EOF'
# pod-httpd.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-httpd
  labels:
    app: httpd_app
spec:
  containers:
    - name: httpd-container
      image: httpd:latest
EOF
```

**Purpose**: creates `pod-httpd.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f pod-httpd.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `pod-httpd.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl get pods --show-labels         # STATUS Running
```

**Purpose**: Lists the current `pods` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pods --show-labels
```

> [!NOTE]
> **Expected Result:**
> - STATUS is `Running` and the label `app=httpd_app` is shown.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: ImagePullBackOff**
**Symptoms**: `ImagePullBackOff`.
**Solution**: Image name typo:
```bash
kubectl describe pod pod-httpd
```

### **Issue 2: Cannot find the pod by label**
**Symptoms**: Cannot find the pod by label.
**Solution**: The label must be `app: httpd_app`.

### **Issue 3: error converting YAML**
**Symptoms**: `error converting YAML`.
**Solution**: Indentation. Use 2 spaces and no tabs.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > pod-httpd.yaml << 'EOF'
# pod-httpd.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-httpd
  labels:
    app: httpd_app
spec:
  containers:
    - name: httpd-container
      image: httpd:latest
EOF
kubectl apply -f pod-httpd.yaml
kubectl get pods --show-labels         # STATUS Running
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 47](../DAY47/task-47-docker-python-app.md) | [🏠 Home](../../README.md) | [Day 49 ➡️](../DAY49/task-49-deploy-applications-with-kubernetes-deployments.md)
