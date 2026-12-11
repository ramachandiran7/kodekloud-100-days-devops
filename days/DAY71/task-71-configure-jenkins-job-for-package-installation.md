**🌟 Task 71 - Configure Jenkins Job for Package Installation**

| | |
|---|---|
| **Day** | 71 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A Jenkins job must install a package of your choice on the storage server over SSH.

👉 **Your task:** Freestyle job `install-packages`, string parameter `PACKAGE`, installs `$PACKAGE` on `ststor01`. Test with `nginx` and `git`.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<NATASHA_PASSWORD>`

---

## 🔹 Step 1: Manage Jenkins > Plugins

---

## 🔹 Step 2: Manage Jenkins > Credentials > System > Global > Add Credentials

---

## 🔹 Step 3: New Item

---

## 🔹 Step 4: Tick This project is parameterized > Add Parameter > String Parameter

---

## 🔹 Step 5: Build Steps > Add build step > Execute shell script on remote host using ssh

```bash
echo '<NATASHA_PASSWORD>' | sudo -S yum install -y $PACKAGE
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 6: Save

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - Console Output ends with `Finished: SUCCESS`; on the server run `rpm -q nginx git`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: $PACKAGE is empty**
**Symptoms**: `$PACKAGE` is empty.
**Solution**: The parameter name must be exactly `PACKAGE`.

### **Issue 2: SSH authentication fails**
**Symptoms**: SSH authentication fails.
**Solution**: Check the credentials username and password, and test the host in System settings.

### **Issue 3: sudo asks for a password**
**Symptoms**: `sudo` asks for a password.
**Solution**: Feed it to as shown in the solution:

---:
```bash
sudo -S
```

## 📋 Quick Command Reference

**On jenkins@jenkins (continuing from the step above):**
```bash
echo '<NATASHA_PASSWORD>' | sudo -S yum install -y $PACKAGE
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 70](../DAY70/task-70-configure-jenkins-user-access.md) | [🏠 Home](../../README.md) | [Day 72 ➡️](../DAY72/task-72-jenkins-parameterized-builds.md)
