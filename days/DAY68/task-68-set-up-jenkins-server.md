**🌟 Task 68 - Set Up Jenkins Server**

| | |
|---|---|
| **Day** | 68 of 100 |
| **Phase** | 5 · 🔧 Jenkins & CI/CD |

**📌 Task Description**

A Jenkins server must be installed, started and set up with an admin user.

👉 **Your task:** Install Jenkins with yum only, start it, create the admin user from the task.

💡 **Note:** Open the **Jenkins** button on the lab's top bar to reach the Jenkins UI. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<USER>`

---

## 🔹 Step 1: On the Jenkins server

```bash
ssh <USER>@jenkins
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Jenkins needs a current Java

```bash
yum install -y java-17-openjdk fontconfig
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 4: Add the Jenkins repo and install

```bash
wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
yum install -y jenkins
```

**Purpose**: Downloads the file at the URL and saves it locally as `/etc/yum.repos.d/jenkins.repo` (`-O` picks the output filename instead of guessing one from the URL).

---

## 🔹 Step 5: Start and enable the service

```bash
systemctl enable --now jenkins
```

**Purpose**: `enable --now` does two things at once: turns `jenkins` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🔹 Step 6: Check the service

```bash
systemctl status jenkins
```

**Purpose**: Shows whether `jenkins` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves.

---

## 🔹 Step 7: Check the current state

```bash
cat /var/lib/jenkins/secrets/initialAdminPassword      # first-login password
```

**Purpose**: First-login password (as the inline note says).

---

## 🔹 Step 8: Open Jenkins (lab button, port 8080) and paste the initial admin password

---

## 🔹 Step 9: Install suggested plugins

---

## 🔹 Step 10: Create First Admin User

---

## 🔹 Step 11: Save and Finish, then Start using Jenkins

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - Log in with the new admin user.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: java: command not found**
**Symptoms**: `java: command not found`.
**Solution**: Run:
```bash
yum install -y java-17-openjdk
```

### **Issue 2: Cannot find the unlock password**
**Symptoms**: Cannot find the unlock password.
**Solution**: `cat /var/lib/jenkins/secrets/initialAdminPassword`.

### **Issue 3: Jenkins will not start**
**Symptoms**: Jenkins will not start.
**Solution**: . Usually Java is missing:

---:
```bash
journalctl -xeu jenkins
```

## 📋 Quick Command Reference

**On jenkins@jenkins:**
```bash
ssh <USER>@jenkins
sudo su -
yum install -y java-17-openjdk fontconfig
wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
yum install -y jenkins
systemctl enable --now jenkins
systemctl status jenkins
cat /var/lib/jenkins/secrets/initialAdminPassword      # first-login password
```

---

## 💡 Additional Tips

- if the repo in your lab differs, follow the task. "yum only" means no manual RPM downloads or tarballs.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 67](../DAY67/task-67-deploy-guest-book-app-on-kubernetes.md) | [🏠 Home](../../README.md) | [Day 69 ➡️](../DAY69/task-69-install-jenkins-plugins.md)
