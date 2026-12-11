**🌟 Task 62 - Manage Secrets in Kubernetes**

| | |
|---|---|
| **Day** | 62 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A secret created from a file must be mounted inside a pod.

**Requirements:**
a. Secret `official` from `/opt/official.txt`.
b. Pod `secret-devops` mounting it.

👉 **Your task:** Secret `official` from `/opt/official.txt` — and the rest of the checklist above.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create the resources

```bash
kubectl create secret generic official --from-file=/opt/official.txt
```

**Purpose**: Creates a Secret object called `official` to hold sensitive data (a password, a file, a key) separately from your Pod definitions, which Pods can then mount as a file or read as an environment variable.

---

## 🔹 Step 2: Check the result

```bash
kubectl get secret official
```

**Purpose**: Lists the current `secret` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🔹 Step 3: Create `secret-devops.yaml`

```bash
cat > secret-devops.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: secret-devops
spec:
  volumes:
    - name: secret-volume
      secret:
        secretName: official
  containers:
    - name: secret-container-devops
      image: debian:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: secret-volume
          mountPath: /opt/demo           # path from your task
EOF
```

**Purpose**: creates `secret-devops.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

> [!NOTE]
> **Expected Result:**
> - Path from your task.

---

## 🔹 Step 4: Create the resources (recheck)

```bash
kubectl apply -f secret-pod.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `secret-pod.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 5: Check the result (recheck)

```bash
kubectl exec secret-devops -c secret-container-devops -- cat /opt/demo/official.txt
```

**Purpose**: Runs a command inside a container that's already running in the pod `secret-devops`, the Kubernetes equivalent of `docker exec`.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl exec secret-devops -c secret-container-devops -- cat /opt/demo/official.txt
```

> [!NOTE]
> **Expected Result:**
> - The secret content is printed.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: The secret key is not official.txt**
**Symptoms**: The secret key is not `official.txt`.
**Solution**: `--from-file` uses the file name as the key. Keep the file name.

### **Issue 2: secret not found**
**Symptoms**: `secret not found`.
**Solution**: Create the secret before the pod.

### **Issue 3: Mount path is empty**
**Symptoms**: Mount path is empty.
**Solution**: Check `mountPath` and `secretName`.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
kubectl create secret generic official --from-file=/opt/official.txt
kubectl get secret official
cat > secret-devops.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: secret-devops
spec:
  volumes:
    - name: secret-volume
      secret:
        secretName: official
  containers:
    - name: secret-container-devops
      image: debian:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: secret-volume
          mountPath: /opt/demo           # path from your task
EOF
kubectl apply -f secret-pod.yaml
kubectl exec secret-devops -c secret-container-devops -- cat /opt/demo/official.txt
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 61](../DAY61/task-61-init-containers-in-kubernetes.md) | [🏠 Home](../../README.md) | [Day 63 ➡️](../DAY63/task-63-deploy-iron-gallery-app-on-kubernetes.md)
