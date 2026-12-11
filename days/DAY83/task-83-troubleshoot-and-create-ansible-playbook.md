**🌟 Task 83 - Troubleshoot and Create Ansible Playbook**

| | |
|---|---|
| **Day** | 83 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A broken Ansible setup must be fixed and a playbook created to make a file on an app server.

👉 **Your task:** Point the inventory at App Server 2 and create a playbook that creates an empty `/tmp/file.txt` on it.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<PASSWORD>`

---

## 🔹 Step 1: Check the current state

```bash
cd /home/thor/ansible                  # use the folder named in your task
cat inventory                          # fix the host, user, password, IP
```

**Purpose**: Use the folder named in your task (as the inline note says).

> [!NOTE]
> **Expected Result:**
> - Use the folder named in your task.
> - Fix the host, user, password, IP.

---

## 🔹 Step 2: Create `inventory`

```bash
cat > inventory << 'EOF'
stapp02 ansible_host=<IP_OR_stapp02> ansible_user=steve ansible_ssh_pass=<PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
EOF
```

**Purpose**: creates `inventory` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 3: Create `playbook.yml`

```bash
cat > playbook.yml << 'EOF'
# playbook.yml
- name: Create an empty file on App Server 2
  hosts: stapp02
  tasks:
    - name: Create /tmp/file.txt
      ansible.builtin.file:
        path: /tmp/file.txt
        state: touch
EOF
```

**Purpose**: creates `playbook.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 4: Run the playbook

```bash
ansible-playbook -i inventory playbook.yml
```

**Purpose**: Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible-playbook -i inventory playbook.yml
```

> [!NOTE]
> **Expected Result:**
> - `ansible -i inventory stapp02 -a "ls -l /tmp/file.txt"`

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Could not match supplied host pattern**
**Symptoms**: `Could not match supplied host pattern`.
**Solution**: `hosts:` must match an inventory name.

### **Issue 2: YAML parse error**
**Symptoms**: YAML parse error.
**Solution**: Use a 2-space indent and no tabs.

### **Issue 3: Module not found**
**Symptoms**: Module not found.
**Solution**: Check the spelling, for example:

---:
```bash
ansible.builtin.file
```

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cd /home/thor/ansible                  # use the folder named in your task
cat inventory                          # fix the host, user, password, IP
cat > inventory << 'EOF'
stapp02 ansible_host=<IP_OR_stapp02> ansible_user=steve ansible_ssh_pass=<PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
EOF
cat > playbook.yml << 'EOF'
# playbook.yml
- name: Create an empty file on App Server 2
  hosts: stapp02
  tasks:
    - name: Create /tmp/file.txt
      ansible.builtin.file:
        path: /tmp/file.txt
        state: touch
EOF
ansible-playbook -i inventory playbook.yml
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 82](../DAY82/task-82-create-ansible-inventory-for-app-server-testing.md) | [🏠 Home](../../README.md) | [Day 84 ➡️](../DAY84/task-84-copy-data-to-app-servers-using-ansible.md)
