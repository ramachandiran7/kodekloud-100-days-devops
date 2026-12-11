**🌟 Task 22 - Clone Git Repository on Storage Server**

| | |
|---|---|
| **Day** | 22 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

An existing bare repository must be cloned to a fixed location on the storage server.

👉 **Your task:** As `natasha`, clone `/opt/<REPO>.git` into `/usr/src/kodekloudrepos/<REPO>` without changing permissions.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<REPO>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh natasha@ststor01                   # stay as natasha. Do NOT use root.
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

> [!NOTE]
> **Expected Result:**
> - Stay as natasha. Do NOT use root.

---

## 🔹 Step 2: Clone the repository

```bash
cd /usr/src/kodekloudrepos
git clone /opt/<REPO>.git /usr/src/kodekloudrepos/<REPO>
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
cd /usr/src/kodekloudrepos/<REPO>
git status
git remote -v
ls -la
```

> [!NOTE]
> **Expected Result:**
> - Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: dubious ownership**
**Symptoms**: `dubious ownership`.
**Solution**: Run:
```bash
git config --global --add safe.directory '*'
```

### **Issue 2: Permission denied**
**Symptoms**: `Permission denied`.
**Solution**: Stay as natasha and do not change permissions.

### **Issue 3: destination path already exists**
**Symptoms**: `destination path already exists`.
**Solution**: The folder already has content. Check `ls -la` and clone into the exact path from the task.

---

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01                   # stay as natasha. Do NOT use root.
cd /usr/src/kodekloudrepos
git clone /opt/<REPO>.git /usr/src/kodekloudrepos/<REPO>
```

---

## 💡 Additional Tips

- if you get "dubious ownership", use the `safe.directory` command at the top. Do not `chmod`/`chown` anything.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 21](../DAY21/task-21-set-up-git-repository-on-storage-server.md) | [🏠 Home](../../README.md) | [Day 23 ➡️](../DAY23/task-23-fork-a-git-repository.md)
