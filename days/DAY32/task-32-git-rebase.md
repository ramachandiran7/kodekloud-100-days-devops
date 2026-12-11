**🌟 Task 32 - Git Rebase**

| | |
|---|---|
| **Day** | 32 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

A feature branch must be brought up to date with master using a rebase, so the history stays linear.

👉 **Your task:** Rebase `feature` onto `master` (no merge commits) and push `feature`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<REPO>`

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

## 🔹 Step 3: Work with branches

```bash
git checkout master
git pull origin master                  # make sure master is current
git checkout feature
```

**Purpose**: Switches your working directory onto the `master` branch.

> [!NOTE]
> **Expected Result:**
> - Make sure master is current.

---

## 🔹 Step 4: Apply the Git operation

```bash
git rebase master
```

**Purpose**: Replays every commit on your current branch on top of `master`'s latest commit, one at a time — the result is a straight line of history instead of a merge commit.

---

## 🔹 Step 5: Push to the remote

```bash
git push origin feature --force         # history was rewritten
```

**Purpose**: Force-pushes: overwrites the remote branch's history with your local one, no questions asked. Needed after a rebase or hard reset rewrites history — but it's dangerous on a shared branch, since it can erase commits someone else pushed.

> [!NOTE]
> **Expected Result:**
> - History was rewritten.

---

## 🔹 Step 6: Edit the conflicted file(s), then

```bash
git add <file>
git rebase --continue
```

**Purpose**: Stages the changes (marks them to be included in the *next* commit) — a commit only ever includes what's been staged.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline --graph --all         # straight line, no merge commits
```

> [!NOTE]
> **Expected Result:**
> - Straight line, no merge commits.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Conflicts during rebase**
**Symptoms**: Conflicts during rebase.
**Solution**: Fix the files, `git add`, then:
```bash
git rebase --continue
```

### **Issue 2: Push rejected**
**Symptoms**: Push rejected.
**Solution**: Rebase rewrites history. Use:
```bash
git push origin feature --force
```

### **Issue 3: Merge commits still present**
**Symptoms**: Merge commits still present.
**Solution**: You merged instead of rebasing. Redo with:

---:
```bash
git rebase master
```

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/<REPO>
git checkout master
git pull origin master                  # make sure master is current
git checkout feature
git rebase master
git push origin feature --force         # history was rewritten
git add <file>
git rebase --continue
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 31](../DAY31/task-31-git-stash.md) | [🏠 Home](../../README.md) | [Day 33 ➡️](../DAY33/task-33-resolve-git-merge-conflicts.md)
