**🌟 Task 17 - Install and Configure PostgreSQL**

| | |
|---|---|
| **Day** | 17 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A new application needs a PostgreSQL database and a user that can use it.

👉 **Your task:** On `stdb01` create database user `<DB_USER>` / password `<DB_PASS>`, create `<DB_NAME>`, grant all privileges. Do not restart PostgreSQL.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<DB_NAME>` `<DB_PASS>` `<DB_USER>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh peter@stdb01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Run the commands

```bash
sudo -u postgres psql
```

**Purpose**: Switches to the `postgres` system account and opens PostgreSQL's interactive prompt — the standard way to run admin SQL right after a fresh install, before any other database user exists.

---

## 🔹 Step 4: Run the SQL statements

```sql
CREATE USER <DB_USER> WITH PASSWORD '<DB_PASS>';
CREATE DATABASE <DB_NAME>;
GRANT ALL PRIVILEGES ON DATABASE <DB_NAME> TO <DB_USER>;
\l
\du
\q
```

**Purpose**: Creates a new PostgreSQL login role with a password.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - `\l` lists the database; `\du` lists the user.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Cannot connect with psql**
**Symptoms**: Cannot connect with `psql`.
**Solution**: Run:
```bash
sudo -u postgres psql
```

### **Issue 2: role already exists**
**Symptoms**: `role already exists`.
**Solution**: It exists. Use `ALTER USER <DB_USER> WITH PASSWORD '<DB_PASS>';`.

### **Issue 3: SQL syntax error**
**Symptoms**: SQL syntax error.
**Solution**: Every statement ends with `;` and the password is in single quotes.

---

## 📋 Quick Command Reference

**On peter@stdb01:**
```bash
ssh peter@stdb01
sudo su -
sudo -u postgres psql
```

---

## 💡 Additional Tips

- do not restart the service. Quote the password with single quotes.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 16](../DAY16/task-16-install-and-configure-nginx-as-an-lbr.md) | [🏠 Home](../../README.md) | [Day 18 ➡️](../DAY18/task-18-configure-lamp-server.md)
