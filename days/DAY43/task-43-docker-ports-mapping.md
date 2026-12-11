**🌟 Task 43 - Docker Ports Mapping**

| | |
|---|---|
| **Day** | 43 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A container must be reachable from the host through a mapped port.

👉 **Your task:** Container `<NAME>` from `nginx:alpine`, host port `<HOST_PORT>` to container port 80, running.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<HOST_PORT>` `<NAME>`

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

## 🔹 Step 3: Run the container

```bash
docker run -d --name <NAME> -p <HOST_PORT>:80 nginx:alpine
```

**Purpose**: Starts a brand-new container named `<NAME>` in the background (`-d` = detached, so it doesn't tie up your terminal). Giving it a name means later commands can refer to `<NAME>` instead of a random container ID.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps                               # PORTS: 0.0.0.0:<HOST_PORT>->80/tcp
curl -I http://localhost:<HOST_PORT>
```

> [!NOTE]
> **Expected Result:**
> - PORTS: 0.0.0.0:<HOST_PORT>->80/tcp.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: port is already allocated**
**Symptoms**: `port is already allocated`.
**Solution**: Another container uses the port. , then stop it:
```bash
docker ps
```

### **Issue 2: Name already in use**
**Symptoms**: Name already in use.
**Solution**: Run:
```bash
docker rm -f <NAME>
```

### **Issue 3: curl fails**
**Symptoms**: Curl fails.
**Solution**: Wait a moment and read:

---:
```bash
docker logs <NAME>
```

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
ssh banner@stapp03
sudo su -
docker run -d --name <NAME> -p <HOST_PORT>:80 nginx:alpine
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 42](../DAY42/task-42-create-a-docker-network.md) | [🏠 Home](../../README.md) | [Day 44 ➡️](../DAY44/task-44-write-a-docker-compose-file.md)
