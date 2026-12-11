**🌟 Task 29 - Manage Git Pull Requests**

| | |
|---|---|
| **Day** | 29 of 100 |
| **Phase** | 2 · 🔀 Version Control & Git |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A story change on a feature branch must go through a pull request in Gitea, with a review and a merge.

👉 **Your task:** A PR is needed for `<BRANCH>` into `master`. Assign `<REVIEWER>` as reviewer, review and merge via the UI.

💡 **Note:** Open the **Gitea UI** button on the lab's top bar. You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<BRANCH>` `<REVIEWER>`

---

## 🔹 Step 1: Gitea UI > log in as the author (e.g. `max`)

---

## 🔹 Step 2: Open the repo > Pull Requests > New Pull Request

---

## 🔹 Step 3: Base = `master`, Compare = `<BRANCH>`

---

## 🔹 Step 4: Title exactly as the task states, e.g. `Added story-<NAME>`

---

## 🔹 Step 5: On the PR page: Reviewers (right side) > select `<REVIEWER>` (e.g. `tom`)

---

## 🔹 Step 6: Sign out

---

## 🔹 Step 7: Open the PR > Files Changed > Review > Approve > Submit

---

## 🔹 Step 8: Click Merge Pull Request > confirm

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

_(see the final step above — that command doubles as the check)_

> [!NOTE]
> **Expected Result:**
> - 📸 Screenshot: the merged PR page.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: Cannot pick a reviewer**
**Symptoms**: Cannot pick a reviewer.
**Solution**: The reviewer needs access to the repo in Gitea.

### **Issue 2: The author cannot approve**
**Symptoms**: The author cannot approve.
**Solution**: Log out and approve as the reviewer.

### **Issue 3: Wrong PR title**
**Symptoms**: Wrong PR title.
**Solution**: Edit it with the exact text from the task.

---

## 📋 Quick Command Reference

**On max@ststor01:**
```bash

```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 28](../DAY28/task-28-git-cherry-pick.md) | [🏠 Home](../../README.md) | [Day 30 ➡️](../DAY30/task-30-git-hard-reset.md)
