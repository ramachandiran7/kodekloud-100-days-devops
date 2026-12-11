**🌟 Task 75 - Jenkins Slave Nodes**

| | |
|---|---|
| **Day** | 75 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

The app servers must join Jenkins as SSH agent nodes.

👉 **Your task:** Add `stapp01/02/03` as SSH agent nodes named `App_server_1/2/3` with labels `stapp01/02/03`.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Each app server needs Java first

```bash
ssh tony@stapp01  "sudo yum install -y java-17-openjdk"
ssh steve@stapp02 "sudo yum install -y java-17-openjdk"
ssh banner@stapp03 "sudo yum install -y java-17-openjdk"
```

**Purpose**: Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session.

---

## 🔹 Step 2: Manage Jenkins > Credentials > Global > Add

---

## 🔹 Step 3: Manage Jenkins > Nodes > New Node

---

## 🔹 Step 4: Repeat for `App_server_2` (`stapp02`, steve) and `App_server_3` (`stapp03`, banner)

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - **Nodes** page shows all three online (no red cross). Click a node > **Log** says "Agent successfully connected".

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Agent offline**
**Symptoms**: Agent offline.
**Solution**: Install Java on the server and check the credentials and remote directory.

### **Issue 2: Host key error**
**Symptoms**: Host key error.
**Solution**: Choose **Non verifying Verification Strategy**.

### **Issue 3: Permission denied on the remote directory**
**Symptoms**: Permission denied on the remote directory.
**Solution**: Use a directory the user owns, for example `/home/tony/jenkins`.

---

## 📋 Quick Command Reference

**Repeat on all three app servers:**
```bash
ssh tony@stapp01  "sudo yum install -y java-17-openjdk"
ssh steve@stapp02 "sudo yum install -y java-17-openjdk"
ssh banner@stapp03 "sudo yum install -y java-17-openjdk"
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 74](../DAY74/task-74-jenkins-database-backup-job.md) | [🏠 Home](../../README.md) | [Day 76 ➡️](../DAY76/task-76-jenkins-project-security.md)
