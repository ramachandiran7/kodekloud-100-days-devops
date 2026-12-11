**🌟 Task 89 - Ansible Manage Services**

| | |
|---|---|
| **Day** | 89 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

Apache must be installed, started and enabled on all app servers with one playbook.

👉 **Your task:** Install, start and enable `httpd` on all app servers using one Ansible playbook.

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
- name: Install and enable httpd
  hosts: all
  become: yes
  tasks:
    - name: Install httpd
      ansible.builtin.yum:
        name: httpd
        state: present

    - name: Start and enable httpd
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: yes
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

## 🔹 Step 5: Run an Ansible command

```bash
ansible -i inventory all -a "systemctl is-active httpd"
ansible -i inventory all -a "systemctl is-enabled httpd"
```

**Purpose**: Runs one ad-hoc shell command against `all` and prints the result — handy for a quick check without writing a whole playbook.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible -i inventory all -a "systemctl is-active httpd"
ansible -i inventory all -a "systemctl is-enabled httpd"
```

> [!NOTE]
> **Expected Result:**
> - Both commands print `active` and `enabled` for every server.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Could not find the requested service**
**Symptoms**: `Could not find the requested service`.
**Solution**: Install httpd first. The yum task must run before the service task.

### **Issue 2: Permission denied**
**Symptoms**: Permission denied.
**Solution**: Add `become: yes`.

### **Issue 3: Starts but is not enabled**
**Symptoms**: Starts but is not enabled.
**Solution**: Add `enabled: yes`.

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
- name: Install and enable httpd
  hosts: all
  become: yes
  tasks:
    - name: Install httpd
      ansible.builtin.yum:
        name: httpd
        state: present

    - name: Start and enable httpd
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: yes
EOF
ansible-playbook -i inventory playbook.yml
ansible -i inventory all -a "systemctl is-active httpd"
ansible -i inventory all -a "systemctl is-enabled httpd"
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 88](../DAY88/task-88-ansible-blockinfile-module.md) | [🏠 Home](../../README.md) | [Day 90 ➡️](../DAY90/task-90-managing-acls-using-ansible.md)
