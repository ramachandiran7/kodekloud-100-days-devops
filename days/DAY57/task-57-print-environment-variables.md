**🌟 Task 57 - Print Environment Variables**

| | |
|---|---|
| **Day** | 57 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A pod must print a message built from environment variables.

👉 **Your task:** Pod `print-envars-greeting`, container `print-env-container` (image `bash`), env `GREETING`, `COMPANY`, `GROUP`, prints them.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `print-envars-greeting.yaml`

```bash
cat > print-envars-greeting.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: print-envars-greeting
spec:
  restartPolicy: Never
  containers:
    - name: print-env-container
      image: bash
      command: ["/bin/sh", "-c", 'echo "$(GREETING) $(COMPANY) $(GROUP)"']
      env:
        - name: GREETING
          value: "Welcome to"
        - name: COMPANY
          value: "DevOps"
        - name: GROUP
          value: "Industries"
EOF
```

**Purpose**: creates `print-envars-greeting.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f print-env.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `print-env.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl logs print-envars-greeting     # Welcome to DevOps Industries
```

**Purpose**: Shows the console output of the pod `print-envars-greeting`.

> [!NOTE]
> **Expected Result:**
> - Welcome to DevOps Industries.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl logs print-envars-greeting
```

> [!NOTE]
> **Expected Result:**
> - The three variables are printed on one line. The pod status `Completed` is normal.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: $(GREETING) printed literally**
**Symptoms**: `$(GREETING)` printed literally.
**Solution**: Check the `env` names and use the exact `$(VAR)` syntax.

### **Issue 2: Pod shows Completed**
**Symptoms**: Pod shows `Completed`.
**Solution**: Normal for a one-shot pod. Read:
```bash
kubectl logs
```

### **Issue 3: CrashLoopBackOff**
**Symptoms**: `CrashLoopBackOff`.
**Solution**: Set `restartPolicy: Never`.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > print-envars-greeting.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: print-envars-greeting
spec:
  restartPolicy: Never
  containers:
    - name: print-env-container
      image: bash
      command: ["/bin/sh", "-c", 'echo "$(GREETING) $(COMPANY) $(GROUP)"']
      env:
        - name: GREETING
          value: "Welcome to"
        - name: COMPANY
          value: "DevOps"
        - name: GROUP
          value: "Industries"
EOF
kubectl apply -f print-env.yaml
kubectl logs print-envars-greeting     # Welcome to DevOps Industries
```

---

## 💡 Additional Tips

- use the exact env values from your task. The pod ends in `Completed`; that is normal.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 56](../DAY56/task-56-deploy-nginx-web-server-on-kubernetes-cluster.md) | [🏠 Home](../../README.md) | [Day 58 ➡️](../DAY58/task-58-deploy-grafana-on-kubernetes-cluster.md)
