# 🚀 AWS Windows EC2 Instance Provisioning using Terraform

This project automates the creation of a Windows EC2 Instance on AWS using Terraform. It provisions the following resources:

* AWS Key Pair
* Security Group with required inbound/outbound rules
* Windows EC2 Instance
* Public IP Association
* Custom Storage Configuration

---

## 📋 Prerequisites

Before using this project, ensure you have:

* AWS Account
* AWS CLI Installed
* Terraform Installed
* Configured AWS Credentials

Verify installations:

```bash
aws --version
terraform --version
```

Configure AWS credentials:

```bash
aws configure
```

Provide:

```text
AWS Access Key ID
AWS Secret Access Key
Default Region Name
Default Output Format
```

---

## 📂 Project Structure

```text
Terraform-Complete-IAC/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── key-pair-for-window-instance.pub
└── README.md
```

---

## 🔑 Key Pair Configuration

Terraform creates an AWS Key Pair using an existing public key file:

```hcl
resource "aws_key_pair" "my_key" {
  key_name   = "key-pair-for-window-instance-v2"
  public_key = file("key-pair-for-window-instance.pub")
}
```

Generate SSH keys if not already available:

### Windows (Git Bash)

```bash
ssh-keygen -t rsa -b 4096 -f key-pair-for-window-instance
```

This creates:

```text
key-pair-for-window-instance
key-pair-for-window-instance.pub
```

---

## 🔥 Security Group Rules

The security group allows:

| Port | Protocol | Purpose                |
| ---- | -------- | ---------------------- |
| 22   | TCP      | SSH                    |
| 80   | TCP      | HTTP                   |
| 443  | TCP      | HTTPS                  |
| 5000 | TCP      | Flask Application      |
| 8080 | TCP      | Custom Web Application |
| 3389 | TCP      | Windows RDP Access     |

Outbound traffic is fully allowed.

---

## 🖥️ EC2 Instance Configuration

The project creates:

* Windows EC2 Instance
* Public IP Address
* Custom Root Volume
* Security Group Attachment
* Key Pair Attachment

Example:

```hcl
resource "aws_instance" "my_ec2_instance" {
  instance_type = var.ec2_instance_type
  ami           = var.ec2_ami_id
}
```

---

## ⚙️ Variables

Example `terraform.tfvars`:

```hcl
env                             = "dev"
ec2_instance_type               = "t3.medium"
ec2_default_root_storage_size   = 30

ec2_ami_id = "ami-xxxxxxxxxxxxxxxxx"
```

---

## 🚀 Deployment Steps

### 1. Initialize Terraform

```bash
terraform init
```

---

### 2. Validate Configuration

```bash
terraform validate
```

---

### 3. Preview Changes

```bash
terraform plan
```

---

### 4. Deploy Infrastructure

```bash
terraform apply
```

Type:

```text
yes
```

when prompted.

---

## 📊 Verify Resources

List created resources:

```bash
terraform state list
```

View outputs:

```bash
terraform output
```

Check AWS Console:

1. EC2 Dashboard
2. Instances
3. Verify the Windows Instance is running

---

## 🔐 Connect to Windows Instance

### Step 1: Get Administrator Password

AWS Console → EC2 → Instance → Actions

```text
Security
└── Get Windows Password
```

Upload your private key:

```text
key-pair-for-window-instance
```

Decrypt the password.

---

### Step 2: Open Remote Desktop

Press:

```text
Windows + R
```

Run:

```text
mstsc
```

Enter:

```text
Public IP Address
```

Login using:

```text
Username: Administrator
Password: <Decrypted Password>
```

---

## 🌐 Hosting Applications

Once connected through RDP:

### IIS Hosting

Install IIS:

```powershell
Install-WindowsFeature -name Web-Server -IncludeManagementTools
```

Website files can be placed inside:

```text
C:\inetpub\wwwroot
```

---

### Flask Application Hosting

Open PowerShell:

```powershell
pip install -r requirements.txt
python app.py
```

Access:

```text
http://<Public-IP>:5000
```

---

## 🧹 Destroy Infrastructure

To remove all resources:

```bash
terraform destroy
```

Type:

```text
yes
```

when prompted.

---

## 📌 Notes

* Ensure Security Group allows required ports.
* Use a valid Windows AMI ID.
* RDP requires Port 3389 to be open.
* IIS content is hosted from `C:\inetpub\wwwroot`.
* For production environments, restrict security group CIDR ranges instead of using `0.0.0.0/0`.

---

## 👨‍💻 Author

**Kumar Devansh**

Terraform | AWS | DevOps Engineer

Automated provisioning of Windows EC2 infrastructure using Infrastructure as Code (IaC).
