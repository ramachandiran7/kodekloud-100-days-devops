**🌟 Task 8 - Install Ansible**

| | |
|---|---|
| **Day** | 8 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

The automation team needs a specific Ansible version installed globally on the jump host.

👉 **Your task:** Install Ansible `<VERSION>` on the jump host using pip3 only, available to all users.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<VERSION>`

---

## 🔹 Step 1: Check pip

```bash
pip3 --version
```

**Purpose**: Prints the installed pip version — a quick check that Python's package installer is actually available.

---

## 🔹 Step 2: Install the package with pip

```bash
sudo pip3 install ansible==<VERSION>   # e.g. 4.7.0 ; sudo = system-wide
```

**Purpose**: Installs a Python package at one exact, pinned version (`package==version`), so the result is reproducible instead of silently picking up whatever "latest" happens to be on the day you run it.

> [!NOTE]
> **Expected Result:**
> - E.g. 4.7.0 ; sudo = system-wide.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible --version
which ansible                        # normally /usr/local/bin/ansible
```

> [!NOTE]
> **Expected Result:**
> - Normally /usr/local/bin/ansible.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: pip3: command not found**
**Symptoms**: `pip3: command not found`.
**Solution**: Run:
```bash
sudo yum install -y python3-pip
```

### **Issue 2: ansible: command not found for another user**
**Symptoms**: `ansible: command not found` for another user.
**Solution**: It was installed with `--user`. Reinstall with or add a symlink in `/usr/bin`:

### **Issue 3: Wrong version installed**
**Symptoms**: Wrong version installed.
**Solution**: Pin it: `sudo pip3 install ansible==<VERSION>`, then check:

---:
```bash
ansible --version
```

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
pip3 --version
sudo pip3 install ansible==<VERSION>   # e.g. 4.7.0 ; sudo = system-wide
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 07](../DAY07/task-7-linux-ssh-authentication.md) | [🏠 Home](../../README.md) | [Day 09 ➡️](../DAY09/task-9-mariadb-troubleshooting.md)
