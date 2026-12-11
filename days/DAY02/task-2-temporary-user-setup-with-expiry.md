**🌟 Task 2 - Temporary User Setup with Expiry**

| | |
|---|---|
| **Day** | 2 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A contractor is joining the development team for a limited time, so the admin team wants an account that expires on its own.

👉 **Your task:** Create user `<USER>` (lowercase) on `stapp03` expiring on `<YYYY-MM-DD>`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<USER>`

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

## 🔹 Step 3: Create the user

```bash
useradd -e <YYYY-MM-DD> <USER>       # e.g. useradd -e 2024-03-28 ravi
```

**Purpose**: Creates a new user account that automatically expires on the given date (`-e YYYY-MM-DD`) — after that date, the account can no longer log in, even with the right password.

> [!NOTE]
> **Expected Result:**
> - E.g. useradd -e 2024-03-28 ravi.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
chage -l <USER>                      # "Account expires" must show your date
id <USER>
```

> [!NOTE]
> **Expected Result:**
> - "Account expires" must show your date.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: invalid date**
**Symptoms**: `invalid date`.
**Solution**: Use the format YYYY-MM-DD, for example `2024-03-28`.

### **Issue 2: chage -l shows Account expires: never**
**Symptoms**: `chage -l` shows `Account expires: never`.
**Solution**: `-e` was missed. Fix:
```bash
chage -E <YYYY-MM-DD> <USER>
```

### **Issue 3: User created on the wrong server**
**Symptoms**: User created on the wrong server.
**Solution**: Check `hostname` before you start. The task names the server.

---

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
ssh banner@stapp03
sudo su -
useradd -e <YYYY-MM-DD> <USER>       # e.g. useradd -e 2024-03-28 ravi
```

---

## 💡 Additional Tips

- the date format is always YYYY-MM-DD. `-e` sets account expiry; `chage -E` can change it later.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 01](../DAY01/task-1-linux-user-setup-with-non-interactive-shell.md) | [🏠 Home](../../README.md) | [Day 03 ➡️](../DAY03/task-3-secure-root-ssh-access.md)
