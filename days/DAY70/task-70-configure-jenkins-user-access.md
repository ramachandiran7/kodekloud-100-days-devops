**🌟 Task 70 - Configure Jenkins User Access**

| | |
|---|---|
| **Day** | 70 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A new Jenkins user must be created and limited with matrix authorization.

👉 **Your task:** Create user `<USER>`, install Matrix Authorization Strategy, give the user the permissions in the task, keep admin with full access.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<USER>`

---

## 🔹 Step 1: Manage Jenkins > Users > Create User

---

## 🔹 Step 2: Manage Jenkins > Plugins

---

## 🔹 Step 3: Manage Jenkins > Security > Authorization

---

## 🔹 Step 4: In the matrix

---

## 🔹 Step 5: Save

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - Log out, log in as `<USER>`: you can see Jenkins but only do what you were allowed to. Log back in as admin.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Locked out after enabling matrix**
**Symptoms**: Locked out after enabling matrix.
**Solution**: Give admin all permissions before saving.

### **Issue 2: The user cannot log in**
**Symptoms**: The user cannot log in.
**Solution**: Create the user under Manage Jenkins, then Users.

### **Issue 3: Wrong permissions**
**Symptoms**: Wrong permissions.
**Solution**: Tick only what the task lists.

---

## 📋 Quick Command Reference

**On jenkins@jenkins:**
```bash

```

---

## 💡 Additional Tips

- if you forget to give admin full access, you lock yourself out. Add admin first, then save.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 69](../DAY69/task-69-install-jenkins-plugins.md) | [🏠 Home](../../README.md) | [Day 71 ➡️](../DAY71/task-71-configure-jenkins-job-for-package-installation.md)
