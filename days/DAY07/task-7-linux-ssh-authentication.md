**🌟 Task 7 - Linux SSH Authentication**

| | |
|---|---|
| **Day** | 7 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

Automation on the jump host needs to log in to every app server without typing a password.

👉 **Your task:** User `thor` on the jump host must SSH to every app server's sudo user without a password.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: On the jump host as thor

```bash
whoami                               # thor
ssh-keygen -t rsa                    # press Enter 3 times (skip if ~/.ssh/id_rsa exists)
```

**Purpose**: Prints the username you're currently logged in as — a 2-second sanity check before you touch anything.

> [!NOTE]
> **Expected Result:**
> - Press Enter 3 times (skip if ~/.ssh/id_rsa exists).

---

## 🔹 Step 2: Set up SSH keys

```bash
ssh-copy-id tony@stapp01             # type "yes", then the lab password
ssh-copy-id steve@stapp02
ssh-copy-id banner@stapp03
```

**Purpose**: Copies your public key to `tony@stapp01`'s list of accepted keys, so future logins as that user don't need a password at all — you'll be prompted for the password *once*, to authorise the copy.

> [!NOTE]
> **Expected Result:**
> - Type "yes", then the lab password.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ssh tony@stapp01 hostname            # no password prompt
ssh steve@stapp02 hostname
ssh banner@stapp03 hostname
```

> [!NOTE]
> **Expected Result:**
> - No password prompt.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Still asked for a password**
**Symptoms**: Still asked for a password.
**Solution**: The key was not copied. Re-run with the correct user for that server:
```bash
ssh-copy-id <user>@<server>
```

### **Issue 2: Permission denied (publickey)**
**Symptoms**: `Permission denied (publickey)`.
**Solution**: On the server run `chmod 700 ~/.ssh` and:
```bash
chmod 600 ~/.ssh/authorized_keys
```

### **Issue 3: Key made as the wrong user**
**Symptoms**: Key made as the wrong user.
**Solution**: Run `whoami`. On the jump host it must be `thor`.

---

## 📋 Quick Command Reference

**On thor@jump-host (continuing from the step above):**
```bash
whoami                               # thor
ssh-keygen -t rsa                    # press Enter 3 times (skip if ~/.ssh/id_rsa exists)
ssh-copy-id tony@stapp01             # type "yes", then the lab password
ssh-copy-id steve@stapp02
ssh-copy-id banner@stapp03
```

---

## 💡 Additional Tips

- each server's sudo user is different. Never generate a key on the app server for this task.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 06](../DAY06/task-6-create-a-cron-job.md) | [🏠 Home](../../README.md) | [Day 08 ➡️](../DAY08/task-8-install-ansible.md)
