**🌟 Task 90 - Managing ACLs Using Ansible**

| | |
|---|---|
| **Day** | 90 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Files with specific ACLs must be created on each app server.

👉 **Your task:** Create files with specific ACLs on each server:.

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
- name: ACL on stapp01
  hosts: stapp01
  become: yes
  tasks:
    - ansible.builtin.file:
        path: /opt/dba
        state: directory
    - ansible.builtin.file:
        path: /opt/dba/blog.txt
        state: touch
        owner: root
        group: root
    - ansible.posix.acl:
        path: /opt/dba/blog.txt
        entity: tony
        etype: group
        permissions: r
        state: present

- name: ACL on stapp02
  hosts: stapp02
  become: yes
  tasks:
    - ansible.builtin.file:
        path: /opt/dba
        state: directory
    - ansible.builtin.file:
        path: /opt/dba/story.txt
        state: touch
        owner: root
        group: root
    - ansible.posix.acl:
        path: /opt/dba/story.txt
        entity: steve
        etype: user
        permissions: rw
        state: present

- name: ACL on stapp03
  hosts: stapp03
  become: yes
  tasks:
    - ansible.builtin.file:
        path: /opt/dba
        state: directory
    - ansible.builtin.file:
        path: /opt/dba/media.txt
        state: touch
        owner: root
        group: root
    - ansible.posix.acl:
        path: /opt/dba/media.txt
        entity: banner
        etype: group
        permissions: rw
        state: present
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
ansible stapp01 -i inventory -b -a "getfacl /opt/dba/blog.txt"
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible stapp01 -i inventory -b -a "getfacl /opt/dba/blog.txt"
```

> [!NOTE]
> **Expected Result:**
> - The ACL entry from the task is listed. Repeat for stapp02 and stapp03.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: ansible.posix.acl not found**
**Symptoms**: `ansible.posix.acl` not found.
**Solution**: Run:
```bash
ansible-galaxy collection install ansible.posix
```

### **Issue 2: setfacl: command not found**
**Symptoms**: `setfacl: command not found`.
**Solution**: Install the `acl` package on the host.

### **Issue 3: Applied to the wrong host**
**Symptoms**: Applied to the wrong host.
**Solution**: Each play must target its own host.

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
- name: ACL on stapp01
  hosts: stapp01
  become: yes
  tasks:
    - ansible.builtin.file:
        path: /opt/dba
        state: directory
    - ansible.builtin.file:
        path: /opt/dba/blog.txt
        state: touch
        owner: root
        group: root
    - ansible.posix.acl:
        path: /opt/dba/blog.txt
        entity: tony
        etype: group
        permissions: r
        state: present

- name: ACL on stapp02
  hosts: stapp02
  become: yes
  tasks:
    - ansible.builtin.file:
        path: /opt/dba
        state: directory
    - ansible.builtin.file:
        path: /opt/dba/story.txt
        state: touch
        owner: root
        group: root
    - ansible.posix.acl:
        path: /opt/dba/story.txt
        entity: steve
        etype: user
        permissions: rw
        state: present

- name: ACL on stapp03
  hosts: stapp03
  become: yes
  tasks:
    - ansible.builtin.file:
        path: /opt/dba
        state: directory
    - ansible.builtin.file:
        path: /opt/dba/media.txt
        state: touch
        owner: root
        group: root
    - ansible.posix.acl:
        path: /opt/dba/media.txt
        entity: banner
        etype: group
        permissions: rw
        state: present
EOF
ansible-playbook -i inventory playbook.yml
ansible stapp01 -i inventory -b -a "getfacl /opt/dba/blog.txt"
```

---

## 💡 Additional Tips

- if `ansible.posix` is missing: `ansible-galaxy collection install ansible.posix`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 89](../DAY89/task-89-ansible-manage-services.md) | [🏠 Home](../../README.md) | [Day 91 ➡️](../DAY91/task-91-ansible-lineinfile-module.md)
