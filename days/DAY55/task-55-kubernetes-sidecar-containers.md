**🌟 Task 55 - Kubernetes Sidecar Containers**

| | |
|---|---|
| **Day** | 55 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A pod needs a sidecar container that reads the web server's logs from a shared volume.

👉 **Your task:** Pod `webserver`, emptyDir `shared-logs`, nginx container + sidecar reading the logs.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `webserver.yaml`

```bash
cat > webserver.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: webserver
spec:
  volumes:
    - name: shared-logs
      emptyDir: {}
  containers:
    - name: nginx-container
      image: nginx:latest
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/nginx
    - name: sidecar-container
      image: ubuntu:latest
      command: ["sh", "-c", "while true; do cat /var/log/nginx/access.log /var/log/nginx/error.log; sleep 30; done"]
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/nginx
EOF
```

**Purpose**: creates `webserver.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f webserver.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `webserver.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl get pod webserver              # READY 2/2
kubectl logs webserver -c sidecar-container
```

**Purpose**: Lists the current `pod` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl get pod webserver
kubectl logs webserver -c sidecar-container
```

> [!NOTE]
> **Expected Result:**
> - READY shows `2/2` and the sidecar prints the Nginx logs.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Sidecar logs are empty**
**Symptoms**: Sidecar logs are empty.
**Solution**: Nginx logs only after a request. Send one with and curl:
```bash
kubectl exec
```

### **Issue 2: READY shows 1/2**
**Symptoms**: READY shows 1/2.
**Solution**: A container failed:
```bash
kubectl describe pod webserver
```

### **Issue 3: Wrong mount path**
**Symptoms**: Wrong mount path.
**Solution**: Both containers must mount `/var/log/nginx`.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > webserver.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: webserver
spec:
  volumes:
    - name: shared-logs
      emptyDir: {}
  containers:
    - name: nginx-container
      image: nginx:latest
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/nginx
    - name: sidecar-container
      image: ubuntu:latest
      command: ["sh", "-c", "while true; do cat /var/log/nginx/access.log /var/log/nginx/error.log; sleep 30; done"]
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/nginx
EOF
kubectl apply -f webserver.yaml
kubectl get pod webserver              # READY 2/2
kubectl logs webserver -c sidecar-container
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 54](../DAY54/task-54-kubernetes-shared-volumes.md) | [🏠 Home](../../README.md) | [Day 56 ➡️](../DAY56/task-56-deploy-nginx-web-server-on-kubernetes-cluster.md)
