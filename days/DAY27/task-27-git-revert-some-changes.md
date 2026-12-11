**🌟 Task 27 - Git Revert Some Changes**

| | |
|---|---|
| **Day** | 27 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

The latest commit introduced an unwanted change and must be undone while keeping the history.

👉 **Your task:** Revert HEAD in `/usr/src/kodekloudrepos/<REPO>`, with the revert commit message `<MESSAGE>` (e.g. `revert games`).

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<MESSAGE>` `<REPO>`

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
git log --oneline                       # note the current HEAD
```

**Purpose**: Part of this step — see the step title above for what it's doing.

> [!NOTE]
> **Expected Result:**
> - Note the current HEAD.

---

## 🔹 Step 3: Apply the Git operation

```bash
git revert --no-commit HEAD             # stage the undo, don't commit yet
```

**Purpose**: Works out what would undo the most recent commit and stages that undo, but — because of `--no-commit` — stops short of actually committing it, so you can write your own commit message first.

> [!NOTE]
> **Expected Result:**
> - Stage the undo, don't commit yet.

---

## 🔹 Step 4: Commit the change

```bash
git commit -m "<MESSAGE>"               # exact text from the task
```

**Purpose**: Records every staged change as a new, permanent snapshot in the project's history, labelled with the message you give it.

> [!NOTE]
> **Expected Result:**
> - Exact text from the task.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline                       # new top commit "<MESSAGE>"
git show --stat HEAD
```

> [!NOTE]
> **Expected Result:**
> - New top commit "<MESSAGE>".

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: An editor opens during revert**
**Symptoms**: An editor opens during revert.
**Solution**: Use `git revert --no-commit HEAD`, then:
```bash
git commit -m "<MESSAGE>"
```

### **Issue 2: Wrong revert message**
**Symptoms**: Wrong revert message.
**Solution**: Before pushing, fix it with:
```bash
git commit --amend -m "<MESSAGE>"
```

### **Issue 3: Revert reports a conflict**
**Symptoms**: Revert reports a conflict.
**Solution**: Resolve the files, `git add`, then:

---:
```bash
git revert --continue
```

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/<REPO>
git log --oneline                       # note the current HEAD
git revert --no-commit HEAD             # stage the undo, don't commit yet
git commit -m "<MESSAGE>"               # exact text from the task
```

---

## 💡 Additional Tips

- `revert` keeps history and adds a new commit, unlike `reset`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 26](../DAY26/task-26-git-manage-remotes.md) | [🏠 Home](../../README.md) | [Day 28 ➡️](../DAY28/task-28-git-cherry-pick.md)
