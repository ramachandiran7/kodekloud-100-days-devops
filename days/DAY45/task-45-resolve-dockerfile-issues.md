**🌟 Task 45 - Resolve Dockerfile Issues**

| | |
|---|---|
| **Day** | 45 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A Dockerfile that used to build is now failing. Find the problem and fix it.

👉 **Your task:** The Dockerfile in `/opt/docker` fails to build. Fix it without changing the base image or data files, then build.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<TAG>`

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

## 🔹 Step 3: Check the current state

```bash
cd /opt/docker
ls -R                                    # what files actually exist?
cat Dockerfile
```

**Purpose**: Part of this step — see the step title above for what it's doing.

> [!NOTE]
> **Expected Result:**
> - What files actually exist?.

---

## 🔹 Step 4: Build the image

```bash
docker build -t test-image . 2>&1 | tail -20     # READ the error
```

**Purpose**: Builds a new image named `test-image` from the Dockerfile in the current directory, running every instruction in it from top to bottom.

> [!NOTE]
> **Expected Result:**
> - READ the error.

---

## 🔹 Step 5: Fix checklist (do whichever the error says)

```text
1. COPY path wrong      -> make it match `ls -R`   (e.g. COPY html/index.html ..., COPY certs/server.crt ...)
2. sed with "/" in text -> escape slashes:  modules\/mod_ssl.so   (or use a different delimiter)
3. Missing space / bad RUN syntax
4. Wrong config path    -> httpd image uses /usr/local/apache2/conf/httpd.conf
5. File referenced but not in the build folder
```

---

## 🔹 Step 6: Open the file for editing

```bash
vi Dockerfile                            # apply the fix
```

**Purpose**: Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

> [!NOTE]
> **Expected Result:**
> - Apply the fix.

---

## 🔹 Step 7: Build the image (recheck)

```bash
docker build -t <TAG> .
```

**Purpose**: Builds a new image named `<TAG>` from the Dockerfile in the current directory, running every instruction in it from top to bottom.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker images | grep <TAG>               # build succeeded
docker run -d --name t1 -p 8080:8080 <TAG>; curl -I http://localhost:8080; docker rm -f t1
```

> [!NOTE]
> **Expected Result:**
> - Build succeeded.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Build stops at COPY**
**Symptoms**: Build stops at `COPY`.
**Solution**: The path does not exist. Compare with `ls -R`.

### **Issue 2: sed error with slashes**
**Symptoms**: `sed` error with slashes.
**Solution**: Escape `/` as `\/` or use another delimiter.

### **Issue 3: The build works but the container exits**
**Symptoms**: The build works but the container exits.
**Solution**: shows the error:

---:
```bash
docker logs <ID>
```

## 📋 Quick Command Reference

**On steve@stapp02:**
```bash
ssh steve@stapp02
sudo su -
cd /opt/docker
ls -R                                    # what files actually exist?
cat Dockerfile
docker build -t test-image . 2>&1 | tail -20     # READ the error
vi Dockerfile                            # apply the fix
docker build -t <TAG> .
```

---

## 💡 Additional Tips

- change only what is broken, keep `FROM` as it is.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 44](../DAY44/task-44-write-a-docker-compose-file.md) | [🏠 Home](../../README.md) | [Day 46 ➡️](../DAY46/task-46-deploy-an-app-on-docker-containers.md)
