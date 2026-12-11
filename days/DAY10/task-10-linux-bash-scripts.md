**🌟 Task 10 - Linux Bash Scripts**

| | |
|---|---|
| **Day** | 10 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

The team needs a scripted backup of a website that is zipped and sent to the backup server without any password prompt.

👉 **Your task:** On App Server 1 create `ecommerce_backup.sh` that zips `/var/www/html/ecommerce` to `/backup/xfusioncorp_ecommerce.zip`, copies it to `stbkp01:/backup/`, without prompting for a password, no `sudo` inside the script.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Log in

```bash
ssh tony@stapp01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Install zip (manual, as the task says)

```bash
sudo yum install -y zip
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 3: Make sure tony can write to /backup and run from a scripts folder

```bash
ls -ld /backup
sudo chown tony:tony /backup
sudo mkdir -p /scripts && sudo chown tony:tony /scripts   # use the path from your task if given
```

**Purpose**: Lists `/backup` itself (`-d`) rather than what's inside it, in long format (`-l`) showing permissions, owner and group — handy for checking a *directory's* own permissions.

> [!NOTE]
> **Expected Result:**
> - Use the path from your task if given.

---

## 🔹 Step 4: Passwordless SSH from tony to the backup server user (clint)

```bash
ssh-keygen -t rsa                    # Enter x3
ssh-copy-id clint@stbkp01            # lab password for clint
ssh clint@stbkp01 "ls -ld /backup"   # no password prompt = success
```

**Purpose**: Generates a brand-new SSH key pair: a private key that never leaves this machine, and a public key you can safely hand out. `-t rsa` just picks the key algorithm.

> [!NOTE]
> **Expected Result:**
> - Lab password for clint.
> - No password prompt = success.

---

## 🔹 Step 5: Create the script

```bash
cat > /scripts/ecommerce_backup.sh << 'SCRIPT'
#!/bin/bash
# Zip the site
zip -rq /backup/xfusioncorp_ecommerce.zip /var/www/html/ecommerce

# Copy to the backup server (key-based, no password, no sudo)
scp /backup/xfusioncorp_ecommerce.zip clint@stbkp01:/backup/
SCRIPT
```

**Purpose**: creates `/scripts/ecommerce_backup.sh` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 6: Make executable and run it as tony

```bash
chmod +x /scripts/ecommerce_backup.sh
/scripts/ecommerce_backup.sh
```

**Purpose**: Sets permissions on `/scripts/ecommerce_backup.sh` so that everyone gets execute permission added, on top of whatever they already had.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ls -l /backup/xfusioncorp_ecommerce.zip
ssh clint@stbkp01 "ls -l /backup/xfusioncorp_ecommerce.zip"
```

> [!NOTE]
> **Expected Result:**
> - Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: zip: command not found**
**Symptoms**: `zip: command not found`.
**Solution**: Run:
```bash
sudo yum install -y zip
```

### **Issue 2: scp asks for a password**
**Symptoms**: `scp` asks for a password.
**Solution**: Key not set up. Run as tony on stapp01:
```bash
ssh-copy-id clint@stbkp01
```

### **Issue 3: Permission denied writing /backup**
**Symptoms**: `Permission denied` writing `/backup`.
**Solution**: `sudo chown tony:tony /backup`. Never put inside the script:

---:
```bash
sudo
```

## 📋 Quick Command Reference

**On tony@stapp01:**
```bash
ssh tony@stapp01
```

**On tony@stapp01 (continuing from the step above):**
```bash
sudo yum install -y zip
ls -ld /backup
sudo chown tony:tony /backup
sudo mkdir -p /scripts && sudo chown tony:tony /scripts   # use the path from your task if given
ssh-keygen -t rsa                    # Enter x3
ssh-copy-id clint@stbkp01            # lab password for clint
ssh clint@stbkp01 "ls -ld /backup"   # no password prompt = success
cat > /scripts/ecommerce_backup.sh << 'SCRIPT'
#!/bin/bash
# Zip the site
zip -rq /backup/xfusioncorp_ecommerce.zip /var/www/html/ecommerce

# Copy to the backup server (key-based, no password, no sudo)
scp /backup/xfusioncorp_ecommerce.zip clint@stbkp01:/backup/
SCRIPT
chmod +x /scripts/ecommerce_backup.sh
/scripts/ecommerce_backup.sh
```

---

## 💡 Additional Tips

- if the zip step says "Permission denied" reading the site, check the folder's permissions. Do not add `sudo` to the script.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 09](../DAY09/task-9-mariadb-troubleshooting.md) | [🏠 Home](../../README.md) | [Day 11 ➡️](../DAY11/task-11-install-and-configure-tomcat-server.md)
