**🌟 KodeKloud Engineer 100 Days of DevOps Challenge**

<div align="center">

![DevOps Banner](https://img.shields.io/badge/DevOps-100%20Days%20Challenge-blue?style=for-the-badge&logo=devbox)
![Progress](https://img.shields.io/badge/Progress-15%20%2F%20100%20Days-green?style=for-the-badge)
![KodeKloud](https://img.shields.io/badge/Platform-KodeKloud-orange?style=for-the-badge&logo=kubernetes)

*Learning DevOps tools and practices through hands-on labs*

</div>

---

## 📌 About This Repository

This repository is my record of the **KodeKloud Engineer 100 Days of DevOps** challenge. Every task has its own file with the **task, a copy-and-paste solution, how to verify it, and the common issues with their fixes**, so a problem and its solution are quick to find.

**🎯 Mission**: Turn theory into practical skills through hands-on tasks across Linux, Git, Docker, Kubernetes, Jenkins, Ansible and Terraform.

**⏱️ Scope**: 100 tasks in 7 phases. The progress table below shows exactly which days I have completed in the lab.

> **Note:** lab values (server names, users, ports, file names) change between KodeKloud accounts. Check each value against your own task. Passwords are never stored in this repo.

---

## 🛠️ Technologies & Tools Covered

<div align="center">

### **System Administration & Web Servers**
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=flat-square&logo=apache&logoColor=white)
![Tomcat](https://img.shields.io/badge/Tomcat-F8DC75?style=flat-square&logo=apachetomcat&logoColor=black)

### **Databases**
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

### **Containerization & Orchestration**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

### **Configuration Management & Infrastructure as Code**
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-623CE4?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

### **CI/CD & Version Control**
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-609926?style=flat-square&logo=gitea&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

</div>

---

## 📅 Journey Structure

### **Daily File Format**
Every day file uses the same layout:

- **📌 Task**: what the lab asks for
- **🔁 Values to change**: the `<PLACEHOLDERS>` to replace with your task's values
- **✅ Solution**: commands, YAML or UI steps to copy and paste
- **🧪 Verification**: how to prove it worked
- **🛠️ Common Issues & Fixes**: errors you may hit and what fixes each one
- **📸 Screenshot**: your verification screenshot, saved in the day's `screenshots/` folder

### **Weekly Themes**
| Week | Focus Area | Days | Key Technologies |
|------|------------|------|------------------|
| 1-3 | **Linux & System Administration** | 1-20 | Users, SSH, cron, SELinux, iptables, Nginx, Apache, databases |
| 4-5 | **Version Control & Git** | 21-34 | Repositories, branching, merging, rebasing, hooks, pull requests |
| 6-7 | **Docker & Containerization** | 35-47 | Images, containers, networks, Dockerfiles, Compose |
| 8-10 | **Kubernetes Orchestration** | 48-67 | Pods, Deployments, volumes, Services, Secrets, full apps |
| 11-12 | **Jenkins & CI/CD** | 68-81 | Jobs, agents, security, pipelines |
| 13-14 | **Ansible Automation** | 82-93 | Inventory, playbooks, modules, roles, templates |
| 15 | **Terraform & AWS** | 94-100 | VPC, EC2, IAM, DynamoDB, CloudWatch |

### **Complete 100-Day Breakdown**

#### **🐧 Linux & System Administration (Days 1-20)**
| Day | Topic | Focus Area | Status |
|:---:|-------|------------|:------:|
| 1 | [Linux User Setup with Non-Interactive Shell](./days/DAY01/task-1-linux-user-setup-with-non-interactive-shell.md) | User management | ✅ Done |
| 2 | [Temporary User Setup with Expiry](./days/DAY02/task-2-temporary-user-setup-with-expiry.md) | Account expiry | ✅ Done |
| 3 | [Secure Root SSH Access](./days/DAY03/task-3-secure-root-ssh-access.md) | SSH hardening | ✅ Done |
| 4 | [Script Execution Permissions](./days/DAY04/task-4-script-execution-permissions.md) | File permissions | ✅ Done |
| 5 | [SELinux Installation and Configuration](./days/DAY05/task-5-selinux-installation-and-configuration.md) | SELinux | ✅ Done |
| 6 | [Create a Cron Job](./days/DAY06/task-6-create-a-cron-job.md) | Job scheduling | ✅ Done |
| 7 | [Linux SSH Authentication](./days/DAY07/task-7-linux-ssh-authentication.md) | Key-based SSH | ✅ Done |
| 8 | [Install Ansible](./days/DAY08/task-8-install-ansible.md) | Ansible install | ✅ Done |
| 9 | [MariaDB Troubleshooting](./days/DAY09/task-9-mariadb-troubleshooting.md) | Database recovery | ✅ Done |
| 10 | [Linux Bash Scripts](./days/DAY10/task-10-linux-bash-scripts.md) | Backup scripting | ✅ Done |
| 11 | [Install and Configure Tomcat Server](./days/DAY11/task-11-install-and-configure-tomcat-server.md) | App server deploy | ✅ Done |
| 12 | [Linux Network Services](./days/DAY12/task-12-linux-network-services.md) | Service troubleshooting | ✅ Done |
| 13 | [IPtables Installation And Configuration](./days/DAY13/task-13-iptables-installation-and-configuration.md) | Host firewall | ✅ Done |
| 14 | [Linux Process Troubleshooting](./days/DAY14/task-14-linux-process-troubleshooting.md) | Process and port triage | ✅ Done |
| 15 | [**Terraform & AWS Cloud**](./days/DAY15/task-15-terraform-aws-cloud.md) | TLS for web servers | ✅ Done |
| 16 | [Install and Configure Nginx as an LBR](./days/DAY16/task-16-install-and-configure-nginx-as-an-lbr.md) | Load balancing | ⬜ Pending |
| 17 | [Install and Configure PostgreSQL](./days/DAY17/task-17-install-and-configure-postgresql.md) | PostgreSQL admin | ⬜ Pending |
| 18 | [Configure LAMP server](./days/DAY18/task-18-configure-lamp-server.md) | LAMP stack | ⬜ Pending |
| 19 | [Install and Configure Web Application](./days/DAY19/task-19-install-and-configure-web-application.md) | Multi-site Apache | ⬜ Pending |
| 20 | [Configure Nginx + PHP-FPM Using Unix Socket](./days/DAY20/task-20-configure-nginx-php-fpm-using-unix-socket.md) | Nginx and PHP-FPM | ⬜ Pending |

#### **🔀 Version Control & Git (Days 21-34)**
| Day | Topic | Focus Area | Status |
|:---:|-------|------------|:------:|
| 21 | [Set Up Git Repository on Storage Server](./days/DAY21/task-21-set-up-git-repository-on-storage-server.md) | Bare repositories | ⬜ Pending |
| 22 | [Clone Git Repository on Storage Server](./days/DAY22/task-22-clone-git-repository-on-storage-server.md) | Cloning repos | ⬜ Pending |
| 23 | [Fork a Git Repository](./days/DAY23/task-23-fork-a-git-repository.md) | Forking in Gitea | ⬜ Pending |
| 24 | [Git Create Branches](./days/DAY24/task-24-git-create-branches.md) | Branching | ⬜ Pending |
| 25 | [Git Merge Branches](./days/DAY25/task-25-git-merge-branches.md) | Merging and pushing | ⬜ Pending |
| 26 | [Git Manage Remotes](./days/DAY26/task-26-git-manage-remotes.md) | Git remotes | ⬜ Pending |
| 27 | [Git Revert Some Changes](./days/DAY27/task-27-git-revert-some-changes.md) | Reverting commits | ⬜ Pending |
| 28 | [Git Cherry Pick](./days/DAY28/task-28-git-cherry-pick.md) | Cherry-picking | ⬜ Pending |
| 29 | [Manage Git Pull Requests](./days/DAY29/task-29-manage-git-pull-requests.md) | Pull requests | ⬜ Pending |
| 30 | [Git Hard Reset](./days/DAY30/task-30-git-hard-reset.md) | Hard reset | ⬜ Pending |
| 31 | [Git Stash](./days/DAY31/task-31-git-stash.md) | Stashing | ⬜ Pending |
| 32 | [Git Rebase](./days/DAY32/task-32-git-rebase.md) | Rebasing | ⬜ Pending |
| 33 | [Resolve Git Merge Conflicts](./days/DAY33/task-33-resolve-git-merge-conflicts.md) | Conflict resolution | ⬜ Pending |
| 34 | [Git Hook](./days/DAY34/task-34-git-hook.md) | Git hooks | ⬜ Pending |

#### **🐳 Docker & Containerization (Days 35-47)**
| Day | Topic | Focus Area | Status |
|:---:|-------|------------|:------:|
| 35 | [Install Docker Packages and Start Docker Service](./days/DAY35/task-35-install-docker-packages-and-start-docker-service.md) | Docker install | ⬜ Pending |
| 36 | [Deploy Nginx Container on Application Server](./days/DAY36/task-36-deploy-nginx-container-on-application-server.md) | Running containers | ⬜ Pending |
| 37 | [Copy File to Docker Container](./days/DAY37/task-37-copy-file-to-docker-container.md) | Copying files | ⬜ Pending |
| 38 | [Pull Docker Image](./days/DAY38/task-38-pull-docker-image.md) | Image tagging | ⬜ Pending |
| 39 | [Create a Docker Image From Container](./days/DAY39/task-39-create-a-docker-image-from-container.md) | Image from a container | ⬜ Pending |
| 40 | [Docker EXEC Operations](./days/DAY40/task-40-docker-exec-operations.md) | Exec into containers | ⬜ Pending |
| 41 | [Write a Docker File](./days/DAY41/task-41-write-a-docker-file.md) | Writing Dockerfiles | ⬜ Pending |
| 42 | [Create a Docker Network](./days/DAY42/task-42-create-a-docker-network.md) | Macvlan networking | ⬜ Pending |
| 43 | [Docker Ports Mapping](./days/DAY43/task-43-docker-ports-mapping.md) | Port mapping | ⬜ Pending |
| 44 | [Write a Docker Compose File](./days/DAY44/task-44-write-a-docker-compose-file.md) | Docker Compose | ⬜ Pending |
| 45 | [Resolve Dockerfile Issues](./days/DAY45/task-45-resolve-dockerfile-issues.md) | Dockerfile debugging | ⬜ Pending |
| 46 | [Deploy an App on Docker Containers](./days/DAY46/task-46-deploy-an-app-on-docker-containers.md) | Multi-service Compose | ⬜ Pending |
| 47 | [Docker Python App](./days/DAY47/task-47-docker-python-app.md) | Containerizing Python | ⬜ Pending |

#### **☸️ Kubernetes Orchestration (Days 48-67)**
| Day | Topic | Focus Area | Status |
|:---:|-------|------------|:------:|
| 48 | [Deploy Pods in Kubernetes Cluster](./days/DAY48/task-48-deploy-pods-in-kubernetes-cluster.md) | Pods | ⬜ Pending |
| 49 | [Deploy Applications with Kubernetes Deployments](./days/DAY49/task-49-deploy-applications-with-kubernetes-deployments.md) | Deployments | ⬜ Pending |
| 50 | [Set Resource Limits in Kubernetes Pods](./days/DAY50/task-50-set-resource-limits-in-kubernetes-pods.md) | Resource limits | ⬜ Pending |
| 51 | [Execute Rolling Updates in Kubernetes](./days/DAY51/task-51-execute-rolling-updates-in-kubernetes.md) | Rolling updates | ⬜ Pending |
| 52 | [Revert Deployment to Previous Version in Kubernetes](./days/DAY52/task-52-revert-deployment-to-previous-version-in-kubernetes.md) | Rollbacks | ⬜ Pending |
| 53 | [Resolve VolumeMounts Issue in Kubernetes](./days/DAY53/task-53-resolve-volumemounts-issue-in-kubernetes.md) | Volume mount debugging | ⬜ Pending |
| 54 | [Kubernetes Shared Volumes](./days/DAY54/task-54-kubernetes-shared-volumes.md) | Shared volumes | ⬜ Pending |
| 55 | [Kubernetes Sidecar Containers](./days/DAY55/task-55-kubernetes-sidecar-containers.md) | Sidecar pattern | ⬜ Pending |
| 56 | [Deploy Nginx Web Server on Kubernetes Cluster](./days/DAY56/task-56-deploy-nginx-web-server-on-kubernetes-cluster.md) | NodePort services | ⬜ Pending |
| 57 | [Print Environment Variables](./days/DAY57/task-57-print-environment-variables.md) | Environment variables | ⬜ Pending |
| 58 | [Deploy Grafana on Kubernetes Cluster](./days/DAY58/task-58-deploy-grafana-on-kubernetes-cluster.md) | Monitoring app | ⬜ Pending |
| 59 | [Troubleshoot Deployment issues in Kubernetes](./days/DAY59/task-59-troubleshoot-deployment-issues-in-kubernetes.md) | Deployment debugging | ⬜ Pending |
| 60 | [Persistent Volumes in Kubernetes](./days/DAY60/task-60-persistent-volumes-in-kubernetes.md) | Persistent storage | ⬜ Pending |
| 61 | [Init Containers in Kubernetes](./days/DAY61/task-61-init-containers-in-kubernetes.md) | Init containers | ⬜ Pending |
| 62 | [Manage Secrets in Kubernetes](./days/DAY62/task-62-manage-secrets-in-kubernetes.md) | Secrets | ⬜ Pending |
| 63 | [Deploy Iron Gallery App on Kubernetes](./days/DAY63/task-63-deploy-iron-gallery-app-on-kubernetes.md) | Multi-tier app | ⬜ Pending |
| 64 | [Fix Python App Deployed on Kubernetes Cluster](./days/DAY64/task-64-fix-python-app-deployed-on-kubernetes-cluster.md) | Fixing a Flask app | ⬜ Pending |
| 65 | [Deploy Redis Deployment on Kubernetes](./days/DAY65/task-65-deploy-redis-deployment-on-kubernetes.md) | Redis and ConfigMaps | ⬜ Pending |
| 66 | [Deploy MySQL on Kubernetes](./days/DAY66/task-66-deploy-mysql-on-kubernetes.md) | MySQL with PV and Secrets | ⬜ Pending |
| 67 | [Deploy Guest Book App on Kubernetes](./days/DAY67/task-67-deploy-guest-book-app-on-kubernetes.md) | Full-stack app | ⬜ Pending |

#### **🔧 Jenkins & CI/CD (Days 68-81)**
| Day | Topic | Focus Area | Status |
|:---:|-------|------------|:------:|
| 68 | [Set Up Jenkins Server](./days/DAY68/task-68-set-up-jenkins-server.md) | Jenkins install | ⬜ Pending |
| 69 | [Install Jenkins Plugins](./days/DAY69/task-69-install-jenkins-plugins.md) | Plugin management | ⬜ Pending |
| 70 | [Configure Jenkins User Access](./days/DAY70/task-70-configure-jenkins-user-access.md) | Access control | ⬜ Pending |
| 71 | [Configure Jenkins Job for Package Installation](./days/DAY71/task-71-configure-jenkins-job-for-package-installation.md) | Remote job over SSH | ⬜ Pending |
| 72 | [Jenkins Parameterized Builds](./days/DAY72/task-72-jenkins-parameterized-builds.md) | Parameterized builds | ⬜ Pending |
| 73 | [Jenkins Scheduled Jobs](./days/DAY73/task-73-jenkins-scheduled-jobs.md) | Scheduled jobs | ⬜ Pending |
| 74 | [Jenkins Database Backup Job](./days/DAY74/task-74-jenkins-database-backup-job.md) | Backup automation | ⬜ Pending |
| 75 | [Jenkins Slave Nodes](./days/DAY75/task-75-jenkins-slave-nodes.md) | Agent nodes | ⬜ Pending |
| 76 | [Jenkins Project Security](./days/DAY76/task-76-jenkins-project-security.md) | Project security | ⬜ Pending |
| 77 | [Jenkins Deploy Pipeline](./days/DAY77/task-77-jenkins-deploy-pipeline.md) | Deploy pipeline | ⬜ Pending |
| 78 | [Jenkins Conditional Pipeline](./days/DAY78/task-78-jenkins-conditional-pipeline.md) | Conditional pipeline | ⬜ Pending |
| 79 | [Jenkins Deployment Job](./days/DAY79/task-79-jenkins-deployment-job.md) | Auto-deploy job | ⬜ Pending |
| 80 | [Jenkins Chained Builds](./days/DAY80/task-80-jenkins-chained-builds.md) | Chained builds | ⬜ Pending |
| 81 | [Jenkins Multistage Pipeline](./days/DAY81/task-81-jenkins-multistage-pipeline.md) | Multistage pipeline | ⬜ Pending |

#### **📦 Ansible Automation (Days 82-93)**
| Day | Topic | Focus Area | Status |
|:---:|-------|------------|:------:|
| 82 | [Create Ansible Inventory for App Server Testing](./days/DAY82/task-82-create-ansible-inventory-for-app-server-testing.md) | Inventory files | ⬜ Pending |
| 83 | [Troubleshoot and Create Ansible Playbook](./days/DAY83/task-83-troubleshoot-and-create-ansible-playbook.md) | Playbook basics | ⬜ Pending |
| 84 | [Copy Data to App Servers using Ansible](./days/DAY84/task-84-copy-data-to-app-servers-using-ansible.md) | Copy module | ⬜ Pending |
| 85 | [Create Files on App Servers using Ansible](./days/DAY85/task-85-create-files-on-app-servers-using-ansible.md) | File module | ⬜ Pending |
| 86 | [Ansible Ping Module Usage](./days/DAY86/task-86-ansible-ping-module-usage.md) | SSH keys for Ansible | ⬜ Pending |
| 87 | [Ansible Install Package](./days/DAY87/task-87-ansible-install-package.md) | Package module | ⬜ Pending |
| 88 | [Ansible Blockinfile Module](./days/DAY88/task-88-ansible-blockinfile-module.md) | blockinfile module | ⬜ Pending |
| 89 | [Ansible Manage Services](./days/DAY89/task-89-ansible-manage-services.md) | Service module | ⬜ Pending |
| 90 | [Managing ACLs Using Ansible](./days/DAY90/task-90-managing-acls-using-ansible.md) | ACLs | ⬜ Pending |
| 91 | [Ansible Lineinfile Module](./days/DAY91/task-91-ansible-lineinfile-module.md) | lineinfile module | ⬜ Pending |
| 92 | [Managing Jinja2 Templates Using Ansible](./days/DAY92/task-92-managing-jinja2-templates-using-ansible.md) | Jinja2 templates | ⬜ Pending |
| 93 | [Using Ansible Conditionals](./days/DAY93/task-93-using-ansible-conditionals.md) | Conditionals | ⬜ Pending |

#### **☁️ Terraform & AWS (Days 94-100)**
| Day | Topic | Focus Area | Status |
|:---:|-------|------------|:------:|
| 94 | [Create VPC Using Terraform](./days/DAY94/task-94-create-vpc-using-terraform.md) | VPC | ⬜ Pending |
| 95 | [Create Security Group Using Terraform](./days/DAY95/task-95-create-security-group-using-terraform.md) | Security groups | ⬜ Pending |
| 96 | [Create EC2 Instance Using Terraform](./days/DAY96/task-96-create-ec2-instance-using-terraform.md) | EC2 and key pairs | ⬜ Pending |
| 97 | [Create IAM Policy Using Terraform](./days/DAY97/task-97-create-iam-policy-using-terraform.md) | IAM policy | ⬜ Pending |
| 98 | [Launch EC2 in Private VPC Subnet Using Terraform](./days/DAY98/task-98-launch-ec2-in-private-vpc-subnet-using-terraform.md) | EC2 in a private subnet | ⬜ Pending |
| 99 | [Attach IAM Policy for DynamoDB Access Using Terraform](./days/DAY99/task-99-attach-iam-policy-for-dynamodb-access-using-terraform.md) | DynamoDB and IAM | ⬜ Pending |
| 100 | [Create and Configure Alarm Using CloudWatch Using Terraform](./days/DAY100/task-100-create-and-configure-alarm-using-cloudwatch.md) | CloudWatch alarm | ⬜ Pending |

**Status legend:** ✅ Done means I completed and verified that day in the lab. ⬜ Pending means not done yet.

---

## 📂 Repository Structure

```
📦 kodekloud-100-days-devops/
├── 📁 days/
│   ├── 📁 DAY01/
│   │   ├── 📄 task-1-linux-user-setup-with-non-interactive-shell.md
│   │   └── 📁 screenshots/
│   ├── 📁 DAY02/
│   │   ├── 📄 task-2-temporary-user-setup-with-expiry.md
│   │   └── 📁 screenshots/
│   ├── 📁 DAY03/ ... DAY99/
│   └── 📁 DAY100/
│       ├── 📄 task-100-create-and-configure-alarm-using-cloudwatch.md
│       └── 📁 screenshots/
├── 📄 README.md
├── 📄 CONTRIBUTING.md
├── 📄 CODE_OF_CONDUCT.md
├── 📄 SECURITY.md
└── 📄 LICENSE
```

---

## 🎯 Learning Objectives

### **Core Competencies**
- ✅ **System Administration**: users, permissions, SSH hardening, SELinux, cron, firewalls
- ✅ **Web & Database Servers**: Apache, Nginx, Tomcat, MariaDB, PostgreSQL
- ✅ **Version Control**: Git workflows, branching, rebasing, hooks, pull requests
- ✅ **Containerization**: Docker images, networks, Compose
- ✅ **Orchestration**: Kubernetes workloads, storage, Secrets, Services
- ✅ **CI/CD Pipelines**: Jenkins jobs, agents, scripted pipelines
- ✅ **Configuration Management**: Ansible playbooks, roles and templates
- ✅ **Infrastructure as Code**: Terraform on AWS (VPC, EC2, IAM, DynamoDB, CloudWatch)

### **Professional Skills**
- 🔧 **Troubleshooting**: read logs, find the root cause, fix it
- 🔐 **Security Basics**: least privilege, key-based access, firewalls
- 📝 **Documentation**: clear, repeatable runbooks

---

## 🚦 Getting Started

### **Prerequisites**
- Basic Linux command line knowledge
- A KodeKloud Engineer account to run the labs
- Git installed on your machine

### **Setup Instructions**
1. **Clone the repository**:
```bash
git clone https://github.com/ramachandiran7/kodekloud-100-days-devops.git
cd kodekloud-100-days-devops
```

2. **Open a day and follow it**:
```bash
cd days/DAY01
cat task-1-*.md
```

3. **Track your progress**:
- Change the day's status from ⬜ Pending to ✅ Done in the table above
- Add your screenshot as `days/DAYxx/screenshots/dayxx.png`
- Update the numbers in [Progress Tracking](#-progress-tracking)

---

## 📈 Progress Tracking

### **Current Status**
- ✅ **Completed**: 15 of 100 days
- ⏳ **Remaining**: 85 days
- 🎯 **Completion Percentage**: 15%

### **Milestones**
- [ ] **Phase 1**: Linux & System Administration (Days 1-20)
- [ ] **Phase 2**: Git & Version Control (Days 21-34)
- [ ] **Phase 3**: Docker & Containerization (Days 35-47)
- [ ] **Phase 4**: Kubernetes Orchestration (Days 48-67)
- [ ] **Phase 5**: Jenkins CI/CD (Days 68-81)
- [ ] **Phase 6**: Ansible Automation (Days 82-93)
- [ ] **Phase 7**: Terraform & AWS (Days 94-100)

---

## 🤝 Community & Collaboration

### **Connect With Me**
- 👤 **GitHub**: [@ramachandiran7](https://github.com/ramachandiran7/)
- 💼 **LinkedIn**: [ramachandiran7](https://www.linkedin.com/in/ramachandiran7/)

### **Join the Challenge**
- ⭐ **Star this repository** to follow along
- 🍴 **Fork it** to start your own 100-day record
- 💬 **Share your progress** with `#100DaysOfDevOps`
- 🔄 **Pull requests welcome**: see [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## 📚 Additional Resources

- 📖 **[KodeKloud](https://kodekloud.com/)** - Learning platform
- 🎯 **[KodeKloud Engineer](https://engineer.kodekloud.com/)** - Where the 100 Days tasks live
- 📝 **[DevOps Roadmap](https://roadmap.sh/devops)** - Learning path
- 🐳 **[Docker Docs](https://docs.docker.com/)** · ☸️ **[Kubernetes Docs](https://kubernetes.io/docs/)** · 📦 **[Ansible Docs](https://docs.ansible.com/)**
- ☁️ **[Terraform Docs](https://developer.hashicorp.com/terraform/docs)** · 🔧 **[Jenkins Docs](https://www.jenkins.io/doc/)** · 🔀 **[Git Docs](https://git-scm.com/doc)**

---

## 🙏 Credits

- Tasks and labs: [KodeKloud Engineer](https://engineer.kodekloud.com/)
- Repository layout inspired by [MiqdadProjects/kodekloud-eng-100-days-devops](https://github.com/MiqdadProjects/kodekloud-eng-100-days-devops) (MIT). The write-ups in this repository are my own.

## 📄 License

MIT. See [LICENSE](./LICENSE).

---

## 💫 Inspiration

*"Small, verified steps every day beat big plans that never start."*

Each task here is one more working skill: a fixed service, a clean deployment, a repeatable runbook.

---

<div align="center">

### 🌟 **Ready to start your own 100 days?**

[![Start Challenge](https://img.shields.io/badge/Start-Day%201-success?style=for-the-badge&logo=rocket)](./days/DAY01/)
[![Follow Progress](https://img.shields.io/badge/Follow-Progress-blue?style=for-the-badge&logo=github)](#-progress-tracking)

</div>
