**🌟 Task 39 - Create a Docker Image From Container**

| | |
|---|---|
| **Day** | 39 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A running container has been tuned by hand. Capture it as a new image.

👉 **Your task:** Commit running container `<CONTAINER>` to a new image `<NAME>:<TAG>` (e.g. `beta:datacenter`).

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<CONTAINER>` `<NAME>` `<TAG>`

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

## 🔹 Step 3: Create the image from the container

```bash
docker commit <CONTAINER> <NAME>:<TAG>
```

**Purpose**: Freezes the current state of the container `<CONTAINER>` (including any manual changes you made inside it) into a brand-new image called `<NAME>:<TAG>`.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker images | grep <NAME>
```

> [!NOTE]
> **Expected Result:**
> - Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: No such container**
**Symptoms**: `No such container`.
**Solution**: for the exact name:
```bash
docker ps -a
```

### **Issue 2: The image is not listed**
**Symptoms**: The image is not listed.
**Solution**: Check the `<NAME>:<TAG>` format and run:
```bash
docker images
```

### **Issue 3: Wrong image name**
**Symptoms**: Wrong image name.
**Solution**: The task sets the name and tag. Match them exactly.

---

## 📋 Quick Command Reference

**On tony@stapp01:**
```bash
ssh tony@stapp01
sudo su -
docker commit <CONTAINER> <NAME>:<TAG>
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 38](../DAY38/task-38-pull-docker-image.md) | [🏠 Home](../../README.md) | [Day 40 ➡️](../DAY40/task-40-docker-exec-operations.md)
