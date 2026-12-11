**🌟 Task 47 - Docker Python App**

| | |
|---|---|
| **Day** | 47 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A Python application must be packaged as an image and run as a container.

👉 **Your task:** On `stapp03` build `<IMAGE>` from a Dockerfile in `/python_app` (deps in `/python_app/src/requirements.txt`, expose `<APP_PORT>`, run `server.py`), then run it.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<APP_PORT>` `<CONTAINER>` `<HOST_PORT>` `<IMAGE>`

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
cd /python_app
ls -R
cat src/requirements.txt
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 4: Create `Dockerfile`

```bash
cat > Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY src/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src/ .
EXPOSE <APP_PORT>
CMD ["python", "server.py"]
EOF
```

**Purpose**: creates `Dockerfile` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 5: Build the image

```bash
docker build -t <IMAGE> .                # e.g. nautilus/python-app
```

**Purpose**: Builds a new image named `<IMAGE>` from the Dockerfile in the current directory, running every instruction in it from top to bottom.

---

## 🔹 Step 6: Run the container

```bash
docker run -d --name <CONTAINER> -p <HOST_PORT>:<APP_PORT> <IMAGE>
```

**Purpose**: Starts a brand-new container named `<CONTAINER>` in the background (`-d` = detached, so it doesn't tie up your terminal). Giving it a name means later commands can refer to `<CONTAINER>` instead of a random container ID.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker ps
curl http://localhost:<HOST_PORT>
docker logs <CONTAINER>
```

> [!NOTE]
> **Expected Result:**
> - Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: ModuleNotFoundError**
**Symptoms**: `ModuleNotFoundError`.
**Solution**: `requirements.txt` was not installed. Check the `COPY` and lines:
```bash
pip install
```

### **Issue 2: server.py not found**
**Symptoms**: `server.py` not found.
**Solution**: Adjust `COPY` to where `server.py` lives.

### **Issue 3: curl fails**
**Symptoms**: Curl fails.
**Solution**: Check `-p <HOST_PORT>:<APP_PORT>` and:

---:
```bash
docker logs
```

## 📋 Quick Command Reference

**On banner@stapp03:**
```bash
ssh banner@stapp03
sudo su -
cd /python_app
ls -R
cat src/requirements.txt
cat > Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY src/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src/ .
EXPOSE <APP_PORT>
CMD ["python", "server.py"]
EOF
docker build -t <IMAGE> .                # e.g. nautilus/python-app
docker run -d --name <CONTAINER> -p <HOST_PORT>:<APP_PORT> <IMAGE>
```

---

## 💡 Additional Tips

- if `server.py` is not under `src/`, adjust the `COPY`. Use the container name and host port from the task.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 46](../DAY46/task-46-deploy-an-app-on-docker-containers.md) | [🏠 Home](../../README.md) | [Day 48 ➡️](../DAY48/task-48-deploy-pods-in-kubernetes-cluster.md)
