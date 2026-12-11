**🌟 Task 40 - Docker EXEC Operations**

| | |
|---|---|
| **Day** | 40 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

Apache has to be installed and reconfigured inside a running container without recreating it.

👉 **Your task:** In container `<CONTAINER>` on `stapp02`: install Apache2 (apt), listen on `<PORT>` (no IP/hostname restriction), keep Apache running and the container running.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<CONTAINER>` `<PORT>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh steve@stapp02
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Run a command in the container

```bash
docker exec -it <CONTAINER> bash
```

**Purpose**: Opens an interactive shell *inside* the already-running container `<CONTAINER>` (`-i` keeps input open, `-t` gives you a proper terminal) — from here it feels just like SSHing into a tiny, disposable server.

---

## 🔹 Step 4: Run the commands

```bash
apt update
apt install -y apache2 curl
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 5: Listen on the new port

```bash
sed -i 's/^Listen 80$/Listen <PORT>/' /etc/apache2/ports.conf
grep -n '^Listen' /etc/apache2/ports.conf
```

**Purpose**: Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

## 🔹 Step 6: (If a default VirtualHost is pinned to :80, update it too)

```bash
sed -i 's/<VirtualHost \*:80>/<VirtualHost *:<PORT>>/' /etc/apache2/sites-available/000-default.conf
```

**Purpose**: Edits the file in place (`-i`) using a find-and-replace pattern (`s/find/replace/`), so you don't have to open an editor just to change one line.

---

## 🔹 Step 7: Manage the service

```bash
service apache2 start
service apache2 status
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 8: Test with curl

```bash
curl -I http://localhost:<PORT>
exit
```

**Purpose**: Sends a request and shows only the response headers, which is enough to confirm a web server answered and with what status code (e.g. `200 OK`), without downloading the whole page.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps                               # container still Up
docker exec <CONTAINER> service apache2 status
```

> [!NOTE]
> **Expected Result:**
> - Container still Up.
> - **on the host:**

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: apt update fails**
**Symptoms**: `apt update` fails.
**Solution**: Run it again and check network access inside the container.

### **Issue 2: Apache: Address already in use**
**Symptoms**: Apache: `Address already in use`.
**Solution**: Port clash. Run inside the container:
```bash
ss -tlnp
```

### **Issue 3: Apache stops when you leave**
**Symptoms**: Apache stops when you leave.
**Solution**: Start it with inside the container. It keeps running while the container runs:

---:
```bash
service apache2 start
```

## 📋 Quick Command Reference

**On steve@stapp02:**
```bash
ssh steve@stapp02
sudo su -
docker exec -it <CONTAINER> bash
apt update
apt install -y apache2 curl
sed -i 's/^Listen 80$/Listen <PORT>/' /etc/apache2/ports.conf
grep -n '^Listen' /etc/apache2/ports.conf
sed -i 's/<VirtualHost \*:80>/<VirtualHost *:<PORT>>/' /etc/apache2/sites-available/000-default.conf
service apache2 start
service apache2 status
curl -I http://localhost:<PORT>
exit
```

---

## 💡 Additional Tips

- containers have no systemd, so use `service apache2 start`. Never use `127.0.0.1:<PORT>` in `Listen`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 39](../DAY39/task-39-create-a-docker-image-from-container.md) | [🏠 Home](../../README.md) | [Day 41 ➡️](../DAY41/task-41-write-a-docker-file.md)
