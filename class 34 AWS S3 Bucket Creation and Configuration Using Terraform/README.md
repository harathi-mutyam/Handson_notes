# AWS S3 Bucket Creation Using Terraform – Hands-on Practical Notes

## 1. Create a Folder

Create a folder named `s3-practice`.

```bash
mkdir s3-practice
cd s3-practice
```

## 2. Create provider.tf

In that folder create a file `provider.tf`.

```hcl
terraform {

  required_providers {

    aws = {

      source  = "hashicorp/aws"

      version = "6.27.0"

    }

  }

}

provider "aws" {

  # Configuration options

  region = "us-east-1"

}
```

## 3. Create main.tf

Create a file `main.tf`.

### S3 bucket (basic)

```hcl
# S3 bucket (basic)

resource "aws_s3_bucket" "example" {

  bucket = "my-tf-test-bucket-7-1-26-1238"

  tags = {

    Name        = "My bucket"

    Environment = "Dev"

  }

}
```

### Ownership controls (this enables ACLs)

```hcl
# this resource code is for Ownership controls (this enables ACLs)

resource "aws_s3_bucket_ownership_controls" "example" {

  bucket = aws_s3_bucket.example.id

  rule {

    object_ownership = "BucketOwnerPreferred" # allows ACLs

  }

}
```

### ACL resource

```hcl
# this resource code is for ACL resource

resource "aws_s3_bucket_acl" "example" {

  bucket = aws_s3_bucket.example.id

  acl    = "private"

}
```

### Versioning

```hcl
# this resource code is for Versioning 

resource "aws_s3_bucket_versioning" "example" {

  bucket = aws_s3_bucket.example.id

  versioning_configuration {

    status = "Enabled"

  }

}
```

### Public access block

```hcl
# this resource code is for Public access block

resource "aws_s3_bucket_public_access_block" "example" {

  bucket = aws_s3_bucket.example.id

  block_public_acls       = true

  block_public_policy     = true

  ignore_public_acls      = true

  restrict_public_buckets = true

}
```

## 4. Terraform Commands

```bash
terraform fmt

terraform validate

terraform init

terraform plan

terraform apply
```

## 5. Destroy the Bucket

```bash
terraform destroy -target=aws_s3_bucket.example   #to destroy the bucket
```


# Notes with Explanation
# AWS S3 Bucket Creation and Configuration Using Terraform – Hands-on Practical Guide

## 1. Practical Overview

### Objective

In this practical session, we will use Terraform to create and configure an Amazon S3 bucket.

We will configure the following S3 features:

1. Create an S3 bucket.
2. Configure S3 bucket ownership controls.
3. Configure bucket ACL.
4. Enable S3 bucket versioning.
5. Configure S3 Block Public Access settings.
6. Apply the Terraform configuration.
7. Destroy the S3 bucket using Terraform.

### Resources Used

| AWS Resource | Purpose |
|---|---|
| `aws_s3_bucket` | Creates an S3 bucket. |
| `aws_s3_bucket_ownership_controls` | Configures object ownership settings. |
| `aws_s3_bucket_acl` | Configures access control permissions. |
| `aws_s3_bucket_versioning` | Enables versioning for objects. |
| `aws_s3_bucket_public_access_block` | Controls public access to the bucket. |

## 2. Create a Project Directory

First, create a directory named `s3-practice` to organize the Terraform configuration files.

```bash
mkdir s3-practice
cd s3-practice
```

Verify the current working directory:

```bash
pwd
```

## 3. Create the AWS Provider Configuration

Create a file named `provider.tf`.

```bash
touch provider.tf
```

Open the file:

```bash
vi provider.tf
```

Add the following Terraform configuration:

```hcl
terraform {

  required_providers {

    aws = {

      source  = "hashicorp/aws"

      version = "6.27.0"

    }

  }

}

provider "aws" {

  # Configuration options

  region = "us-east-1"

}
```

### Explanation

- `terraform`: Defines the Terraform configuration block.
- `required_providers`: Specifies the providers required by the Terraform project.
- `aws`: Identifies the AWS provider.
- `source`: Specifies the provider source from the Terraform Registry.
- `version`: Specifies the AWS provider version.
- `provider "aws"`: Configures the AWS provider.
- `region`: Specifies the AWS region where the S3 bucket will be created.

In this practical, we are using the `us-east-1` AWS region.

## 4. Create the Main Terraform Configuration

Create another file named `main.tf`.

```bash
touch main.tf
```

Open the file:

```bash
vi main.tf
```

We will define all the S3 bucket resources inside this file.

## 5. Create an S3 Bucket

The first step is to create an S3 bucket using the `aws_s3_bucket` resource.

Add the following configuration to `main.tf`.

```hcl
# S3 bucket (basic)

resource "aws_s3_bucket" "example" {

  bucket = "my-tf-test-bucket-7-1-26-1238"

  tags = {

    Name        = "My bucket"

    Environment = "Dev"

  }

}
```

### Explanation

- `resource`: Defines an AWS resource that Terraform will manage.
- `aws_s3_bucket`: Specifies the AWS S3 bucket resource type.
- `example`: Terraform's local resource name.
- `bucket`: Defines the S3 bucket name.
- `tags`: Adds metadata to the S3 bucket.
- `Name`: Identifies the bucket.
- `Environment`: Specifies the environment associated with the bucket.

**Important:** S3 bucket names must be globally unique. If the bucket name is already being used by another AWS account, choose another name.

## 6. Configure S3 Bucket Ownership Controls

Next, configure ownership controls for the S3 bucket.

Ownership controls determine how ownership of uploaded objects is handled.

Add the following configuration to `main.tf`.

```hcl
# this resource code is for Ownership controls (this enables ACLs)

resource "aws_s3_bucket_ownership_controls" "example" {

  bucket = aws_s3_bucket.example.id

  rule {

    object_ownership = "BucketOwnerPreferred" # allows ACLs

  }

}
```

### Explanation

- `aws_s3_bucket_ownership_controls`: Defines the ownership controls for the S3 bucket.
- `bucket`: References the S3 bucket created using the previous resource.
- `aws_s3_bucket.example.id`: Retrieves the ID of the S3 bucket.
- `rule`: Defines the ownership configuration.
- `object_ownership`: Specifies the object ownership setting.
- `BucketOwnerPreferred`: Configures bucket-owner-preferred ownership and allows ACLs.

## 7. Configure S3 Bucket ACL

ACL stands for Access Control List.

It is used to configure access permissions for an S3 bucket or its objects.

Add the following configuration to `main.tf`.

```hcl
# this resource code is for ACL resource

resource "aws_s3_bucket_acl" "example" {

  bucket = aws_s3_bucket.example.id

  acl    = "private"

}
```

### Explanation

- `aws_s3_bucket_acl`: Defines the ACL configuration.
- `bucket`: References the S3 bucket.
- `acl`: Specifies the access control setting.
- `private`: Configures private access.

In this practical, we are configuring the bucket ACL as `private`.

## 8. Enable S3 Bucket Versioning

Versioning helps maintain multiple versions of an object in an S3 bucket.

When versioning is enabled, uploading an object with the same key creates another version instead of simply replacing the existing version.

Add the following configuration to `main.tf`.

```hcl
# this resource code is for Versioning 

resource "aws_s3_bucket_versioning" "example" {

  bucket = aws_s3_bucket.example.id

  versioning_configuration {

    status = "Enabled"

  }

}
```

### Explanation

- `aws_s3_bucket_versioning`: Defines the S3 versioning configuration.
- `bucket`: References the S3 bucket.
- `versioning_configuration`: Defines the versioning settings.
- `status`: Specifies the versioning status.
- `Enabled`: Enables versioning for the S3 bucket.

## 9. Configure S3 Public Access Block

Amazon S3 provides public access block settings to control public access to buckets and objects.

In this practical, we will enable all four public access block settings.

Add the following configuration to `main.tf`.

```hcl
# this resource code is for Public access block

resource "aws_s3_bucket_public_access_block" "example" {

  bucket = aws_s3_bucket.example.id

  block_public_acls       = true

  block_public_policy     = true

  ignore_public_acls      = true

  restrict_public_buckets = true

}
```

### Explanation

| Configuration | Purpose |
|---|---|
| `block_public_acls` | Blocks new public ACLs. |
| `block_public_policy` | Blocks public bucket policies. |
| `ignore_public_acls` | Ignores public ACLs when evaluating access. |
| `restrict_public_buckets` | Restricts public and cross-account access granted through public policies. |

Setting all four values to `true` enables the public access restrictions.

## 10. Verify the Terraform Project Files

At this stage, your project directory should contain the following files:

```text
s3-practice/
│
├── provider.tf
│
└── main.tf
```

Verify the files:

```bash
ls -l
```

## 11. Format the Terraform Configuration

Run the following command:

```bash
terraform fmt
```

### Purpose

The `terraform fmt` command formats Terraform configuration files according to the standard Terraform formatting conventions.

## 12. Initialize the Terraform Project

Run:

```bash
terraform init
```

### Purpose

The `terraform init` command initializes the Terraform working directory.

It downloads the required AWS provider and prepares the project for Terraform operations.

## 13. Validate the Terraform Configuration

Run:

```bash
terraform validate
```

### Purpose

The `terraform validate` command checks whether the Terraform configuration is syntactically valid and internally consistent.

## 14. Review the Execution Plan

Run:

```bash
terraform plan
```

### Purpose

The `terraform plan` command shows the changes Terraform intends to make before applying the configuration.

Review the planned resources and configuration changes.

## 15. Create the S3 Bucket

Run:

```bash
terraform apply
```

Terraform displays the execution plan and asks for confirmation.

Enter:

```text
yes
```

Terraform creates the S3 bucket and configures the resources defined in `main.tf`.

## 16. Verify the S3 Bucket in AWS Console

After successful Terraform execution:

1. Log in to the AWS Management Console.
2. Open the Amazon S3 service.
3. Navigate to the Buckets section.
4. Search for the bucket name:

```text
my-tf-test-bucket-7-1-26-1238
```

5. Open the bucket.
6. Verify the following configurations:
   - Bucket ownership controls.
   - ACL configuration.
   - Versioning status.
   - Block Public Access settings.

## 17. Destroy the S3 Bucket Using Terraform

To destroy the S3 bucket resource, execute:

```bash
terraform destroy -target=aws_s3_bucket.example   #to destroy the bucket
```

Terraform displays the resources that will be destroyed and asks for confirmation.

Enter:

```text
yes
```

### Purpose

The `terraform destroy -target` command targets the specified resource for destruction.

The specified target in this practical is:

```text
aws_s3_bucket.example
```
