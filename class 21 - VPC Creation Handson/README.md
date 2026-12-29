# AWS VPC – Hands-on Practical Notes

## Step 1: Create a VPC

1. Go to VPC Console → Create VPC.

2. VPC Settings:
   - Choose VPC only.
   - Name: `my-vpc`
   - IPv4 CIDR block: Choose IPv4 CIDR Manual Input.
   - CIDR: `192.168.0.0/16` (specify the IP range here).
   - Tenancy: Choose Default.
   - Tag:
     - Key: `Name`
     - Value: `my-vpc`
   - Leave all other options as default.

3. Click Create VPC.

Go to Your VPC and observe VPC created or not.

---

## Step 2: Create and Attach an Internet Gateway

1. Go to Internet Gateways → Create Internet Gateway.
   - Name: `my-igw` or `IGV-test`.

2. Click Create Internet Gateway.

Go to Internet Gateways and check whether your Internet Gateway has been created or not.

Select your Internet Gateway; you will see that its state is Detached.

Now click on your Internet Gateway ID, then go to Actions.

3. Click Actions → Attach to VPC → Available VPCs: Select `my-vpc` → Click on Attach Internet Gateway.

Now you can observe that the state has changed to Attached.

---

## Step 3: Create Subnets

Go to VPC → Click on Subnets → Create Subnet.

- VPC ID: Choose your MY-VPC here.

### Public Subnet

- Subnet Name: Provide `public-subnet-1a`.
- Availability Zone: `us-east-1a`.
- VPC CIDR: `192.168.0.0/16`.
- Subnet CIDR: `192.168.1.0/24`.
- Tag:
  - Key: `Name`
  - Value: `public-subnet-1a`
- Click Add Subnet.

### Private Subnet

- Name: `private-subnet-1a`.
- Availability Zone: `us-east-1a`.
- VPC CIDR: `192.168.0.0/16`.
- Subnet CIDR: `192.168.2.0/24`.
- Tag:
  - Key: `Name`
  - Value: `private-subnet-1a`
- Click Create Subnet.

---

## Step 4: Create NAT Gateway & Route Tables

### 1. Create Elastic IP

- VPC → Elastic IPs → Allocate Elastic IP address.
- Network Border Group: `us-east-1`.
- Tag:
  - Key = `Name`
  - Value = `my-vpc-eip`
- Click Allocate.

You can observe the Elastic IP address was created.

### 2. Create NAT Gateway

Go to NAT Gateways → Create NAT Gateway.

- Name: `myvpc-nat`.
- Availability Mode: Choose Regional.
- VPC: `my-vpc` (select your VPC).
- Connectivity Type: Public (because NAT Gateway was created in the public subnet for private one).
- Method of Elastic IP allocation: Manual.
- Elastic IP: Select the EIP created above (where your subnet zones are created).
- Click Create NAT Gateway.

Wait until state changed to Available.

### 3. Create Route Tables

Don't use the default route table here.

Create 2 route tables.

#### Steps to Create Public Route Table

Route tables → Create a Route table.

- Name: `public-rt` or `RT-public-1a`.
- VPC: Choose your VPC (`my-vpc`).
- Tag:
  - Key: `Name`
  - Value: `public-rt`
- Click on Create a route table.

#### Steps to Create Private Route Table

Route tables → Create a Route table.

- Name: `private-rt` or `RT-private-1a`.
- VPC: `my-vpc` (choose your VPC here).
- Tag:
  - Key: `Name`
  - Value: `private-rt`
- Click on Create a route table.

---

## Step 5: Configure Routes

### Public Route Table

1. Select `public-rt` → Click on your public-rt (route table) (need to give an internet access).

2. Go to Routes tab → Edit Routes → Add Route.

   - Destination: `0.0.0.0/0`
   - Target: Select Internet Gateway → Then select `my-igw` (your Internet Gateway here).
   - Click on Save Changes.

Now Route table is not associated with our public subnet. So we are doing:

3. Go to your Public route table → Subnet associations → Edit Subnet association → Select (check the checkbox of) your public-subnet → Click on Save Association.

Now you can see that your public subnet is associated through an explicit subnet association.

### Create a Subnet Association for Private Route Table

1. Select `private-rt`.

2. Routes → Edit Routes → Add Route.

   - Destination: `0.0.0.0/0` (All traffic).
   - Target: NAT Gateway → Select `myvpc-nat`.

3. Go to your private route table → Subnet associations → Edit Subnet association → Select your private-subnet → Click on Save Association.

Now you can see that your Private subnet is associated through our explicit subnet association.

---

## Step 6: Create Security Groups

### Public SG

VPC → Security Groups → Create a security group here.

- Name: `public-sg`.
- Description: `public-sg`.
- VPC: Choose your VPC here.

**Inbound Rule**

| Type | Source |
|---|---|
| SSH | Select My IP or anywhere |

Save changes.

### Steps to Attach Created Security Group (public-sg) to VPC (my-vpc)

If you are not choosing VPC at the time of creation of security group, follow these steps:

You have created public security group under the VPC security groups, not under EC2 security groups. So it was not directly reflected at the EC2 instance security group. Then you must attach to VPC. For that follow the below steps.

VPC → Security Groups → Click on public security group ID → VPC-associations-new tab → Click on Associate VPC → Select here `my-vpc` → Click Associate VPC.

### Create Private SG

- Name: `private-sg`.
- Description: `private-sg`.
- VPC: Choose your VPC here.

**Inbound Rule**

| Type | Source |
|---|---|
| SSH | Select Custom → Select public-sg (on search symbol:) |

Select EC2 instance security group here.

### Steps to Attach Created Security Group (private-sg) to VPC (my-vpc)

If you are not choosing VPC at the time of creation of security group, follow these steps:

You have created public security group under the VPC security groups, not under EC2 security groups. So it was not directly reflected at the EC2 instance security group. Then you must attach to VPC. For that follow the below steps.

VPC → Security Groups → Click on private security group ID → VPC-associations-new tab → Click on Associate VPC → Select here `my-vpc` → Click Associate VPC.

If you create security group at EC2, don't need steps for attach security group to VPC.

Or at the time of security group under VPC, if you choose VPC: your VPC, don't need the steps to attach created security group to VPC.

---

## Step 7: Launch EC2 Instances

### Public EC2 Instance

- Name: `Baton-server` or `test-ec2-public-sub-instance`.
- AMI: Amazon Linux.
- Key pair: Existing key (my key is `amazonkey.pem` saved under Downloads folder).

**Network Settings: Click on Edit**

- VPC: `my-vpc` (select your VPC here).
- Subnet: Select `public-subnet-1a` here.
- Auto-assign Public IP: Enable (because it has internet).
- SG: `public-sg`.

Click on Launch Instance.

### Launch Private EC2 Instance

- Name: `Baton-server-private`.
- AMI: Amazon Linux.
- Key pair: Existing key.

**Network**

- VPC: `my-vpc`.
- Subnet: Select `private-subnet` here.
- Auto-assign Public IP: Disable.
- SG: `private-sg`.
- Click on Launch Instance.

---

## Step 8: Connect to EC2 Instances

### Public Instance

Copy the public IP of public EC2 instance.

Click on public EC2 instance ID → Click on Connect → Click on SSH Client tab and observe the example.

From Git Bash:

```bash
ssh -i Downloads/amazonkey.pem ec2-user@<public-ip>
```

```bash
sudo -i
```

### Try to Connect Private Server or Instance Directly (Using Public EC2 as a Bastion)

In the AWS Console → Select private instance → Click on Connect → SSH Client tab → Example:

```bash
ssh -i "amazonkey.pem" ec2-user@private-ip
```

Copy the command.

Go to Git Bash of public EC2 instance server.

Paste it here.

```bash
ssh -i "amazonkey.pem" ec2-user@private-ip
```

You will get the error (permission denied).

List all items to check whether PEM key is created or not.

```bash
ls
```

Open the PEM key file.

```bash
vim amazonkey.pem
```

Hit Enter and press `i`.

Paste the amazonkey.pem content here (go to folders → Downloads → Open Amazonkey.pem → Copy the content and paste it in vim editor).

Press Esc key and press `:wq`, press Enter key.

Again run: The private IP of private server here (instance) using the below command.

```bash
ssh -i "amazonkey.pem" ec2-user@private-ip
```

Again you get the error because it doesn't have permissions.

List all in a long format.

```bash
ls -al
```

Change permissions, give only read permission.

```bash
chmod 400 amazonkey.pem
```

Connect to private server or instance.

```bash
ssh -i amazonlinux.pem ec2-user@<private-ip>
```

After running this command, you will switch to private server or instance.

<img width="940" height="424" alt="image" src="https://github.com/user-attachments/assets/2d7dc4fc-a8a5-4fe4-a160-9b283d3779e0" />


```bash
sudo -i
```

Install Git.

```bash
yum install git -y
```

```bash
git --version
```

Here you installed Git in the private server. But generally private server has no internet but NAT Gateway provided internet from the public subnet.

---

## Step 9: NAT Gateway Test

On private EC2:

### Disable NAT Route (Simulate No Internet)

Go to Route Tables → Select `private-rt` → Edit Routes → Remove NAT rule → Save Changes.

Go to Git Bash and again try to install HTTPD.

```bash
yum install httpd -y
```

It fails, because no internet. (I disabled the NAT Gateway so there is no internet here.)

### Re-enable NAT Route

Add NAT back in private route table → Edit Routes → Add Route.

- Destination: `0.0.0.0/0` (All traffic).
- Target: NAT Gateway → Select `myvpc-nat`.
- Save Changes.

Go back to Git Bash and run the same command now.

```bash
yum install httpd -y
```

Now it works.

---

# Part 2 – VPC Endpoints

## Step 10: Install & Configure AWS CLI

On private EC2:

### Download & Install AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

```bash
unzip awscliv2.zip
```

```bash
sudo ./aws/install
```

Press Enter key.

Check version.

```bash
aws --version
```

Location saved AWS is under:

```text
/usr/local/bin/aws
```

---

## Step 11: Create IAM User & Access Keys

### Steps to Create IAM User

IAM → Users → Create User.

- Name: `test-admin`.
- Just click on Next.
- Permissions Options: Attach Policies directly.
- Permissions: `AdministratorAccess`.
- Click on Next.
- Click on Create User.

### Steps to Create Access Key

Select the created user → Click on created user → Click on Security Credentials tab → Click on Create access key.

- Use case: Choose Command line Interface (CLI).
- Confirmation: Check the checkbox for understanding.
- Click on Next.
- Description tag value: `testadminkeys`.
- Click on Create access key button.

Access Keys are created.

### Steps to Configure AWS CLI on Private EC2

Now go to Git Bash.

```bash
aws configure
```

Provide the following values:

- AWS Access Key ID: Paste Access Key here (copy from AWS created access key).
- AWS Secret Access Key: Paste it here.
- Default region name: `us-east-1` (give here your VPC region).
- Default Output format: `json`.

---

## Step 12: Test S3 Access

Create bucket.

```bash
/usr/local/bin/aws s3 mb s3://testbkt2611553 --region eu-central-1
```

Go to AWS Console and check whether the S3 bucket created or not under S3 general buckets.

---

## Step 13: Steps to Create IAM Role for EC2

It's not recommended to store access keys and secret keys saved in the laptop. It's not secure. So create a role.

### Create IAM Role

1. IAM → Roles → Create Role.

   **Trusted Entity Type:** AWS Service.

   - Use Case: Service or use case: Select EC2.
   - Click on Next.
   - Permissions: `AmazonS3FullAccess`.
   - Click on Next.
   - Name: `s3-admin-role`.
   - Click on Create a role button.

### Steps to Attach Role to Private EC2 Instance

EC2 → Select Private-server → Actions → Security → Modify IAM role → Choose your created IAM Role here (`s3-admin-role`) → Click on Update IAM Role button.

After attaching this, go to Git Bash and check the role is working or not.

### Test from Git Bash

```bash
/usr/local/bin/aws s3 rb s3://testbkt2611553 --region eu-central-1
```

It removes the bucket.

Or:

```bash
/usr/local/bin/aws s3 rb s3://testbkt765 --force
```

Go to AWS Console → S3 and confirm the bucket is deleted.

### Remove the NAT Entry

Later remove the NAT Entry now follow the below steps in the AWS Console:

Go to VPC → Route Tables → Select `private-rt` → Routes → Edit Route → Remove the NAT-related route → Save Changes.

Go to Git Bash and check again.

```bash
/usr/local/bin/aws s3 ls
```

No output because private subnet has no NAT, so no internet access.

It's not working because NAT entry is not in private-rt (private route table).

---

## Step 14: Steps for Creation of Endpoint

1. VPC → Endpoints → Create Endpoint.

   - Name: `my-s3-endpoint`.
   - Type: AWS Services.
   - Services: Search for S3 here: Select Gateway here.
   - VPC: Select your `my-vpc`.
   - Route tables: `private-rt`, `public-rt` (select your private route table and public route table here).
   - Tags:
     - Key: `Name`
     - Value: `my-s3-endpoint`.
   - Create Endpoint.

When status changed to Attached from Pending, then check it in Git Bash.

```bash
/usr/local/bin/aws s3 ls
```

You can see list of buckets here. It works even without NAT using endpoint.

### Remove the Endpoint Connection

Let's remove the endpoint connection.

Go to VPC → Endpoints → Select your endpoint → Actions → Delete and check it again.

```bash
/usr/local/bin/aws s3 ls
```

It's not working now because no internet connection now.

Press Ctrl and Z.

---

## Step 15: Clean Up / Deletion Process

1. Terminate EC2 instances.
2. Delete Endpoint.
3. Delete NAT Gateway (wait for “deleted” state).
4. VPC → Elastic IPs → Select your EIP → Actions → Release Elastic IP.
5. VPC → Select your VPC → Actions → Delete.
6. Delete IAM User: IAM → Your created user → Delete.
7. Delete IAM Role: IAM → Roles → `s3-admin-role` (your role name) → Click on Delete.

---

# Part 3 – Additional VPC Reference Notes
<img width="940" height="574" alt="image" src="https://github.com/user-attachments/assets/5e4acf7a-52d9-48a9-90b5-9e78537ac614" />

## Boston Host
<img width="940" height="607" alt="image" src="https://github.com/user-attachments/assets/555edb77-f95b-4607-81f1-cfa5706dca01" />

2nd pic for Boston host.

### Video References

**How to setup VPC, Public, Private Subnet, NAT, Internet Gateway, Route Table?**

https://www.youtube.com/watch?v=43tIX7901Gs&list=PL7iMyoQPMtAN4xl6oWzafqJebfay7K8KP&index=6

**Bostonhost:**

https://www.youtube.com/watch?v=pI6glWVEkcY&list=PL7iMyoQPMtAN4xl6oWzafqJebfay7K8KP&index=6

https://www.youtube.com/watch?v=ydxEeVAqVdo

---

## Why IAM Role?

- Access keys are unsafe and can be stolen.
- IAM Role gives temporary, automatic credentials.
- No need to store keys on EC2.
- This is the secure AWS-recommended way.

## Why VPC Endpoint?

- VPC Endpoint allows EC2 in a private subnet to reach S3 without internet.
- It creates a private connection inside AWS.
- No NAT required, so it saves money.
- More secure because traffic never goes to the public internet.
