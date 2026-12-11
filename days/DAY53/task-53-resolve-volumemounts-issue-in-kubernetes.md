**🌟 Task 53 - Resolve VolumeMounts Issue in Kubernetes**

| | |
|---|---|
| **Day** | 53 of 100 |
| **Phase** | 4 · ☸️ Kubernetes Orchestration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A pod running Nginx and PHP-FPM is not serving pages because of a volume mount problem. Fix it.

👉 **Your task:** Pod `nginx-phpfpm` with ConfigMap `nginx-config` is broken. Fix it, then copy `/home/thor/index.php` into nginx's document root.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Investigate

```bash
kubectl get pod nginx-phpfpm -o yaml > /tmp/pod.yaml
kubectl get configmap nginx-config -o yaml        # note: root /var/www/html;
grep -n -B2 -A3 mountPath /tmp/pod.yaml
```

**Purpose**: Lists the current `pod` resources and their status — the quickest way to check whether something is `Running`, `Pending`, or missing entirely.

> [!NOTE]
> **Expected Result:**
> - Note: root /var/www/html;.

---

## 🔹 Step 2: Fix: change the nginx-container mountPath to /var/www/html

```bash
vi /tmp/pod.yaml
kubectl delete pod nginx-phpfpm
kubectl apply -f /tmp/pod.yaml
kubectl get pod nginx-phpfpm
```

**Purpose**: Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

## 🔹 Step 3: Copy the PHP file into nginx's root

```bash
kubectl cp /home/thor/index.php nginx-phpfpm:/var/www/html/index.php -c nginx-container
```

**Purpose**: Copies a file between your machine and a running pod's filesystem.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
kubectl cp /home/thor/index.php nginx-phpfpm:/var/www/html/index.php -c nginx-container
```

> [!NOTE]
> **Expected Result:**
> - Click the lab's **Website** button: the PHP page shows.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: pod updates may not change fields**
**Symptoms**: `pod updates may not change fields`.
**Solution**: Pods are immutable. Delete the pod and apply the edited YAML.

### **Issue 2: Blank page or 404**
**Symptoms**: Blank page or 404.
**Solution**: The nginx-container `mountPath` must equal the `root` in the config.

### **Issue 3: PHP file not served**
**Symptoms**: PHP file not served.
**Solution**: Copy it again with:

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
kubectl get pod nginx-phpfpm -o yaml > /tmp/pod.yaml
kubectl get configmap nginx-config -o yaml        # note: root /var/www/html;
grep -n -B2 -A3 mountPath /tmp/pod.yaml
vi /tmp/pod.yaml
kubectl delete pod nginx-phpfpm
kubectl apply -f /tmp/pod.yaml
kubectl get pod nginx-phpfpm
kubectl cp /home/thor/index.php nginx-phpfpm:/var/www/html/index.php -c nginx-container
```

---

## 💡 Additional Tips

- most pod fields cannot be edited in place, so delete and re-apply.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 52](../DAY52/task-52-revert-deployment-to-previous-version-in-kubernetes.md) | [🏠 Home](../../README.md) | [Day 54 ➡️](../DAY54/task-54-kubernetes-shared-volumes.md)
