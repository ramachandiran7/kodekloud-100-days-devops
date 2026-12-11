**🌟 Task 30 - Git Hard Reset**

| | |
|---|---|
| **Day** | 30 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

The repository history must be rolled back to an earlier commit and the remote updated to match.

👉 **Your task:** Reset `/usr/src/kodekloudrepos/<REPO>` so only the initial commit and `<COMMIT_MESSAGE>` remain.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<COMMIT_MESSAGE>` `<HASH>` `<REPO>`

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
git log --oneline                       # find the hash of "<COMMIT_MESSAGE>"
```

**Purpose**: Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command.

> [!NOTE]
> **Expected Result:**
> - Find the hash of "<COMMIT_MESSAGE>".

---

## 🔹 Step 4: Apply the Git operation

```bash
git reset --hard <HASH>
```

**Purpose**: Moves the current branch pointer back to `<HASH>` and throws away every commit (and every uncommitted change) after it. There's no undo for the discarded changes, so this is one of Git's genuinely destructive commands.

---

## 🔹 Step 5: Check the repository (recheck)

```bash
git log --oneline                       # only the 2 wanted commits remain
```

**Purpose**: Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command.

> [!NOTE]
> **Expected Result:**
> - Only the 2 wanted commits remain.

---

## 🔹 Step 6: Push to the remote

```bash
git push origin master --force
```

**Purpose**: Force-pushes: overwrites the remote branch's history with your local one, no questions asked. Needed after a rebase or hard reset rewrites history — but it's dangerous on a shared branch, since it can erase commits someone else pushed.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline
git status
git ls-remote origin                    # remote master == your <HASH>
```

> [!NOTE]
> **Expected Result:**
> - Remote master == your <HASH>.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Push rejected (non-fast-forward)**
**Symptoms**: Push rejected (non-fast-forward).
**Solution**: History was rewritten. Use:
```bash
git push origin master --force
```

### **Issue 2: Wrong commits remain**
**Symptoms**: Wrong commits remain.
**Solution**: `git reflog` finds the old HEAD. Run again:
```bash
git reset --hard <HASH>
```

### **Issue 3: dubious ownership**
**Symptoms**: `dubious ownership`.
**Solution**: Use `safe.directory`.

---

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/<REPO>
git log --oneline                       # find the hash of "<COMMIT_MESSAGE>"
git reset --hard <HASH>
git log --oneline                       # only the 2 wanted commits remain
git push origin master --force
```

---

## 💡 Additional Tips

- `--hard` deletes later commits and working changes. Force-push rewrites remote history.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 29](../DAY29/task-29-manage-git-pull-requests.md) | [🏠 Home](../../README.md) | [Day 31 ➡️](../DAY31/task-31-git-stash.md)
