**🌟 Task 33 - Resolve Git Merge Conflicts**

| | |
|---|---|
| **Day** | 33 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A push was rejected. Fix a typo in a story file, resolve the resulting conflict and push.

👉 **Your task:** As `max`, fix a typo in `story-index.txt` in `/home/max/story-blog`, resolve the conflict, push, verify in Gitea.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Log in to the server

```bash
ssh max@ststor01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Check the repository

```bash
cd /home/max/story-blog
git status
git log --oneline -5
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 3: Check the current state

```bash
cat story-index.txt                     # find the typo
```

**Purpose**: Find the typo (as the inline note says).

> [!NOTE]
> **Expected Result:**
> - Find the typo.

---

## 🔹 Step 4: Fix the typo

```bash
vi story-index.txt
git add story-index.txt
git commit -m "Fix typo in story-index.txt"
```

**Purpose**: Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

## 🔹 Step 5: Push is rejected (remote has new commits). Rebase onto them

```bash
git push origin master                  # ! [rejected] ...
git pull --rebase origin master
```

**Purpose**: Uploads your local commits on this branch to the `origin` remote's `master` branch.

---

## 🔹 Step 6: Conflict in story-index.txt. Open it, remove the <<<<<<< ======= >>>>>>> markers,

```bash
#    keep the correct lines (both writers' stories + the typo fix)
vi story-index.txt
git add story-index.txt
git rebase --continue
```

**Purpose**: Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

## 🔹 Step 7: Push

```bash
git push origin master
```

**Purpose**: Uploads your local commits on this branch to the `origin` remote's `master` branch.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git push origin master
```

> [!NOTE]
> **Expected Result:**
> - Open Gitea, repo `story-blog`, open `story-index.txt`. The typo is fixed and both authors' lines are present. Screenshot it.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Conflict markers left in the file**
**Symptoms**: Conflict markers left in the file.
**Solution**: Delete every `<<<<<<<`, `=======` and `>>>>>>>` line.

### **Issue 2: Stuck in the middle of a rebase**
**Symptoms**: Stuck in the middle of a rebase.
**Solution**: `git status` shows the next step: `git add`, then:
```bash
git rebase --continue
```

### **Issue 3: Push still rejected**
**Symptoms**: Push still rejected.
**Solution**: Run again, then push:

---:
```bash
git pull --rebase origin master
```

## 📋 Quick Command Reference

**On max@ststor01:**
```bash
ssh max@ststor01
cd /home/max/story-blog
git status
git log --oneline -5
cat story-index.txt                     # find the typo
vi story-index.txt
git add story-index.txt
git commit -m "Fix typo in story-index.txt"
git push origin master                  # ! [rejected] ...
git pull --rebase origin master
#    keep the correct lines (both writers' stories + the typo fix)
vi story-index.txt
git add story-index.txt
git rebase --continue
git push origin master
```

---

## 💡 Additional Tips

- run `git status` any time to see which step you are in.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 32](../DAY32/task-32-git-rebase.md) | [🏠 Home](../../README.md) | [Day 34 ➡️](../DAY34/task-34-git-hook.md)
