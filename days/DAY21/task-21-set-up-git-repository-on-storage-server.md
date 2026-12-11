**🌟 Task 21 - Set Up Git Repository on Storage Server**

| | |
|---|---|
| **Day** | 21 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

Developers need a central Git repository on the storage server, created as a bare repository.

👉 **Your task:** On the storage server install Git and create a bare repo at `/opt/<NAME>.git`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<NAME>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh natasha@ststor01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Install the packages

```bash
yum install -y git
git --version
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 4: Initialise the repository

```bash
cd /opt
git init --bare <NAME>.git            # e.g. games.git
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ls -ld /opt/<NAME>.git
git -C /opt/<NAME>.git rev-parse --is-bare-repository      # true
```

> [!NOTE]
> **Expected Result:**
> - True.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: git: command not found**
**Symptoms**: `git: command not found`.
**Solution**: Run:
```bash
yum install -y git
```

### **Issue 2: The repo is not bare**
**Symptoms**: The repo is not bare.
**Solution**: Re-create it with:
```bash
git init --bare <name>.git
```

### **Issue 3: Permission denied in /opt**
**Symptoms**: `Permission denied` in `/opt`.
**Solution**: Run as root with:

---:
```bash
sudo su -
```

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
sudo su -
yum install -y git
git --version
cd /opt
git init --bare <NAME>.git            # e.g. games.git
```

---

## 💡 Additional Tips

- a bare repo has no working files. It is the shared "central" repo others push to.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 20](../DAY20/task-20-configure-nginx-php-fpm-using-unix-socket.md) | [🏠 Home](../../README.md) | [Day 22 ➡️](../DAY22/task-22-clone-git-repository-on-storage-server.md)
