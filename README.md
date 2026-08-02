# 🚀 AWS Project 1: Create and Access an EC2 Instance on AWS

## 📌 Project Overview

This project demonstrates how to launch an Amazon EC2 instance and securely access it using SSH from a local machine.

---

## 🎯 Objective

- Launch an EC2 Instance
- Configure a Key Pair
- Configure a Security Group
- Connect using SSH
- Verify successful connection

---

## 🛠 AWS Services Used

- Amazon EC2
- EC2 Key Pair
- Security Group
- SSH
- Amazon Linux 2023

---

# Step 1: Launch EC2 Instance

Launched an Amazon Linux 2023 EC2 instance.

| Setting | Value |
|---------|-------|
| Instance Name | ec2_launch |
| AMI | Amazon Linux 2023 |
| Instance Type | t2.micro |
| Region | us-east-1 |

### Screenshot

![Launch](Screenshots/01-launch-instance.png)

---

# Step 2: Create Key Pair

Created an RSA Key Pair in .pem format.

### Screenshot

![Key Pair](Screenshots/02-key-pair.png)

---

# Step 3: Configure Security Group

Configured SSH access.

Inbound Rule

- SSH
- Port 22
- Source : My IP

### Screenshot

![Security Group](Screenshots/03-security-group.png)

---

# Step 4: Launch Instance

Successfully launched the EC2 instance.

### Screenshot

![Running Instance](Screenshots/04-instance-running.png)

---

# Step 5: Connect using SSH

Connected successfully from Windows Terminal.

Commands used

```bash
ssh -i "ec2_project_key.pem" ec2-user@<Public-DNS>
```

Verified connection using

```bash
whoami
hostname
pwd
ls
ls -la
```

### Screenshot

![SSH](Screenshots/05-ssh-connected.png)

---

# Project Outcome

Successfully launched and accessed an EC2 instance using SSH.

---

# Key Learning

- Launch EC2
- Create Key Pair
- Configure Security Group
- SSH Authentication
- Linux Basic Commands