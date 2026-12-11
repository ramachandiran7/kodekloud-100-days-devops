**🌟 Task 92 - Managing Jinja2 Templates Using Ansible**

| | |
|---|---|
| **Day** | 92 of 100 |
| **Phase** | 6 · 📦 Ansible Automation |

**📌 Task Description**

A role with a Jinja2 template must deploy a page that includes the host's name.

👉 **Your task:** Run the `httpd` role on `stapp02`. Template `index.html.j2` with the dynamic hostname, deployed to `/var/www/html/index.html`, owner = sudo user, mode `0644`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<APACHE_PORT>`

---

## 🔹 Step 1: Check the current state

```bash
cd ~/ansible
ls role/httpd                            # tasks/ templates/ ... already exists
```

**Purpose**: Part of this step — see the step title above for what it's doing.

> [!NOTE]
> **Expected Result:**
> - Tasks/ templates/ ... already exists.

---

## 🔹 Step 2: Create `role/httpd/templates/index.html.j2`

```bash
cat > role/httpd/templates/index.html.j2 << 'EOF'
This file was created using Ansible on {{ inventory_hostname }}
EOF
```

**Purpose**: creates `role/httpd/templates/index.html.j2` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 3: Append to `role/httpd/tasks/main.yml`

```bash
cat >> role/httpd/tasks/main.yml << 'EOF'
- name: Deploy index.html from template
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: "{{ ansible_user }}"
    group: "{{ ansible_user }}"
    mode: '0644'
EOF
```

**Purpose**: adds more lines to the end of `role/httpd/tasks/main.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 4: Create `playbook.yml`

```bash
cat > playbook.yml << 'EOF'
- hosts: stapp02
  become: yes
  roles:
    - role/httpd
EOF
```

**Purpose**: creates `playbook.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 5: Run the playbook

```bash
ansible-playbook -i inventory playbook.yml
```

**Purpose**: Runs every task in `playbook.yml`, in order, against whichever hosts in `inventory` match the playbook's `hosts:` line.

---

## 🔹 Step 6: Test with curl

```bash
curl http://stapp02:<APACHE_PORT>        # shows the hostname text
```

**Purpose**: Requests the page over plain HTTP and prints the response body — the simplest way to prove a web server is reachable and serving the right content.

> [!NOTE]
> **Expected Result:**
> - Shows the hostname text.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://stapp02:<APACHE_PORT>
```

> [!NOTE]
> **Expected Result:**
> - The page shows the template text with the host name filled in.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: role not found**
**Symptoms**: `role not found`.
**Solution**: Run from `~/ansible`. The role path is `role/httpd`.

### **Issue 2: Could not find or access index.html.j2**
**Symptoms**: `Could not find or access index.html.j2`.
**Solution**: The file goes in `templates/` inside the role.

### **Issue 3: The hostname is not shown**
**Symptoms**: The hostname is not shown.
**Solution**: Use `{{ inventory_hostname }}` in the template.

---

## 📋 Quick Command Reference

**On thor@jump-host:**
```bash
cd ~/ansible
ls role/httpd                            # tasks/ templates/ ... already exists
cat > role/httpd/templates/index.html.j2 << 'EOF'
This file was created using Ansible on {{ inventory_hostname }}
EOF
cat >> role/httpd/tasks/main.yml << 'EOF'
- name: Deploy index.html from template
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: "{{ ansible_user }}"
    group: "{{ ansible_user }}"
    mode: '0644'
EOF
cat > playbook.yml << 'EOF'
- hosts: stapp02
  become: yes
  roles:
    - role/httpd
EOF
ansible-playbook -i inventory playbook.yml
curl http://stapp02:<APACHE_PORT>        # shows the hostname text
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 91](../DAY91/task-91-ansible-lineinfile-module.md) | [🏠 Home](../../README.md) | [Day 93 ➡️](../DAY93/task-93-using-ansible-conditionals.md)
