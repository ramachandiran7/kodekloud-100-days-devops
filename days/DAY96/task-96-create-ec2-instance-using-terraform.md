**🌟 Task 96 - Create EC2 Instance Using Terraform**

| | |
|---|---|
| **Day** | 96 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

**📌 Task Description**

An EC2 instance with its own RSA key pair must be created with Terraform.

👉 **Your task:** Instance `devops-ec2`, AMI `<AMI_ID>`, `t2.micro`, RSA key pair `devops-kp` (private key saved locally), default security group, all in one `main.tf`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<AMI_ID>`

---

## 🔹 Step 1: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

# RSA key pair
resource "tls_private_key" "devops_key" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "aws_key_pair" "devops_kp" {
  key_name   = "devops-kp"
  public_key = tls_private_key.devops_key.public_key_openssh
}

# Save the private key on disk
resource "local_file" "private_key" {
  content         = tls_private_key.devops_key.private_key_pem
  filename        = "/home/bob/terraform/devops-kp.pem"
  file_permission = "0400"
}

# Default VPC and its default security group
data "aws_vpc" "default" {
  default = true
}

data "aws_security_group" "default" {
  name   = "default"
  vpc_id = data.aws_vpc.default.id
}

resource "aws_instance" "devops_ec2" {
  ami                    = "<AMI_ID>"            # e.g. ami-0c101f26f147fa7fd
  instance_type          = "t2.micro"
  key_name               = aws_key_pair.devops_kp.key_name
  vpc_security_group_ids = [data.aws_security_group.default.id]

  tags = {
    Name = "devops-ec2"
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
cd /home/bob/terraform           # use the folder named in your task
terraform init
terraform validate
terraform plan
terraform apply -auto-approve
```

> [!NOTE]
> **Expected Result:**
> - `ls -l /home/bob/terraform/devops-kp.pem` and `terraform show | grep -A10 devops_ec2`.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: provider tls not found**
**Symptoms**: `provider tls not found`.
**Solution**: Run again:
```bash
terraform init
```

### **Issue 2: The .pem file has wrong permissions**
**Symptoms**: The `.pem` file has wrong permissions.
**Solution**: Set `file_permission = "0400"`.

### **Issue 3: InvalidKeyPair.Duplicate**
**Symptoms**: `InvalidKeyPair.Duplicate`.
**Solution**: The key name exists. Run or change the name:

---:
```bash
terraform destroy
```

## 📋 Quick Command Reference

**On bob@jump-host:**
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

# RSA key pair
resource "tls_private_key" "devops_key" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "aws_key_pair" "devops_kp" {
  key_name   = "devops-kp"
  public_key = tls_private_key.devops_key.public_key_openssh
}

# Save the private key on disk
resource "local_file" "private_key" {
  content         = tls_private_key.devops_key.private_key_pem
  filename        = "/home/bob/terraform/devops-kp.pem"
  file_permission = "0400"
}

# Default VPC and its default security group
data "aws_vpc" "default" {
  default = true
}

data "aws_security_group" "default" {
  name   = "default"
  vpc_id = data.aws_vpc.default.id
}

resource "aws_instance" "devops_ec2" {
  ami                    = "<AMI_ID>"            # e.g. ami-0c101f26f147fa7fd
  instance_type          = "t2.micro"
  key_name               = aws_key_pair.devops_kp.key_name
  vpc_security_group_ids = [data.aws_security_group.default.id]

  tags = {
    Name = "devops-ec2"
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

[⬅️ Day 95](../DAY95/task-95-create-security-group-using-terraform.md) | [🏠 Home](../../README.md) | [Day 97 ➡️](../DAY97/task-97-create-iam-policy-using-terraform.md)
