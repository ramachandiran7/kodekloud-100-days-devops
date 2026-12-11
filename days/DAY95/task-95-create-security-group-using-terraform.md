**🌟 Task 95 - Create Security Group Using Terraform**

| | |
|---|---|
| **Day** | 95 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

**📌 Task Description**

Back at **xFusionCorp Industries'** Stratos Datacenter, the next item on the infrastructure team's list is this one.

A security group allowing web and SSH traffic must be created with Terraform.

👉 **Your task:** `xfusion-sg`, description `Security group for Nautilus App Servers`, inbound HTTP 80 and SSH 22 from `0.0.0.0/0`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

---

## 🔹 Step 1: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

data "aws_vpc" "default" {
  default = true
}

resource "aws_security_group" "xfusion_sg" {
  name        = "xfusion-sg"
  description = "Security group for Nautilus App Servers"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "xfusion-sg"
  }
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
> - The security group `xfusion-sg` is listed with ports 80 and 22.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: DuplicateGroup**
**Symptoms**: `DuplicateGroup`.
**Solution**: A group with that name exists. Use the task's exact name or run:
```bash
terraform destroy
```

### **Issue 2: vpc_id required**
**Symptoms**: `vpc_id` required.
**Solution**: Add the default VPC data source.

### **Issue 3: Rules are wrong**
**Symptoms**: Rules are wrong.
**Solution**: Ports 80 and 22, protocol `tcp`.

---

## 📋 Quick Command Reference

**On bob@jump-host:**
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

data "aws_vpc" "default" {
  default = true
}

resource "aws_security_group" "xfusion_sg" {
  name        = "xfusion-sg"
  description = "Security group for Nautilus App Servers"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "xfusion-sg"
  }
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

- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 94](../DAY94/task-94-create-vpc-using-terraform.md) | [🏠 Home](../../README.md) | [Day 96 ➡️](../DAY96/task-96-create-ec2-instance-using-terraform.md)
