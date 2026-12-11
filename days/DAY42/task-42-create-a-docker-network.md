**🌟 Task 42 - Create a Docker Network**

| | |
|---|---|
| **Day** | 42 of 100 |
| **Phase** | 3 · 🐳 Docker & Containerization |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A new macvlan Docker network with a specific subnet and gateway is required.

👉 **Your task:** Network `<NAME>`, driver `macvlan`, subnet and ip-range `<SUBNET>`, gateway `<GATEWAY>`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<GATEWAY>` `<NAME>` `<SUBNET>`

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

## 🔹 Step 3: Create the network

```bash
docker network create -d macvlan \
  --subnet=<SUBNET> \
  --ip-range=<SUBNET> \
  --gateway=<GATEWAY> \
  <NAME>
```

**Purpose**: Creates a custom Docker network using the `macvlan` driver, which gives each container its own MAC address directly on the physical network — as if it were a separate physical machine rather than sharing the host's address.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
docker network ls | grep <NAME>
docker network inspect <NAME>           # driver macvlan, subnet, gateway correct
```

> [!NOTE]
> **Expected Result:**
> - Driver macvlan, subnet, gateway correct.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Pool overlaps**
**Symptoms**: `Pool overlaps`.
**Solution**: The subnet is in use. `docker network ls`, then:
```bash
docker network inspect
```

### **Issue 2: Network already exists**
**Symptoms**: Network already exists.
**Solution**: then create it again:
```bash
docker network rm <NAME>
```

### **Issue 3: Wrong driver**
**Symptoms**: Wrong driver.
**Solution**: Make sure `-d macvlan` is set.

---

## 📋 Quick Command Reference

**On steve@stapp02:**
```bash
ssh steve@stapp02
sudo su -
docker network create -d macvlan \
  --subnet=<SUBNET> \
  --ip-range=<SUBNET> \
  --gateway=<GATEWAY> \
  <NAME>
```

---

## 💡 Additional Tips

- if Docker asks for a parent interface, add `-o parent=eth0`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 41](../DAY41/task-41-write-a-docker-file.md) | [🏠 Home](../../README.md) | [Day 43 ➡️](../DAY43/task-43-docker-ports-mapping.md)
