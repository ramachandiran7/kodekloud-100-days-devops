**🌟 Task 37 - Copy File to Docker Container**

| | |
|---|---|
| **Day** | 37 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

An encrypted file on the Docker host must be copied into a running container.

👉 **Your task:** Copy `/tmp/nautilus.txt.gpg` from the Docker host to `/opt/` in container `<CONTAINER>`, unmodified.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<CONTAINER>`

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

## 🔹 Step 3: Check Docker

```bash
docker ps                               # confirm the container is running
```

**Purpose**: Lists the containers that are currently running.

> [!NOTE]
> **Expected Result:**
> - Confirm the container is running.

---

## 🔹 Step 4: Copy the file into the container

```bash
docker cp /tmp/nautilus.txt.gpg <CONTAINER>:/opt/
```

**Purpose**: Copies a file between the Docker host and a container's own filesystem (works in either direction, depending on which side names the container).

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker exec <CONTAINER> ls -l /opt/
md5sum /tmp/nautilus.txt.gpg
docker exec <CONTAINER> md5sum /opt/nautilus.txt.gpg    # checksums match
```

> [!NOTE]
> **Expected Result:**
> - Checksums match.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: No such container**
**Symptoms**: `No such container`.
**Solution**: for the real name. Start it if stopped:
```bash
docker ps -a
```

### **Issue 2: Source file not found**
**Symptoms**: Source file not found.
**Solution**: The file is on the Docker host. Check `ls -l /tmp/`.

### **Issue 3: Checksums differ**
**Symptoms**: Checksums differ.
**Solution**: Copy again and do not edit the file.

---

## 📋 Quick Command Reference

**On tony@stapp01:**
```bash
ssh tony@stapp01
sudo su -
docker ps                               # confirm the container is running
docker cp /tmp/nautilus.txt.gpg <CONTAINER>:/opt/
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 36](../DAY36/task-36-deploy-nginx-container-on-application-server.md) | [🏠 Home](../../README.md) | [Day 38 ➡️](../DAY38/task-38-pull-docker-image.md)
