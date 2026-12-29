# Terraform Fundamentals and AWS EC2 Provisioning

## 1. Introduction to Terraform

Terraform means transferring atmosphere of planet.

This tool is from hashicop organisation.

It is an infrastructure as a code tool.

Terraform is a powerful Infrastructure as Code (IaC) tool developed by HashiCorp that allows users to automate, build, and version cloud environments across multiple platforms like AWS, Azure, and Google Cloud. By using a declarative coding approach, it eliminates the need for manual configuration, ensuring that infrastructure remains consistent and easily manageable. A central component is the state file, which records the current status of the infrastructure to detect and correct any manual deviations automatically. To begin using it, users must authenticate with cloud providers via credentials and install necessary plugins through an initialisation process. The standard workflow involves formatting, validating, and planning configurations before final application to ensure the code is syntactically correct and safe. Ultimately, this automation enables the efficient creation, modification, and destruction of complex cloud resources such as virtual servers, security groups, and storage buckets.

## 2. Install Terraform

Installation documentation:

https://developer.hashicorp.com/terraform/install

For Windows: Download AMD64.

Open PowerShell as an administrator → Install Terraform.

```bash
choco install terraform -y
```

Check the version number of Terraform:

```bash
terraform –version
```

Close the PowerShell after checking the Terraform version.

## 3. Configure AWS CLI

To configure AWS CLI in the virtual machine first we have to create an IAM user with required permissions and policies.

We have to give an administrative access to the Terraform user.

### 3.1 Create an IAM User

Go to AWS Console login and create an IAM user.

IAM → Users → Create an user.

| Setting | Value |
|---|---|
| Username | Terraformadmin |
| Permissions | Attach policies directly |
| Policy | AdministratorAccess |

Click on Next → Click on Create User.

### 3.2 Create Access Keys

Create access keys for the created user:

- Click on created user.
- Security credentials.
- Create access key.
- Choose CLI.
- Give confirmation select I understand.
- Next.
- Description Tag Value: Terraaccesskey.
- Create access key.

Copy or save the access key and secret keys.

### 3.3 Install AWS CLI

Install AWS CLI in our system.

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

Open Git Bash and configure the keys:

```bash
aws --version
aws configure
```

Paste the access key and secret key here.

Close the Git Bash.

After configure AWS credentials in your system.

## 4. Create Terraform Project Folder

Create a folder in D drive → Terraform → Inside Terraform folder create one more folder → Engville1.

Open VS Code → File → Open Folder → Select Terraform folder.

### 4.1 Install Terraform Extension in VS Code

Click on Extensions → Search Terraform → Select HashiCorp Terraform → Install it (to guide correct syntax).

### 4.2 Terraform State File

By checking the state file, Terraform determines and maintains the current state of the AWS infrastructure. Checking the statefile, Terraform will maintains the AWS infrastructure.

Specifications required to launching an EC2 instance are AMI, keypair, Security group, …

## 5. Understanding AMI IDs

Each AMI has AMI ID. Each region has different AMI IDs.

Each AMI has a unique AMI ID, and the AMI ID differs across regions.

For example → Go EC2 → Click on Launch Instance → Select AWS AMI → It has one AMI ID → If select Ubuntu it has another AMI ID.

Click on this link and check it later:

https://cloud-images.ubuntu.com/locator/ec2/

Search like in Google browser:

`hashicop terraform data block for ami`

Copy the code from there and make changes according to your requirement.

## 6. Fetch AMI Information Using Terraform Data Block

How to fetch AMI info and data from outside of Terraform.

In VS Code → Engville-1 folder → Right click → Create a new file.

File name:

```text
instID.tf
```

### 6.1 instID.tf

```hcl
# The "data" block is used to fetch data from an existing resource
# This block retrieves information about the latest Amazon Machine Image (AMI) for Ubuntu 22.04
data "aws_ami" "amiID" {
  most_recent = true # Ensures that the most recent AMI matching the filters is selected

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
    # The wildcard (*) ensures it picks up all versions of Ubuntu 22.04 server AMIs
  }

  # Second filter to ensure the AMI uses HVM (Hardware Virtual Machine) virtualization

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  owners = ["099720109477"]
  # Specifies that the AMI must be owned by Canonical (official Ubuntu provider)
}

# Output block to display the fetched AMI ID

output "instance_id" {
  description = "AMI ID of Ubuntu instance"
  value       = data.aws_ami.amiID.id
}
```

### 6.2 What is a Data Block?

In Terraform, a data block (also called a data source) is used to read or fetch information about existing resources without creating or modifying them.

#### What is a Data Block?

A data block allows Terraform to query infrastructure that already exists, such as:

- AMIs
- VPCs
- Subnets
- Security Groups
- IAM roles

Terraform only reads this data and uses it in other resources.

| Block | Purpose |
|---|---|
| Resource block | Creates or manages infrastructure |
| Data block | Reads existing infrastructure |

A data block does not create anything.

Inside a data block, arguments are used.

`most_recent = true` is a boolean argument.

Filters are also arguments in the above code.

In the above code we gave 4 arguments in the data block (Data block (fetch the information)). Those are:

- most_recent
- filter
- filter
- owners

Output block prints the information.

### 6.3 What This Code Does

- Fetches the most recent Ubuntu 22.04 AMI available in the current AWS region.
- Filters by:
  - AMI name.
  - HVM virtualization.
  - Canonical’s AWS account ID (099720109477).
- Outputs the AMI ID, which will be different per region.

Ctrl + S to save the file.

## 7. Execute Terraform Commands

Click on Terminal → New Terminal → Open Git Bash Terminal → Check the folder.

```bash
ls
cd EnggVille-1
```

### 7.1 Terraform Format

```bash
terraform fmt
```

This will automatically format all `.tf` files in your current directory.

### 7.2 Terraform Init

```bash
terraform init
```

It creates a Terraform folder, `terraform.lock.hcl`.

### 7.3 Terraform Validate

```bash
terraform validate
```

What it does (in plain terms):

- Checks your Terraform files for syntax errors.
- Verifies references and structure.
- Does not create or change any infrastructure.

Tip:

Run this after `terraform init` and often during development to catch mistakes early.

### 7.4 Terraform Plan

```bash
terraform plan
```

### 7.5 Terraform Apply

```bash
terraform apply
```

If u run this command `terraform.tf.state` file will created. All information stored in this file.

- Creates or updates infrastructure.
- Shows a plan, then asks for confirmation.
- Applies the changes when you type yes.

### 7.6 Terraform Commands – Explanation

#### 1. terraform fmt

Formats your code.

- Automatically fixes spacing, indentation, and layout in `.tf` files.
- Makes the code clean and consistent.
- Helps everyone follow the same standard format.

Think of it as: Auto-correct for Terraform code.

#### 2. terraform init

Prepares your project.

- Reads all Terraform files in the folder.
- Downloads required providers and plugins.
- Sets up the working directory.

Think of it as: Project setup or installation step.

#### 3. terraform validate

Checks for errors.

- Verifies syntax and configuration.
- Ensures arguments and values are valid.
- Does not check cloud resources.

Think of it as: Spell-check for Terraform code.

#### 4. terraform plan

Shows what will happen.

- Compares current infrastructure with desired configuration.
- Displays what will be created, updated, or deleted.
- Makes no actual changes.
- Helps avoid unexpected infrastructure changes.

Think of it as: Preview before making changes.

#### 5. terraform apply

Makes the changes.

- Creates, updates, or deletes infrastructure.
- Asks for confirmation before applying.
- Saves changes in the Terraform state file.

Think of it as: Execute the plan.

Terraform AWS Provider documentation:

https://registry.terraform.io/providers/hashicorp/aws/latest/docs

---

## 8. Launch an EC2 Instance Using Terraform

Create a new folder (EnggVille-2) under Terraform.

Create a new file under EnggVille-2 → Give name as `instID.tf`.

Copy the content from EnggVille-1 folder `instID.tf` and paste it in the EnggVille-2 `instID.tf`.

Save this using Ctrl + S.

### 8.1 Create Provider.tf

Create one more file under EnggVille-2 → Give name as:

```text
Provider.tf
```

Open the below link in browser and get the provider code:

https://registry.terraform.io/providers/hashicorp/aws/latest/docs

Open this link. Copy the below content and paste it in VS Code `provider.tf`.

```hcl
# Configure the AWS Provider
provider "aws" {
  region = "us-east-1"
}
```

Ctrl + S to save the file.

### 8.2 Create Keypair.tf

Create `keypair.tf`.

Get the keypair information from the documentation:

https://registry.terraform.io/providers/hashicorp/aws/latest/docs

Copy the below code and paste it in VS Code `keypair.tf`.

```hcl
resource "aws_key_pair" "deployer" {
  key_name   = "deploykey"
  public_key = ""  #paste the deploykey.pub key data here check it below
}
```

### 8.3 Generate SSH Key Pair

In Git Bash terminal:

```bash
cd ..
cd EnggVille-2
ssh-keygen
```

Hit Enter.

Enter file in which to save the key: `deploykey`.

Enter.

Enter.

```bash
ls
```

List the all keys information.

```bash
cat deloykey.pub
```

Copy the deploykey.pub key information and paste it in the provider.tf at public key = “” check it above.

Finally looks like this:

```hcl
resource "aws_key_pair" "deployer" {
  key_name   = "deploykey"
  public_key = "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIO8IQxS8lVVMkxTY+YeIPjggUEhF256g1w0ArS3/uLwL harathi@HARATHI_HOME"   #replace this content according to ur pubkey info
}
```

Save the file Ctrl + S.

Check it in Git Bash:

```bash
cat keypair.tf
```

### 8.4 Create Security Group File

Create one more file for security group:

```text
SecGrp.tf
```

Go to Terraform documentation:

https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/key_pair

Search security → Under VPC section → Under Resources section → `aws_security_group` → Copy the basic usage code and paste in VS Code `SecGrp.tf` and make changes according to your requirement.

#### SecGrp.tf

```hcl
#first resource we are giving the security group name
resource "aws_security_group" "deploy_sg" {
  name        = "deploy_sg"
  description = "deploy_sg"

  tags = {
    Name = "deploy_sg"
  }
}

resource "aws_vpc_security_group_ingress_rule" "sshfromMyIP" {
  security_group_id = aws_security_group.deploy_sg.id
  cidr_ipv4         = "79.249.18.15/32"   #replace with ur ipv4/32 Replace with ur IP (for example my ip is copy IPv4 from https://whatismyipaddress.com/)

  from_port         = 22
  ip_protocol       = "tcp"
  to_port           = 22
}

resource "aws_vpc_security_group_ingress_rule" "allow_http" {
  security_group_id = aws_security_group.deploy_sg.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  ip_protocol       = "tcp"
  to_port           = 80
}

resource "aws_vpc_security_group_egress_rule" "allow_all_traffic_ipv4" {
  security_group_id = aws_security_group.deploy_sg.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1" # semantically equivalent to all ports
}

resource "aws_vpc_security_group_egress_rule" "allow_all_traffic_ipv6" {
  security_group_id = aws_security_group.deploy_sg.id
  cidr_ipv6         = "::/0"
  ip_protocol       = "-1" # semantically equivalent to all ports
}
```

Save this file Ctrl + S.

### 8.5 Create Instance.tf

Create one more file:

```text
instance.tf
```

Go to documentation → Search EC2 → Under EC2 (Elastic Compute Cloud) → Under Resources → `aws_ec2_instance_state` → Copy this content.

#### instance.tf

```hcl
resource "aws_instance" "Webserver" {
  ami                    = data.aws_ami.amiID.id #copy output value from the instId.tf and paste it here
  instance_type          = "t3.micro"
  key_name               = "deploykey"
  vpc_security_group_ids = [aws_security_group.deploy_sg.id]
  availability_zone      = "us-east-1a"

  tags = {
    Name    = "Dev-Webserver"
    Project = "Devops"
  }
}
```

## 9. Execute Terraform Commands to Create EC2 Instance

Run the following commands in Git Bash terminal:

### 9.1 Format Terraform Files

```bash
terraform fmt
```

### 9.2 Initialize Terraform

```bash
terraform init
```

### 9.3 Validate Terraform Configuration

```bash
terraform validate
```

U will get error missing provider.

Run init again:

```bash
terraform init
```

It creates the `terraform.lock.hcl`.

### 9.4 Plan Infrastructure

```bash
terraform plan
```

It show 7 resources to add.

### 9.5 Apply Infrastructure

```bash
terraform apply
```

Press yes.

7 resources are added and creates a EC2 instance.

Go to `terraform.tfstate` and observe the changes.

Go to AWS Console and check it devops-webserver created.

## 10. Change EC2 Instance Type Using Terraform

Go VS Code → Change the `instance_type` in `instance.tf` file to `t2.micro`.

```hcl
instance_type = "t2.micro"
```

Save the changes.

Go to Git Bash terminal in VS Code.

```bash
terraform apply
```

U can observe 0 to add, 1 to change.

Press yes.

Go to AWS Console and refresh the EC2 instance → U can observe instance type changed to t2.micro from t3.micro.

## 11. Destroy Infrastructure Using Terraform

Go to VS Code → Git Bash terminal.

```bash
terraform destroy
```

To destroy.

Terraform documentation:

https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ec2_instance_state
