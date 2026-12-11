**🌟 Task 41 - Write a Docker File**

| | |
|---|---|
| **Day** | 41 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A custom image is needed: Ubuntu with Apache on a non-default port, defined in a Dockerfile.

👉 **Your task:** `/opt/docker/Dockerfile` (capital D) based on `ubuntu:24.04`, installs apache2, listens on `<PORT>`.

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

## 🔹 Step 3: Create the directory

```bash
mkdir -p /opt/docker
```

**Purpose**: Creates the directory `/opt/docker` — and any missing parent directories along the way (`-p`) — without complaining if some of it already exists.

---

## 🔹 Step 4: Create `/opt/docker/Dockerfile`

```bash
cat > /opt/docker/Dockerfile << 'EOF'
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Change the listening port
RUN sed -i 's/^Listen 80$/Listen <PORT>/' /etc/apache2/ports.conf && \
    sed -i 's/<VirtualHost \*:80>/<VirtualHost *:<PORT>>/' /etc/apache2/sites-available/000-default.conf

EXPOSE <PORT>
CMD ["apache2ctl", "-D", "FOREGROUND"]
EOF
```

**Purpose**: creates `/opt/docker/Dockerfile` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 5: Build the image

```bash
cd /opt/docker
docker build -t apache-ubuntu .
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker images | grep apache-ubuntu
docker run -d --name apache-test -p <PORT>:<PORT> apache-ubuntu
curl -I http://localhost:<PORT>
docker rm -f apache-test                # clean up the test
```

> [!NOTE]
> **Expected Result:**
> - Clean up the test.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: The build asks questions or hangs**
**Symptoms**: The build asks questions or hangs.
**Solution**: Add `ENV DEBIAN_FRONTEND=noninteractive` before `apt-get`.

### **Issue 2: Dockerfile: no such file**
**Symptoms**: `Dockerfile: no such file`.
**Solution**: The name is case-sensitive: `Dockerfile` with a capital D.

### **Issue 3: Port did not change**
**Symptoms**: Port did not change.
**Solution**: The patterns did not match. Check the files inside a test container:

---:
```bash
sed
```

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
ssh banner@stapp03
sudo su -
mkdir -p /opt/docker
cat > /opt/docker/Dockerfile << 'EOF'
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Change the listening port
RUN sed -i 's/^Listen 80$/Listen <PORT>/' /etc/apache2/ports.conf && \
    sed -i 's/<VirtualHost \*:80>/<VirtualHost *:<PORT>>/' /etc/apache2/sites-available/000-default.conf

EXPOSE <PORT>
CMD ["apache2ctl", "-D", "FOREGROUND"]
EOF
cd /opt/docker
docker build -t apache-ubuntu .
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 40](../DAY40/task-40-docker-exec-operations.md) | [🏠 Home](../../README.md) | [Day 42 ➡️](../DAY42/task-42-create-a-docker-network.md)
