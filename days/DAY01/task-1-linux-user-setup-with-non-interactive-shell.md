**🌟 Task 1 - Linux User Setup with Non-Interactive Shell**

| | |
|---|---|
| **Day** | 1 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

The xFusionCorp Industries admin team needs a service account that cannot open an interactive shell, to meet the requirements of a backup agent tool.

**Requirements:**
a. Create user `<USER>` with a non-interactive shell on `stapp02`.
b. 📍 This is carried out on **the app server named in the task (App Server 2 = stapp02, user steve)**.

👉 **Your task:** Create user `<USER>` with a non-interactive shell on `stapp02` — and the rest of the checklist above.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<USER>`

---

## 🔹 Step 1: From jump host, log in to the server

```bash
ssh steve@stapp02
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Confirm the user does not already exist (no output = good)

```bash
grep <USER> /etc/passwd
```

**Purpose**: Same check as above, just with `grep` reading the file directly instead of through `cat`.

---

## 🔹 Step 4: Check which nologin path this OS uses

```bash
which nologin                        # /sbin/nologin or /usr/sbin/nologin
```

**Purpose**: Prints the full path of the `nologin` program that would run if you typed its name — useful for confirming it's installed and *which* copy you'd actually get.

> [!NOTE]
> **Expected Result:**
> - /sbin/nologin or /usr/sbin/nologin.

---

## 🔹 Step 5: Create the user

```bash
useradd <USER> -s /sbin/nologin
```

**Purpose**: Creates a new user account whose login shell is `nologin`, a fake shell that immediately rejects any interactive login. The account can still own files and run background services — it just can never hand you a terminal.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
getent passwd <USER>                 # last field must be the nologin path
id <USER>
```

> [!NOTE]
> **Expected Result:**
> - Last field must be the nologin path.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: useradd: user already exists**
**Symptoms**: `useradd: user already exists`.
**Solution**: Check with `grep <USER> /etc/passwd`. If only the shell is wrong, fix it:
```bash
usermod -s /sbin/nologin <USER>
```

### **Issue 2: command not found / Permission denied**
**Symptoms**: `command not found` / `Permission denied`.
**Solution**: You are not root. Run first:
```bash
sudo su -
```

### **Issue 3: Shell column still shows /bin/bash**
**Symptoms**: Shell column still shows `/bin/bash`.
**Solution**: Wrong flag or path. Check `which nologin` and re-apply with:

---:
```bash
usermod -s
```

## 📋 Quick Command Reference

**On steve@stapp02:**
```bash
ssh steve@stapp02
sudo su -
grep <USER> /etc/passwd
which nologin                        # /sbin/nologin or /usr/sbin/nologin
useradd <USER> -s /sbin/nologin
```

---

## 💡 Additional Tips

- a non-interactive shell stops anyone logging in as this account, which suits service/backup accounts.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[🏠 Home](../../README.md) | [Day 02 ➡️](../DAY02/task-2-temporary-user-setup-with-expiry.md)
