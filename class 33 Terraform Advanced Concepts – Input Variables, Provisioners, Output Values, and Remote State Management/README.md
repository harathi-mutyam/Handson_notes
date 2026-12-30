# Terraform Advanced Concepts – Input Variables, Provisioners, Output Values, and Remote State Management
# Organised Notes
# Terraform Session 37 & 38 – Advanced Hands-on Practical Notes

## Topics Covered

1. Terraform Input Variables
2. Using Variables for AWS Region and Availability Zone
3. Using Variables for AMI IDs
4. Terraform Provisioners
   - Local-exec Provisioner
   - Remote-exec Provisioner
   - File Provisioner
5. Deploying an Apache Web Server Using Terraform
6. Creating an IAM User Using Terraform
7. Terraform Output Blocks
8. Saving EC2 Public and Private IP Addresses
9. Storing Terraform State in an Amazon S3 Backend
10. Terraform Initialization, Validation, Planning and Deployment

---

# Session 37 – Terraform Variables and Provisioners

## 1. Understanding Terraform Input Variables

### What are input variables?

Input variables allow us to pass values into Terraform configuration files without hardcoding those values directly into our resources.

For example, when creating an EC2 instance, we may need to specify:

- AWS region
- Availability Zone
- AMI ID
- Instance type
- Key pair name

Instead of writing these values directly inside the resource block, we can define variables and reference them wherever required.

### Why do we use variables?

- To avoid repeating the same values.
- To make Terraform configuration reusable.
- To change infrastructure settings easily.
- To maintain separate configurations for development, testing and production environments.

### Practical example

Create a project directory:

```bash
mkdir terraform-variables-demo
cd terraform-variables-demo
```

Create the following files:

```text
terraform-variables-demo/
├── provider.tf
├── variables.tf
├── main.tf
└── terraform.tfvars
```

### Step 1 – Configure the AWS provider

Create `provider.tf`.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

**Explanation:**

- `terraform` defines the required provider.
- `hashicorp/aws` identifies the AWS provider.
- `provider "aws"` configures the AWS connection.
- `var.aws_region` retrieves the region from the input variable.

### Step 2 – Declare input variables

Create `variables.tf`.

```hcl
variable "aws_region" {
  description = "AWS region for infrastructure deployment"
  type        = string
  default     = "eu-north-1"
}

variable "availability_zone" {
  description = "Availability Zone for EC2 instance"
  type        = string
  default     = "eu-north-1a"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "ami_id" {
  description = "AMI ID for the EC2 instance"
  type        = string
}
```

**Explanation:**

| Argument | Purpose |
|---|---|
| `variable` | Declares an input variable |
| `description` | Explains the variable |
| `type` | Defines the expected data type |
| `default` | Provides a default value |
| `ami_id` | Accepts the AMI ID as an input |

### Step 3 – Create the terraform.tfvars file

Create `terraform.tfvars`.

```hcl
aws_region        = "eu-north-1"
availability_zone = "eu-north-1a"
instance_type     = "t3.micro"
ami_id            = "YOUR_VALID_AMI_ID"
```

Replace `YOUR_VALID_AMI_ID` with a valid AMI ID available in your selected AWS region.

**What is terraform.tfvars?**

Terraform automatically loads values from a file named `terraform.tfvars`.

It allows us to keep environment-specific values separate from the main Terraform configuration.

### Step 4 – Create an EC2 instance

Create `main.tf`.

```hcl
resource "aws_instance" "web_server" {
  ami               = var.ami_id
  instance_type     = var.instance_type
  availability_zone = var.availability_zone

  tags = {
    Name = "Terraform-Variable-Server"
  }
}
```

**Explanation:**

- `aws_instance` creates an EC2 instance.
- `var.ami_id` retrieves the AMI ID.
- `var.instance_type` retrieves the instance type.
- `var.availability_zone` retrieves the Availability Zone.
- `tags` assigns a name to the EC2 instance.

### Step 5 – Execute Terraform commands

```bash
terraform fmt
terraform init
terraform validate
terraform plan
terraform apply
```

Enter `yes` when Terraform requests confirmation.

### Step 6 – Verify the EC2 instance

Open:

```text
AWS Console
    → EC2
    → Instances
```

Verify that the instance named `Terraform-Variable-Server` has been created.

---

## 2. Understanding Variable Types

Terraform supports different variable data types.

| Variable type | Description | Example |
|---|---|---|
| string | Stores text | `"t3.micro"` |
| number | Stores numeric values | `2` |
| bool | Stores true or false | `true` |
| list | Stores multiple values | `["a", "b"]` |
| map | Stores key-value pairs | `{dev = "t3.micro"}` |
| object | Stores structured values | `{name = "web", size = 2}` |

### Practical example – List variable

```hcl
variable "allowed_ports" {
  type    = list(number)
  default = [22, 80, 443]
}
```

The list contains three port numbers:

- 22 – SSH
- 80 – HTTP
- 443 – HTTPS

### Practical example – Map variable

```hcl
variable "instance_types" {
  type = map(string)

  default = {
    dev  = "t3.micro"
    test = "t3.small"
    prod = "t3.medium"
  }
}
```

Use the map inside a resource:

```hcl
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = var.instance_types["dev"]

  tags = {
    Name = "Terraform-Map-Demo"
  }
}
```

**Explanation:**

The expression `var.instance_types["dev"]` retrieves the instance type associated with the `dev` key.

To use another environment, change the key to `test` or `prod`.

---

## 3. Understanding Terraform Provisioners

### What are provisioners?

Terraform provisioners allow us to execute scripts or commands during resource creation or destruction.

For example, after creating an EC2 instance, we may want to:

- Install Apache.
- Download website files.
- Copy configuration files.
- Execute shell commands.
- Configure an application.

Terraform provides three commonly used provisioners:

| Provisioner | Purpose |
|---|---|
| `local-exec` | Executes commands on the machine running Terraform |
| `remote-exec` | Executes commands on the remote resource |
| `file` | Copies files from the local machine to a remote resource |

Provisioners are generally used when a task cannot be handled conveniently through normal Terraform resource configuration or a cloud-init/user-data mechanism.

## 4. Local-exec Provisioner

### What is local-exec?

The `local-exec` provisioner executes a command on the system where Terraform is running.

For example, if Terraform is executed from your Windows laptop using Git Bash, the command runs on your Windows laptop, not on the EC2 instance.

### Practical example

Add the following resource to `main.tf`.

```hcl
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = "Terraform-Local-Exec"
  }

  provisioner "local-exec" {
    command = "echo EC2 instance created successfully"
  }
}
```

Execute:

```bash
terraform fmt
terraform validate
terraform plan
terraform apply
```

**Expected output:**

```text
EC2 instance created successfully

Apply complete!
Resources: 1 added, 0 changed, 0 destroyed.
```

**Explanation:**

After Terraform creates the EC2 instance, the `local-exec` provisioner runs the specified command on the local machine.

### Another practical example – Save the EC2 public IP

```hcl
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  provisioner "local-exec" {
    command = "echo ${self.public_ip} >> public-ip.txt"
  }

  tags = {
    Name = "Terraform-IP-Demo"
  }
}
```

After applying Terraform, check the file:

```bash
cat public-ip.txt
```

The public IP address of the created EC2 instance will be written into the file.

---

## 5. Remote-exec Provisioner

### What is remote-exec?

The `remote-exec` provisioner executes commands directly on a remote server.

For example, Terraform can create an EC2 instance and then connect to that instance using SSH to install Apache.

### Practical example – Install Apache on EC2

Add the following configuration to `main.tf`.

```hcl
resource "aws_instance" "web_server" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  vpc_security_group_ids = [aws_security_group.web_sg.id]
  key_name               = "YOUR_KEY_PAIR_NAME"

  tags = {
    Name = "Terraform-Remote-Exec"
  }

  connection {
    type        = "ssh"
    user        = "ubuntu"
    private_key = file("YOUR_KEY_PAIR_PATH.pem")
    host        = self.public_ip
  }

  provisioner "remote-exec" {
    inline = [
      "sudo apt update",
      "sudo apt install apache2 -y",
      "sudo systemctl start apache2",
      "sudo systemctl enable apache2"
    ]
  }
}
```

The configuration assumes that the selected AMI is Ubuntu.

For Amazon Linux, use the appropriate SSH username and package-management commands.

### Create a security group

Add the following resource to `main.tf`.

```hcl
resource "aws_security_group" "web_sg" {
  name        = "terraform-web-sg"
  description = "Allow SSH and HTTP traffic"

  ingress {
    description = "SSH access"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR_PUBLIC_IP/32"]
  }

  ingress {
    description = "HTTP access"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

Replace `YOUR_PUBLIC_IP/32` with your trusted public IP address.

### Execute Terraform

```bash
terraform fmt
terraform init
terraform validate
terraform plan
terraform apply
```

### Verify Apache installation

Copy the EC2 public IP from the AWS Console.

Open a browser:

```text
http://EC2_PUBLIC_IP
```

You should see the Apache default web page.

---

## 6. File Provisioner

### What is the file provisioner?

The file provisioner copies files or directories from the local system to a remote server.

For example, suppose we have a website script named `web.sh` on our local machine.

We can use Terraform to copy that script to an EC2 instance and execute it.

### Step 1 – Create the web.sh script

Create a file named `web.sh`.

```bash
#!/bin/bash

sudo apt update -y

sudo apt install apache2 wget unzip -y

sudo systemctl start apache2

sudo systemctl enable apache2

cd /tmp

wget https://www.tooplate.com/zip-templates/2110_character.zip

unzip -o 2110_character.zip

sudo cp -r 2110_character/* /var/www/html/

sudo systemctl restart apache2
```

### Step 2 – Copy and execute the script using Terraform

Add the following provisioners inside the EC2 resource.

```hcl
provisioner "file" {
  source      = "web.sh"
  destination = "/tmp/web.sh"
}

provisioner "remote-exec" {
  inline = [
    "chmod +x /tmp/web.sh",
    "sudo bash /tmp/web.sh"
  ]
}
```

The EC2 resource must also contain the SSH `connection` configuration shown in the previous section.

### Step 3 – Execute Terraform

```bash
terraform fmt
terraform validate
terraform plan
terraform apply
```

### Step 4 – Verify the website

Copy the EC2 public IP and open:

```text
http://EC2_PUBLIC_IP
```

The Tooplate website should appear.

### Provisioner workflow

```text
Terraform Configuration
        |
        v
Create EC2 Instance
        |
        v
Connect to EC2 Using SSH
        |
        v
Copy web.sh Using File Provisioner
        |
        v
Execute web.sh Using Remote-exec
        |
        v
Install Apache and Website Files
        |
        v
Access Website Through Browser
```

---

## 7. Creating an IAM User Using Terraform

Terraform can also create IAM resources in AWS.

### Step 1 – Create an IAM user

Create a file named `iam.tf`.

```hcl
resource "aws_iam_user" "terraform_user" {
  name = "terraform-created-user"

  tags = {
    Name = "Terraform-IAM-User"
  }
}
```

### Step 2 – Execute Terraform

```bash
terraform fmt
terraform validate
terraform plan
terraform apply
```

### Step 3 – Verify in AWS Console

Navigate to:

```text
AWS Console
    → IAM
    → Users
```

You should find the user:

```text
terraform-created-user
```

**Explanation:**

- `aws_iam_user` is the AWS IAM user resource.
- `name` defines the IAM username.
- `tags` adds metadata to the IAM user.

This configuration creates the IAM user only. It does not automatically attach permissions or create access keys.

---

# Session 38 – Terraform Outputs and Remote State

## 8. Understanding Terraform Output Blocks

### What is an output block?

Terraform output blocks display selected information after infrastructure deployment.

For example, after creating an EC2 instance, we may want to display:

- Instance ID
- Public IP address
- Private IP address
- Availability Zone
- Public DNS name

Instead of opening the AWS Console and searching for these values manually, we can retrieve them through Terraform outputs.

### Practical example

Create or update `outputs.tf`.

```hcl
output "instance_id" {
  description = "EC2 instance ID"
  value       = aws_instance.web_server.id
}

output "public_ip" {
  description = "Public IP address"
  value       = aws_instance.web_server.public_ip
}

output "private_ip" {
  description = "Private IP address"
  value       = aws_instance.web_server.private_ip
}

output "availability_zone" {
  description = "EC2 Availability Zone"
  value       = aws_instance.web_server.availability_zone
}
```

### Execute Terraform

```bash
terraform fmt
terraform validate
terraform plan
terraform apply
```

### Expected output

```text
instance_id = "i-xxxxxxxxxxxxxxxxx"

public_ip = "XX.XX.XX.XX"

private_ip = "172.31.XX.XX"

availability_zone = "eu-north-1a"

Apply complete!
Resources: 1 added, 0 changed, 0 destroyed.
```

The values above are illustrative. Your actual values will be different.

### Retrieve outputs separately

To display all outputs:

```bash
terraform output
```

To display only the public IP:

```bash
terraform output public_ip
```

To display the instance ID:

```bash
terraform output instance_id
```

To display the output in JSON format:

```bash
terraform output -json
```

---

## 9. Save EC2 Private IP Using Local-exec

We can combine Terraform outputs and the local-exec provisioner to save infrastructure information into a local file.

### Practical example

Inside the EC2 resource:

```hcl
provisioner "local-exec" {
  command = "echo ${self.private_ip} >> private-ip.txt"
}
```

Execute:

```bash
terraform apply
```

Check the generated file:

```bash
cat private-ip.txt
```

**Expected output:**

```text
172.31.XX.XX
```

This allows us to save selected infrastructure information for later reference.

---

## 10. Understanding Terraform State Files

### What is a Terraform state file?

Terraform maintains a state file to keep track of the infrastructure it manages.

The default state file is named:

```text
terraform.tfstate
```

It stores information about the resources managed by Terraform and their attributes.

For example, when Terraform creates an EC2 instance, it records information such as:

- EC2 instance ID
- AMI ID
- Instance type
- Private IP address
- Public IP address
- Resource attributes

### Why is the state file important?

Terraform uses the state file to understand the relationship between the configuration files and the real AWS infrastructure.

When we execute:

```bash
terraform plan
```

Terraform compares the desired configuration with the recorded state and the actual infrastructure information it can refresh.

### Check the state file

```bash
ls -lh terraform.tfstate
```

Display the state file:

```bash
cat terraform.tfstate
```

List resources tracked by Terraform:

```bash
terraform state list
```

**Important:** Terraform state can contain sensitive information. Do not commit it to a public Git repository or share it unnecessarily.

---

## 11. Why Store Terraform State in Amazon S3?

By default, Terraform stores state locally in the project directory.

This can create problems when multiple people or systems work on the same infrastructure.

For example:

- A developer may execute Terraform from one laptop.
- Another developer may execute Terraform from another laptop.
- A CI/CD pipeline may also need to access the same infrastructure.

If each system maintains a different local state file, they may not have a consistent view of the infrastructure.

To address this, Terraform supports remote state storage.

Amazon S3 can be used as a remote backend.

### Advantages of using an S3 backend

1. Centralized state storage.
2. State remains available when changing machines.
3. Team members can use the same remote state.
4. S3 versioning can help recover previous state versions.
5. State locking can help prevent concurrent state modifications when configured.

---

## 12. Creating an S3 Bucket for Terraform State

### Step 1 – Create an S3 bucket

Open the AWS Console.

Navigate to:

```text
AWS Console
    → S3
    → Create bucket
```

Example bucket name:

```text
my-terraform-state-bucket-unique-12345
```

Choose your AWS region.

Keep Block Public Access enabled.

Create the bucket.

**Important:** S3 bucket names must be globally unique. Replace the example with your own unique bucket name.

### Step 2 – Enable S3 bucket versioning

Open the bucket.

Navigate to:

```text
Properties
    → Bucket Versioning
    → Edit
    → Enable
    → Save changes
```

Versioning allows us to retain previous versions of the Terraform state object.

---

## 13. Configure the S3 Backend

### What is a backend?

A Terraform backend determines where Terraform stores its state file.

The default backend is local.

By configuring an S3 backend, Terraform stores the state remotely in an S3 bucket.

### Step 1 – Create backend.tf

Create a file named `backend.tf`.

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state-bucket-unique-12345"
    key          = "terraform/session37-38/terraform.tfstate"
    region       = "eu-north-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Replace the example bucket name with the bucket you created.

**Explanation:**

| Argument | Purpose |
|---|---|
| `backend "s3"` | Configures Amazon S3 as the backend |
| `bucket` | Name of the S3 bucket |
| `key` | Object path where the state is stored |
| `region` | AWS region of the bucket |
| `encrypt` | Enables server-side encryption |
| `use_lockfile` | Enables S3-based state locking |

The IAM identity used by Terraform must have the required S3 permissions for the state object and lock object.

### Step 2 – Initialize the backend

Run:

```bash
terraform init
```

Terraform initializes the S3 backend and prepares the working directory.

If you are migrating an existing local state to S3, Terraform may ask whether you want to copy the existing state to the new backend.

Choose the migration option only after reviewing the existing state and confirming that the destination bucket and key are correct.

### Step 3 – Verify the S3 state file

Open:

```text
AWS Console
    → S3
    → Your Terraform State Bucket
```

Navigate to:

```text
terraform/
    session37-38/
        terraform.tfstate
```

You should find the remote Terraform state object after Terraform has written state to the backend.

You can also check it through AWS CLI:

```bash
aws s3 ls s3://my-terraform-state-bucket-unique-12345/terraform/session37-38/
```

### Expected output

```text
terraform.tfstate
```

---

## 14. Working with Terraform After Configuring the S3 Backend

Once the S3 backend is initialized, continue using the normal Terraform workflow.

### Step 1 – Format the configuration

```bash
terraform fmt
```

### Step 2 – Initialize Terraform

```bash
terraform init
```

### Step 3 – Validate the configuration

```bash
terraform validate
```

### Step 4 – Generate the execution plan

```bash
terraform plan
```

### Step 5 – Apply the infrastructure

```bash
terraform apply
```

Enter:

```text
yes
```

### Step 6 – Verify the remote state

```bash
terraform state list
```

Check the S3 bucket from the AWS Console or AWS CLI to confirm that the state object exists.

---

## 15. Complete Terraform Command Reference

| Command | Purpose |
|---|---|
| `terraform init` | Initializes the Terraform working directory |
| `terraform fmt` | Formats Terraform configuration files |
| `terraform validate` | Checks configuration syntax and consistency |
| `terraform plan` | Displays proposed infrastructure changes |
| `terraform apply` | Creates or updates infrastructure |
| `terraform destroy` | Destroys infrastructure managed by the configuration |
| `terraform output` | Displays output values |
| `terraform state list` | Lists resources tracked in state |
| `terraform show` | Displays the current state or a saved plan |
| `terraform providers` | Displays provider requirements |
| `terraform refresh` | Legacy state-refresh command; prefer normal plan/apply refresh behaviour |

---

## 16. Complete Hands-on Practice – Terraform EC2 Deployment

### Objective

Deploy an EC2 instance using Terraform variables, install Apache, display the instance details using output blocks and store the Terraform state in Amazon S3.

### Project directory structure

```text
terraform-session-37-38/
│
├── provider.tf
├── variables.tf
├── terraform.tfvars
├── main.tf
├── outputs.tf
├── backend.tf
└── web.sh
```

### Execution workflow

```text
Create Terraform Project
        |
        v
Configure AWS Provider
        |
        v
Declare Input Variables
        |
        v
Configure terraform.tfvars
        |
        v
Create S3 Backend
        |
        v
Initialize Terraform
        |
        v
Create Security Group and EC2
        |
        v
Install Apache Using Provisioner
        |
        v
Display EC2 Information
        |
        v
Verify Website
        |
        v
Verify Remote State in S3
```

### Final verification commands

```bash
terraform fmt

terraform init

terraform validate

terraform plan

terraform apply

terraform output

terraform state list
```

Verify the following in AWS:

1. EC2 instance is running.
2. Security group has the required inbound rules.
3. Apache is installed and running.
4. Website is accessible through the EC2 public IP.
5. Terraform outputs display the instance information.
6. Terraform state is stored in the configured S3 bucket.

### Cleanup

When the practical exercise is completed and you no longer need the infrastructure:

```bash
terraform destroy
```

Review the destruction plan before confirming.

The S3 bucket used for remote state is separate from the EC2 infrastructure. Terraform will not automatically delete that bucket merely because you destroy the EC2 resources.

Keep the remote state and its bucket until you have finished the exercise and no longer need the state information.

---

# Important Concepts – Quick Revision

| Concept | Meaning |
|---|---|
| Input variable | Accepts values from outside the resource configuration |
| `terraform.tfvars` | Supplies values for declared input variables |
| Local-exec | Runs a command on the machine executing Terraform |
| Remote-exec | Runs commands on a remote resource |
| File provisioner | Copies local files to a remote resource |
| Output block | Displays selected resource information |
| State file | Records Terraform-managed infrastructure information |
| Local backend | Stores state on the local machine |
| S3 backend | Stores state remotely in Amazon S3 |
| State locking | Helps prevent simultaneous state modifications |








## Running Notes from class 
# 1. Variables in Terraform
<img width="940" height="438" alt="image" src="https://github.com/user-attachments/assets/254d2f27-efd5-4f66-bb80-a0c260148ad8" />
<img width="838" height="475" alt="image" src="https://github.com/user-attachments/assets/d919e38a-5551-43db-8ecf-55f3696a3538" />

## 1.1 Input Variables

Input Variables: External values are injected into another module.

Input variables in Terraform are used to parameterize your configuration, so you can reuse code and avoid hard-coding values.

### Why Use Input Variables?

- Make code reusable
- Avoid hardcoding values
- Customize infrastructure for different environments (dev, prod)
- Improve readability and maintainability

### Defining an Input Variable

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
}
```

### Using an Input Variable

```hcl
resource "aws_instance" "web" {
  instance_type = var.instance_type
}
```

### Passing Values to Variables

**1. Using terraform.tfvars**

```hcl
instance_type = "t3.micro"
```

Terraform variable documentation:

https://developer.hashicorp.com/terraform/language/block/variable

```hcl
variable "region" {
  type    = string
  default = <default-value>
}
```
<img width="906" height="644" alt="image" src="https://github.com/user-attachments/assets/90f631ca-41a7-4339-8563-9c15a265c8ee" />
<img width="620" height="308" alt="image" src="https://github.com/user-attachments/assets/d5b8c041-8769-44ca-823c-e9e78fc6a810" />

## 1.2 Hands-on – Create Variables in Terraform

Right click on EngVille-2 → Copy the content → Paste it under Terraform and rename copy to folder to EngVille-3.

Under EngVille-3:

### Change in provider.tf

```hcl
# Configure the AWS Provider
provider "aws" {
  # region = "us-east-1"
  region = var.region
}
```

### Create a Variable File for Region

Create a file:

`vars.tf`

```hcl
variable "region" {

  default = "us-east-1"

}

variable "zone1" {

  default = "us-east-1a"

}
```

Ctrl + S.

Go to instance.tf.

Change:

```hcl
availability_zone = var.zone1
```

Ctrl + S.

### Execute Terraform Commands

In Git Bash:

```bash
ls
cd engville-3
terraform fmt
terraform validate
terraform plan
```

Observe the output.

## 1.3 Create One More Variable for AMI ID

Create one more variable for amiid in vars.tf.

```hcl
variable "amiID" {
  type = map
  default = {
    us-east-1  = "ami-0ecb62995f68bb549" #go to aws console login in browser and go to ec2→launch instance→select ubuntu ami→copy the AMI ID paste it here ami-0ecb62995f68bb549
    ap-south-1 = "ami-02b8269d5e85954ef" #same frm the ap south region ami id
  }

}
```

Ctrl + S.

Go to instance.tf.

Change:

```hcl
ami = var.amiID[var.region]
```

Ctrl + S.

One variable is depend on another variable. Here AMI ID variable is depended on region variable. `var.amiID` is dictionary.

### Execute Terraform Apply

In Git Bash terminal:

```bash
terraform apply
```

Enter yes.

Go to browser → AWS Console → EC2 instance → EC2 instance was created from Terraform → Check the AMI ID.

Destroy the infrastructure:

```bash
terraform destroy
```

---

# 2. Provisioners in Terraform (Simple)

Documentation:

https://developer.hashicorp.com/packer/docs/provisioners

Provisioners use built-in and third-party software to install and configure the machine image after booting. Provisioners prepare the system, so you may want to use them for the following use cases:

- installing packages
- patching the kernel
- creating users
- downloading application code

Provisioners are used to run scripts or commands on a resource after it is created.

## 2.1 Main Types of Provisioners

### 1. local-exec Provisioners

Runs a command on your local machine.

```hcl
resource “null_resource” “example_local” {
  provisioner "local-exec" {
    command = "echo Resource created"
  }
}
```

### 2. remote-exec

Runs commands on the remote resource (like an EC2 instance).
<img width="686" height="281" alt="image" src="https://github.com/user-attachments/assets/dbd7a6e1-b217-4938-8d66-e96d27498809" />

### 3. file

Copies files from local machine to the remote resource.
<img width="659" height="361" alt="image" src="https://github.com/user-attachments/assets/a39fb0fc-6704-4eb7-ab76-32d6bd342bc1" />

<img width="895" height="581" alt="image" src="https://github.com/user-attachments/assets/a660c08b-c068-4d55-9ab7-57336c35dc6d" />

## 2.2 Hands-on Provisioners

Copy the Engville-3 folder paste it under Terraform folder.

Rename that folder as `TF-Provisoners`.

Provisioners are used in the resource block in instance.tf.

In Git Bash terminal:

```bash
cd ..
ls
cd TF-Provisoners
```

### Create a New File web.sh

```bash
apt update
apt install apache2 wget unzip -y
systemctl start apache2
systemctl enable apache2
wget https://www.tooplate.com/zip-templates/2150_living_parallax.zip
unzip -o 2150_living_parallax.zip
cp -r 2150_living_parallax/* /var/www/html/
```

### 2.3 Add File Provisioner in instance.tf

Go to instance.tf → Add provisioner in the resource block under tag section.

```hcl
provisioner "file" {
  source      = "web.sh"
  destination = "/tmp/web.sh"
}

connection {
  type        = "ssh"
  user        = var.webuser
  private_key = file("deploykey")
  host        = self.public_ip
}
```

Save the file.

### 2.4 Change Security Group Configuration

Go to SecGrp.tf file.

Change the resource name `sshfrommyIP` to `sshfromIPv4`.

And cidr_ipv4 value from myip to `0.0.0.0/0`.

```hcl
resource "aws_vpc_security_group_ingress_rule" "sshfromIPv4" {
  security_group_id = aws_security_group.deploy_sg.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 22
  ip_protocol       = "tcp"
  to_port           = 22
}
```

### 2.5 Add Remote Provisioner

Add one more remote provisioner in instance.tf in the resource block under connection paste the below code.

```hcl
provisioner "remote-exec" {
  inline = [
    "chmod +x /tmp/web.sh",
    "sudo /tmp/web.sh"
  ]
}
```

### 2.6 Add One More Resource to Check EC2 Instance State

Add one more resource in the instance.tf to check the EC2 instance is running or not.

Go to instance.tf → Add the below code (at the end).

```hcl
resource "aws_ec2_instance_state" "webserver-state" {
  instance_id = aws_instance.Webserver.id
  state       = "running"
}
```

### 2.7 Delete Terraform State Files and Execute Commands

Delete the Terraform state file and backup file manually.

Go to Git Bash terminal:

```bash
terraform validate
```

We will get error missing required provider. So run Terraform init.

```bash
terraform init
```

Terraform has been successfully initialized!

```bash
terraform validate
```

Success! The configuration is valid.

```bash
terraform plan
```

Plan: 8 to add, 0 to change, 0 to destroy.

```bash
terraform apply
```

Press yes.

Go to AWS Console in browser → EC2 → U can observe previous EC2 instance has terminated and one more EC2 instance (Dev-Webserver) created.

Copy the newly created webserver public IP and check it in browser:

```text
publicip:80
```

Observe the output.

Stop the EC2 instance (Dev-Webserver) in AWS Console manually.

Run the Terraform apply in VS Code and check it. It will automatically.

---

# 3. Create an IAM User Using Terraform

Create a project folder using Git Bash terminal in VS under Terraform Folder.

```bash
mkdir TF-iam-user
cd TF-iam-user
```

In TF-iam-user folder VS create file `provider.tf`.

## 3.1 provider.tf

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

## 3.2 Create main.tf

Create a file `main.tf`.

```hcl
resource "aws_iam_user" "tf_my_user" {
  name = "my-first-iam-user"
}
```

## 3.3 Execute Terraform Commands

In Git Bash:

```bash
terraform fmt
terraform validate
terraform init
terraform validate
terraform plan
terraform apply
```

- `terraform init` – Initialize Terraform will downloads the AWS provider.
- `terraform validate` – 
- `terraform plan` – Check what will be created. Terraform will say it’s going to create 1 IAM user.
- `terraform apply` – Create the IAM user in AWS.

Go to AWS Console → Open IAM → Users → You will see `my-first-iam-user`.

---

# 4. Output Block in Terraform

Add output block in TF-Provisoners folder instance.tf file.

```hcl
output “WebServerPublicIP” {
  description = “public ip of ubuntu ec2 instance”
  value       = ami_instance.WebServer.public_ip
}

output “WebServerPrivateIP” {
  description = “private ip of ubuntu ec2 instance”
  value       = ami_instance.WebServer.private_ip
}
```

## 4.1 Store Output Information in a Separate File Using local-exec Provisioner

If u want to store the public and private IP (output information) of in separate file use the local-Exec provisioner.

Add local-exec provisioner in instance.tf in the resource block of WebServer (under remote-exec provisioner block).
<img width="809" height="406" alt="image" src="https://github.com/user-attachments/assets/b05ccb90-4ca2-4d0c-9e57-f8df15d58696" />

```hcl
provisioner "local-exec" {
  command = "echo ${self.private_ip} >> private-ips.txt"
  interpreter = ["bash", "-c"]   #tells Terraform to execute the given command using the Bash shell, where -c runs the command passed as a string.

  #This command runs locally using the Bash shell to capture the resource’s private IP address and append it to a file (private-ips.txt), creating the file if it does not already exist.
}
```

Ctrl + S.

Go to Git Bash terminal:

```bash
cd TF-Provisoners
terraform fmt
terraform validate
terraform plan
terraform apply
```

Press yes.

You can observe `private_ips.txt` file is created in TF-Provisoners folder.

In Git Bash terminal:

```bash
terraform destroy
```

---

# 5. Store Terraform State File in S3 Bucket

State file deletions result in Terraform losing its infrastructure knowledge, making managing or modifying existing resources challenging.

To maintain copy of Terraform.tfstate file in S3 buckets to avoid accidental deletion of files.

To maintain the backups create S3 bucket.

## 5.1 Create an S3 Bucket

Go to AWS Console in browser → Create an S3 bucket under us-east-1 region.

| Setting | Value |
|---|---|
| Name | my-tf-terraform-tfstate-file-912026105 |
| ACL | Disabled – leave it |
| Block All Public Access | Leave it |
| Bucket Versioning | Enable |

Click on Create Bucket.

## 5.2 Create backend.tf File

Go Terraform folder → TF-Provisoners → Create a new file.

File name:

```text
backend.tf
```

### backend.tf

```hcl
terraform {

  backend "s3" {
    bucket = "my-tf-terraform-tfstate-file-9120261054"
    key    = "Terraform/backend.tfstate"
    region = "us-east-1"

  }
}
```

Note: backend is a block.

## 5.3 Execute Terraform Commands

Go to Git Bash terminal:

```bash
terraform fmt
terraform validate
terraform init
terraform validate
terraform plan
terraform apply
```

Press yes.

Go to S3 bucket in AWS Console → And check it `terraform.tfstate` file is created under Terraform folder.

In this way we can store `terraform.tfstate` file in the S3 bucket.

## 5.4 Destroy Infrastructure and Delete S3 Bucket

```bash
terraform destroy
```

In browser → AWS Console → S3 → Empty the bucket → Delete the bucket also.
