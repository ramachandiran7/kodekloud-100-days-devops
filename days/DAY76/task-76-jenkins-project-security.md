**🌟 Task 76 - Jenkins Project Security**

| | |
|---|---|
| **Day** | 76 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

Fine-grained, per-job permissions must be given to two users on a Jenkins job.

👉 **Your task:** For job `Packages`, give users `sam` and `rohan` specific permissions with inheritance.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Make sure the users exist (Manage Jenkins > Users) and the Matrix Authorization…

---

## 🔹 Step 2: Manage Jenkins > Security > Authorization

---

## 🔹 Step 3: Open job Packages > Configure > tick Enable project-based security

---

## 🔹 Step 4: Inheritance Strategy

---

## 🔹 Step 5: Add users and tick permissions

---

## 🔹 Step 6: Save

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - Log in as `sam` and `rohan` separately and confirm the buttons match.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: The user cannot see the job**
**Symptoms**: The user cannot see the job.
**Solution**: They need **Overall > Read** and **Job > Read**.

### **Issue 2: Permissions are not applied**
**Symptoms**: Permissions are not applied.
**Solution**: Enable **project-based security** on the job.

### **Issue 3: Locked out**
**Symptoms**: Locked out.
**Solution**: Keep admin with full rights.

---

## 📋 Quick Command Reference

**On jenkins@jenkins:**
```bash

```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 75](../DAY75/task-75-jenkins-slave-nodes.md) | [🏠 Home](../../README.md) | [Day 77 ➡️](../DAY77/task-77-jenkins-deploy-pipeline.md)
