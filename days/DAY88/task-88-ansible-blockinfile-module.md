**🌟 Task 88 - Ansible Blockinfile Module**

| | |
|---|---|
| **Day** | 88 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

**📌 Task Description**

Apache must be installed and a page written with the blockinfile module.

**Requirements:**
a. Install and start httpd on all app servers.
b. Create `/var/www/html/index.html` with 3 lines via `blockinfile`.
c. Owner/group `apache`, mode `0744`.

👉 **Your task:** Install and start httpd on all app servers — and the rest of the checklist above.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<APACHE_PORT>` `<BANNER_PASSWORD>` `<STEVE_PASSWORD>` `<TONY_PASSWORD>`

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
- name: Deploy httpd with a sample page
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

    - name: Create index.html using blockinfile
      ansible.builtin.blockinfile:
        path: /var/www/html/index.html
        create: yes
        owner: apache
        group: apache
        mode: '0744'
        block: |
          Welcome to XfusionCorp!
          This is Nautilus sample file, created using Ansible!
          Please do not modify this file manually!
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

## 🔹 Step 5: Test with curl

```bash
curl http://stapp01:<APACHE_PORT>
```

**Purpose**: Requests the page over plain HTTP and prints the response body — the simplest way to prove a web server is reachable and serving the right content.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible -i inventory all -a "cat /var/www/html/index.html"
curl http://stapp01:<APACHE_PORT>
```

> [!NOTE]
> **Expected Result:**
> - The three lines from the task are shown.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: index.html contains marker comments**
**Symptoms**: `index.html` contains marker comments.
**Solution**: Normal for `blockinfile`. It adds BEGIN and END ANSIBLE MANAGED BLOCK lines.

### **Issue 2: httpd is not running**
**Symptoms**: Httpd is not running.
**Solution**: Add the service task with `state: started`.

### **Issue 3: Wrong permissions**
**Symptoms**: Wrong permissions.
**Solution**: `owner` and `group` are `apache`, `mode: '0744'`.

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
- name: Deploy httpd with a sample page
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

    - name: Create index.html using blockinfile
      ansible.builtin.blockinfile:
        path: /var/www/html/index.html
        create: yes
        owner: apache
        group: apache
        mode: '0744'
        block: |
          Welcome to XfusionCorp!
          This is Nautilus sample file, created using Ansible!
          Please do not modify this file manually!
EOF
ansible-playbook -i inventory playbook.yml
curl http://stapp01:<APACHE_PORT>
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 87](../DAY87/task-87-ansible-install-package.md) | [🏠 Home](../../README.md) | [Day 89 ➡️](../DAY89/task-89-ansible-manage-services.md)
