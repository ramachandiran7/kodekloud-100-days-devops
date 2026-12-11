**🌟 Task 11 - Install and Configure Tomcat Server**

| | |
|---|---|
| **Day** | 11 of 100 |
| **Phase** | 1 · 🐧 Linux & System Administration |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A Java application must be deployed on an app server with Tomcat, running on a custom port.

👉 **Your task:** Install Tomcat on `stapp03`, run on port `<PORT>`, deploy `/tmp/ROOT.war` from the jump host, test `http://stapp03:<PORT>`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<PORT>`

---

## 🔹 Step 1: FROM JUMP HOST: copy the WAR

```bash
scp /tmp/ROOT.war banner@stapp03:/tmp/
```

**Purpose**: Securely copies one file to (or from) a remote server over SSH, using the same login you'd use with `ssh`.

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
yum install -y tomcat
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 5: Change the HTTP connector port (the AJP connector 8009 stays untouched)

```bash
grep -n 'Connector port' /etc/tomcat/server.xml
sed -i 's/Connector port="8080"/Connector port="<PORT>"/' /etc/tomcat/server.xml
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 6: Deploy as the root app

```bash
rm -rf /usr/share/tomcat/webapps/ROOT*
cp /tmp/ROOT.war /usr/share/tomcat/webapps/ROOT.war
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 7: Start

```bash
systemctl enable --now tomcat
sleep 10
ls /usr/share/tomcat/webapps         # a ROOT/ folder appears = deployed
```

**Purpose**: `enable --now` does two things at once: turns `tomcat` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

> [!NOTE]
> **Expected Result:**
> - A ROOT/ folder appears = deployed.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
curl http://stapp03:<PORT>
```

> [!NOTE]
> **Expected Result:**
> - **from jump host:**

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Blank page or 404**
**Symptoms**: Blank page or 404.
**Solution**: The old `ROOT` folder is still there. Remove `/usr/share/tomcat/webapps/ROOT*`, copy the WAR again, restart Tomcat.

### **Issue 2: Still answers on 8080**
**Symptoms**: Still answers on 8080.
**Solution**: did not match. Run `grep -n 'Connector port' /etc/tomcat/server.xml` and edit by hand:
```bash
sed
```

### **Issue 3: Connection refused**
**Symptoms**: `Connection refused`.
**Solution**: `systemctl status tomcat`, then to confirm the port:

---:
```bash
ss -tlnp
```

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
scp /tmp/ROOT.war banner@stapp03:/tmp/
ssh banner@stapp03
sudo su -
yum install -y tomcat
grep -n 'Connector port' /etc/tomcat/server.xml
sed -i 's/Connector port="8080"/Connector port="<PORT>"/' /etc/tomcat/server.xml
rm -rf /usr/share/tomcat/webapps/ROOT*
cp /tmp/ROOT.war /usr/share/tomcat/webapps/ROOT.war
systemctl enable --now tomcat
sleep 10
ls /usr/share/tomcat/webapps         # a ROOT/ folder appears = deployed
```

---

## 💡 Additional Tips

- if curl fails, check `systemctl status tomcat` and `ss -tlnp | grep <PORT>`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 10](../DAY10/task-10-linux-bash-scripts.md) | [🏠 Home](../../README.md) | [Day 12 ➡️](../DAY12/task-12-linux-network-services.md)
