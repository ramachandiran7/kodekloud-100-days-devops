**🌟 Task 91 - Ansible Lineinfile Module**

| | |
|---|---|
| **Day** | 91 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

Apache must be set up and a line prepended to the page with the lineinfile module.

**Requirements:**
a. Install and start httpd.
b. `index.html` contains `This is a Nautilus sample file, created using Ansible!`.
c. **prepend** `Welcome to xFusionCorp Industries!` with `lineinfile`.
d. Owner/group `apache`, mode `0744`.

👉 **Your task:** Install and start httpd — and the rest of the checklist above.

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
- name: httpd with lineinfile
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

    - name: Create index.html
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: "This is a Nautilus sample file, created using Ansible!\n"
        owner: apache
        group: apache
        mode: '0744'

    - name: Prepend a line
      ansible.builtin.lineinfile:
        path: /var/www/html/index.html
        insertbefore: BOF
        line: "Welcome to xFusionCorp Industries!"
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
ansible -i inventory all -a "cat /var/www/html/index.html"
```

**Purpose**: Runs one ad-hoc shell command against `all` and prints the result — handy for a quick check without writing a whole playbook.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
ansible -i inventory all -a "cat /var/www/html/index.html"
```

> [!NOTE]
> **Expected Result:**
> - The "Welcome..." line is first, the "This is..." line second.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: The line is added at the end**
**Symptoms**: The line is added at the end.
**Solution**: Use `insertbefore: BOF`.

### **Issue 2: Wrong ownership**
**Symptoms**: Wrong ownership.
**Solution**: Set `owner` and `group` to `apache` and `mode: '0744'` on the copy task.

### **Issue 3: A duplicate line appears**
**Symptoms**: A duplicate line appears.
**Solution**: `lineinfile` is idempotent, so a re-run is safe.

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
- name: httpd with lineinfile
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

    - name: Create index.html
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: "This is a Nautilus sample file, created using Ansible!\n"
        owner: apache
        group: apache
        mode: '0744'

    - name: Prepend a line
      ansible.builtin.lineinfile:
        path: /var/www/html/index.html
        insertbefore: BOF
        line: "Welcome to xFusionCorp Industries!"
EOF
ansible-playbook -i inventory playbook.yml
ansible -i inventory all -a "cat /var/www/html/index.html"
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 90](../DAY90/task-90-managing-acls-using-ansible.md) | [🏠 Home](../../README.md) | [Day 92 ➡️](../DAY92/task-92-managing-jinja2-templates-using-ansible.md)
