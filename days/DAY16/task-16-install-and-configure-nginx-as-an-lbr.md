**🌟 Task 16 - Install and Configure Nginx as an LBR**

| | |
|---|---|
| **Day** | 16 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Traffic to the application must be shared across all app servers by an Nginx load balancer.

👉 **Your task:** On `stlb01` install Nginx and load balance across all three app servers in `/etc/nginx/nginx.conf`. Do not change Apache's port.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<APACHE_PORT>`

---

## 🔹 Step 1: Find Apache's port and make sure Apache runs on every app server

```bash
ssh tony@stapp01 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'
ssh steve@stapp02 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'
ssh banner@stapp03 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'
# Start any that are inactive:  sudo systemctl enable --now httpd
```

**Purpose**: Runs a single command on the remote server over SSH and prints its output back here, without opening a full interactive session.

---

## 🔹 Step 2: On the LBR

```bash
ssh loki@stlb01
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
yum install -y nginx
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 5: Open the file for editing

```bash
vi /etc/nginx/nginx.conf
```

**Purpose**: Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

## 🔹 Step 6: Inside the `http { ... }` block add the upstream, and point the existing `server` block at it

```nginx
http {
    upstream app_servers {
        server stapp01:<APACHE_PORT>;
        server stapp02:<APACHE_PORT>;
        server stapp03:<APACHE_PORT>;
    }

    server {
        listen 80;
        server_name stlb01;

        location / {
            proxy_pass http://app_servers;
        }
    }
}
```

---

## 🔹 Step 7: Test the configuration

```bash
nginx -t
```

**Purpose**: Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

## 🔹 Step 8: Start and enable the service

```bash
systemctl enable --now nginx
systemctl restart nginx
```

**Purpose**: `enable --now` does two things at once: turns `nginx` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
systemctl enable --now nginx
systemctl restart nginx
```

> [!NOTE]
> **Expected Result:**
> - `curl http://stlb01` from the jump host, and click the lab's **StaticApp** button.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: 502 Bad Gateway**
**Symptoms**: 502 Bad Gateway.
**Solution**: An app server's Apache is down or the port is wrong. Check and the Listen port on each server:
```bash
systemctl is-active httpd
```

### **Issue 2: Default Nginx page still shows**
**Symptoms**: Default Nginx page still shows.
**Solution**: The default `server` block was not changed. Make `location /` use `proxy_pass`.

### **Issue 3: nginx -t: upstream directive not allowed here**
**Symptoms**: `nginx -t`: upstream directive not allowed here.
**Solution**: `upstream` must be inside the `http { }` block.

---

## 📋 Quick Command Reference

**On loki@stlb01 (continuing from the step above):**
```bash
ssh tony@stapp01 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'
ssh steve@stapp02 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'
ssh banner@stapp03 'grep ^Listen /etc/httpd/conf/httpd.conf; systemctl is-active httpd'
# Start any that are inactive:  sudo systemctl enable --now httpd
```

**On loki@stlb01:**
```bash
ssh loki@stlb01
```

**On loki@stlb01 (continuing from the step above):**
```bash
sudo su -
yum install -y nginx
vi /etc/nginx/nginx.conf
nginx -t
systemctl enable --now nginx
systemctl restart nginx
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 15](../DAY15/task-15-terraform-aws-cloud.md) | [🏠 Home](../../README.md) | [Day 17 ➡️](../DAY17/task-17-install-and-configure-postgresql.md)
