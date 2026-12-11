**🌟 Task 4 - Script Execution Permissions**

| | |
|---|---|
| **Day** | 4 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

A script left on an app server cannot be run by the team. It needs the correct executable permissions.

👉 **Your task:** Make `/tmp/xfusioncorp.sh` executable for everyone on `stapp01`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Log in to the server

```bash
ssh tony@stapp01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Check the current state

```bash
ls -l /tmp/xfusioncorp.sh            # before
```

**Purpose**: Lists files in long format: permissions, owner, group, size and modification time all in one line.

---

## 🔹 Step 3: Set the file permissions

```bash
sudo chmod a+x /tmp/xfusioncorp.sh   # adds execute for user, group, others
```

**Purpose**: Sets permissions on `/tmp/xfusioncorp.sh` so that everyone gets execute permission added, on top of whatever they already had.

> [!NOTE]
> **Expected Result:**
> - Adds execute for user, group, others.

---

## 🔹 Step 4: Check the current state (recheck)

```bash
ls -l /tmp/xfusioncorp.sh            # after
```

**Purpose**: Lists files in long format: permissions, owner, group, size and modification time all in one line.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ls -l /tmp/xfusioncorp.sh            # after
```

> [!NOTE]
> **Expected Result:**
> - The permission string shows `x` three times, e.g. `-rwxr-xr-x`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Operation not permitted**
**Symptoms**: `Operation not permitted`.
**Solution**: Use the command shown in the matching step above.

### **Issue 2: Others still cannot run the script**
**Symptoms**: Others still cannot run the script.
**Solution**: Only the owner bit was set. Use `755`:
```bash
chmod a+x
```

### **Issue 3: Changed on the wrong server**
**Symptoms**: Changed on the wrong server.
**Solution**: The task names the app server. Check `hostname`.

---

## 📋 Quick Command Reference

**On tony@stapp01:**
```bash
ssh tony@stapp01
ls -l /tmp/xfusioncorp.sh            # before
sudo chmod a+x /tmp/xfusioncorp.sh   # adds execute for user, group, others
ls -l /tmp/xfusioncorp.sh            # after
```

---

## 💡 Additional Tips

- `chmod 755` also works. `a+x` leaves other bits untouched.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 03](../DAY03/task-3-secure-root-ssh-access.md) | [🏠 Home](../../README.md) | [Day 05 ➡️](../DAY05/task-5-selinux-installation-and-configuration.md)
