**🌟 Task 94 - Create VPC Using Terraform**

| | |
|---|---|
| **Day** | 94 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

A VPC must be created in AWS with Terraform.

👉 **Your task:** VPC `xfusion-vpc` in `us-east-1`, any valid CIDR, file `main.tf`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "xfusion_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "xfusion-vpc"
  }
}
EOF
```

**Purpose**: creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Run Terraform

```bash
terraform init && terraform validate && terraform plan && terraform apply -auto-approve
```

**Purpose**: Downloads the provider plugins the configuration needs (here, the AWS provider) and sets up the working directory's local state. Always the first command you run in a new or changed configuration.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
terraform init && terraform validate && terraform plan && terraform apply -auto-approve
```

> [!NOTE]
> **Expected Result:**
> - `terraform show | grep -A3 xfusion` (or `aws ec2 describe-vpcs` if the CLI is configured).

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: terraform init fails**
**Symptoms**: `terraform init` fails.
**Solution**: Check internet access and the provider block.

### **Issue 2: InvalidVpc.Range**
**Symptoms**: `InvalidVpc.Range`.
**Solution**: Use a valid CIDR such as `10.0.0.0/16`.

### **Issue 3: The Name tag is missing**
**Symptoms**: The Name tag is missing.
**Solution**: Add `tags = { Name = "xfusion-vpc" }`.

---

## 📋 Quick Command Reference

**On bob@jump-host:**
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "xfusion_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "xfusion-vpc"
  }
}
EOF
terraform init && terraform validate && terraform plan && terraform apply -auto-approve
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 93](../DAY93/task-93-using-ansible-conditionals.md) | [🏠 Home](../../README.md) | [Day 95 ➡️](../DAY95/task-95-create-security-group-using-terraform.md)
