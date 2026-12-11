**🌟 Task 81 - Jenkins Multistage Pipeline**

| | |
|---|---|
| **Day** | 81 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A pipeline with Deploy and Test stages must deploy the site and then check the live page.

👉 **Your task:** Pipeline `deploy-job` with stages **Deploy** and **Test** (case-sensitive names). Test checks the LBR URL content and fails fast.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: New Item

---

## 🔹 Step 2: Pipeline > Definition: Pipeline script

```groovy
pipeline {
    agent { label 'ststor01' }
    stages {
        stage('Deploy') {
            steps {
                sh '''
                    cd /var/www/html
                    git pull origin master
                '''
            }
        }
        stage('Test') {
            steps {
                sh '''
                    curl -sf http://stlb01:8091 | grep "Welcome to xFusionCorp Industries"
                '''
            }
        }
    }
}
```

---

## 🔹 Step 3: Click Save

---

## 🔹 Step 4: Click Build Now and open the Stage View

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - The Stage View shows two green stages. `curl http://stlb01:8091` prints the welcome text.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: The Test stage fails**
**Symptoms**: The Test stage fails.
**Solution**: The page text does not match. Check:
```bash
curl http://stlb01:8091
```

### **Issue 2: Stage names are wrong**
**Symptoms**: Stage names are wrong.
**Solution**: Use exactly `Deploy` and `Test`.

### **Issue 3: Wrong job type**
**Symptoms**: Wrong job type.
**Solution**: Use **Pipeline**, not Multibranch.

---

## 📋 Quick Command Reference

---

## 💡 Additional Tips

- `curl -f` plus `grep` returns non-zero when the page is missing or wrong, which fails the stage.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 80](../DAY80/task-80-jenkins-chained-builds.md) | [🏠 Home](../../README.md) | [Day 82 ➡️](../DAY82/task-82-create-ansible-inventory-for-app-server-testing.md)
