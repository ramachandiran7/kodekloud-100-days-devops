**🌟 Task 98 - Launch EC2 in Private VPC Subnet Using Terraform**

| | |
|---|---|
| **Day** | 98 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

**📌 Task Description**

The DevOps team at **xFusionCorp Industries** (Stratos Datacenter) has flagged another task for today's practice round.

An EC2 instance must be launched in a private subnet with Terraform, using variables and outputs.

👉 **Your task:** VPC `xfusion-priv-vpc` (10.0.0.0/16), subnet `xfusion-priv-subnet` (10.0.1.0/24, no public IP), EC2 `xfusion-priv-ec2` (`t2.micro`), security group allowing only the VPC CIDR. Use `variables.tf`, `terraform.tfvars`, `outputs.tf`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<AMI_ID>`

---

## 🔹 Step 1: Create `variables.tf`

```bash
cat > variables.tf << 'EOF'
variable "region"        { default = "us-east-1" }
variable "vpc_name"      {}
variable "vpc_cidr"      {}
variable "subnet_name"   {}
variable "subnet_cidr"   {}
variable "instance_name" {}
variable "ami_id"        {}
variable "instance_type" { default = "t2.micro" }
EOF
```

**Purpose**: creates `variables.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create `terraform.tfvars`

```bash
cat > terraform.tfvars << 'EOF'
vpc_name      = "xfusion-priv-vpc"
vpc_cidr      = "10.0.0.0/16"
subnet_name   = "xfusion-priv-subnet"
subnet_cidr   = "10.0.1.0/24"
instance_name = "xfusion-priv-ec2"
ami_id        = "<AMI_ID>"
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

resource "aws_vpc" "priv_vpc" {
  cidr_block = var.vpc_cidr
  tags       = { Name = var.vpc_name }
}

resource "aws_subnet" "priv_subnet" {
  vpc_id                  = aws_vpc.priv_vpc.id
  cidr_block              = var.subnet_cidr
  map_public_ip_on_launch = false
  tags                    = { Name = var.subnet_name }
}

resource "aws_security_group" "priv_sg" {
  name        = "xfusion-priv-sg"
  description = "Allow traffic only from inside the VPC"
  vpc_id      = aws_vpc.priv_vpc.id

  ingress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.vpc_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "priv_ec2" {
  ami                         = var.ami_id
  instance_type               = var.instance_type
  subnet_id                   = aws_subnet.priv_subnet.id
  vpc_security_group_ids      = [aws_security_group.priv_sg.id]
  associate_public_ip_address = false
  tags                        = { Name = var.instance_name }
}
EOF
```

**Purpose**: creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 4: Create `outputs.tf`

```bash
cat > outputs.tf << 'EOF'
output "vpc_id"      { value = aws_vpc.priv_vpc.id }
output "subnet_id"   { value = aws_subnet.priv_subnet.id }
output "instance_id" { value = aws_instance.priv_ec2.id }
output "private_ip"  { value = aws_instance.priv_ec2.private_ip }
EOF
```

**Purpose**: creates `outputs.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 5: Run Terraform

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
terraform output
terraform show
```

> [!NOTE]
> **Expected Result:**
> - The outputs show the VPC, subnet and instance IDs, and the instance has no public IP.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: No value for required variable**
**Symptoms**: `No value for required variable`.
**Solution**: Add it to:
```bash
terraform.tfvars
```

### **Issue 2: The instance has a public IP**
**Symptoms**: The instance has a public IP.
**Solution**: Set `map_public_ip_on_launch = false` and `associate_public_ip_address = false`.

### **Issue 3: An output is missing**
**Symptoms**: An output is missing.
**Solution**: Check the names in `outputs.tf` against the task.

---

## 📋 Quick Command Reference

**On bob@jump-host:**
```bash
cat > variables.tf << 'EOF'
variable "region"        { default = "us-east-1" }
variable "vpc_name"      {}
variable "vpc_cidr"      {}
variable "subnet_name"   {}
variable "subnet_cidr"   {}
variable "instance_name" {}
variable "ami_id"        {}
variable "instance_type" { default = "t2.micro" }
EOF
cat > terraform.tfvars << 'EOF'
vpc_name      = "xfusion-priv-vpc"
vpc_cidr      = "10.0.0.0/16"
subnet_name   = "xfusion-priv-subnet"
subnet_cidr   = "10.0.1.0/24"
instance_name = "xfusion-priv-ec2"
ami_id        = "<AMI_ID>"
EOF
cat > main.tf << 'EOF'
provider "aws" {
  region = var.region
}

resource "aws_vpc" "priv_vpc" {
  cidr_block = var.vpc_cidr
  tags       = { Name = var.vpc_name }
}

resource "aws_subnet" "priv_subnet" {
  vpc_id                  = aws_vpc.priv_vpc.id
  cidr_block              = var.subnet_cidr
  map_public_ip_on_launch = false
  tags                    = { Name = var.subnet_name }
}

resource "aws_security_group" "priv_sg" {
  name        = "xfusion-priv-sg"
  description = "Allow traffic only from inside the VPC"
  vpc_id      = aws_vpc.priv_vpc.id

  ingress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.vpc_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "priv_ec2" {
  ami                         = var.ami_id
  instance_type               = var.instance_type
  subnet_id                   = aws_subnet.priv_subnet.id
  vpc_security_group_ids      = [aws_security_group.priv_sg.id]
  associate_public_ip_address = false
  tags                        = { Name = var.instance_name }
}
EOF
cat > outputs.tf << 'EOF'
output "vpc_id"      { value = aws_vpc.priv_vpc.id }
output "subnet_id"   { value = aws_subnet.priv_subnet.id }
output "instance_id" { value = aws_instance.priv_ec2.id }
output "private_ip"  { value = aws_instance.priv_ec2.private_ip }
EOF
cd /home/bob/terraform           # use the folder named in your task
terraform init
terraform validate
terraform plan
terraform apply -auto-approve
```

---

## 💡 Additional Tips

- output names must match what your task asks for, if it names any.
- Keep the commands you actually ran (with your own real values, never a password) in your own notes alongside this file — that's what makes this your own documented project.

---

[⬅️ Day 97](../DAY97/task-97-create-iam-policy-using-terraform.md) | [🏠 Home](../../README.md) | [Day 99 ➡️](../DAY99/task-99-attach-iam-policy-for-dynamodb-access-using-terraform.md)
