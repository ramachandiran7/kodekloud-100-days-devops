**🌟 Task 20 - Configure Nginx + PHP-FPM Using Unix Socket**

| | |
|---|---|
| **Day** | 20 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

An application needs Nginx and PHP-FPM 8.3 working together through a Unix socket.

👉 **Your task:** On `stapp03`: Nginx on port `<PORT>` with root `/var/www/html`, PHP-FPM 8.3 on socket `/var/run/php-fpm/default.sock`, test `curl http://stapp03:<PORT>/index.php`. Do not modify `index.php` / `info.php`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<PORT>`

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

## 🔹 Step 3: Check the current state

```bash
cat /etc/os-release                           # note the major version (8 / 9)
```

**Purpose**: Note the major version (8 / 9) (as the inline note says).

> [!NOTE]
> **Expected Result:**
> - Note the major version (8 / 9).

---

## 🔹 Step 4: Install Nginx

```bash
yum install -y nginx
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 5: Install PHP 8.3 from the Remi repo (replace 9 with your OS major version)

```bash
dnf install -y epel-release
dnf install -y https://rpms.remirepo.net/enterprise/remi-release-9.rpm
dnf module reset php -y
dnf module enable php:remi-8.3 -y
dnf install -y php-fpm php-cli php-mysqlnd php-mbstring php-xml
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 6: Check PHP

```bash
php -v                                        # 8.3.x
```

**Purpose**: 8.3.x (as the inline note says).

---

## 🔹 Step 7: Configure PHP-FPM

```bash
vi /etc/php-fpm.d/www.conf
```

**Purpose**: Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

## 🔹 Step 8: Set these lines (find and replace the existing ones)

```ini
user = nginx
group = nginx
listen = /var/run/php-fpm/default.sock
listen.owner = nginx
listen.group = nginx
listen.mode = 0660
```

---

## 🔹 Step 9: Create the directory

```bash
mkdir -p /var/run/php-fpm
```

**Purpose**: Creates the directory `/var/run/php-fpm` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

## 🔹 Step 10: Set the ownership

```bash
chown nginx:nginx /var/run/php-fpm
```

**Purpose**: Changes who owns `/var/run/php-fpm` to `nginx:nginx`.

---

## 🔹 Step 11: Configure Nginx

```bash
vi /etc/nginx/nginx.conf
```

**Purpose**: Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

## 🔹 Step 12: Inside the `server { ... }` block

```nginx
    listen       <PORT>;
    listen       [::]:<PORT>;
    root         /var/www/html;
    index        index.php index.html;

    location ~ \.php$ {
        fastcgi_pass   unix:/var/run/php-fpm/default.sock;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }
```

---

## 🔹 Step 13: Test the configuration

```bash
nginx -t
```

**Purpose**: Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

## 🔹 Step 14: Start and enable the service

```bash
systemctl enable --now php-fpm
systemctl enable --now nginx
systemctl restart php-fpm nginx
```

**Purpose**: `enable --now` does two things at once: turns `php-fpm` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🔹 Step 15: Check the current state (recheck)

```bash
ls -l /var/run/php-fpm/default.sock           # socket exists
```

**Purpose**: Lists files in long format: permissions, owner, group, size and modification time all in one line.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://stapp03:<PORT>/index.php
```

> [!NOTE]
> **Expected Result:**
> - **from jump host:**

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: 502 Bad Gateway**
**Symptoms**: 502 Bad Gateway.
**Solution**: Socket path or permissions are wrong. `/var/run/php-fpm/default.sock` must exist and be owned by nginx.

### **Issue 2: File not found**
**Symptoms**: `File not found.`.
**Solution**: `root` or `SCRIPT_FILENAME` is wrong in the Nginx PHP block.

### **Issue 3: php-fpm will not start**
**Symptoms**: `php-fpm` will not start.
**Solution**: `mkdir -p /var/run/php-fpm`, then read:

---:
```bash
journalctl -xeu php-fpm
```

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
ssh banner@stapp03
sudo su -
cat /etc/os-release                           # note the major version (8 / 9)
yum install -y nginx
dnf install -y epel-release
dnf install -y https://rpms.remirepo.net/enterprise/remi-release-9.rpm
dnf module reset php -y
dnf module enable php:remi-8.3 -y
dnf install -y php-fpm php-cli php-mysqlnd php-mbstring php-xml
php -v                                        # 8.3.x
vi /etc/php-fpm.d/www.conf
mkdir -p /var/run/php-fpm
chown nginx:nginx /var/run/php-fpm
vi /etc/nginx/nginx.conf
nginx -t
systemctl enable --now php-fpm
systemctl enable --now nginx
systemctl restart php-fpm nginx
ls -l /var/run/php-fpm/default.sock           # socket exists
```

---

## 💡 Additional Tips

- a 502 error usually means the socket path or owner/group is wrong, or php-fpm is not running. Check `journalctl -xeu php-fpm`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 19](../DAY19/task-19-install-and-configure-web-application.md) | [🏠 Home](../../README.md) | [Day 21 ➡️](../DAY21/task-21-set-up-git-repository-on-storage-server.md)
