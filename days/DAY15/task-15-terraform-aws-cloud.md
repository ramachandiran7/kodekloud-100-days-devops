**🌟 Task 15 - **Terraform & AWS Cloud****

| | |
|---|---|
| **Day** | 15 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

The team wants a site served over HTTPS using Nginx and a self-signed certificate.

👉 **Your task:** On `stapp03` install Nginx, use `/tmp/nautilus.crt` and `/tmp/nautilus.key`, serve `index.html` containing `Welcome!`, test with `curl -Ik https://<APP_IP>/`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_IP>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh banner@stapp03
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Install the packages

```bash
yum install -y nginx
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 4: Put the cert and key in a proper place

```bash
mkdir -p /etc/nginx/ssl
mv /tmp/nautilus.crt /etc/nginx/ssl/
mv /tmp/nautilus.key /etc/nginx/ssl/
chmod 600 /etc/nginx/ssl/nautilus.key
```

**Purpose**: Creates the directory `/etc/nginx/ssl` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

## 🔹 Step 5: Find the document root

```bash
grep -n 'root' /etc/nginx/nginx.conf          # usually /usr/share/nginx/html
```

**Purpose**: Usually /usr/share/nginx/html (as the inline note says).

---

## 🔹 Step 6: Create the page

```bash
echo "Welcome!" > /usr/share/nginx/html/index.html
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 7: SSL server block

```bash
cat > /etc/nginx/conf.d/ssl.conf << 'CONF'
server {
    listen 443 ssl;
    server_name _;
    ssl_certificate     /etc/nginx/ssl/nautilus.crt;
    ssl_certificate_key /etc/nginx/ssl/nautilus.key;
    root  /usr/share/nginx/html;
    index index.html;
}
CONF
```

**Purpose**: creates `/etc/nginx/conf.d/ssl.conf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 8: Test the config, then start

```bash
nginx -t
systemctl enable --now nginx
systemctl restart nginx
```

**Purpose**: Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl -Ik https://<APP_IP>/                   # HTTP/1.1 200 OK   (-k = accept self-signed)
curl -k https://<APP_IP>/                    # Welcome!
```

> [!NOTE]
> **Expected Result:**
> - HTTP/1.1 200 OK   (-k = accept self-signed).
> - Welcome!.
> - **from jump host:**

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: nginx -t: cannot load certificate**
**Symptoms**: `nginx -t`: cannot load certificate.
**Solution**: Wrong path or file name. `ls -l /etc/nginx/ssl/` and fix the config.

### **Issue 2: Connection refused on 443**
**Symptoms**: `Connection refused` on 443.
**Solution**: Not listening. must show 443. Check the `listen 443 ssl;` line:
```bash
ss -tlnp
```

### **Issue 3: curl: certificate problem**
**Symptoms**: Curl: certificate problem.
**Solution**: The certificate is self-signed. Use (or `-Ik`):

---:
```bash
curl -k
```

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
ssh banner@stapp03
sudo su -
yum install -y nginx
mkdir -p /etc/nginx/ssl
mv /tmp/nautilus.crt /etc/nginx/ssl/
mv /tmp/nautilus.key /etc/nginx/ssl/
chmod 600 /etc/nginx/ssl/nautilus.key
grep -n 'root' /etc/nginx/nginx.conf          # usually /usr/share/nginx/html
echo "Welcome!" > /usr/share/nginx/html/index.html
cat > /etc/nginx/conf.d/ssl.conf << 'CONF'
server {
    listen 443 ssl;
    server_name _;
    ssl_certificate     /etc/nginx/ssl/nautilus.crt;
    ssl_certificate_key /etc/nginx/ssl/nautilus.key;
    root  /usr/share/nginx/html;
    index index.html;
}
CONF
nginx -t
systemctl enable --now nginx
systemctl restart nginx
```

---

## 💡 Additional Tips

- get the IP with `getent hosts stapp03` on the jump host. `nginx -t` must say "syntax is ok".
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 14](../DAY14/task-14-linux-process-troubleshooting.md) | [🏠 Home](../../README.md) | [Day 16 ➡️](../DAY16/task-16-install-and-configure-nginx-as-an-lbr.md)
