**🌟 Task 26 - Git Manage Remotes**

| | |
|---|---|
| **Day** | 26 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A second remote repository is needed. Add it, commit a file and push to it.

👉 **Your task:** In `/usr/src/kodekloudrepos/<REPO>` add remote `<REMOTE_NAME>` pointing at `/opt/<NEW_REPO>.git`, commit `/tmp/index.html` on master, push master to the new remote.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<NEW_REPO>` `<REMOTE_NAME>` `<REPO>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh natasha@ststor01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Go to the working folder

```bash
cd /usr/src/kodekloudrepos/<REPO>
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 3: Check the repository

```bash
git remote add <REMOTE_NAME> /opt/<NEW_REPO>.git
git remote -v
```

**Purpose**: Registers `/opt/<NEW_REPO>.git` as another remote repository, under the short nickname `<REMOTE_NAME>`, so you can push/pull to it without typing the full path every time.

---

## 🔹 Step 4: Copy the file

```bash
cp /tmp/index.html .
```

**Purpose**: Copies a file from source to destination.

---

## 🔹 Step 5: Commit the change

```bash
git add index.html
git commit -m "Add index.html"
```

**Purpose**: Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged.

---

## 🔹 Step 6: Push to the remote

```bash
git push <REMOTE_NAME> master
```

**Purpose**: Uploads your local commits on this branch to the `<REMOTE_NAME>` remote's `master` branch.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git remote -v
git ls-remote <REMOTE_NAME>             # shows refs/heads/master with your commit
```

> [!NOTE]
> **Expected Result:**
> - Shows refs/heads/master with your commit.

---

## 📸 Screenshot Verification

![Day 26 Verification](./screenshots/devops-day26.png)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: remote already exists**
**Symptoms**: `remote already exists`.
**Solution**: Run:
```bash
git remote set-url <REMOTE_NAME> /opt/<NEW_REPO>.git
```

### **Issue 2: Push fails with no such repository**
**Symptoms**: Push fails with no such repository.
**Solution**: Check the path with `ls -d /opt/*.git`.

### **Issue 3: nothing to commit**
**Symptoms**: `nothing to commit`.
**Solution**: The file is already tracked or `cp` failed. Run:

---:
```bash
git status
```

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/<REPO>
git remote add <REMOTE_NAME> /opt/<NEW_REPO>.git
git remote -v
cp /tmp/index.html .
git add index.html
git commit -m "Add index.html"
git push <REMOTE_NAME> master
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 25](../DAY25/task-25-git-merge-branches.md) | [🏠 Home](../../README.md) | [Day 27 ➡️](../DAY27/task-27-git-revert-some-changes.md)
