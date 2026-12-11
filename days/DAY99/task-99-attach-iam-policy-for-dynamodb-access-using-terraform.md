**🌟 Task 99 - Attach IAM Policy for DynamoDB Access Using Terraform**

| | |
|---|---|
| **Day** | 99 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A DynamoDB table, an IAM role and a read-only policy must be created and attached with Terraform.

👉 **Your task:** Table `nautilus-table`, role `nautilus-role` (EC2 trust), policy `nautilus-readonly-policy` (GetItem, Scan, Query on that table), attach policy to role. Use variables, outputs, tfvars. `terraform plan` afterwards must show no changes.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `variables.tf`

```bash
cat > variables.tf << 'EOF'
variable "region"      { default = "us-east-1" }
variable "table_name"  {}
variable "role_name"   {}
variable "policy_name" {}
EOF
```

**Purpose**: creates `variables.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create `terraform.tfvars`

```bash
cat > terraform.tfvars << 'EOF'
table_name  = "nautilus-table"
role_name   = "nautilus-role"
policy_name = "nautilus-readonly-policy"
EOF
```

**Purpose**: creates `terraform.tfvars` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 3: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = var.region
}

resource "aws_dynamodb_table" "table" {
  name         = var.table_name
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_iam_role" "role" {
  name = var.role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_policy" "readonly" {
  name = var.policy_name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["dynamodb:GetItem", "dynamodb:Scan", "dynamodb:Query"]
      Resource = aws_dynamodb_table.table.arn
    }]
  })
}

resource "aws_iam_role_policy_attachment" "attach" {
  role       = aws_iam_role.role.name
  policy_arn = aws_iam_policy.readonly.arn
}
EOF
```

**Purpose**: creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 4: Create `outputs.tf`

```bash
cat > outputs.tf << 'EOF'
output "table_name"  { value = aws_dynamodb_table.table.name }
output "role_name"   { value = aws_iam_role.role.name }
output "policy_arn"  { value = aws_iam_policy.readonly.arn }
EOF
```

**Purpose**: creates `outputs.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 5: Run Terraform

```bash
terraform init && terraform validate && terraform apply -auto-approve
terraform plan                           # "No changes."
```

**Purpose**: Downloads the provider plugins the configuration needs (here, the AWS provider) and sets up the working directory's local state. Always the first command you run in a new or changed configuration.

---

## 🧪 Verification

Run these commands to verify your work before clicking **Finish** in KodeKloud:

```bash
terraform plan
```

> [!NOTE]
> **Expected Result:**
> - The plan says `No changes. Your infrastructure matches the configuration.`

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: plan shows changes after apply**
**Symptoms**: `plan` shows changes after apply.
**Solution**: A value differs. Compare the plan output and fix the resource.

### **Issue 2: The role cannot be assumed**
**Symptoms**: The role cannot be assumed.
**Solution**: The principal service must be `ec2.amazonaws.com`.

### **Issue 3: ValidationException on the key**
**Symptoms**: `ValidationException` on the key.
**Solution**: Set the hash key attribute type to `S`.

---

## 📋 Quick Command Reference

**On bob@jump-host:**
```bash
cat > variables.tf << 'EOF'
variable "region"      { default = "us-east-1" }
variable "table_name"  {}
variable "role_name"   {}
variable "policy_name" {}
EOF
cat > terraform.tfvars << 'EOF'
table_name  = "nautilus-table"
role_name   = "nautilus-role"
policy_name = "nautilus-readonly-policy"
EOF
cat > main.tf << 'EOF'
provider "aws" {
  region = var.region
}

resource "aws_dynamodb_table" "table" {
  name         = var.table_name
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_iam_role" "role" {
  name = var.role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_policy" "readonly" {
  name = var.policy_name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["dynamodb:GetItem", "dynamodb:Scan", "dynamodb:Query"]
      Resource = aws_dynamodb_table.table.arn
    }]
  })
}

resource "aws_iam_role_policy_attachment" "attach" {
  role       = aws_iam_role.role.name
  policy_arn = aws_iam_policy.readonly.arn
}
EOF
cat > outputs.tf << 'EOF'
output "table_name"  { value = aws_dynamodb_table.table.name }
output "role_name"   { value = aws_iam_role.role.name }
output "policy_arn"  { value = aws_iam_policy.readonly.arn }
EOF
terraform init && terraform validate && terraform apply -auto-approve
terraform plan                           # "No changes."
```

---

## 💡 Additional Tips

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 98](../DAY98/task-98-launch-ec2-in-private-vpc-subnet-using-terraform.md) | [🏠 Home](../../README.md) | [Day 100 ➡️](../DAY100/task-100-create-and-configure-alarm-using-cloudwatch.md)
