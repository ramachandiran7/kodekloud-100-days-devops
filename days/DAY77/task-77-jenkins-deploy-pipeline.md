**🌟 Task 77 - Jenkins Deploy Pipeline**

| | |
|---|---|
| **Day** | 77 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A pipeline must deploy the latest code from Gitea to the web root on the storage server.

👉 **Your task:** Pipeline job that updates `/var/www/html` on the Storage Server from the Gitea repo, live through the LBR.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Log in to the server

```bash
ssh natasha@ststor01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Install the packages

```bash
sudo yum install -y java-17-openjdk git
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 3: Set the ownership

```bash
sudo chown -R natasha:natasha /var/www/html      # (or the user the task names)
git config --global --add safe.directory /var/www/html
cd /var/www/html && git remote -v && git branch  # repo is already cloned here
```

**Purpose**: Recursively changes who owns `/var/www/html` (and everything inside it) to `natasha:natasha` — the part before the colon is the owning user, the part after is the owning group.

> [!NOTE]
> **Expected Result:**
> - (or the user the task names).
> - Repo is already cloned here.

---

## 🔹 Step 4: Credentials: add `natasha` (username/password) with ID `ststor01`

---

## 🔹 Step 5: Manage Jenkins > Nodes > New Node

---

## 🔹 Step 6: New Item

---

## 🔹 Step 7: Pipeline > Definition: Pipeline script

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
    }
}
```

---

## 🔹 Step 8: Save > Build Now

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - Open the LBR URL (lab website button): your latest content shows with no sub-folder.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: git pull fails with an ownership error**
**Symptoms**: `git pull` fails with an ownership error.
**Solution**: Run:
```bash
git config --global --add safe.directory /var/www/html
```

### **Issue 2: Agent offline**
**Symptoms**: Agent offline.
**Solution**: Check Java and the node credentials.

### **Issue 3: Permission denied in /var/www/html**
**Symptoms**: Permission denied in `/var/www/html`.
**Solution**: the folder to the agent user:

---:
```bash
chown
```

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
```

**On jenkins@jenkins (continuing from the step above):**
```bash
sudo yum install -y java-17-openjdk git
sudo chown -R natasha:natasha /var/www/html      # (or the user the task names)
git config --global --add safe.directory /var/www/html
cd /var/www/html && git remote -v && git branch  # repo is already cloned here
```

---

## 💡 Additional Tips

- if `git pull` asks for credentials, set the remote URL with the Gitea user's login or a token.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 76](../DAY76/task-76-jenkins-project-security.md) | [🏠 Home](../../README.md) | [Day 78 ➡️](../DAY78/task-78-jenkins-conditional-pipeline.md)
