**🌟 Task 9 - MariaDB Troubleshooting**

| | |
|---|---|
| **Day** | 9 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

The MariaDB service on the database server has stopped working and must be brought back.

**Requirements:**
a. MariaDB is down on the DB server (stdb01). Find the cause and restore it.
b. 📍 This is carried out on **`ssh peter@stdb01`, then `sudo su -`**.

👉 **Your task:** MariaDB is down on the DB server (stdb01). Find the cause and restore it — and the rest of the checklist above.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: See the failure

```bash
systemctl status mariadb
journalctl -xeu mariadb | tail -40
tail -30 /var/log/mariadb/mariadb.log
```

**Purpose**: Shows whether `mariadb` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves.

---

## 🔹 Step 2: Check the usual suspects

```bash
ls -ld /var/lib/mysql /var/run/mariadb /var/log/mariadb
ls -l /var/lib/mysql | head
df -h                                 # full disk?
ss -tlnp | grep 3306                  # port already taken?
```

**Purpose**: Lists `/var/lib/mysql` itself (`-d`) rather than what's inside it, in long format (`-l`) showing permissions, owner and group — handy for checking a *directory's* own permissions.

> [!NOTE]
> **Expected Result:**
> - Port already taken?.

---

## 🔹 Step 3: Fix what you found (most common: wrong owner / missing dir)

```bash
mkdir -p /var/lib/mysql
chown -R mysql:mysql /var/lib/mysql
chmod 755 /var/lib/mysql
chown -R mysql:mysql /var/log/mariadb /var/run/mariadb 2>/dev/null
```

**Purpose**: Creates the directory `/var/lib/mysql` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

## 🔹 Step 4: Start and enable

```bash
systemctl start mariadb
systemctl enable mariadb
systemctl status mariadb
```

**Purpose**: Starts the `mariadb` service right now.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
mysql -e "SHOW DATABASES;"
```

> [!NOTE]
> **Expected Result:**
> - Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Journal mentions permission denied on /var/lib/mysql**
**Symptoms**: Journal mentions permission denied on `/var/lib/mysql`.
**Solution**: Run:
```bash
chown -R mysql:mysql /var/lib/mysql
```

### **Issue 2: Address already in use**
**Symptoms**: `Address already in use`.
**Solution**: Run and look for 3306. Stop whatever holds the port:
```bash
ss -tlnp
```

### **Issue 3: Missing directory or No space left on device**
**Symptoms**: Missing directory or `No space left on device`.
**Solution**: Create the directory and fix ownership. Check `df -h` for a full disk.

---

## 📋 Quick Command Reference

**On peter@stdb01:**
```bash
systemctl status mariadb
journalctl -xeu mariadb | tail -40
tail -30 /var/log/mariadb/mariadb.log
ls -ld /var/lib/mysql /var/run/mariadb /var/log/mariadb
ls -l /var/lib/mysql | head
df -h                                 # full disk?
ss -tlnp | grep 3306                  # port already taken?
mkdir -p /var/lib/mysql
chown -R mysql:mysql /var/lib/mysql
chmod 755 /var/lib/mysql
chown -R mysql:mysql /var/log/mariadb /var/run/mariadb 2>/dev/null
systemctl start mariadb
systemctl enable mariadb
systemctl status mariadb
```

---

## 💡 Additional Tips

- read the journal first. The fix depends on the error (permissions, missing directory, config typo in `/etc/my.cnf`, disk full).
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 08](../DAY08/task-8-install-ansible.md) | [🏠 Home](../../README.md) | [Day 10 ➡️](../DAY10/task-10-linux-bash-scripts.md)
