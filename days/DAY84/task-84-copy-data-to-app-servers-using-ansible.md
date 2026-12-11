**🌟 Task 84 - Copy Data to App Servers using Ansible**

| | |
|---|---|
| **Day** | 84 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

**📌 Task Description**

An index file must be copied to all app servers using Ansible.

👉 **Your task:** Copy `/usr/src/finance/index.html` to `/opt/finance/index.html` on all 3 app servers. Inventory `/home/thor/ansible/inventory`, playbook `/home/thor/ansible/playbook.yml`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<BANNER_PASSWORD>` `<STEVE_PASSWORD>` `<TONY_PASSWORD>`

---

## 🔹 Step 1: Create the directory

```bash
mkdir -p /home/thor/ansible && cd /home/thor/ansible     # use the folder named in your task
```

**Purpose**: Creates the directory `/home/thor/ansible` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

> [!NOTE]
> **Expected Result:**
> - Use the folder named in your task.

---

## 🔹 Step 2: Create `inventory`

```bash
cat > inventory << 'EOF'
stapp01 ansible_host=stapp01 ansible_user=tony ansible_ssh_pass=<TONY_PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
stapp02 ansible_host=stapp02 ansible_user=steve ansible_ssh_pass=<STEVE_PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
stapp03 ansible_host=stapp03 ansible_user=banner ansible_ssh_pass=<BANNER_PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
EOF
```

**Purpose**: creates `inventory` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 3: Create `playbook.yml`

```bash
cat > playbook.yml << 'EOF'
- name: Copy index.html to all app servers
  hosts: all
  become: yes
  tasks:
    - name: Make sure the destination folder exists
      ansible.builtin.file:
        path: /opt/finance
        state: directory
        mode: '0755'

    - name: Copy index.html
      ansible.builtin.copy:
        src: /usr/src/finance/index.html
        dest: /opt/finance/index.html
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
> - `ansible -i inventory all -a "ls -l /opt/finance/index.html"`

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Could not find or access the source**
**Symptoms**: `Could not find or access` the source.
**Solution**: Check the path on the jump host.

### **Issue 2: The destination folder is missing**
**Symptoms**: The destination folder is missing.
**Solution**: Create it with a `file` task first.

### **Issue 3: Permission denied**
**Symptoms**: Permission denied.
**Solution**: Add `become: yes`.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
mkdir -p /home/thor/ansible && cd /home/thor/ansible     # use the folder named in your task
cat > inventory << 'EOF'
stapp01 ansible_host=stapp01 ansible_user=tony ansible_ssh_pass=<TONY_PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
stapp02 ansible_host=stapp02 ansible_user=steve ansible_ssh_pass=<STEVE_PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
stapp03 ansible_host=stapp03 ansible_user=banner ansible_ssh_pass=<BANNER_PASSWORD> ansible_ssh_common_args='-o StrictHostKeyChecking=no'
EOF
cat > playbook.yml << 'EOF'
- name: Copy index.html to all app servers
  hosts: all
  become: yes
  tasks:
    - name: Make sure the destination folder exists
      ansible.builtin.file:
        path: /opt/finance
        state: directory
        mode: '0755'

    - name: Copy index.html
      ansible.builtin.copy:
        src: /usr/src/finance/index.html
        dest: /opt/finance/index.html
EOF
ansible-playbook -i inventory playbook.yml
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 83](../DAY83/task-83-troubleshoot-and-create-ansible-playbook.md) | [🏠 Home](../../README.md) | [Day 85 ➡️](../DAY85/task-85-create-files-on-app-servers-using-ansible.md)
