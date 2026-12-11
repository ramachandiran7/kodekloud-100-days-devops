**🌟 Task 13 - IPtables Installation And Configuration**

| | |
|---|---|
| **Day** | 13 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

To harden the app servers, only the load balancer may reach Apache's port. All other traffic must be dropped.

👉 **Your task:** Install iptables on all app servers. Block `<PORT>` for everyone except the load balancer `<LBR_IP>`. Rules must survive reboot.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<LBR_IP>` `<PORT>`

---

## 🔹 Step 1: Find the LBR IP (from jump host)

```bash
getent hosts stlb01
```

**Purpose**: Resolves a hostname to its IP address using whatever name resolution the system has configured (usually `/etc/hosts` in these labs).

---

## 🔹 Step 2: On EACH app server (stapp01, stapp02, stapp03)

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

## 🔹 Step 4: Install the packages

```bash
yum install -y iptables iptables-services
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 5: Start and enable the service

```bash
systemctl enable --now iptables
```

**Purpose**: `enable --now` does two things at once: turns `iptables` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🔹 Step 6: Order matters: ACCEPT first, DROP second

```bash
iptables -I INPUT 1 -p tcp -s <LBR_IP> --dport <PORT> -j ACCEPT
iptables -I INPUT 2 -p tcp --dport <PORT> -j DROP
```

**Purpose**: Inserts (`-I`) a new firewall rule into the INPUT chain at position 1. `-p tcp --dport <port>` matches traffic for that protocol and port, an optional `-s <ip>` narrows it to one source address, and `-j ACCEPT` means matching traffic gets allowed through. Rules are checked top-to-bottom, so *where* you insert a rule matters as much as the rule itself.

---

## 🔹 Step 7: Persist

```bash
service iptables save || iptables-save > /etc/sysconfig/iptables
```

**Purpose**: The CentOS/RHEL shortcut for the same thing `iptables-save` does: persists the current rules to disk.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
iptables -L INPUT -n --line-numbers        # ACCEPT on line 1, DROP on line 2
cat /etc/sysconfig/iptables | grep <PORT>
# From jump host (not the LBR): should hang / fail
curl -m 5 http://jump-host:<PORT>
# From the LBR: should work
ssh loki@stlb01 "curl -m 5 http://jump-host:<PORT>"
```

> [!NOTE]
> **Expected Result:**
> - ACCEPT on line 1, DROP on line 2.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Rules are gone after reboot**
**Symptoms**: Rules are gone after reboot.
**Solution**: They were not saved. Run:
```bash
service iptables save
```

### **Issue 2: The load balancer is blocked too**
**Symptoms**: The load balancer is blocked too.
**Solution**: ACCEPT must sit above DROP. Check:
```bash
iptables -L INPUT -n --line-numbers
```

### **Issue 3: iptables: command not found**
**Symptoms**: `iptables: command not found`.
**Solution**: Run:
```bash
yum install -y iptables iptables-services
```

## 📋 Quick Command Reference

**On thor@jump-host (continuing from the step above):**
```bash
getent hosts stlb01
```

**Repeat on all three app servers:**
```bash
ssh thor@jump-host
```

**On thor@jump-host (continuing from the step above):**
```bash
sudo su -
yum install -y iptables iptables-services
systemctl enable --now iptables
iptables -I INPUT 1 -p tcp -s <LBR_IP> --dport <PORT> -j ACCEPT
iptables -I INPUT 2 -p tcp --dport <PORT> -j DROP
service iptables save || iptables-save > /etc/sysconfig/iptables
```

---

## 💡 Additional Tips

- do not touch the SSH rule or you will lock yourself out.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 12](../DAY12/task-12-linux-network-services.md) | [🏠 Home](../../README.md) | [Day 14 ➡️](../DAY14/task-14-linux-process-troubleshooting.md)
