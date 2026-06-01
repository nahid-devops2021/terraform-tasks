# AWS EC2 Key Pair Creation Using Terraform

## Problem Statement

The Nautilus DevOps team is migrating part of their infrastructure to AWS and requires a Terraform configuration to create an EC2 Key Pair.

### Requirements

* Create an AWS EC2 Key Pair named **datacenter-kp**
* Key pair type must be **RSA**
* Save the private key to **/home/bob/datacenter-kp.pem**
* Terraform working directory: **/home/bob/terraform**
* Use **main.tf** only

---

## Architecture

### Resource Flow

```text
Terraform
   │
   ├── tls_private_key
   │       │
   │       ├── Generate RSA Private Key
   │       └── Generate RSA Public Key
   │
   ├── local_file
   │       │
   │       └── Save Private Key
   │           (/home/bob/datacenter-kp.pem)
   │
   └── aws_key_pair
           │
           └── Upload Public Key to AWS
```

### Components

| Resource        | Purpose                     |
| --------------- | --------------------------- |
| tls_private_key | Generates RSA key pair      |
| local_file      | Saves private key locally   |
| aws_key_pair    | Creates EC2 Key Pair in AWS |

---

## Terraform Configuration

### File: `/home/bob/terraform/main.tf`

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
      version = "5.91.0"
    }
  }
}

provider "aws" {
  region                      = "us-east-1"
  skip_credentials_validation = true
  skip_requesting_account_id  = true
  s3_use_path_style = true
}

resource "tls_private_key" "datacenter_kp" {
  algorithm = "RSA"
  rsa_bits  = 2048
}

resource "local_file" "private_key" {
  content         = tls_private_key.datacenter_kp.private_key_pem
  filename        = "/home/bob/datacenter-kp.pem"
  file_permission = "0600"
}

resource "aws_key_pair" "datacenter_kp" {
  key_name   = "datacenter-kp"
  public_key = tls_private_key.datacenter_kp.public_key_openssh
}
```

---

## Deployment Steps

### Step 1: Navigate to Terraform Directory

```bash
cd /home/bob/terraform
```

### Step 2: Create main.tf

```bash
vi main.tf
```

Paste the Terraform code above and save the file.

### Step 3: Initialize Terraform

```bash
terraform init
```

Expected output:

```text
Terraform has been successfully initialized!
```

### Step 4: Validate Configuration

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

### Step 5: Review Execution Plan

```bash
terraform plan
```

### Step 6: Apply Configuration

```bash
terraform apply -auto-approve
```

Expected output:

```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
```

---

## Verification

### Verify AWS Key Pair

```bash
aws ec2 describe-key-pairs --key-names datacenter-kp
```

Expected output should contain:

```json
{
  "KeyName": "datacenter-kp"
}
```

### Verify Private Key File

```bash
ls -l /home/bob/datacenter-kp.pem
```

Expected output:

```text
-rw------- 1 bob bob xxxx datacenter-kp.pem
```

### Verify Key Content

```bash
head -2 /home/bob/datacenter-kp.pem
```

Expected output:

```text
-----BEGIN RSA PRIVATE KEY-----
```

---

## Troubleshooting

### Issue: Provider Download Fails

**Error**

```text
Failed to query available provider packages
```

**Solution**

```bash
terraform init -upgrade
```

---

### Issue: AWS Authentication Error

**Error**

```text
No valid credential sources found
```

**Solution**

Verify AWS credentials:

```bash
aws sts get-caller-identity
```

---

### Issue: Key Pair Already Exists

**Error**

```text
InvalidKeyPair.Duplicate
```

**Solution**

Delete the existing key pair or use Terraform import.

```bash
aws ec2 delete-key-pair --key-name datacenter-kp
```

Then rerun:

```bash
terraform apply -auto-approve
```

---

## Cleanup

Remove all resources created by Terraform.

```bash
cd /home/bob/terraform
terraform destroy -auto-approve
```

---

## Key Concepts

### tls_private_key

Generates a cryptographic RSA key pair within Terraform.

### local_file

Writes the generated private key to the local filesystem.

### aws_key_pair

Imports the generated public key into AWS EC2, making it available for EC2 instance SSH access.

### file_permission

Ensures the private key is protected using Linux permission mode `0600`.

---

## Summary

Successfully created an AWS EC2 RSA Key Pair named **datacenter-kp** using Terraform. The public key was uploaded to AWS, and the private key was securely stored at:

```text
/home/bob/datacenter-kp.pem
```

All resources were managed through a single Terraform configuration file:

```text
/home/bob/terraform/main.tf
```
