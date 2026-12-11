**🌟 Task 73 - Jenkins Scheduled Jobs**

| | |
|---|---|
| **Day** | 73 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A scheduled job must copy Apache logs from an app server to the storage server every 10 minutes.

👉 **Your task:** Job `copy-logs` every 10 minutes: copy `/var/log/httpd/*_log` from `stapp02` to `/usr/src/sysops` on `ststor01`.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<NATASHA_PASSWORD>`

---

## 🔹 Step 1: Install SSH Credentials, Publish Over SSH

---

## 🔹 Step 2: Manage Jenkins > System > Publish over SSH > SSH Servers > Add

---

## 🔹 Step 3: Prep on `stapp02` (sshpass lets scp run without a prompt)

```bash
ssh steve@stapp02
sudo yum install -y epel-release && sudo yum install -y sshpass
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 4: Prep on `ststor01`: `ssh natasha@ststor01 "ls -ld /usr/src/sysops"` (must exist and be…

---

## 🔹 Step 5: New Item

---

## 🔹 Step 6: Build Triggers > Build periodically

---

## 🔹 Step 7: Build Steps > Send files or execute commands over SSH

```bash
sudo sshpass -p '<NATASHA_PASSWORD>' scp -o StrictHostKeyChecking=no /var/log/httpd/access_log /var/log/httpd/error_log natasha@ststor01:/usr/src/sysops/
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 8: Save > Build Now

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - `ssh natasha@ststor01 "ls -l /usr/src/sysops"` shows both logs. Wait 10 minutes and the next scheduled run appears.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: sshpass: command not found**
**Symptoms**: `sshpass: command not found`.
**Solution**: Install it on stapp02 (EPEL).

### **Issue 2: Permission denied reading the logs**
**Symptoms**: Permission denied reading the logs.
**Solution**: Use in the exec command:
```bash
sudo
```

### **Issue 3: The schedule does not fire**
**Symptoms**: The schedule does not fire.
**Solution**: Use `*/10 * * * *` under Build periodically.

---

## 📋 Quick Command Reference

**On steve@stapp02:**
```bash
ssh steve@stapp02
sudo yum install -y epel-release && sudo yum install -y sshpass
```

**On jenkins@jenkins (continuing from the step above):**
```bash
sudo sshpass -p '<NATASHA_PASSWORD>' scp -o StrictHostKeyChecking=no /var/log/httpd/access_log /var/log/httpd/error_log natasha@ststor01:/usr/src/sysops/
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 72](../DAY72/task-72-jenkins-parameterized-builds.md) | [🏠 Home](../../README.md) | [Day 74 ➡️](../DAY74/task-74-jenkins-database-backup-job.md)
