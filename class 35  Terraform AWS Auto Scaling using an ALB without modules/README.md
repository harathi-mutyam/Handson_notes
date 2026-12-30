# AWS Auto Scaling Using an Application Load Balancer (ALB) with Terraform – Hands-on Practical Notes

# AWS Auto Scaling using an ALB without modules

## 1. Create a Project Folder

Open Git Bash terminal.

Create a folder:

```bash
mkdir terraform-autoscaling
cd terraform-autoscaling
```

## 2. Create Terraform Files

Create these files:

```bash
touch {provider.tf,variables.tf,vpc.tf,security.tf,alb.tf,autoscaling.tf,outputs.tf,keypair.tf}
```

## 3. Configure Input Variables – variables.tf

Add the below code in `variables.tf`.

```hcl
variable "region" {
  description = "AWS region to deploy resources"
  type        = string
  default     = "us-east-1"
}
variable "vpc_cidr" {
  description = "CIDR block for VPC"
  type = string
  default = "10.0.0.0/16"
}
variable "public_1_subnet_cidr" {
    description = "Public Subnet 1 CIDR"
    type = string
    default = "10.0.1.0/24"
  
}
variable "public_1_subnet_availabilityzone" {
  description = "Public Subnet 1 Availability zone"
    type = string
    default = "us-east-1a"
}
variable "public_2_subnet_cidr" {
    description = "Public Subnet 2 CIDR"
    type = string
    default = "10.0.2.0/24"
  
}
variable "public_2_subnet_availabilityzone" {
  description = "Public Subnet 2 Availability zone"
    type = string
    default = "us-east-1b"
}
variable "ami_image_id" {
     description = "Amazon Linux 2 (us-east-1)"
    type = string
    default = "ami-0c02fb55956c7d316"
  
}
variable "instance_type" {
    description = "Instance Type"
    type = string
    default = "t2.micro"
  
}
variable "my_ip" {
    description = "my ip"
    type = string
    default = "79.249.28.82/32"   # replace this ip with my ip
  
}

variable "asg_desired_capacity" {
    description = "Desired Number of EC2 instances"
    type = number
    default = 2
  
}
variable "asg_max_size" {
  description = "Maximum Auto Scaling Group Size"
    type = number
    default = 4
  
}
variable "asg_min_size" {
  description = "Minimum Auto Scaling Group Size"
    type = number
    default = 1
  
}
```

## 4. Configure Terraform Provider – provider.tf

Add the below code in `provider.tf` (Configure Terraform Provider).

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region   = var.region  #"us-east-1"
}
```

## 5. Create VPC & Subnets – vpc.tf

Add the below code in `vpc.tf` (Create VPC & Subnets).

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr #"10.0.0.0/16"
  tags = {
    Name = "autoscaling-vpc"
  }
}

resource "aws_subnet" "public_1" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_1_subnet_cidr #"10.0.1.0/24"
  availability_zone       = var.public_1_subnet_availabilityzone #"us-east-1a"
  map_public_ip_on_launch = true
}

resource "aws_subnet" "public_2" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_2_subnet_cidr #"10.0.2.0/24"
  availability_zone       = var.public_2_subnet_availabilityzone #"us-east-1b"
  map_public_ip_on_launch = true
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table" "public_rt" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
}

resource "aws_route_table_association" "public_1" {
  subnet_id      = aws_subnet.public_1.id
  route_table_id = aws_route_table.public_rt.id
}

resource "aws_route_table_association" "public_2" {
  subnet_id      = aws_subnet.public_2.id
  route_table_id = aws_route_table.public_rt.id
}
```

## 6. Configure Security Groups – security.tf

Add below code in `security.tf` (Security Groups: ALB, EC2 SGs).

### ALB Security Group

```hcl
resource "aws_security_group" "alb_sg" {
  vpc_id = aws_vpc.main.id

  ingress {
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

### EC2 Security Group

```hcl
resource "aws_security_group" "ec2_sg" {
  vpc_id = aws_vpc.main.id

  ingress {
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
    security_groups = [aws_security_group.alb_sg.id]
  }

  #added ssh for ec2 instance
  #Allow SSH from your IP
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.my_ip]  #["87.183.236.66/32"]  # replace YOUR_IP with your public IP
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

## 7. Create Application Load Balancer – alb.tf

Add below code in the `alb.tf` (Create Application Load Balancer).

```hcl
resource "aws_lb" "alb" {
  name               = "autoscaling-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb_sg.id]
  subnets            = [
    aws_subnet.public_1.id,
    aws_subnet.public_2.id
  ]
}

resource "aws_lb_target_group" "tg" {
  name     = "autoscaling-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    path = "/"
  }
}

resource "aws_lb_listener" "listener" {
  load_balancer_arn = aws_lb.alb.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.tg.arn
  }
}
```

## 8. Create Key Pair – keypair.tf

Add below code in `keypair.tf`.

```hcl
resource "aws_key_pair" "my_new_key" {
  key_name   = "asgkeygen"  # AWS key name
  public_key = "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHLHbXlxCEsapTFNMjxYdmEdxYBmj3o6SJP8oybas6cm harathi@HARATHI_HOME"
}
```

### Generate SSH Key Pair

In Git Bash terminal:

```bash
ssh-keygen press enter    #to generates public and private keys
```

```text
Enter file in which to save the key : asgkeygen
Enter
Enter
```

```bash
ls
cat asgkeygen.pub
```

copy the key information and paste it in `keypair.tf` at `public_key`.

## 9. Configure Auto Scaling Group – autoscaling.tf

Add below code in the `autoscaling.tf` (Auto Scaling Group).

### Code for Launch Template resource block in autoscaling.tf

```hcl
resource "aws_launch_template" "lt" {
  name_prefix   = "autoscaling-lt"
  image_id      = var.ami_image_id #"ami-0c02fb55956c7d316" # Amazon Linux 2 (us-east-1)
  instance_type = var.instance_type #"t2.micro"
  key_name = aws_key_pair.my_new_key.key_name  #"asgkeygen" # dynamically get AWS key name
  vpc_security_group_ids = [aws_security_group.ec2_sg.id]

#Dont copy blue color code its only for understanding its hardcoded to load html
  user_data = base64encode(<<EOF
#!/bin/bash
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "Hello from Auto Scaling Group" > /var/www/html/index.html
EOF
  )
# Note : don’t copy this one u can replace the above code with below green color line and create web-server-userdata-script.sh file using touch command and place the website script file in # that one check the script file in at the end of this document
 user_data = base64encode(file("${path.module}/web-server-userdata-script.sh"))
}
```

## 10. Create Website User Data Script

Create a file `web-server-userdata-script.sh` in Git Bash under current folder.

```bash
touch web-server-userdata-script.sh
```

Open `web-server-userdata-script.sh` file paste below code Launch the full website via user-data.

```bash
#!/bin/bash
# Update system packages
yum update -y

# Install Apache web server, wget, and unzip
yum install -y httpd wget unzip

# Start Apache and enable it on boot
systemctl start httpd
systemctl enable httpd

# Navigate to temporary directory
cd /tmp

# Download the website template
wget https://www.tooplate.com/zip-templates/2150_living_parallax.zip

# Unzip the template
unzip -o 2150_living_parallax.zip

# Copy website files to Apache document root
cp -r 2150_living_parallax/* /var/www/html/

# Set proper permissions
chown -R apache:apache /var/www/html/
chmod -R 755 /var/www/html/
```

### Code for Auto Scaling Group in autoscaling.tf

```hcl
resource "aws_autoscaling_group" "asg" {
  desired_capacity = var.asg_desired_capacity #2
  max_size         = var.asg_max_size #4
  min_size         = var.asg_min_size #1

  vpc_zone_identifier = [
  aws_subnet.public_1.id,
  aws_subnet.public_2.id
]

  launch_template {
    id      = aws_launch_template.lt.id
    version = "$Latest"
  }

  target_group_arns = [aws_lb_target_group.tg.arn]

  tag {
    key                 = "Name"
    value               = "autoscaling-instance"
    propagate_at_launch = true
  }
}
```

## 11. Configure Outputs – outputs.tf

Add below code in the `outputs.tf` (Outputs).

```hcl
output "alb_dns_name" {
  value = aws_lb.alb.dns_name
}
```

## 12. Deploy the Infrastructure

Deploy the Infrastructure in Git Bash terminal.

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Type `yes` when asked.

## 13. Test Auto Scaling

1. Copy ALB DNS name from output
2. Open it in browser
3. You should see:

```text
Hello from Auto Scaling Group
```

🎉 Success!

## 14. Optional: If Website Is Not Loading

This one optional if website is not loading use the below code.

If u want u can create `userdata_scrtipt.sh` file for script in git bash under `terraform-autoscaling` folder.

```bash
touch userdata_script.sh
```

Open `userdata_script.sh` file paste the below code.

```bash
#!/bin/bash
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "Hello from Auto Scaling Group" > /var/www/html/index.html
```

Open `autoscaling.tf` file in that resource block of “aws_launch_template”.

### Replace old user_data section

```hcl
user_data = base64encode(<<EOF
#!/bin/bash
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "Hello from Auto Scaling Group" > /var/www/html/index.html
EOF
  )
```

With the below code.

```hcl
user_data = base64encode(file("${path.module}/userdata_script.sh"))
```

save the both files.

```bash
terraform init
terraform apply -auto-approve  # in git bash
```

check the result copy the dns name of load balancer check it in browser.

## 15. Launch the Full Website via User Data

I wrote below code same above also.

Launch the full website via user-data.

To launch a website through user data.

Create `web-server-userdata-script.sh` file under `terraform-autoscaling` folder.

```bash
touch web-server-userdata-script.sh  #in git bash
```

copy the below code in the `web-server-userdata-script.sh`.

```bash
#!/bin/bash
# Update system packages
yum update -y

# Install Apache web server, wget, and unzip
yum install -y httpd wget unzip

# Start Apache and enable it on boot
systemctl start httpd
systemctl enable httpd

# Navigate to temporary directory
cd /tmp

# Download the website template
wget https://www.tooplate.com/zip-templates/2150_living_parallax.zip

# Unzip the template
unzip -o 2150_living_parallax.zip

# Copy website files to Apache document root
cp -r 2150_living_parallax/* /var/www/html/

# Set proper permissions
chown -R apache:apache /var/www/html/
chmod -R 755 /var/www/html/
```

save the file.

Update your Launch Template user_data to use this new script:

```hcl
user_data = base64encode(file("${path.module}/web-server-userdata-script.sh"))
```

in git bash:

```bash
terraform apply -auto-approve
```

open the ALB DNS Name in a browser. You can see the Living Parallax website loaded successfully.

## 16. Push the Terraform Auto Scaling Project into GitHub

To push the your terraform auto scaling ptoject into your git repository follow the below code.

Works even if you already made mistakes before.

In gitbash terminal:

```bash
cd /d/harathi/Terraform/terraform-autoscaling 
touch .gitignore
```

open `.gitignore` file in vs code.

```gitignore
# Terraform
.terraform/
*.tfstate
*.tfstate.backup
*.tfstate.*
crash.log
```

save it.

in gitbash terminal:

```bash
rm -rf .git
git init
git branch -M main
git add .gitignore
git commit -m "Add gitignore to teraform project"
git add .
git commit -m "Auto scaling terraforma project with userdata"
```

in browser in ur github repository create repository with this name:

```bash
git remote add origin https://github.com/harathi-mutyam/terraform-autoscaling-userdata.git
git push -f origin main
```
