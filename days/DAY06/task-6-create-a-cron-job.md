**🌟 Task 6 - Create a Cron Job**

| | |
|---|---|
| **Day** | 6 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

The team needs a recurring job on the app servers to prove that scheduling works before real jobs are added.

👉 **Your task:** On all app servers install cronie, start crond, and add `*/5 * * * * echo hello > /tmp/cron_text` for root.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Log in to the server

```bash
ssh tony@stapp01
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
yum install -y cronie
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 4: Start and enable the service

```bash
systemctl enable --now crond
```

**Purpose**: `enable --now` does two things at once: turns `crond` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🔹 Step 5: Add the entry ONCE (keeps existing entries)

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * echo hello > /tmp/cron_text") | crontab -
```

**Purpose**: Rebuilds the current user's whole crontab in one shot: it reads whatever jobs already exist (`crontab -l`), tacks the new line onto the end, and feeds the combined list back into `crontab -`. Doing it this way means you don't accidentally wipe out jobs that were already scheduled.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
systemctl status crond               # active (running)
crontab -l                           # entry listed exactly once
sleep 300; cat /tmp/cron_text        # prints: hello
```

> [!NOTE]
> **Expected Result:**
> - Active (running).
> - Entry listed exactly once.
> - Prints: hello.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: crontab: command not found**
**Symptoms**: `crontab: command not found`.
**Solution**: Run:
```bash
yum install -y cronie
```

### **Issue 2: The job never runs**
**Symptoms**: The job never runs.
**Solution**: `systemctl enable --now crond`, then:
```bash
systemctl status crond
```

### **Issue 3: The entry appears twice**
**Symptoms**: The entry appears twice.
**Solution**: The add command ran twice. Remove one line with:

---:
```bash
crontab -e
```

## 📋 Quick Command Reference

**On tony@stapp01:**
```bash
ssh tony@stapp01
```

**On tony@stapp01 (continuing from the step above):**
```bash
sudo su -
yum install -y cronie
systemctl enable --now crond
(crontab -l 2>/dev/null; echo "*/5 * * * * echo hello > /tmp/cron_text") | crontab -
```

---

## 💡 Additional Tips

- running the add-line twice creates a duplicate entry. If so, fix it with `crontab -e`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 05](../DAY05/task-5-selinux-installation-and-configuration.md) | [🏠 Home](../../README.md) | [Day 07 ➡️](../DAY07/task-7-linux-ssh-authentication.md)
