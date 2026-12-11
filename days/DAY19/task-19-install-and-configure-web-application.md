**🌟 Task 19 - Install and Configure Web Application**

| | |
|---|---|
| **Day** | 19 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

Two static websites must be served from one Apache server on a custom port.

👉 **Your task:** On `stapp03` serve `/home/thor/blog` and `/home/thor/cluster` at `http://localhost:<PORT>/blog/` and `/cluster/`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<PORT>`

---

## 🔹 Step 1: FROM JUMP HOST: copy both sites

```bash
scp -r /home/thor/blog /home/thor/cluster banner@stapp03:/tmp/
```

**Purpose**: Securely copies a whole folder to (or from) a remote server over SSH, recursively (`-r`), using the same login you'd use with `ssh`.

---

## 🔹 Step 2: On the app server

```bash
ssh banner@stapp03
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 3: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 4: Install the packages

```bash
yum install -y httpd
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 5: Edit the configuration with sed

```bash
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
```

**Purpose**: Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

## 🔹 Step 6: Put the sites under the document root, so the URL paths match

```bash
cp -r /tmp/blog    /var/www/html/blog
cp -r /tmp/cluster /var/www/html/cluster
chmod -R 755 /var/www/html/blog /var/www/html/cluster
```

**Purpose**: Copies a whole folder, contents and all (`-r` = recursive).

---

## 🔹 Step 7: Start and enable the service

```bash
systemctl enable --now httpd
systemctl restart httpd
```

**Purpose**: `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://localhost:<PORT>/blog/
curl http://localhost:<PORT>/cluster/
```

> [!NOTE]
> **Expected Result:**
> - **on the server:**

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: 404 on /blog/**
**Symptoms**: 404 on `/blog/`.
**Solution**: The folder is not under `/var/www/html`. Run `ls /var/www/html`.

### **Issue 2: 403 Forbidden**
**Symptoms**: 403 Forbidden.
**Solution**: Run:
```bash
chmod -R 755 /var/www/html/blog /var/www/html/cluster
```

### **Issue 3: Connection refused**
**Symptoms**: `Connection refused`.
**Solution**: Check the `Listen` line and that httpd is running.

---

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
scp -r /home/thor/blog /home/thor/cluster banner@stapp03:/tmp/
ssh banner@stapp03
sudo su -
yum install -y httpd
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
cp -r /tmp/blog    /var/www/html/blog
cp -r /tmp/cluster /var/www/html/cluster
chmod -R 755 /var/www/html/blog /var/www/html/cluster
systemctl enable --now httpd
systemctl restart httpd
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 18](../DAY18/task-18-configure-lamp-server.md) | [🏠 Home](../../README.md) | [Day 20 ➡️](../DAY20/task-20-configure-nginx-php-fpm-using-unix-socket.md)
