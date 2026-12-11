**🌟 Task 79 - Jenkins Deployment Job**

| | |
|---|---|
| **Day** | 79 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A job must deploy code to the web root automatically whenever the repository changes.

👉 **Your task:** Job `nautilus-app-deployment`: poll Gitea `master` and copy the code to `/var/www/html` on the Storage Server. Apache runs on port 8080 on all app servers.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Repeat on stapp01, stapp02, stapp03

```bash
sudo yum install -y httpd
sudo sed -i 's/^Listen .*/Listen 8080/' /etc/httpd/conf/httpd.conf
sudo systemctl enable --now httpd
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 2: New Item

---

## 🔹 Step 3: General > Restrict where this project can be run

---

## 🔹 Step 4: Source Code Management > Git

---

## 🔹 Step 5: Build Triggers > Poll SCM

---

## 🔹 Step 6: Build Steps > Execute shell

```bash
sudo chown -R sarah:sarah /var/www/html 2>/dev/null || true
rm -rf /var/www/html/*
cp -r $WORKSPACE/* /var/www/html/
```

**Purpose**: Recursively changes who owns `/var/www/html` (and everything inside it) to `sarah:sarah` — the part before the colon is the owning user, the part after is the owning group.

---

## 🔹 Step 7: Save > Build Now

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - LBR URL shows the page. Push a change in Gitea (edit `index.html`) and watch a new build start within a minute.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Polling does not trigger**
**Symptoms**: Polling does not trigger.
**Solution**: Set the schedule `* * * * *` and the branch `*/master`.

### **Issue 2: Files are not copied**
**Symptoms**: Files are not copied.
**Solution**: The node label must be `ststor01`. Check permissions of `/var/www/html`.

### **Issue 3: The LBR page fails**
**Symptoms**: The LBR page fails.
**Solution**: Apache must listen on 8080 on all app servers.

---

## 📋 Quick Command Reference

**Repeat on stapp01, stapp02, stapp03:**
```bash
sudo yum install -y httpd
sudo sed -i 's/^Listen .*/Listen 8080/' /etc/httpd/conf/httpd.conf
sudo systemctl enable --now httpd
```

**On jenkins@jenkins (continuing from the step above):**
```bash
sudo chown -R sarah:sarah /var/www/html 2>/dev/null || true
rm -rf /var/www/html/*
cp -r $WORKSPACE/* /var/www/html/
```

---

## 💡 Additional Tips

- adjust ownership and paths to what the task says.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 78](../DAY78/task-78-jenkins-conditional-pipeline.md) | [🏠 Home](../../README.md) | [Day 80 ➡️](../DAY80/task-80-jenkins-chained-builds.md)
