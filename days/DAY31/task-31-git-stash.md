**🌟 Task 31 - Git Stash**

| | |
|---|---|
| **Day** | 31 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A developer stashed some work in progress. Restore a specific stash, commit it and push.

👉 **Your task:** Restore `stash@{<N>}` in `/usr/src/kodekloudrepos/<REPO>`, commit, push to `origin/master`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<N>` `<REPO>`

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

## 🔹 Step 3: Apply the Git operation

```bash
git stash list                          # see all stashes
git stash apply stash@{<N>}             # e.g. stash@{1}
```

**Purpose**: Lists every shelved set of changes you've stashed away, each with an index like `stash@{0}`.

> [!NOTE]
> **Expected Result:**
> - See all stashes.

---

## 🔹 Step 4: Check the repository

```bash
git status
```

**Purpose**: Shows what's staged, what's changed but unstaged, and what's untracked, right now — the first command to run any time you're not sure what state the repo is in.

---

## 🔹 Step 5: Commit the change

```bash
git add .
git commit -m "Restore stashed changes"
```

**Purpose**: Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged.

---

## 🔹 Step 6: Push to the remote

```bash
git push origin master
```

**Purpose**: Uploads your local commits on this branch to the `origin` remote's `master` branch.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline -2
git status
```

> [!NOTE]
> **Expected Result:**
> - Every command above completes with no error, and the result matches what the task description asked for.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: stash@{N} not found**
**Symptoms**: `stash@{N}` not found.
**Solution**: and use the correct index:
```bash
git stash list
```

### **Issue 2: Conflict on apply**
**Symptoms**: Conflict on apply.
**Solution**: Resolve it, , then commit:
```bash
git add
```

### **Issue 3: Change missing on the remote**
**Symptoms**: Change missing on the remote.
**Solution**: You must commit and also run:

---:
```bash
git push origin master
```

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/<REPO>
git stash list                          # see all stashes
git stash apply stash@{<N>}             # e.g. stash@{1}
git status
git add .
git commit -m "Restore stashed changes"
git push origin master
```

---

## 💡 Additional Tips

- `apply` keeps the stash in the list; `pop` removes it. Use the one the task implies, `apply` is the safe default.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 30](../DAY30/task-30-git-hard-reset.md) | [🏠 Home](../../README.md) | [Day 32 ➡️](../DAY32/task-32-git-rebase.md)
