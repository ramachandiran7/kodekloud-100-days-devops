**🌟 Task 72 - Jenkins Parameterized Builds**

| | |
|---|---|
| **Day** | 72 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

A parameterized Jenkins job must accept a string and a choice value and print them.

👉 **Your task:** Job `parameterized-job`: string `Stage` (default `Build`), choice `env` (`Development`, `Staging`, `Production`), echo both, build once with `env=Staging`.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: New Item

---

## 🔹 Step 2: This project is parameterized

---

## 🔹 Step 3: Build Steps > Execute shell

```bash
echo "Stage is: $Stage"
echo "Environment is: $env"
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 4: Save > Build with Parameters > `env=Staging` > Build

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - Console Output shows both values.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Build with Parameters is missing**
**Symptoms**: Build with Parameters is missing.
**Solution**: Tick **This project is parameterized**.

### **Issue 2: Values are empty in the console**
**Symptoms**: Values are empty in the console.
**Solution**: Parameter names are case-sensitive.

### **Issue 3: The choice list is wrong**
**Symptoms**: The choice list is wrong.
**Solution**: Put one choice per line.

---

## 📋 Quick Command Reference

**On jenkins@jenkins:**
```bash
echo "Stage is: $Stage"
echo "Environment is: $env"
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 71](../DAY71/task-71-configure-jenkins-job-for-package-installation.md) | [🏠 Home](../../README.md) | [Day 73 ➡️](../DAY73/task-73-jenkins-scheduled-jobs.md)
