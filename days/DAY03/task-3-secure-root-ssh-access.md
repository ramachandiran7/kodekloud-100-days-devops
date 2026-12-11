**🌟 Task 3 - Secure Root SSH Access**

| | |
|---|---|
| **Day** | 3 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

After a security audit, direct root login over SSH must be disabled on every app server.

👉 **Your task:** Disable root SSH login on ALL app servers. Repeat on stapp01, stapp02, stapp03.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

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

## 🔹 Step 3: Back up, then change the setting

```bash
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
```

**Purpose**: Copies a file from source to destination.

---

## 🔹 Step 4: Check syntax BEFORE restarting (a typo can lock you out)

```bash
sshd -t
```

**Purpose**: Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

## 🔹 Step 5: Start and enable the service

```bash
systemctl restart sshd
```

**Purpose**: Stops and starts `sshd` again, so it picks up a configuration change you just made.

---

## 🔹 Step 6: Check the current state

```bash
grep -i '^PermitRootLogin' /etc/ssh/sshd_config
exit; exit
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ssh root@stapp01                     # must say: Permission denied
```

> [!NOTE]
> **Expected Result:**
> - Must say: Permission denied.
> - **from jump host:**

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: sshd fails to restart**
**Symptoms**: `sshd` fails to restart.
**Solution**: Typo in the config. `sshd -t` shows the line. Restore with:
```bash
cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
```

### **Issue 2: Root can still log in**
**Symptoms**: Root can still log in.
**Solution**: Two `PermitRootLogin` lines, or sshd was not restarted. Keep one line `PermitRootLogin no`, then:
```bash
systemctl restart sshd
```

### **Issue 3: Only one server fixed**
**Symptoms**: Only one server fixed.
**Solution**: The task says all app servers. Repeat on stapp01, stapp02 and stapp03.

---

## 📋 Quick Command Reference

**On tony@stapp01:**
```bash
ssh tony@stapp01
```

**On tony@stapp01 (continuing from the step above):**
```bash
sudo su -
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sshd -t
systemctl restart sshd
grep -i '^PermitRootLogin' /etc/ssh/sshd_config
exit; exit
```

---

## 💡 Additional Tips

- if `grep` shows two PermitRootLogin lines, edit the file with `vi` so only `PermitRootLogin no` is active.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 02](../DAY02/task-2-temporary-user-setup-with-expiry.md) | [🏠 Home](../../README.md) | [Day 04 ➡️](../DAY04/task-4-script-execution-permissions.md)
