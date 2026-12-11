**🌟 Task 46 - Deploy an App on Docker Containers**

| | |
|---|---|
| **Day** | 46 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A PHP web container and a MariaDB container must be deployed together with Docker Compose.

👉 **Your task:** `/opt/devops/docker-compose.yml` with `web` (php:apache, `php_host`) and `db` (mariadb, `mysql_host`). Deploy detached.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<COMPLEX_PASSWORD>` `<COMPLEX_ROOT_PASSWORD>` `<DB_USER>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh tony@stapp01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Switch to root

```bash
sudo su -
```

**Purpose**: Switches you to the root user with a fresh login shell (the trailing `-` reloads root's own environment and working directory). Every command after this runs with full administrative rights, so these tasks almost always start here.

---

## 🔹 Step 3: Create the directory

```bash
mkdir -p /opt/devops
```

**Purpose**: Creates the directory `/opt/devops` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

## 🔹 Step 4: Create `/opt/devops/docker-compose.yml`

```bash
cat > /opt/devops/docker-compose.yml << 'EOF'
services:
  web:
    image: php:apache
    container_name: php_host
    ports:
      - "6100:80"
    volumes:
      - /var/www/html:/var/www/html
    depends_on:
      - db

  db:
    image: mariadb:latest
    container_name: mysql_host
    ports:
      - "3306:3306"
    volumes:
      - /var/lib/mysql:/var/lib/mysql
    environment:
      MYSQL_DATABASE: database_host
      MYSQL_USER: <DB_USER>
      MYSQL_PASSWORD: <COMPLEX_PASSWORD>
      MYSQL_ROOT_PASSWORD: <COMPLEX_ROOT_PASSWORD>
EOF
```

**Purpose**: creates `/opt/devops/docker-compose.yml` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 5: Start the stack

```bash
cd /opt/devops
docker compose up -d
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps                                # php_host and mysql_host both Up
curl -I http://localhost:6100
```

> [!NOTE]
> **Expected Result:**
> - Php_host and mysql_host both Up.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: port is already allocated (3306 or 6100)**
**Symptoms**: `port is already allocated` (3306 or 6100).
**Solution**: Stop the container that owns the port.

### **Issue 2: The DB container exits**
**Symptoms**: The DB container exits.
**Solution**: An environment variable is missing or invalid:
```bash
docker logs mysql_host
```

### **Issue 3: Web cannot reach the DB**
**Symptoms**: Web cannot reach the DB.
**Solution**: Use the service name `db` or the container name `mysql_host`.

---

## 📋 Quick Command Reference

**On tony@stapp01:**
```bash
ssh tony@stapp01
sudo su -
mkdir -p /opt/devops
cat > /opt/devops/docker-compose.yml << 'EOF'
services:
  web:
    image: php:apache
    container_name: php_host
    ports:
      - "6100:80"
    volumes:
      - /var/www/html:/var/www/html
    depends_on:
      - db

  db:
    image: mariadb:latest
    container_name: mysql_host
    ports:
      - "3306:3306"
    volumes:
      - /var/lib/mysql:/var/lib/mysql
    environment:
      MYSQL_DATABASE: database_host
      MYSQL_USER: <DB_USER>
      MYSQL_PASSWORD: <COMPLEX_PASSWORD>
      MYSQL_ROOT_PASSWORD: <COMPLEX_ROOT_PASSWORD>
EOF
cd /opt/devops
docker compose up -d
```

---

## 💡 Additional Tips

- replace ports, DB name and image tags with your task's values. Use passwords of your own.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 45](../DAY45/task-45-resolve-dockerfile-issues.md) | [🏠 Home](../../README.md) | [Day 47 ➡️](../DAY47/task-47-docker-python-app.md)
