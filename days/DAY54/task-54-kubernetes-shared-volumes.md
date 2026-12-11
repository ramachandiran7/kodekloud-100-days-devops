**🌟 Task 54 - Kubernetes Shared Volumes**

| | |
|---|---|
| **Day** | 54 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Two containers in one pod must share data through a common volume.

👉 **Your task:** Pod `volume-share-nautilus`, emptyDir `volume-share`, container 1 mounts `/tmp/blog`, container 2 mounts `/tmp/games`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `volume-share-nautilus.yaml`

```bash
cat > volume-share-nautilus.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: volume-share-nautilus
spec:
  volumes:
    - name: volume-share
      emptyDir: {}
  containers:
    - name: volume-container-nautilus-1
      image: ubuntu:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: volume-share
          mountPath: /tmp/blog
    - name: volume-container-nautilus-2
      image: ubuntu:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: volume-share
          mountPath: /tmp/games
EOF
```

**Purpose**: creates `volume-share-nautilus.yaml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create the resources

```bash
kubectl apply -f volume-share.yaml
```

**Purpose**: Tells Kubernetes to create (or, if it already exists, update) whatever resources are described in `volume-share.yaml`, so the cluster's actual state matches what's written in the file. This is the normal, repeatable way to make changes — safe to run more than once.

---

## 🔹 Step 3: Check the result

```bash
kubectl exec volume-share-nautilus -c volume-container-nautilus-1 -- sh -c 'echo "hello from 1" > /tmp/blog/blog.txt'
kubectl exec volume-share-nautilus -c volume-container-nautilus-2 -- cat /tmp/games/blog.txt
```

**Purpose**: Runs a command inside a container that's already running in the pod `volume-share-nautilus`, the Kubernetes equivalent of `docker exec`.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl exec volume-share-nautilus -c volume-container-nautilus-2 -- cat /tmp/games/blog.txt
```

> [!NOTE]
> **Expected Result:**
> - Container 2 prints the text that container 1 wrote.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: File not visible in container 2**
**Symptoms**: File not visible in container 2.
**Solution**: Both mounts must use the same volume name.

### **Issue 2: container not found**
**Symptoms**: `container not found`.
**Solution**: Add `-c <container-name>`.

### **Issue 3: Pod not Ready**
**Symptoms**: Pod not Ready.
**Solution**: Run:
```bash
kubectl describe pod volume-share-nautilus
```

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cat > volume-share-nautilus.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: volume-share-nautilus
spec:
  volumes:
    - name: volume-share
      emptyDir: {}
  containers:
    - name: volume-container-nautilus-1
      image: ubuntu:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: volume-share
          mountPath: /tmp/blog
    - name: volume-container-nautilus-2
      image: ubuntu:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: volume-share
          mountPath: /tmp/games
EOF
kubectl apply -f volume-share.yaml
kubectl exec volume-share-nautilus -c volume-container-nautilus-1 -- sh -c 'echo "hello from 1" > /tmp/blog/blog.txt'
kubectl exec volume-share-nautilus -c volume-container-nautilus-2 -- cat /tmp/games/blog.txt
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 53](../DAY53/task-53-resolve-volumemounts-issue-in-kubernetes.md) | [🏠 Home](../../README.md) | [Day 55 ➡️](../DAY55/task-55-kubernetes-sidecar-containers.md)
