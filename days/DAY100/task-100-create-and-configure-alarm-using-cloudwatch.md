**🌟 Task 100 - Create and Configure Alarm Using CloudWatch Using Terraform**

| | |
|---|---|
| **Day** | 100 of 100 |
| **Phase** | 7 · ☁️ Terraform & AWS |

**📌 Task Description**

An EC2 instance and a CloudWatch CPU alarm that notifies an existing SNS topic must be created with Terraform.

👉 **Your task:** EC2 `nautilus-ec2` (Ubuntu, `t2.micro`, AMI `<AMI_ID>`), alarm `nautilus-alarm`: CPUUtilization, Average, `>= 90` for 1 period of 5 minutes, notify the **existing** SNS topic `nautilus-sns-topic` (reference it, do not create it). Outputs `KKE_instance_name` and `KKE_alarm_name`.

💡 **Note:** You can find the live infrastructure details — including the real server hostnames and each account's login password — by clicking the **Details of all Users and Servers** button on the top-right of the KodeKloud lab page. This repo never stores those passwords; copy the one you need from that page each time.

🔁 **Values to change:** replace each of these with the value from **your** task: `<AMI_ID>`

---

## 🔹 Step 1: Create `main.tf`

```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

# Existing SNS topic: look it up
data "aws_sns_topic" "existing" {
  name = "nautilus-sns-topic"
}

resource "aws_instance" "nautilus_ec2" {
  ami           = "<AMI_ID>"            # e.g. ami-0c02fb55956c7d316
  instance_type = "t2.micro"

  tags = {
    Name = "nautilus-ec2"
  }
}

resource "aws_cloudwatch_metric_alarm" "nautilus_alarm" {
  alarm_name          = "nautilus-alarm"
  alarm_description   = "CPU >= 90% for 5 minutes"
  namespace           = "AWS/EC2"
  metric_name         = "CPUUtilization"
  statistic           = "Average"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  threshold           = 90
  period              = 300
  evaluation_periods  = 1

  dimensions = {
    InstanceId = aws_instance.nautilus_ec2.id
  }

  alarm_actions = [data.aws_sns_topic.existing.arn]
}
EOF
```

**Purpose**: creates `main.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 2: Create `outputs.tf`

```bash
cat > outputs.tf << 'EOF'
output "KKE_instance_name" {
  value = aws_instance.nautilus_ec2.tags["Name"]
}

output "KKE_alarm_name" {
  value = aws_cloudwatch_metric_alarm.nautilus_alarm.alarm_name
}
EOF
```

**Purpose**: creates `outputs.tf` using everything typed between the two `EOF` markers, in one paste — the normal copy-paste way to create a multi-line file without opening an editor by hand.

---

## 🔹 Step 3: Run Terraform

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
```

> [!NOTE]
> **Expected Result:**
> - Both `KKE_instance_name` and `KKE_alarm_name` are printed.

---

## 📸 Screenshot Verification

📂 [**View screenshots for this task**](./screenshots/)

---

## 🔧 Troubleshooting Common Issues

### **Issue 1: couldn't find resource for SNS**
**Symptoms**: `couldn't find resource` for SNS.
**Solution**: The name must match exactly: `nautilus-sns-topic`.

### **Issue 2: The alarm does not fire**
**Symptoms**: The alarm does not fire.
**Solution**: Check `period`, `threshold`, `statistic` and `evaluation_periods`.

### **Issue 3: Output name is wrong**
**Symptoms**: Output name is wrong.
**Solution**: Use `KKE_instance_name` and `KKE_alarm_name` exactly.

---

## 📋 Quick Command Reference

**On bob@jump-host:**
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

# Existing SNS topic: look it up
data "aws_sns_topic" "existing" {
  name = "nautilus-sns-topic"
}

resource "aws_instance" "nautilus_ec2" {
  ami           = "<AMI_ID>"            # e.g. ami-0c02fb55956c7d316
  instance_type = "t2.micro"

  tags = {
    Name = "nautilus-ec2"
  }
}

resource "aws_cloudwatch_metric_alarm" "nautilus_alarm" {
  alarm_name          = "nautilus-alarm"
  alarm_description   = "CPU >= 90% for 5 minutes"
  namespace           = "AWS/EC2"
  metric_name         = "CPUUtilization"
  statistic           = "Average"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  threshold           = 90
  period              = 300
  evaluation_periods  = 1

  dimensions = {
    InstanceId = aws_instance.nautilus_ec2.id
  }

  alarm_actions = [data.aws_sns_topic.existing.arn]
}
EOF
cat > outputs.tf << 'EOF'
output "KKE_instance_name" {
  value = aws_instance.nautilus_ec2.tags["Name"]
}

output "KKE_alarm_name" {
  value = aws_cloudwatch_metric_alarm.nautilus_alarm.alarm_name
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

[⬅️ Day 99](../DAY99/task-99-attach-iam-policy-for-dynamodb-access-using-terraform.md) | [🏠 Home](../../README.md)
