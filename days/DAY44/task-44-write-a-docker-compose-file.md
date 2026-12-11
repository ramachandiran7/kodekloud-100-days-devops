**🌟 Task 44 - Write a Docker Compose File**

| | |
|---|---|
| **Day** | 44 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

A container must be deployed with Docker Compose and serve content from a host folder.

👉 **Your task:** `/opt/docker/docker-compose.yml`, image `httpd:latest`, container name `<NAME>`, host `<HOST_PORT>` to container 80, mount `/opt/itadmin` to `/usr/local/apache2/htdocs`. Do not change `/opt/itadmin`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<HOST_PORT>` `<NAME>`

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

## 🔹 Step 3: Create `/opt/docker/docker-compose.yml`

```bash
cat > /opt/docker/docker-compose.yml << 'EOF'
services:
  httpd:
    image: httpd:latest
    container_name: httpd
    ports:
      - "6400:80"
    volumes:
      - /opt/itadmin:/usr/local/apache2/htdocs
EOF
```

**Purpose**: creates `/opt/docker/docker-compose.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 4: Start the stack

```bash
docker compose -f /opt/docker/docker-compose.yml up -d
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps
curl http://localhost:6400              # shows /opt/itadmin content
```

> [!NOTE]
> **Expected Result:**
> - Shows /opt/itadmin content.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Page shows the default It works!**
**Symptoms**: Page shows the default `It works!`.
**Solution**: The bind mount path is wrong. Check `/opt/itadmin`.

### **Issue 2: Port already in use**
**Symptoms**: Port already in use.
**Solution**: and stop the old container:
```bash
docker ps
```

### **Issue 3: docker compose not found**
**Symptoms**: `docker compose` not found.
**Solution**: Older installs use:

---:
```bash
docker-compose
```

## 📋 Quick Command Reference

**On steve@stapp02:**
```bash
ssh steve@stapp02
sudo su -
cat > /opt/docker/docker-compose.yml << 'EOF'
services:
  httpd:
    image: httpd:latest
    container_name: httpd
    ports:
      - "6400:80"
    volumes:
      - /opt/itadmin:/usr/local/apache2/htdocs
EOF
docker compose -f /opt/docker/docker-compose.yml up -d
```

---

## 💡 Additional Tips

- older Compose may need `version: "3"` at the top and `docker-compose` (with a hyphen).
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 43](../DAY43/task-43-docker-ports-mapping.md) | [🏠 Home](../../README.md) | [Day 45 ➡️](../DAY45/task-45-resolve-dockerfile-issues.md)
