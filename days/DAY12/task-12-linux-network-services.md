**🌟 Task 12 - Linux Network Services**

| | |
|---|---|
| **Day** | 12 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

The monitoring tool reports that Apache on an app server cannot be reached on its port. Find the cause and fix it.

👉 **Your task:** Apache on `jump-host` is not reachable on port `<PORT>`. Find and fix it, without weakening security.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<PORT>`

---

## 🔹 Step 1: From jump host: confirm the symptom

```bash
curl -I http://jump-host:<PORT>
telnet jump-host <PORT>                # (or: nc -zv jump-host <PORT>)
```

**Purpose**: Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page.

> [!NOTE]
> **Expected Result:**
> - (or: nc -zv jump-host <PORT>).

---

## 🔹 Step 2: On the server

```bash
ssh thor@jump-host
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 3: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 4: Check the service

```bash
systemctl status httpd
```

**Purpose**: Shows whether `httpd` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves.

---

## 🔹 Step 5: Check the current state

```bash
grep -n '^Listen' /etc/httpd/conf/httpd.conf     # must be: Listen <PORT>
```

**Purpose**: Must be: Listen <PORT> (as the inline note says).

> [!NOTE]
> **Expected Result:**
> - Must be: Listen <PORT>.

---

## 🔹 Step 6: Test the configuration

```bash
httpd -t                                          # config syntax OK?
```

**Purpose**: Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

> [!NOTE]
> **Expected Result:**
> - Config syntax OK?.

---

## 🔹 Step 7: Check the network

```bash
ss -tulnp | grep <PORT>                           # who holds the port?
```

**Purpose**: Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port.

> [!NOTE]
> **Expected Result:**
> - Who holds the port?.

---

## 🔹 Step 8: Option A: Another service holds the port (often sendmail/postfix)

```bash
systemctl stop sendmail && systemctl disable sendmail
```

**Purpose**: Stops the `sendmail` service.

---

## 🔹 Step 9: Option B: Wrong Listen line

```bash
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
```

**Purpose**: Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

## 🔹 Step 10: Option C: Apache simply stopped

```bash
systemctl enable --now httpd
```

**Purpose**: `enable --now` does two things at once: turns `httpd` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🔹 Step 11: Option D: Firewall blocks the port: ADD a rule, do not flush the firewall

```bash
iptables -L INPUT -n --line-numbers
iptables -I INPUT -p tcp --dport <PORT> -j ACCEPT
iptables-save > /etc/sysconfig/iptables    # make it persistent
```

**Purpose**: Lists every rule currently in the INPUT chain, with numeric addresses (`-n`) and a position number next to each (`--line-numbers`) — you need those position numbers to insert a new rule in the right place.

> [!NOTE]
> **Expected Result:**
> - Make it persistent.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl -I http://jump-host:<PORT>              # HTTP/1.1 200 OK
```

> [!NOTE]
> **Expected Result:**
> - HTTP/1.1 200 OK.
> - **from jump host:**

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Connection refused**
**Symptoms**: `Connection refused`.
**Solution**: Apache is stopped:
```bash
systemctl enable --now httpd
```

### **Issue 2: httpd fails with Address already in use**
**Symptoms**: Httpd fails with `Address already in use`.
**Solution**: Another service owns the port. Stop and disable it (often sendmail).

### **Issue 3: Works on the server, fails from the jump host**
**Symptoms**: Works on the server, fails from the jump host.
**Solution**: Firewall. Insert an ACCEPT rule for the port and save the rules.

---

## 📋 Quick Command Reference

**On thor@jump-host (continuing from the step above):**
```bash
curl -I http://jump-host:<PORT>
telnet jump-host <PORT>                # (or: nc -zv jump-host <PORT>)
```

**On thor@jump-host:**
```bash
ssh thor@jump-host
```

**On thor@jump-host (continuing from the step above):**
```bash
sudo su -
systemctl status httpd
grep -n '^Listen' /etc/httpd/conf/httpd.conf     # must be: Listen <PORT>
httpd -t                                          # config syntax OK?
ss -tulnp | grep <PORT>                           # who holds the port?
systemctl stop sendmail && systemctl disable sendmail
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
systemctl enable --now httpd
iptables -L INPUT -n --line-numbers
iptables -I INPUT -p tcp --dport <PORT> -j ACCEPT
iptables-save > /etc/sysconfig/iptables    # make it persistent
```

---

## 💡 Additional Tips

- `-I` inserts at the top so the rule lands above any REJECT rule.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 11](../DAY11/task-11-install-and-configure-tomcat-server.md) | [🏠 Home](../../README.md) | [Day 13 ➡️](../DAY13/task-13-iptables-installation-and-configuration.md)
