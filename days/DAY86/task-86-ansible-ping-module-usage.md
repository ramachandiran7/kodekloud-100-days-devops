**🌟 Task 86 - Ansible Ping Module Usage**

| | |
|---|---|
| **Day** | 86 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Ansible must reach an app server using SSH keys instead of a password.

👉 **Your task:** Make `ansible stapp03 -i /home/thor/ansible/inventory -m ping` work without a password.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Set up SSH keys

```bash
ssh-keygen -t rsa                       # Enter x3 (skip if a key exists)
ssh-copy-id banner@stapp03              # lab password once
ssh banner@stapp03 hostname             # no prompt
```

**Purpose**: Generates a brand-new SSH key pair: a private key that never leaves this machine, and a public key you can safely hand out. `-t rsa` just picks the key algorithm.

> [!NOTE]
> **Expected Result:**
> - Enter x3 (skip if a key exists).
> - Lab password once.

---

## 🔹 Step 2: Create `/home/thor/ansible/inventory`

```bash
cat > /home/thor/ansible/inventory << 'EOF'
stapp03 ansible_host=<IP_OR_stapp03> ansible_user=banner
EOF
```

**Purpose**: creates `/home/thor/ansible/inventory` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 3: Run an Ansible command

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping     # SUCCESS "pong"
```

**Purpose**: SUCCESS "pong" (as the inline note says).

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping
```

> [!NOTE]
> **Expected Result:**
> - The result is `SUCCESS` with `"ping": "pong"` and no password prompt.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Still prompts for a password**
**Symptoms**: Still prompts for a password.
**Solution**: Remove `ansible_ssh_pass` and re-run:
```bash
ssh-copy-id
```

### **Issue 2: Permission denied (publickey)**
**Symptoms**: `Permission denied (publickey)`.
**Solution**: Check `~/.ssh` permissions on the server.

### **Issue 3: Wrong user**
**Symptoms**: Wrong user.
**Solution**: The inventory user must be `banner` for stapp03.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
ssh-keygen -t rsa                       # Enter x3 (skip if a key exists)
ssh-copy-id banner@stapp03              # lab password once
ssh banner@stapp03 hostname             # no prompt
cat > /home/thor/ansible/inventory << 'EOF'
stapp03 ansible_host=<IP_OR_stapp03> ansible_user=banner
EOF
ansible stapp03 -i /home/thor/ansible/inventory -m ping     # SUCCESS "pong"
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 85](../DAY85/task-85-create-files-on-app-servers-using-ansible.md) | [🏠 Home](../../README.md) | [Day 87 ➡️](../DAY87/task-87-ansible-install-package.md)
