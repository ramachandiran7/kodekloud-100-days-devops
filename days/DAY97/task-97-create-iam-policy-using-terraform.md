**🌟 Task 97 - Create IAM Policy Using Terraform**

| | |
|---|---|
| **Day** | 97 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

**📌 Task Description**

Continuing the **100 Days of DevOps** challenge, here is the scenario the team at **xFusionCorp Industries** needs solved next.

A read-only IAM policy for EC2 must be created with Terraform.

👉 **Your task:** Policy `iampolicy_jim`: read-only view of EC2 instances, AMIs and snapshots.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_iam_policy" "iampolicy_jim" {
  name        = "iampolicy_jim"
  description = "Read-only access to EC2 instances, AMIs and snapshots"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ec2:Describe*",
          "ec2:GetConsole*"
        ]
        Resource = "*"
      }
    ]
  })
}
EOF
```

**Purpose**: creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Run Terraform

```bash
cd /home/bob/terraform           # use the folder named in your task
terraform init
terraform validate
terraform plan
terraform apply -auto-approve
```

**Purpose**: Use the folder named in your task (as the inline note says).

> [!NOTE]
> **Expected Result:**
> - Use the folder named in your task.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
terraform show
```

> [!NOTE]
> **Expected Result:**
> - The policy `iampolicy_jim` is listed with the EC2 read actions.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: MalformedPolicyDocument**
**Symptoms**: `MalformedPolicyDocument`.
**Solution**: The JSON structure is wrong. Use `jsonencode` as in the solution.

### **Issue 2: The policy name differs**
**Symptoms**: The policy name differs.
**Solution**: Use the exact name `iampolicy_jim`.

### **Issue 3: Wrong actions**
**Symptoms**: Wrong actions.
**Solution**: Use the actions listed in the task.

---

## 📋 Quick Command Reference

**On bob@jump-host:**
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_iam_policy" "iampolicy_jim" {
  name        = "iampolicy_jim"
  description = "Read-only access to EC2 instances, AMIs and snapshots"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ec2:Describe*",
          "ec2:GetConsole*"
        ]
        Resource = "*"
      }
    ]
  })
}
EOF
cd /home/bob/terraform           # use the folder named in your task
terraform init
terraform validate
terraform plan
terraform apply -auto-approve
```

---

## 💡 Additional Tips

- `ec2:Describe*` covers `DescribeInstances`, `DescribeImages` and `DescribeSnapshots`. If the task lists exact actions, write those instead.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 96](../DAY96/task-96-create-ec2-instance-using-terraform.md) | [🏠 Home](../../README.md) | [Day 98 ➡️](../DAY98/task-98-launch-ec2-in-private-vpc-subnet-using-terraform.md)
