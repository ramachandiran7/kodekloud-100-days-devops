**🌟 Task 80 - Jenkins Chained Builds**

| | |
|---|---|
| **Day** | 80 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

A second job must run after the deployment job succeeds and restart Apache on the app servers.

👉 **Your task:** Job 1 `nautilus-app-deployment` deploys code. Job 2 `manage-services` restarts Apache on all app servers only if Job 1 is stable.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<BANNER_PASSWORD>` `<STEVE_PASSWORD>` `<TONY_PASSWORD>`

---

## 🔹 Step 1: Build Job 1 exactly as in Day 79

---

## 🔹 Step 2: New Item

---

## 🔹 Step 3: Build Triggers > Build after other projects are built

---

## 🔹 Step 4: Build Steps > Execute shell

```bash
sshpass -p '<TONY_PASSWORD>'   ssh -o StrictHostKeyChecking=no tony@stapp01   "sudo systemctl restart httpd"
sshpass -p '<STEVE_PASSWORD>'  ssh -o StrictHostKeyChecking=no steve@stapp02  "sudo systemctl restart httpd"
sshpass -p '<BANNER_PASSWORD>' ssh -o StrictHostKeyChecking=no banner@stapp03 "sudo systemctl restart httpd"
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 5: Save

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - Run Job 1 and watch Job 2 start by itself. Console Output of Job 2 shows three successful restarts.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Job 2 never starts**
**Symptoms**: Job 2 never starts.
**Solution**: Job 1 must be stable (not unstable or failed).

### **Issue 2: sshpass: command not found**
**Symptoms**: `sshpass: command not found`.
**Solution**: Install EPEL and sshpass on the Jenkins server.

### **Issue 3: Restart fails**
**Symptoms**: Restart fails.
**Solution**: The SSH user needs sudo rights.

---

## 📋 Quick Command Reference

**On jenkins@jenkins (continuing from the step above):**
```bash
sshpass -p '<TONY_PASSWORD>'   ssh -o StrictHostKeyChecking=no tony@stapp01   "sudo systemctl restart httpd"
sshpass -p '<STEVE_PASSWORD>'  ssh -o StrictHostKeyChecking=no steve@stapp02  "sudo systemctl restart httpd"
sshpass -p '<BANNER_PASSWORD>' ssh -o StrictHostKeyChecking=no banner@stapp03 "sudo systemctl restart httpd"
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 79](../DAY79/task-79-jenkins-deployment-job.md) | [🏠 Home](../../README.md) | [Day 81 ➡️](../DAY81/task-81-jenkins-multistage-pipeline.md)
