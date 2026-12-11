**🌟 Task 74 - Jenkins Database Backup Job**

| | |
|---|---|
| **Day** | 74 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A scheduled job must dump a database and copy the backup to the backup server.

👉 **Your task:** Job `database-backup` every 10 minutes: `mysqldump` of `<DB_NAME>` on `stdb01`, named `db_$(date +%F).sql`, copied to `/home/clint/db_backups` on `stbkp01`.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<CLINT_PASSWORD>` `<DB_NAME>` `<DB_PASS>` `<DB_USER>`

---

## 🔹 Step 1: Install Publish Over SSH; add an SSH server `stdb01` (user from the lab page) under…

---

## 🔹 Step 2: Prep on `stdb01`: `sudo yum install -y epel-release sshpass` (and `mysql` client if…

---

## 🔹 Step 3: New Item

---

## 🔹 Step 4: Build Triggers > Build periodically

---

## 🔹 Step 5: Build Steps > Send files or execute commands over SSH

```bash
mkdir -p /tmp/db-backup
mysqldump -u <DB_USER> -p'<DB_PASS>' <DB_NAME> > /tmp/db-backup/db_$(date +%F).sql
sshpass -p '<CLINT_PASSWORD>' scp -o StrictHostKeyChecking=no /tmp/db-backup/db_$(date +%F).sql clint@stbkp01:/home/clint/db_backups/
rm -f /tmp/db-backup/db_$(date +%F).sql
```

**Purpose**: Creates the directory `/tmp/db-backup` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

## 🔹 Step 6: Save > Build Now

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - `ssh clint@stbkp01 "ls -l /home/clint/db_backups"` shows `db_YYYY-MM-DD.sql`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Access denied in mysqldump**
**Symptoms**: `Access denied` in mysqldump.
**Solution**: Wrong DB user or password.

### **Issue 2: scp fails**
**Symptoms**: `scp` fails.
**Solution**: The destination directory must exist on stbkp01.

### **Issue 3: Wrong file name**
**Symptoms**: Wrong file name.
**Solution**: Use `db_$(date +%F).sql`.

---

## 📋 Quick Command Reference

**On jenkins@jenkins (continuing from the step above):**
```bash
mkdir -p /tmp/db-backup
mysqldump -u <DB_USER> -p'<DB_PASS>' <DB_NAME> > /tmp/db-backup/db_$(date +%F).sql
sshpass -p '<CLINT_PASSWORD>' scp -o StrictHostKeyChecking=no /tmp/db-backup/db_$(date +%F).sql clint@stbkp01:/home/clint/db_backups/
rm -f /tmp/db-backup/db_$(date +%F).sql
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 73](../DAY73/task-73-jenkins-scheduled-jobs.md) | [🏠 Home](../../README.md) | [Day 75 ➡️](../DAY75/task-75-jenkins-slave-nodes.md)
