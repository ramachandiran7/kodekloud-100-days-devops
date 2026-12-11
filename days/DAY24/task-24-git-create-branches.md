**🌟 Task 24 - Git Create Branches**

| | |
|---|---|
| **Day** | 24 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

A new branch must be created from master for upcoming work, without changing any code.

👉 **Your task:** In `/usr/src/kodekloudrepos/<REPO>` create branch `<NEW_BRANCH>` from `master`. No code changes.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<NEW_BRANCH>` `<REPO>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh natasha@ststor01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Check the repository

```bash
cd /usr/src/kodekloudrepos/<REPO>
git status
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 3: Work with branches

```bash
git checkout master
git branch <NEW_BRANCH>                # creates it WITHOUT switching
```

**Purpose**: Switches your working directory onto the `master` branch.

> [!NOTE]
> **Expected Result:**
> - Creates it WITHOUT switching.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git branch -a
git log --oneline -1 master
git log --oneline -1 <NEW_BRANCH>      # same commit hash as master
```

> [!NOTE]
> **Expected Result:**
> - Same commit hash as master.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: branch already exists**
**Symptoms**: `branch already exists`.
**Solution**: It exists already. to confirm:
```bash
git branch -a
```

### **Issue 2: The new branch does not match master**
**Symptoms**: The new branch does not match master.
**Solution**: It was created from another branch. Run `git checkout master` first, then:
```bash
git branch <NEW_BRANCH>
```

### **Issue 3: dubious ownership**
**Symptoms**: `dubious ownership`.
**Solution**: Use the `safe.directory` command from the top of this phase.

---

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/<REPO>
git status
git checkout master
git branch <NEW_BRANCH>                # creates it WITHOUT switching
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 23](../DAY23/task-23-fork-a-git-repository.md) | [🏠 Home](../../README.md) | [Day 25 ➡️](../DAY25/task-25-git-merge-branches.md)
