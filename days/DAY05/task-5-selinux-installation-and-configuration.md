**🌟 Task 5 - SELinux Installation and Configuration**

| | |
|---|---|
| **Day** | 5 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

As part of a security rollout, the SELinux packages must be installed and the SELinux mode set in its configuration file for later use.

👉 **Your task:** Install SELinux packages and set it to disabled (no reboot needed). Ignore the live `sestatus` output.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Log in to the server

```bash
ssh steve@stapp02
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Install the packages

```bash
yum install -y selinux-policy selinux-policy-targeted policycoreutils policycoreutils-python-utils libselinux-utils
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 4: Package install creates /etc/selinux/config. Set the mode

```bash
sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
```

**Purpose**: Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
grep ^SELINUX= /etc/selinux/config   # SELINUX=disabled
```

> [!NOTE]
> **Expected Result:**
> - SELINUX=disabled.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: /etc/selinux/config: No such file**
**Symptoms**: `/etc/selinux/config: No such file`.
**Solution**: Install the packages first, then edit the file.

### **Issue 2: sestatus still shows enforcing or permissive**
**Symptoms**: `sestatus` still shows enforcing or permissive.
**Solution**: Expected: the config applies after a reboot. Do not reboot unless the task says so.

### **Issue 3: sed changed nothing**
**Symptoms**: `sed` changed nothing.
**Solution**: Spacing differs. Open `vi /etc/selinux/config` and set `SELINUX=disabled` by hand.

---

## 📋 Quick Command Reference

**On steve@stapp02:**
```bash
ssh steve@stapp02
sudo su -
yum install -y selinux-policy selinux-policy-targeted policycoreutils policycoreutils-python-utils libselinux-utils
sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
```

---

## 💡 Additional Tips

- the change takes effect only after a reboot. Do not reboot unless the task says so. Use `dnf` instead of `yum` if `yum` is missing.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 04](../DAY04/task-4-script-execution-permissions.md) | [🏠 Home](../../README.md) | [Day 06 ➡️](../DAY06/task-6-create-a-cron-job.md)
