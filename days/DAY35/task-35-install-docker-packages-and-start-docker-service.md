**🌟 Task 35 - Install Docker Packages and Start Docker Service**

| | |
|---|---|
| **Day** | 35 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A server needs Docker CE and the Compose plugin installed and running.

**Requirements:**
a. On `stapp03` install Docker CE and the Compose plugin.
b. Start and enable Docker.

👉 **Your task:** On `stapp03` install Docker CE and the Compose plugin — and the rest of the checklist above.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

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
yum install -y yum-utils
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 4: Add the repository

```bash
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
# (on dnf systems: dnf config-manager --add-repo <same URL>)
```

**Purpose**: Registers an extra package repository (`https://download.docker.com/linux/centos/docker-ce.repo`) so the package manager knows where to find software that isn't in the default repos.

---

## 🔹 Step 5: Install the packages (recheck)

```bash
yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Purpose**: Installs the named package(s) using the system's package manager. `-y` auto-answers "yes" to the install prompt, so the command doesn't sit there waiting for you.

---

## 🔹 Step 6: Start and enable the service

```bash
systemctl enable --now docker
```

**Purpose**: `enable --now` does two things at once: turns `docker` on for every future boot (`enable`) *and* starts it immediately (`--now`) — the standard way to bring a service up for good.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker --version
docker compose version
systemctl status docker                # active (running)
docker run --rm hello-world
```

> [!NOTE]
> **Expected Result:**
> - Active (running).

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: yum-config-manager: command not found**
**Symptoms**: `yum-config-manager: command not found`.
**Solution**: Run:
```bash
yum install -y yum-utils
```

### **Issue 2: Package conflict with runc or podman**
**Symptoms**: Package conflict with runc or podman.
**Solution**: Add `--allowerasing` to the install command.

### **Issue 3: permission denied on the docker socket**
**Symptoms**: `permission denied` on the docker socket.
**Solution**: Use run as root:

---:
```bash
sudo
```

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
ssh banner@stapp03
sudo su -
yum install -y yum-utils
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
# (on dnf systems: dnf config-manager --add-repo <same URL>)
yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 34](../DAY34/task-34-git-hook.md) | [🏠 Home](../../README.md) | [Day 36 ➡️](../DAY36/task-36-deploy-nginx-container-on-application-server.md)
