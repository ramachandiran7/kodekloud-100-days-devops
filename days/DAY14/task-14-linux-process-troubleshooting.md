**🌟 Task 14 - Linux Process Troubleshooting**

| | |
|---|---|
| **Day** | 14 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Apache is down on one of the app servers. Find out why and get it running again on the expected port.

👉 **Your task:** One app server's Apache is down. Make Apache run on port `<PORT>` on all app servers.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<PORT>`

---

## 🔹 Step 1: From jump host: find the broken one

```bash
curl -I http://stapp01:<PORT>
curl -I http://stapp02:<PORT>
curl -I http://stapp03:<PORT>
```

**Purpose**: Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page.

---

## 🔹 Step 2: On the failing server

```bash
ssh tony@stapp01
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
journalctl -xeu httpd | tail -30
```

**Purpose**: Shows whether `httpd` is currently running, stopped, or failed, plus its most recent log lines — the first thing to check when a service misbehaves.

---

## 🔹 Step 5: Test the configuration

```bash
httpd -t                                           # config errors
```

**Purpose**: Checks the configuration file for syntax errors before you reload the service. Catching a typo here beats finding out the hard way when the service refuses to (re)start.

---

## 🔹 Step 6: Check the current state

```bash
grep -n '^Listen' /etc/httpd/conf/httpd.conf
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 7: Check the network

```bash
ss -tlnp | grep <PORT>                             # port conflict?
```

**Purpose**: Lists which processes are listening on which TCP/UDP ports right now (`-t` TCP, `-u` UDP, `-l` listening sockets only, `-n` numeric ports instead of resolving names, `-p` show the owning process) — the fastest way to find out what's already using a port.

---

## 🔹 Step 8: Fixes

```bash
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
systemctl stop sendmail 2>/dev/null; systemctl disable sendmail 2>/dev/null   # if it holds the port
systemctl enable --now httpd
systemctl restart httpd
```

**Purpose**: Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

> [!NOTE]
> **Expected Result:**
> - If it holds the port.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl -I http://stapp01:<PORT>; curl -I http://stapp02:<PORT>; curl -I http://stapp03:<PORT>
```

> [!NOTE]
> **Expected Result:**
> - Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: httpd -t reports a syntax error**
**Symptoms**: `httpd -t` reports a syntax error.
**Solution**: Fix the line it names, then restart.

### **Issue 2: Address already in use**
**Symptoms**: `Address already in use`.
**Solution**: Stop the conflicting service. Avoid `kill -9` on managed services.

### **Issue 3: Other servers use a different port**
**Symptoms**: Other servers use a different port.
**Solution**: Check `grep ^Listen /etc/httpd/conf/httpd.conf` on all three.

---

## 📋 Quick Command Reference

**On tony@stapp01 (continuing from the step above):**
```bash
curl -I http://stapp01:<PORT>
curl -I http://stapp02:<PORT>
curl -I http://stapp03:<PORT>
```

**On tony@stapp01:**
```bash
ssh tony@stapp01
```

**On tony@stapp01 (continuing from the step above):**
```bash
sudo su -
systemctl status httpd
journalctl -xeu httpd | tail -30
httpd -t                                           # config errors
grep -n '^Listen' /etc/httpd/conf/httpd.conf
ss -tlnp | grep <PORT>                             # port conflict?
sed -i 's/^Listen .*/Listen <PORT>/' /etc/httpd/conf/httpd.conf
systemctl stop sendmail 2>/dev/null; systemctl disable sendmail 2>/dev/null   # if it holds the port
systemctl enable --now httpd
systemctl restart httpd
```

---

## 💡 Additional Tips

- prefer `systemctl stop <service>` over `kill -9`. Check the other two servers also listen on `<PORT>`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 13](../DAY13/task-13-iptables-installation-and-configuration.md) | [🏠 Home](../../README.md) | [Day 15 ➡️](../DAY15/task-15-terraform-aws-cloud.md)
