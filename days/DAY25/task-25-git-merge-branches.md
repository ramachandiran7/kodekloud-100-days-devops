**🌟 Task 25 - Git Merge Branches**

| | |
|---|---|
| **Day** | 25 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

New work lives on a feature branch. Create it, add a file, merge it into master and push both.

👉 **Your task:** In `/usr/src/kodekloudrepos/<REPO>` create branch `<BRANCH>` from master, add `/tmp/index.html`, commit, merge into master, push both branches to origin.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<BRANCH>` `<REPO>`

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
git checkout -b <BRANCH>               # create + switch
```

**Purpose**: Switches your working directory onto the `master` branch.

> [!NOTE]
> **Expected Result:**
> - Create + switch.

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

## 🔹 Step 6: Work with branches (recheck)

```bash
git checkout master
```

**Purpose**: Switches your working directory onto the `master` branch.

---

## 🔹 Step 7: Apply the Git operation

```bash
git merge <BRANCH>
```

**Purpose**: Combines the changes from `<BRANCH>` into whichever branch you're currently on, creating a merge commit if the histories have diverged.

---

## 🔹 Step 8: Push to the remote

```bash
git push origin <BRANCH>
git push origin master
```

**Purpose**: Uploads your local commits on this branch to the `origin` remote's `<BRANCH>` branch.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git log --oneline --graph --all
git status                              # "up to date with origin/master"
```

> [!NOTE]
> **Expected Result:**
> - "up to date with origin/master".

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Please tell me who you are**
**Symptoms**: `Please tell me who you are`.
**Solution**: Set `git config --global user.name` and:
```bash
git config --global user.email
```

### **Issue 2: Push rejected**
**Symptoms**: Push rejected.
**Solution**: first, then push again:
```bash
git pull origin <branch>
```

### **Issue 3: Master is not updated on the remote**
**Symptoms**: Master is not updated on the remote.
**Solution**: Push both: the branch and master.

---

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/<REPO>
git checkout master
git checkout -b <BRANCH>               # create + switch
cp /tmp/index.html .
git add index.html
git commit -m "Add index.html"
git checkout master
git merge <BRANCH>
git push origin <BRANCH>
git push origin master
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 24](../DAY24/task-24-git-create-branches.md) | [🏠 Home](../../README.md) | [Day 26 ➡️](../DAY26/task-26-git-manage-remotes.md)
