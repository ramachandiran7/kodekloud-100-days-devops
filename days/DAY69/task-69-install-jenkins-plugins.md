**🌟 Task 69 - Install Jenkins Plugins**

| | |
|---|---|
| **Day** | 69 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

Jenkins needs the Git and GitLab plugins installed.

👉 **Your task:** Install the Git and GitLab plugins.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Log in as admin

---

## 🔹 Step 2: Manage Jenkins > Plugins > Available plugins

---

## 🔹 Step 3: Search `Git`, tick Git

---

## 🔹 Step 4: Click Install, then tick Restart Jenkins when installation is complete and no jobs are…

---

## 🔹 Step 5: When Jenkins is back, log in again

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - **Plugins > Installed plugins**, search `Git` and `GitLab`: both listed.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Plugin not found**
**Symptoms**: Plugin not found.
**Solution**: Search under Available plugins. Refresh the plugin index if the list is empty.

### **Issue 2: The plugin shows pending restart**
**Symptoms**: The plugin shows pending restart.
**Solution**: Restart Jenkins from Manage Jenkins.

### **Issue 3: Install fails**
**Symptoms**: Install fails.
**Solution**: Check the Jenkins server has internet access.

---

## 📋 Quick Command Reference

**On jenkins@jenkins:**
```bash

```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 68](../DAY68/task-68-set-up-jenkins-server.md) | [🏠 Home](../../README.md) | [Day 70 ➡️](../DAY70/task-70-configure-jenkins-user-access.md)
