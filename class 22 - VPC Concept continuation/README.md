# AWS VPC – High Availability, Load Balancer, VPC Endpoints and VPC Peering Hands-on

## 26/11/2025 – DevOps 26

# Part 1 – VPC Concept Continuation

## How to Create a VPC with High Availability

- Subnets must be placed in the minimum 2 Availability Zones.
- AZ1: Public subnet, private subnet.
- AZ2: Public subnet and private subnet.
- Host website from the private server.
- We are providing the internet to private server via load balancer.
- One more security group for load balancer.

**Region:** Mumbai `ap-south-1`

---

## Step 1: Create a VPC

1. Go to VPC Console → Create VPC.

2. VPC Settings:
   - Choose VPC only.
   - Name: `my-web-vpc`
   - IPv4 CIDR block: Choose IPv4 CIDR Manual Input.
   - CIDR: `172.20.0.0/16` (specify the IP range here).
   - Tenancy: Choose Default.
   - Tag:
     - Key: `Name`
     - Value: `my-vpc`
   - Leave all other options as default.

3. Click Create VPC.

Go to Your VPC and observe VPC created or not.

---

## Step 2: Create and Attach an Internet Gateway

- Go to Internet Gateways → Create Internet Gateway.
  - Name: `my-igw` or `IGV-test`.
- Click Create Internet Gateway.

Go to Internet Gateways and check whether your Internet Gateway has been created or not.

Select your Internet Gateway; you will see that its state is Detached.

Now click on your Internet Gateway ID, then go to Actions.

- Click Actions → Attach to VPC → Available VPCs: Select `my-vpc` → Click on Attach Internet Gateway.

Now you can observe that the state has changed to Attached.

---

## Step 3: Create Subnets

Create 2 public subnets and 2 private subnets here.

Go to VPC → Click on Subnets → Create Subnet.

- VPC ID: Choose your MY-VPC here.

### Public Subnet 1

- Subnet Name: Provide `web-public-subnet1`.
- Availability Zone: `ap-south-1a`.
- VPC CIDR: `172.20.0.0/16`.
- Subnet CIDR: `172.20.1.0/24`.
- Tag:
  - Key: `Name`
  - Value: `web-public-subnet1`
- Click Add Subnet.

### Public Subnet 2

- Subnet Name: Provide `web-public-subnet2`.
- Availability Zone: `ap-south-1b`.
- VPC CIDR: `172.20.0.0/16`.
- Subnet CIDR: `172.20.2.0/24`.
- Tag:
  - Key: `Name`
  - Value: `web-public-subnet2`
- Click Add Subnet.

### Private Subnet 1

- Name: `private-subnet1`.
- Availability Zone: `ap-south-1a`.
- VPC CIDR: `172.20.0.0/16`.
- Subnet CIDR: `192.168.3.0/24`.
- Tag:
  - Key: `Name`
  - Value: `private-subnet1`
- Click Add Subnet.

### Private Subnet 2

- Name: `private-subnet2`.
- Availability Zone: `ap-south-1b`.
- VPC CIDR: `172.20.0.0/16`.
- Subnet CIDR: `172.20.4.0/24`.
- Tag:
  - Key: `Name`
  - Value: `private-subnet2`

Click Create Subnet.

---

## Step 4: Create NAT Gateway & Route Tables

### 1. Create Elastic IP

- VPC → Elastic IPs → Allocate Elastic IP address.
- Network Border Group: `ap-south-1`.
- Tag:
  - Key = `Name`
  - Value = `EIP-Nat`
- Click Allocate.

You can observe the Elastic IP address was created.

### 2. Create NAT Gateway

- Go to NAT Gateways → Create NAT Gateway.
  - Name: `NAT-test-vpc-private`.
  - Availability Mode: Choose Zonal.
  - Subnet: Choose one public subnet here (either one `web-public-subnet1` or 2) here.
  - Connectivity Type: Public (because NAT Gateway was created in the public subnet for private one).
  - Elastic IP: Select the EIP created above (`EIP-Nat`).
- Click Create NAT Gateway.

Wait until state changed to Available.

### 3. Create Route Tables

Don't use the default route table here.

Create 2 route tables.

#### Steps to Create Public Route Table

Route tables → Create a Route table.

- Name: `public-rt`.
- VPC: Choose your VPC (`my-vpc`).
- Tag:
  - Key: `Name`
  - Value: `public-rt`
- Click on Create a route table.

Go to Routes tab → Edit Routes → Add Route.

1. Destination: `0.0.0.0/0`
2. Target: Select Internet Gateway → Then select `my-igw` (your Internet Gateway here).
3. Click on Save Changes.

Click on Subnet associations tab → Edit Subnet association → Select your public-subnets (`web-public-subnet1`, `web-public-subnet2`) → Click on Save Association.

#### Steps to Create Private Route Table

Route tables → Create a Route table.

- Name: `private-rt`.
- VPC: `my-vpc` (choose your VPC here).
- Tag:
  - Key: `Name`
  - Value: `private-rt`
- Click on Create a route table.

1. Routes → Edit Routes → Add Route.
   - Destination: `0.0.0.0/0` (All traffic).
   - Target: NAT Gateway → Select `NAT-test-vpc-private`.

2. Click on Subnet associations tab → Edit Subnet association → Select your private-subnets (`private-subnet2`, `private-subnet1`) → Click on Save Association.

---

## Step 5: Create 2 Key Pairs for Public and Private Servers

Go to EC2 → Key pairs → Create key pair.

- Create Public server key: `web-pub-key` (public-keypair).
- Create Private server Key: `web-private-key` (private-keypair).

---

## Step 6: Create Security Groups

### Public SG

VPC → Security → Security Groups → Create a security group here.

- Name: `web-public-sg`.
- Description: `web-public-sg`.
- VPC: Choose your VPC here.

**Inbound Rule**

| Type | Source |
|---|---|
| SSH | Select My IP |

Click on Create Security Group button.

### Create Load Balancer SG

- Name: `web-ELB-sg`.
- Description: `web-ELB-sg`.
- VPC: Choose your VPC here.

**Inbound Rules**

| Type | Port Range | Source |
|---|---:|---|
| Custom TCP | 80 | Anywhere IPv4 |
| Custom TCP | 80 | Anywhere IPv6 |

### Create Private SG

- Name: `web-private-sg`.
- Description: `private-sg`.
- VPC: Choose your VPC here.

**Inbound Rules**

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Select Custom → Select `web-public-sg` (select EC2 instance security group here) |
| Custom TCP | 80 | Select Custom → `web-ELB-sg` (load balancer security group here) |

Click on Create Security Group button.

---

## Step 7: Launch EC2 Instances

### Public EC2 Instance

- Name: `public-server`.
- AMI: Amazon Linux.
- Key pair: `web-pub-key`.

**Network Settings: Click on Edit**

- VPC: `my-vpc` (select your VPC here).
- Subnet: Select `public-subnet2` (either one public subnet) here.
- Auto-assign Public IP: Enable (because it is internet).
- SG: `web-public-sg`.

Click on Launch Instance.

### Launch Private EC2 Instance

- Name: `private-server`.
- AMI: Amazon Linux.
- Key pair: Existing key.

**Network**

- VPC: `my-vpc`.
- Subnet: Select one private-subnet here.
- Auto-assign Public IP: Disable.
- SG: `web-private-sg`.
- Click on Launch Instance.

---

## Step 8: Connect to EC2 Instances

Copy the public IP address of public server → Go to Git Bash.

### Copy Private Key to Public Server

Steps to connect EC2 instance:

```bash id="7h0xk1"
scp -i Downloads/web-pub-key.pem Downloads/web-priv-key.pem ec2-user@<public-server-public-ip>:/home/ec2-user/
```

Copy private key to public server.

Example:

```bash id="4a9xq8"
scp -i Downloads/public-keypair.pem Downloads/private-keypair.pem ec2-user@3.122.61.49:/home/ec2-user/
```

Hit Enter key.

```text id="j0p5sw"
yes
```

### Connect to Public Server

```bash id="x8f4u2"
ssh -i Downloads/web-pub-key.pem ec2-user@publicip
```

It was connected public subnet2 (`ec2-user@ip-172-20-2-155`).

List files.

```bash id="t8b0vp"
ls
```

Private key has copied.

```bash id="x3g7m9"
pwd
```

Shows here `/home/ec2-user`.

### Connect to Private Server

Copy the SSH client command:

In the AWS Console → Select private instance → Click on Connect → SSH Client tab → Example:

```bash id="k9q2wy"
ssh -i "web-priv-key.pem" ec2-user@privateip
```

Copy the command.

Go to Git Bash of public EC2 instance server.

Paste command here.

```bash id="f4v6z1"
ssh -i "web-priv-key.pem" ec2-user@privateip
```

You will get the error (permission denied).

Change permissions.

```bash id="c5m8x3"
chmod 400 web-priv-key.pem
```

Connect to the private server.

```bash id="u2k7p9"
ssh -i "web-priv-key.pem" ec2-user@privateip
```

SSH to the private server (`ec2-user@ip-172-20-4-209`), connected to private server.

Become root.

```bash id="v6n1r4"
sudo -i
```

Install HTTPD, unzip and wget.

```bash id="b3x8q5"
yum install httpd unzip wget -y
```

Start HTTPD.

```bash id="m9k2f7"
systemctl start httpd
```

Enable HTTPD.

```bash id="q4w7e2"
systemctl enable httpd
```

Go to tooplate.com → Select any one → Right click → Inspect → Network tab → Download → Copy the zip file URL.

Download the ZIP file.

```bash id="r8y3t6"
wget <zip-url>
```

Unzip filename.

```bash id="e5u1j9"
unzip filename.zip
```

List files.

```bash id="a7d4k2"
ls
```

Copy files to the web directory.

```bash id="p6z9x3"
cp -r filename/* /var/www/html/
```

```bash id="w2f5h8"
ls /var/www/html
```

Now you can't access from the browser.

CREATE A LOAD BALANCER. Follow below steps:

Target group: Choose your target group here.

Wait until load balancer state to available.

---

## Step 9: Create Target Group

1. EC2 → Click Target Groups.
2. Click Create target group.
3. Choose Target type (e.g., Instances).
4. Enter a Name: `web-tg`.
5. VPC: Choose your VPC.
6. Set Health check settings (or keep default).
7. Click Next.
8. Available instances: Private server instance and click Include as pending below.
9. Click Next.
10. Click Create target group.

---

## Step 10: Create Application Load Balancer (ALB)

### Steps to Create an Application Load Balancer (ALB)

#### 1. Navigate to Load Balancers

Go to EC2 → Load Balancers → Create → Application Load Balancer.

#### 2. Specify Basic Configuration

- Name: `web-alb`.
- Scheme: Internet-facing.
- VPC: Choose your VPC.

#### 3. Select Subnets

Choose at least two public subnets only (created by us) in different Availability Zones. (Do not select private subnets here.)

#### 4. Configure Security Groups

`web-alb-sg` here.

#### 5. Configure Listener

- Protocol: HTTP.
- Port: `80`.

#### 6. Configure Target Group

- Select your existing target group: `web-tg`.
- Target type: Instances.
- Port: `80`.

#### 7. Create Load Balancer

Click Create Load Balancer to finalize setup.

Wait until the state changes to available.

Click on created ALB and copy the DNS name.

Go to VPC → Select your VPC → Actions → Edit VPC settings → (Check the checkbox to) Enable DNS name hostnames → Save Changes.

Go to browser → Paste the DNS name on browser and test it.

---

# Part 2 – VPC Endpoints Concept

## Step 11: Install AWS CLI on Private EC2

Go to Git Bash.

Install AWS CLI on Private EC2.

```bash id="n7c3v5"
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

```bash id="x4m8q2"
unzip awscliv2.zip
```

```bash id="j6p2r9"
sudo ./aws/install
```

Press Enter.

```bash id="f8w3z1"
aws --version
```

Next, I ran the following AWS CLI commands: after attaching the role to private server instance.

```bash id="k5y1v7"
/usr/local/bin/aws s3 mb s3://testbkt2711621 --region eu-central-1
```

```bash id="p9x4m2"
/usr/local/bin/aws s3 ls
```

After I got the above error DNS name in the web browser also not worked. Additionally, I added an inbound rule to the security group associated with the ALB (Application Load Balancer) to allow all HTTP traffic. I then checked the DNS name in the browser or copied and pasted the DNS name into the browser to test the connection.

---

## Step 12: Use IAM Role to Access EC2

### First Create IAM Role

IAM → Roles → Create Role → Select EC2 → Permissions: `AmazonS3FullAccess` → Name: `s3-admin-role`.

### Attach Role to EC2 Instance

EC2 → Private instance → Actions → Security → Modify IAM Role → Choose your created IAM Role here (`s3-admin-role`) → Click on Update IAM Role button.

### Test in Git Bash

```bash id="z2q6w4"
/usr/local/bin/aws s3 mb s3://testbkt2611553 --region ap-south-1
```

```bash id="a3m7n5"
/usr/local/bin/aws s3 ls
```

---

## Step 13: Remove the NAT Entry

Later remove the NAT Entry now follow the below steps in the AWS Console:

Go to ap-south-1 (your region) → VPC → Route Tables → Select private route (`private-rt`) → Routes → Edit Route → Remove the NAT-related route → Save Changes.

Go to Git Bash and check again.

```bash id="v4p8y1"
/usr/local/bin/aws s3 ls
```

It's not working because NAT entry is not in private-rt (private route table).

---

## Step 14: Create VPC Endpoint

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

When status changed to Available from Pending, then check it in Git Bash.

```bash id="c7y2m8"
/usr/local/bin/aws s3 ls
```

You can see list of buckets here. It works even without NAT using endpoint.

### Remove the Endpoint Connection

Let's remove the endpoint connection.

Go to VPC → Endpoints → Select your endpoint → Actions → Delete and check it again in Git Bash.

```bash id="h1k6q9"
/usr/local/bin/aws s3 ls
```

It's not working now because no internet connection now.

Press Ctrl and Z.

---

## Notes

- With NAT gateway, the private server can access S3 through the internet.
- Without NAT, S3 access fails even if the server has full S3 IAM permissions.
- With an S3 VPC Endpoint, the private server can access S3 without NAT or internet.

---

## Deletion Process

To avoid charges:

1. Delete VPC endpoint.
2. Delete VPC peering.
3. Delete NAT gateway (wait for deleted state).
4. Delete ALB.
5. Delete Target Group.
6. Terminate EC2 instances.
7. Delete Keypairs.
8. Delete IAM Role.
9. Release Elastic IP.
10. Delete both VPCs (in Mumbai region and US region).

---

# Part 3 – VPC Peering Hands-on

## VPC Peering Hands-on

### Note

Create security group for private server only in 2nd VPC add in inbound rule:

---
<img width="939" height="1253" alt="image" src="https://github.com/user-attachments/assets/1c15fe03-7a86-4b7f-8462-62c4c56bdb11" />
<img width="939" height="1253" alt="image" src="https://github.com/user-attachments/assets/af86f2ec-ed1f-45fc-bcca-41b639f7bfa9" />
<img width="939" height="1253" alt="image" src="https://github.com/user-attachments/assets/ed9aa6b2-f772-4a84-a2a7-45987a4a8245" />

## 1. VPC Peering Basics (Very Simple)

### VPC Peering Rules

- Each VPC CIDR must be unique.
- Peering can be:
  - Same region – same account.
  - Same region – different accounts.
  - Different region – same account.
  - Different region – different accounts.

You are doing Mumbai region ↔ Ireland region peering.

---

## 2. Setup in Frankfurt Region

### Step 1: Create VPC

- Name: `frank-vpc`.
- Example CIDR: `172.20.0.0/16`.

### Step 2: Create Internet Gateway (IGW)

- Attach IGW to your VPC.

### Step 3: Create Subnets

- Public Subnet:
  - Name: `frank-pub-subnet`
  - Subnet CIDR: `172.20.1.0/24`
- Private Subnet:
  - Name: `frank-priv-subnet`
  - Subnet CIDR: `172.20.2.0/24`

### Step 4: NAT Gateway

- Allocate or create Elastic IP:
  - Key: `Name`
  - Value: `frank-EIP`
- Create NAT gateway in Public Subnet:
  - Provide name: `frank-Nat`.
  - Choose your VPC (if availability mode is regional).
  - Availability mode: Zonal.
  - Subnet: Public-frank-sub (select public subnet group whatever you created here).
  - Type: Public.
  - Select Elastic IP.

### Step 5: Route Tables

**Public Route Table**

- Name: `frank-pub-RT`.
- VPC: Frankfurt-vpc (your VPC).
- Route `0.0.0.0/0` → Internet Gateway → Select your IGW-frankfurt-vpc here.
- Associate Public Subnet → Select: `frank-pub-subnet` (public subnet here).

**Private Route Table**

- Name: `frank-priv-RT`.
- VPC: Frankfurt-vpc (your VPC).
- Route `0.0.0.0/0` → NAT Gateway → Select your `frank-Nat` here.
- Associate Private Subnet → Select: `frank-priv-subnet`.

### Step 6: Security Group

**Public server security group**

- Name: `frank-pub-SG`.
- VPC: Select your VPC.

Allow:

- SSH (22) for Linux, MyIP.

**Private server Security group**

- Name: `frank-priv-SG`.
- VPC: Select your VPC.

Allow:

- SSH (22), Custom, attach public server security group here.

### Step 7: Create EC2 Servers

Create one key for public server and another key for private server in this region.

**Bastion public Server**

- Name: `frank-bastion-server`.
- In Public Subnet (select your public subnet).
- Auto assign public IP: Enable.
- SG: `frank-pub-SG`.

**Private Server**

- In Private Subnet.
- Name: `frnk-priv-server`.
- In private subnet (select `frank-priv-subnet`).
- SG: `frank-priv-SG`.

### Step 8: Connect

- You first connect to Bastion Server using your `.pem`.
- From Bastion → Connect to Private server.
- (Using private key copied to Bastion.)

Follow below commands.

**Syntax**

```bash id="d8f2m6"
scp -i <publicserverkeyname> <privateserverkeyname> ec2-user@<publicip-address-of-public-server>:/<remote-path>/
```

Copy the private key from your local machine to the EC2 instance.

```bash id="r4w9x2"
scp -i Downloads/web-pub-key.pem Downloads/private-key.pem ec2-user@3.72.6.240:/home/ec2-user/
```

Connect to the public bastion server EC2 instance.

```bash id="y5k3p8"
ssh -i Downloads/web-pub-key.pem ec2-user@3.72.6.240
```

Connect to the private server from public EC2 instance. You will get error because it doesn't have permissions.

```bash id="f6v1z4"
ssh -i "private-key.pem" ec2-user@172.20.2.21
```

Change the permissions of private key file.

```bash id="w3j8q5"
chmod 400 private-key.pem
```

Connect to the private server from public EC2 instance.

```bash id="m2n7c9"
ssh -i "private-key.pem" ec2-user@172.20.2.21
```

It's connected now.

```text id="x7p4b1"
[ec2-user@ip-172-20-2-21 ~]
```

Now you are in the private server.

---

## 3. Setup in Ireland Region

(Same steps as Frankfurt)

### Step 1–7: Same Setup

- Create VPC → Example CIDR: `172.22.0.0/16`.
- Create IGW and attach to VPC.
- Create Public + Private subnets.
- Create EIP and Create NAT.
- Setup public and private Route tables.
- Create public and private security groups same as Frankfurt region.
- Create Private instance (choose Ireland-private-subnet private subnet here) with one key here (`ireland.pem`).

You now have:

| Region | VPC CIDR | Servers |
|---|---|---|
| Frankfurt | 172.20.0.0/16 | Bastion + Private |
| Ireland | 172.22.0.0/16 | Private |

---

## 4. Test Connectivity (Before Peering)

From Frankfurt Private server → Try connecting to Ireland Private server.

It will NOT work.

Because:

- No peering connection.
- No security group rules.
- No route table entries.

---

## 5. Create VPC Peering (Frankfurt ↔ Ireland)

### Step 1: Create Peering from Mumbai

AWS Console → VPC → Peering.

- Create Peering Connection.
- Requester: Frankfurt VPC ID.
- Accepter: Ireland VPC ID.

### Steps

- Peering Name: `frankfurt-nv-peering`.
- Requester (Your current region - Frankfurt).
- VPC ID: `frank-vpc` (select your VPC).
- Account: My account (same account).
- Region: Choose another region.
- VPC ID: Select `eu-west-1` (Ireland).
- Peer VPC ID (VPC ID (Accepter)): Paste the VPC ID of you created (created in Ireland).

Click Create Peering Connection.

### Step 2: Accept Peering in Ireland

- Go to Ireland VPC Console → Peering.
- Select request → Actions → Accept.

Now peering = Active.

---

## 6. Modify Route Tables (Very Important)

### Frankfurt Private RT

Add route:

- Destination: Ireland VPC CIDR `172.22.0.0/16`.
- Target: Peering Connection, select peering ID here.

### Ireland Private RT

Add route:

- Destination: Frankfurt VPC CIDR `172.20.0.0/16`.
- Target: Peering Connection, select peering ID here.

Now routing is done.

---

## 7. Update Security Groups

### In Frankfurt Private Server SG

Add inbound:

- Custom SSH.
- Source: Ireland VPC CIDR `172.22.0.0/16`.

### In Ireland Private Server SG

Add inbound:

- Custom SSH.
- Source: Frankfurt VPC CIDR `172.20.0.0/16`.

Now both VPCs are allowed to talk.

---

## 8. Connect Through First Region Private Server to Ireland Region Private Server

On Frankfurt private server in Git Bash:

Create a same-name `.pem` file from the Ireland region here. Go to Downloads, copy the content of `ireland.pem` and paste it in Vim editor and save it.

```bash id="q9w3e6"
vim ireland.pem
```

Change the permissions.

```bash id="v4r8t2"
chmod 400 ireland.pem
```

Connect to the Ireland private server.

```bash id="n6x2k5"
ssh -i "ireland.pem" ec2-user@172.22.2.43
```

Private server address of Ireland region.

```text id="c3p7y1"
[ec2-user@ip-172-22-2-43~]
```

Now you are inside the Ireland private server from Frankfurt private server.

Choose the route table for nvpeer-VPC (private/public whichever you want to allow communication).
