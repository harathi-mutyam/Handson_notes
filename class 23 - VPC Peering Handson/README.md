# VPC Peering – Hands-on Practical Notes

## VPC Peering Handson
<img width="939" height="1253" alt="image" src="https://github.com/user-attachments/assets/77c4119f-86c5-48cf-8879-cb89fd610dbb" />
<img width="939" height="1253" alt="image" src="https://github.com/user-attachments/assets/bf17dc31-eb6f-48bb-9311-350383d6bda5" />
<img width="939" height="1253" alt="image" src="https://github.com/user-attachments/assets/4ecb0db2-5bea-441a-bedd-433d317bbf93" />

**Note:** Create security group for private server only in 2nd VPC add in inbound rule:

## 1. VPC PEERING BASICS (VERY SIMPLE)

### VPC Peering rules

- Each VPC CIDR must be unique
- Peering can be:
  - Same region – same account
  - Same region – different accounts
  - Different region – same account
  - Different region – different accounts

You are doing Mumbai region ↔ Ireland region peering

---

## 2. SETUP IN Frankfurt REGION

### Step 1: Create VPC

- Name : frank-vpc Example CIDR: 172.20.0.0/16

### Step 2: Create Internet Gateway (IGW)

- Attach IGW to your VPC

### Step 3: Create Subnets

- Public Subnet : name : frank-pub-subnet ,subnet CIDR : 172.20.1.0/24
- Private Subnet: frank-priv-subnet ,subnet CIDR : 172.20.2.0/24

### Step 4: NAT Gateway

- Allocate or create Elastic IP: Kay: Name Value : frank-EIP
- Create NAT gateway in Public Subnet: provide name:frank-Nat, choose your VPC(if availability mode is regional),availability mode : Zonal ,subnet : public-frank-sub(select public subnet group whatever you created here) Type:public, select Elastic IP

### Step 5: Route Tables

**Public Route Table:**

name: frank-pub-RT , vpc : Frankfurt-vpc(your vpc)

- Route 0.0.0.0/0 → Internet Gateway → select ur IGW-frankfurt-vpc here
- Associate Public Subnet → select : frank-pub-subnet(public subnet here)

**Private Route Table:**

name: frank-priv-RT , vpc : Frankfurt-vpc(your vpc)

- Route 0.0.0.0/0 → NAT Gateway → select ur frank-Nat here
- Associate Private Subnet) → select : frank-priv-subnet

### Step 6: Security Group

**Public server security group:** name: frank-pub-SG, vpc: select ur Vpc

Allow:

- SSH (22) for Linux , MyIP

**Private server Security group:** name: frank-priv-SG, vpc: select ur Vpc

Allow:

- SSH (22) ,custom ,attach public server security group here

### Step 7: Create EC2 Servers

Create one key for public server and another key for private server in this region

- Bastion public Server →name : frank-bastion-server, In Public Subnet(select ur public subnet) ,Auto assign public ip:enable,SG:frank-pub-SG
- Private Server → In Private Subnet→name:frnk-priv-server,in private subnet(select frank-priv-subnet),sg: frank-priv-SG

### Step 8: Connect

- You first connect to Bastion Server using your .pem
- From Bastion → connect to Private server

(using private key copied to Bastion)

Follow below commands

**Syntax:**

```bash
scp -i <publicserverkeyname> <privateserverkeyname> ec2-user(remote user for amazon linux)@<publicip address of public server(remote host)>:/<remote-path>/
```

```bash
harathi@HARATHI_HOME MINGW64 ~
$ scp -i Downloads/web-pub-key.pem Downloads/private-key.pem ec2-user@3.72.6.240:/home/ec2-user/
```

```bash
#copy the private key from your local machine to the EC2 instance:
harathi@HARATHI_HOME MINGW64 ~
$ ssh -i Downloads/web-pub-key.pem ec2-user@3.72.6.240
```

```bash
# connect to the public bastion server ec2 instance

[ec2-user@ip-172-20-1-32 ~]$ ssh -i "private-key.pem" ec2-user@172.20.2.21
```

```bash
# connect to the private server from public ec2 instance u will get error bez it doesn’t have permissions

[ec2-user@ip-172-20-1-32 ~]$ chmod 400 private-key.pem
```

```bash
#chnage the permissions of private key file

[ec2-user@ip-172-20-1-32 ~]$ ssh -i "private-key.pem" ec2-user@172.20.2.21
```

```bash
#connect to the private server from public ec2 instance.its connected now
[ec2-user@ip-172-20-2-21 ~]
```

```text
#now u r in the private server
```

---

## 3. SETUP IN IRELAND REGION

(Same steps as frankfurt)

### Step 1–7: Same Setup

- Create VPC → Example CIDR: 172.22.0.0/16
- Create IGW and attach to VPC
- Create Public + Private subnets
- Create EIP and Create NAT
- Setup public and private Route tables
- Create public and private security groups same as Frankfurt region
- Create Private instance (choose (Ireland-private-subnet)private subnet here) with one key here(ireland.pem)

You now have:

| Region | VPC CIDR | Servers |
|---|---|---|
| Frankfurt | 172.20.0.0/16 | Bastion + Private |
| Ireland | 172.22.0.0/16 | Private |

---

## 4. TEST CONNECTIVITY (Before Peering)

From Frankfurt Private server → try connecting to Ireland Private server.

❌ It will NOT work

Because:

- No peering connection
- No security group rules
- No route table entries

---

## 5. CREATE VPC PEERING (Frankfurt ↔ Ireland)

### Step 1: Create peering from Mumbai

AWS Console → VPC → Peering

- Create Peering Connection
- Requester: Frankfurt VPC ID
- Accepter: Ireland VPC ID

**Steps:**

- Peering Name : frankfurt-nv-peering
- Requester (Your current region - frankfurt)
- VPC ID: frank-vpc (select ur vpc)
- Account : my account (same account)
- Region : choose another region
- VPC ID: Select: eu-west-1 (ireland)
- Peer VPC ID(VPC ID (Accepter)): Paste the VPC ID of u created (created in ireland)

Click Create Peering Connection

### Step 2: Accept peering in Ireland

- Go to Ireland VPC Console → Peering
- Select request→ Actions → Accept

Now peering = Active

---

## 6. MODIFY ROUTE TABLES (VERY IMPORTANT)

### Frankfurt Private RT

Add route:

- Destination: Ireland VPC CIDR 172.22.0.0/16
- Target: Peering Connection select peeringid here

### Ireland Private RT

Add route:

- Destination: Frankfurt VPC CIDR 172.20.0.0/16
- Target: Peering Connection select peering id here

✔️ Now routing is done.

---

## 7. UPDATE SECURITY GROUPS

### In Frankfurt Private Server SG

Add inbound:

- Custom SSH
- Source: Ireland VPC CIDR 172.22.0.0/16

### In Ireland Private Server SG

Add inbound:

- Custom SSH
- Source: frankfurt VPC CIDR 172.20.0.0/16

✔️ Now both VPCs are allowed to talk.

---

## 8. CONNECT THROUGH first region private SERVER to irland region private server

On frankfurt private server in git bash

```bash
[ec2-user@ip-172-20-2-21 ~]$ vim ireland.pem
```

```bash
#create a samename.pem file from the irland region here.go to downloads copy the content of irland.pem and paste it in vim editor and save it
```

```bash
[ec2-user@ip-172-20-2-21 ~]$ chmod 400 ireland.pem
```

```bash
#change the permissions
[ec2-user@ip-172-20-2-21 ~]$ ssh -i "ireland.pem" ec2-user@172.22.2.43
```

```bash
#private server address of irland region
[ec2-user@ip-172-22-2-43~]
```

✔️ Now you are inside the Ireland private server from frankfurt private server.

Choose the route table for nvpeer-VPC (private/public whichever you want to allow communication)
