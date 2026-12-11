**🌟 Task 38 - Pull Docker Image**

| | |
|---|---|
| **Day** | 38 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

An image must be pulled and also tagged under a new name.

👉 **Your task:** Pull `busybox:musl` and create tag `busybox:media`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Log in to the server

```bash
ssh banner@stapp03
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Pull the image

```bash
docker pull busybox:musl
```

**Purpose**: Downloads the image `busybox:musl` from a registry (Docker Hub, unless told otherwise) without running it yet.

---

## 🔹 Step 4: Tag the image

```bash
docker tag busybox:musl busybox:media
```

**Purpose**: Gives the existing image `busybox:musl` an additional name, `busybox:media` — both names now point at the exact same image, so this doesn't use any extra disk space.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker images | grep busybox            # both tags, same IMAGE ID
```

> [!NOTE]
> **Expected Result:**
> - Both tags, same IMAGE ID.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: pull access denied**
**Symptoms**: `pull access denied`.
**Solution**: Check the spelling of `busybox:musl`.

### **Issue 2: The new tag is missing**
**Symptoms**: The new tag is missing.
**Solution**: `docker images`, then repeat:
```bash
docker tag
```

### **Issue 3: Done on the wrong server**
**Symptoms**: Done on the wrong server.
**Solution**: The task names the app server. Check `hostname`.

---

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
ssh banner@stapp03
sudo su -
docker pull busybox:musl
docker tag busybox:musl busybox:media
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 37](../DAY37/task-37-copy-file-to-docker-container.md) | [🏠 Home](../../README.md) | [Day 39 ➡️](../DAY39/task-39-create-a-docker-image-from-container.md)
