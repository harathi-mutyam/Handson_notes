<img width="906" height="644" alt="image" src="https://github.com/user-attachments/assets/9fb07ee2-0c0f-430c-af41-54861c649e09" /># Terraform Advanced Concepts – Input Variables, Provisioners, Output Values, and Remote State Management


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
