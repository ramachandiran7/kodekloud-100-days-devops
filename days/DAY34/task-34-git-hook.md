**🌟 Task 34 - Git Hook**

| | |
|---|---|
| **Day** | 34 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

Every push to master must automatically create a dated release tag, using a Git hook.

**Requirements:**
a. Merge `feature` into `master` in `/usr/src/kodekloudrepos/<REPO>`.
b. Create a `post-update` hook in `/opt/<REPO>.git` that tags `release-YYYY-MM-DD`.
c. Test.
d. Push. Use natasha.
e. Don't change permissions.

👉 **Your task:** Merge `feature` into `master` in `/usr/src/kodekloudrepos/<REPO>` — and the rest of the checklist above.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<REPO>`

---

## 🔹 Step 1: Log in to the server

```bash
ssh natasha@ststor01
```

**Purpose**: Opens an SSH session as the given user on that server — this is how almost every lab task is actually carried out, since you rarely touch a GUI.

---

## 🔹 Step 2: Merge

```bash
cd /usr/src/kodekloudrepos/<REPO>
git checkout master
git merge feature
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 3: Create the hook in the BARE repo

```bash
vi /opt/<REPO>.git/hooks/post-update
```

**Purpose**: Opens the file in a terminal text editor so you can change it by hand. (This guide uses `cat … << EOF` instead wherever it can, so the whole file can be pasted in one go.)

---

## 🔹 Step 4: Run the commands

```bash
#!/bin/bash
# Create a release tag whenever master is pushed
for ref in "$@"; do
  if [ "$ref" = "refs/heads/master" ]; then
    TAG="release-$(date +%F)"
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🔹 Step 5: Check the repository

```bash
    git tag -f "$TAG" refs/heads/master
  fi
done
exit 0
```

**Purpose**: Creates (or moves, with `-f`) a tag called `"$TAG"` pointing at the current commit — a permanent, human-readable label for that exact point in history.

---

## 🔹 Step 6: Set the file permissions

```bash
chmod +x /opt/<REPO>.git/hooks/post-update
```

**Purpose**: Sets permissions on `/opt/<REPO>.git/hooks/post-update` so that everyone gets execute permission added, on top of whatever they already had.

---

## 🔹 Step 7: Push (this triggers the hook)

```bash
cd /usr/src/kodekloudrepos/<REPO>
git push origin master
```

**Purpose**: Part of this step — see the step title above for what it's doing.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
git --git-dir=/opt/<REPO>.git tag      # release-<today's date>
git fetch --tags && git tag
```

> [!NOTE]
> **Expected Result:**
> - Release-<today's date>.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: The tag is not created**
**Symptoms**: The tag is not created.
**Solution**: The hook must be named exactly `post-update` and be executable ():
```bash
chmod +x
```

### **Issue 2: Nothing happened on merge**
**Symptoms**: Nothing happened on merge.
**Solution**: The hook only fires on to the bare repo:
```bash
git push
```

### **Issue 3: Wrong tag name**
**Symptoms**: Wrong tag name.
**Solution**: Use the exact format from the task: `release-YYYY-MM-DD`.

---

## 📋 Quick Command Reference

**On natasha@ststor01:**
```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/<REPO>
git checkout master
git merge feature
vi /opt/<REPO>.git/hooks/post-update
#!/bin/bash
# Create a release tag whenever master is pushed
for ref in "$@"; do
  if [ "$ref" = "refs/heads/master" ]; then
    TAG="release-$(date +%F)"
    git tag -f "$TAG" refs/heads/master
  fi
done
exit 0
chmod +x /opt/<REPO>.git/hooks/post-update
cd /usr/src/kodekloudrepos/<REPO>
git push origin master
```

---

## 💡 Additional Tips

- the hook only fires on a push to the bare repo, not on a local merge. If the tag name has a required format, follow the task exactly.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 33](../DAY33/task-33-resolve-git-merge-conflicts.md) | [🏠 Home](../../README.md) | [Day 35 ➡️](../DAY35/task-35-install-docker-packages-and-start-docker-service.md)
