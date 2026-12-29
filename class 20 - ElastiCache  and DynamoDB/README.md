# AWS ElastiCache and DynamoDB – Hands-on Practical Notes

# Part 1 – ElastiCache (Memcached) Setup

## Step 1: Create Security Group

Go to EC2 → Security Groups → Create security group.

- Security group name: `backend-sg` (Backend Security group)
- Description: backend cache access

### Inbound Rules

| Type | Port | Source |
|---|---:|---|
| Custom TCP | 11211 | Select EC2 instance security group |

Save the security group.

In the EC2 security group (`mycustom-sg`), add inbound rules as SSH with My IP.

---

## Step 2: Create ElastiCache (Memcached) Cluster

Go to ElastiCache → Get Started → Caches → Create cache.

### Configuration

| Setting | Value |
|---|---|
| Engine | Memcached |
| Deployment option | Node-based cluster |
| Creation method | Cluster cache |
| Location | AWS Cloud |

### Cluster Info

| Setting | Value |
|---|---|
| Cluster name | web-memcache |
| Engine version | Default |
| Port | 11211 |
| Parameter group | Default |
| Node type | cache.t3.micro |
| Number of nodes | 1 |

### Network

| Setting | Value |
|---|---|
| Network type | IPv4 |
| Subnet group | Create new |
| Name | web-sub-grp |

Leave all other settings default.

Click Next.

### Security

- Encryption in transit: Uncheck.
- Security group: Choose `backend-sg` (Remove Default).
- Maintenance window: No preference.

Click Next → Create.

---

## Step 3: Create EC2 Instance for Testing

Go to EC2 → Launch instance.

| Setting | Value |
|---|---|
| Name | cache-server |
| AMI | Amazon Linux |
| Instance type | t2.micro |
| Key pair | Select existing |
| Security group | Select your EC2 security group (mycustom-sg), not backend-sg |

Click Launch instance.

---

## Step 4: Test Connection from EC2 (Memcached)

SSH into your EC2 instance (`cache-server`).

```bash
ssh -i "your-key.pem" ec2-user@YOUR_PUBLIC_IP
```

Become root.

```bash
sudo -i
```

Install the Memcached tool.

```bash
yum install memcached -y
```

Shows version (no space between `--` and `version`).

```bash
memcached --version
```

Install Telnet.

```bash
yum install telnet -y
```

Now go to Amazon Console and check whether the status of the created cache is available or not.

If status changed from creating to available:

1. Configure endpoint.
2. Copy that configure endpoint.

Telnet: Paste the configure endpoint here, remove that last `:` symbol and give space, hit Enter.

```bash
telnet web-memcache.xxxxx.cfg.use1.cache.amazonaws.com 11211
```

Example:

```bash
telnet mycache.abc123.cfg.use1.cache.amazonaws.com 11211
```

This opens a connection to Memcached.

### Store a Key

```text
set mykey 0 60 11
```

- `mykey` → key
- `0` → flags
- `60` → TTL (60 seconds)
- `11` → value length

Type the value.

```text
Hello World
```

You will see:

```text
STORED
```

Means the value is stored.

### Retrieve the Value

```text
get mykey
```

Output:

```text
VALUE mykey 0 11
Hello World
END
```

This confirms your cache is working.

### Exit Telnet

Press `CTRL` key and `]` to exit Telnet, then type:

```text
quit
```

This exits Telnet fully.

---

## Running Notes for Practical ElastiCache (Memcached)

First create a security group or add some rules to the existing security group.

- Security group name: `backend-sg`
- Description:

### Inbound Rules

| Type | Port | Source |
|---|---:|---|
| Custom TCP | 11211 | Add EC2 instance security group here |

### Create Cache

ElastiCache → Get Started → Caches → Create cache.

**Configuration:**

- Engine: Choose Memcached.
- Deployment option: Node-based cluster.
- Creation method: Cluster cache.
- Location: Choose AWS Cloud.

**Cluster Info:**

- Name: `web-memcache`
- Engine version: Default.
- Port: `11211`
- Parameter groups: Default.
- Node type: `cache.t3.micro`
- No of nodes: `1`

**Network:**

- Network type: IPv4.
- Subnet group: Choose Create new subnet group.
- Name: `web-sub-grp`
- Leave the other things now.

Click Next.

- Encryption in transit: Uncheck.
- Security group: Choose `backend-sg`.
- Maintenance window: No preference.

Next → Create.

### Launch EC2 Instance

Later go to EC2 instances → Launch EC2 instance.

- Name: `cache-server`
- Amazon Linux.
- T2.micro.
- Key pair: Select.
- Security group: EC2-related security group.

Click on Create EC2 instance.

### Connect Using Git Bash

Go to Git Bash.

```bash
ssh Downloads/amazonkey.pem ec2-user@public-ip-of-ec2-instance
```

```bash
sudo -i
```

Now go to Amazon Console and check status of created cache.

If status changed from creating to available:

1. Configure endpoint.
2. Copy that configure endpoint.

And test connection now in Git Bash.

Install Memcached tool on your EC2 machine.

```bash
yum install memcached -y
```

```bash
memcached --version
```

Install Telnet.

```bash
yum install telnet -y
```

Telnet: Paste the configure endpoint here, remove that last `:` symbol and give space, hit Enter.

For example:

```bash
telnet mycache.abc123.cfg.use1.cache.amazonaws.com 11211
```

### Store a Key

```text
set mykey 0 60 11
```

- `mykey` → Name of the key
- `0` → Flags (metadata, usually 0)
- `60` → Time-to-live (TTL) in seconds
- `11` → Size of the value (number of bytes)

Enter the value as Hello World.

```text
Hello World
```

You will see `STORED`, means key-value pair was successfully saved.

### Retrieve the Key

```text
get mykey
```

You will see:

```text
VALUE mykey 0 11
Hello World
END
```

The value you stored is returned correctly.

Just give `CTRL` and `]` to exit from web cache.

```text
quit
```

And Enter key to exit from Telnet.

Telnet connection will be closed.

### Delete ElastiCache and EC2

Go to AWS.

Later delete the created cache:

- Select created cache.
- Actions → Delete.

Terminate the EC2 instance.

---

# Part 2 – DynamoDB Hands-on

## Step 1: Creating a DynamoDB Table

DynamoDB → Create Table.

### 1. Table Name

- Set table name to: `employees-table`

### 2. Primary Keys

| Key | Name | Type |
|---|---|---|
| Partition Key | EmployeeId | Number |
| Sort Key | EmployeePhoneNumber | Number |

### 3. Choose Custom Settings

Under Table settings → Select Customize settings.

### 4. Table Type

Choose: DynamoDB Standard.

### 5. Read and Write Capacity Settings

- Select Provisioned.
- Read Capacity: Turn OFF (no auto-scaling).
  - Set Provisioned Read Capacity Units: `1`.
- Write Capacity: Turn OFF (no auto-scaling).
  - Set Provisioned Write Capacity Units: `1`.

### 6. Secondary Indexes

Do NOT add any secondary indexes.

### 7. Encryption at Rest

- Encryption Key Management: AWS Owned Key.
- (Default, fully managed by AWS.)

### 8. Delete Protection

Uncheck "Turn on delete protection".

(This allows the table to be deleted later if needed.)

### 9. Create Table

- Click Create table.
- Wait until the table status becomes Active.

After creation of table add attributes to that table.

---

## DynamoDB – Introduction

DynamoDB is a serverless, highly available, fully managed NoSQL database that delivers single-digit millisecond performance at any scale.

You don’t manage servers, storage, clusters, or replication—AWS handles everything.

---

## DynamoDB – Running Notes

AWS → DynamoDB → Create Table.

### Table Settings

- Table name: `employees-table` (provide name here).
- Partition key: `EmployeeId`, select Number.
- Sort key – optional: `EmployeePhoneNumber`, select Number.
- Table settings: Choose Customize settings.
- Table settings: Customise settings.
- Choose table class: DynamoDB Standard.
- Read/write capacity settings: Choose Provisioned.

### Read Capacity

- Auto scaling: OFF.
- Provisioned capacity units: Give `1`.

### Write Capacity

- Auto scaling: OFF.
- Provisioned capacity units: Give `1` here.

### Secondary Indexes

Don't do anything here.

### Encryption at Rest

- Encryption key management: Choose AWS owned key.

### Delete Protection

Uncheck Turn on delete protection.

Click on Create Table.

---

## Additional Notes

Go to parameter groups → Create a parameter group → In real time.

Subnets groups are also created in real time.

Create a cloud cache with parameters group and subnets group.

---

# Part 3 – ElastiCache (Redis OSS) Setup

## Step 1: Create Security Group

Create a Security Group for Redis.

Go to EC2 → Security Groups → Create security group.

### Details

- Security group name: `redis-backend-sg`
- Description: Redis backend access.

### Inbound Rules

| Type | Port | Source |
|---|---:|---|
| Custom TCP | 6379 (Redis default port) | EC2 instance security group (your app/EC2 SG) |

Click Create Security Group.

### Modify EC2 Security Group (mycustom-sg)

In `mycustom-sg`, add inbound rules:

- SSH
  - Type: SSH
  - Port: `22`
  - Source: My IP

Save.

---

## Step 2: Create ElastiCache (Redis OSS) Cluster

Go to ElastiCache → Caches → Create cache.

### Configuration

| Setting | Value |
|---|---|
| Engine | Redis OSS |
| Deployment option | Cluster mode disabled (single primary) |
| Creation method | Cache |
| Location | AWS Cloud |

### Cluster Info

| Setting | Value |
|---|---|
| Cluster name | web-redis |
| Engine version | Default |
| Port | 6379 |
| Parameter group | Default |
| Node type | cache.t3.micro |
| Number of replicas | 0 (optional) |

### Network

| Setting | Value |
|---|---|
| Network type | IPv4 |
| Subnet group | Create new |
| Name | redis-sub-grp |

Keep all other settings default.

Click Next.

### Security

- Encryption in transit: OFF (for simple lab/testing).
- Security group: Select `redis-backend-sg`, remove the default.
- Maintenance window: No preference.

Click Next → Create.

Wait until status becomes available.

---

## Step 3: Create EC2 Instance for Testing

Go to EC2 → Launch instance.

| Setting | Value |
|---|---|
| Name | redis-test-server |
| AMI | Amazon Linux 2 |
| Instance type | t2.micro |
| Key pair | Select existing |
| Security group | Choose mycustom-sg |

Launch instance.

---

## Step 4: Test Connection from EC2 (Redis OSS)

SSH into the EC2 instance.

```bash
ssh -i "your-key.pem" ec2-user@YOUR_PUBLIC_IP
```

Become root.

```bash
sudo -i
```

---

## Step 5: Install Redis CLI Tools

```bash
yum install -y redis6
```

Check version.

```bash
redis-cli --version
```

(If redis6 not available: `yum install -y redis`)

---

## Step 6: Get the Redis “Primary Endpoint”

From AWS Console:

ElastiCache → Redis → Your cluster → Configuration.

Copy something like:

```text
web-redis.xxxxxx.ng.0001.use1.cache.amazonaws.com
```

---

## Step 7: Connect Using redis-cli

```bash
redis-cli -h web-redis.xxxxxx.ng.0001.use1.cache.amazonaws.com -p 6379
```

If AUTH is enabled (not default):

```bash
redis-cli -h your-endpoint -p 6379 -a "yourpassword"
```

---

## Step 8: Basic Redis Commands (Test)

### Ping Test

```redis
PING
```

Expected:

```text
PONG
```

### Set a Key

```redis
SET mykey "Hello World"
```

Output:

```text
OK
```

### Get the Key

```redis
GET mykey
```

Output:

```text
"Hello World"
```

### Set Key with TTL

```redis
SET mykey2 "testvalue" EX 60
```

### View TTL

```redis
TTL mykey2
```

### Exit Redis CLI

```redis
QUIT
```
