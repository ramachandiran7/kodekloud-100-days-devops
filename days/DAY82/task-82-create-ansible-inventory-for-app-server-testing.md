**🌟 Task 82 - Create Ansible Inventory for App Server Testing**

| | |
|---|---|
| **Day** | 82 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A host inventory file must be created so Ansible can reach an app server.

👉 **Your task:** `/home/thor/playbook/inventory` with App Server 3 and the variables `ansible_host`, `ansible_user`, `ansible_ssh_pass`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<PASSWORD>`

---

## 🔹 Step 1: Check the current state

```bash
cd /home/thor/playbook
getent hosts stapp03                              # IP, if you want it
```

**Purpose**: Part of this step — see the step title above for what it's doing.

> [!NOTE]
> **Expected Result:**
> - IP, if you want it.

---

## 🔹 Step 2: Create `inventory`

```bash
cat > inventory << 'EOF'
stapp03 ansible_host=<IP_OR_stapp03> ansible_user=banner ansible_ssh_pass=<PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
EOF
```

**Purpose**: creates `inventory` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible -i inventory stapp03 -m ping             # "pong"
```

> [!NOTE]
> **Expected Result:**
> - "pong".
> - If a playbook exists there: `ansible-playbook -i inventory playbook.yml`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: UNREACHABLE**
**Symptoms**: `UNREACHABLE`.
**Solution**: Check `ansible_host`, `ansible_user` and the password.

### **Issue 2: Host key error**
**Symptoms**: Host key error.
**Solution**: Add `ansible_ssh_common_args='-o StrictHostKeyChecking=no'`.

### **Issue 3: No inventory warning**
**Symptoms**: `No inventory` warning.
**Solution**: Pass `-i inventory`.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cd /home/thor/playbook
getent hosts stapp03                              # IP, if you want it
cat > inventory << 'EOF'
stapp03 ansible_host=<IP_OR_stapp03> ansible_user=banner ansible_ssh_pass=<PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
EOF
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 81](../DAY81/task-81-jenkins-multistage-pipeline.md) | [🏠 Home](../../README.md) | [Day 83 ➡️](../DAY83/task-83-troubleshoot-and-create-ansible-playbook.md)
