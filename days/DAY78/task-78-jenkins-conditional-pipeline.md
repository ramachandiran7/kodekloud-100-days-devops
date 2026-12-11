**🌟 Task 78 - Jenkins Conditional Pipeline**

| | |
|---|---|
| **Day** | 78 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A pipeline must deploy either the master or the feature branch, chosen at build time.

👉 **Your task:** Pipeline with a `BRANCH` choice parameter (`master` or `feature`) that deploys only that branch.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: New Item

---

## 🔹 Step 2: Pipeline > Definition: Pipeline script

```groovy
pipeline {
    agent { label 'ststor01' }
    parameters {
        choice(name: 'BRANCH', choices: ['master', 'feature'], description: 'Branch to deploy')
    }
    stages {
        stage('Deploy') {
            steps {
                sh """
                    cd /var/www/html
                    git fetch --all
                    git checkout ${params.BRANCH}
                    git pull origin ${params.BRANCH}
                """
            }
        }
    }
}
```

---

## 🔹 Step 3: Click Save

---

## 🔹 Step 4: Click Build with Parameters, choose `master`, click Build, then open the LBR page

---

## 🔹 Step 5: Build again with `feature` and check the LBR page again

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://stlb01
```

> [!NOTE]
> **Expected Result:**
> - Run **Build with Parameters** once with `master` and once with `feature`. After each run:
> - The page changes to match the branch you deployed, and the console ends with `Finished: SUCCESS`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: checkout fails because of local changes**
**Symptoms**: `checkout` fails because of local changes.
**Solution**: `git stash` or first:
```bash
git checkout -- .
```

### **Issue 2: Branch not found**
**Symptoms**: Branch not found.
**Solution**: before the checkout:
```bash
git fetch --all
```

### **Issue 3: The parameter is not used**
**Symptoms**: The parameter is not used.
**Solution**: Use `${params.BRANCH}` inside a double-quoted shell string.

---

## 📋 Quick Command Reference

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 77](../DAY77/task-77-jenkins-deploy-pipeline.md) | [🏠 Home](../../README.md) | [Day 79 ➡️](../DAY79/task-79-jenkins-deployment-job.md)
