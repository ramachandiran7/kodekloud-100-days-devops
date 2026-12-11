**🌟 Task 36 - Deploy Nginx Container on Application Server**

| | |
|---|---|
| **Day** | 36 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

An Nginx container must be running on an app server.

👉 **Your task:** On `stapp01` create container `<NAME>` from `nginx:alpine`, running.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<NAME>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh tony@stapp01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Run the container

```bash
docker run -d --name <NAME> nginx:alpine
```

**Purpose**: Starts a brand-new container named `<NAME>` in the background (`-d` = detached, so it doesn't tie up your terminal). Giving it a name means later commands can refer to `<NAME>` instead of a random container ID.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps                               # STATUS shows "Up"
docker ps -a --filter name=<NAME>
```

> [!NOTE]
> **Expected Result:**
> - STATUS shows "Up".

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: container name already in use**
**Symptoms**: `container name already in use`.
**Solution**: Remove the old one with , then run again:
```bash
docker rm -f <NAME>
```

### **Issue 2: Image pull fails**
**Symptoms**: Image pull fails.
**Solution**: Check the tag spelling `nginx:alpine`.

### **Issue 3: The container exited**
**Symptoms**: The container exited.
**Solution**: Read:

---:
```bash
docker logs <NAME>
```

## 📋 Quick Command Reference

**On tony@stapp01:**
```bash
ssh tony@stapp01
sudo su -
docker run -d --name <NAME> nginx:alpine
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 35](../DAY35/task-35-install-docker-packages-and-start-docker-service.md) | [🏠 Home](../../README.md) | [Day 37 ➡️](../DAY37/task-37-copy-file-to-docker-container.md)
