**🌟 Task 18 - Configure LAMP server**

| | |
|---|---|
| **Day** | 18 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A WordPress site is planned. Build the LAMP stack: Apache and PHP on the app servers and a MariaDB database on the database server.

👉 **Your task:** Apache + PHP on all app servers (port `<PORT>`), MariaDB on the DB server with database `<DB_NAME>` and user `<DB_USER>`. `/var/www/html` is a shared mount.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<DB_NAME>` `<DB_PASS>` `<DB_USER>` `<PORT>`

---

## 🔹 Step 1: On EACH app server (stapp01, stapp02, stapp03)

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

## 🔹 Step 3: Install the packages

```bash
yum install -y httpd php php-mysqlnd php-gd php-xml php-mbstring
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 4: Edit the configuration with sed

```bash
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
```

**Purpose**: Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

## 🔹 Step 5: Start and enable the service

```bash
systemctl enable --now httpd
systemctl restart httpd
```

**Purpose**: `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🔹 Step 6: Check the network

```bash
ss -tlnp | grep <PORT>
exit; exit
```

**Purpose**: Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port.

---

## 🔹 Step 7: On the DB server

```bash
ssh peter@stdb01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 8: Switch to root (recheck)

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 9: Install the packages (recheck)

```bash
yum install -y mariadb-server
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 10: Start and enable the service (recheck)

```bash
systemctl enable --now mariadb
```

**Purpose**: `enable --now` does two things at once: turns `mariadb` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🔹 Step 11: Work with the database

```bash
mysql
```

**Purpose**: Opens MariaDB/MySQL's interactive prompt as the current (root) user.

---

## 🔹 Step 12: Run the SQL statements

```sql
CREATE DATABASE <DB_NAME>;
CREATE USER '<DB_USER>'@'%' IDENTIFIED BY '<DB_PASS>';
GRANT ALL PRIVILEGES ON <DB_NAME>.* TO '<DB_USER>'@'%';
FLUSH PRIVILEGES;
EXIT;
```

**Purpose**: Creates an empty database with the given name, ready for tables to be added to it.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - Open the LBR's **App** button: it should show a database connection success message with the username.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: App page says database connection failed**
**Symptoms**: App page says database connection failed.
**Solution**: The user or host is wrong. Create it as `'<DB_USER>'@'%'` and run `FLUSH PRIVILEGES;`.

### **Issue 2: Apache does not listen on the new port**
**Symptoms**: Apache does not listen on the new port.
**Solution**: Edit `Listen`, then:
```bash
systemctl restart httpd
```

### **Issue 3: Access denied for user**
**Symptoms**: `Access denied for user`.
**Solution**: Password mismatch. Re-create the user with the task's password.

---

## 📋 Quick Command Reference

**Repeat on all three app servers:**
```bash
ssh tony@stapp01
```

**On tony@stapp01 (continuing from the step above):**
```bash
sudo su -
yum install -y httpd php php-mysqlnd php-gd php-xml php-mbstring
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
systemctl enable --now httpd
systemctl restart httpd
ss -tlnp | grep <PORT>
exit; exit
```

**On peter@stdb01:**
```bash
ssh peter@stdb01
```

**On tony@stapp01 (continuing from the step above):**
```bash
sudo su -
yum install -y mariadb-server
systemctl enable --now mariadb
mysql
```

---

## 💡 Additional Tips

- the user host must be `'%'` (or the app servers' IPs) because connections come from other machines.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 17](../DAY17/task-17-install-and-configure-postgresql.md) | [🏠 Home](../../README.md) | [Day 19 ➡️](../DAY19/task-19-install-and-configure-web-application.md)
