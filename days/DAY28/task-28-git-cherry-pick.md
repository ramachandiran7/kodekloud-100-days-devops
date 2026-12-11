**🌟 Task 28 - Git Cherry Pick**

| | |
|---|---|
| **Day** | 28 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

Only one commit from the feature branch is wanted on master.

👉 **Your task:** Apply only the commit "<COMMIT_MESSAGE>" from `feature` onto `master`.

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
git log feature --oneline               # find the hash of "<COMMIT_MESSAGE>"
```

**Purpose**: Lists commit history. `--oneline` compresses each commit to one line (hash + message) — the quickest way to find a commit hash you need for another command.

> [!NOTE]
> **Expected Result:**
> - Find the hash of "<COMMIT_MESSAGE>".

---

## 🔹 Step 4: Work with branches

```bash
git checkout master
```

**Purpose**: Switches your working directory onto the `master` branch.

---

## 🔹 Step 5: Apply the Git operation

```bash
git cherry-pick <HASH>
```

**Purpose**: Copies just the one commit `<HASH>` onto your current branch, without bringing along any of the commits around it.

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
git log --oneline -3                    # cherry-picked commit is on master
git status
```

> [!NOTE]
> **Expected Result:**
> - Cherry-picked commit is on master.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Cannot find the commit hash**
**Symptoms**: Cannot find the commit hash.
**Solution**: and look for the message:
```bash
git log feature --oneline
```

### **Issue 2: Cherry-pick conflict**
**Symptoms**: Cherry-pick conflict.
**Solution**: Edit the file, `git add`, then:
```bash
git cherry-pick --continue
```

### **Issue 3: Change is not on the remote**
**Symptoms**: Change is not on the remote.
**Solution**: Run:
```bash
git push origin master
```

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/<REPO>
git log feature --oneline               # find the hash of "<COMMIT_MESSAGE>"
git checkout master
git cherry-pick <HASH>
git push origin master
```

---

## 💡 Additional Tips

- if there is a conflict: edit the file, `git add <file>`, `git cherry-pick --continue`.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 27](../DAY27/task-27-git-revert-some-changes.md) | [🏠 Home](../../README.md) | [Day 29 ➡️](../DAY29/task-29-manage-git-pull-requests.md)
