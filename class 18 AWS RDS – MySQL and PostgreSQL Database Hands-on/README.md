# AWS RDS – MySQL and PostgreSQL Database Hands-on

## 1. Introduction to RDS

- RDS: Relational Database Service
- RDS is going to support RDBMS databases.
- You can reserve the database instances.
- The instances in RDS are also called database instances.
- Aurora is highly chargeable and gives faster performance.
- Aurora is 2 types:
  1. Server-based
  2. Serverless

---

# Part 1 – Create MySQL RDS Database

## Step 1 – Create MySQL RDS Database

1. Go to AWS Console → RDS → Databases → Create Database.
2. Creation method: Choose **Standard Create**.
3. Engine type: **MySQL**.
   - Edition: MySQL Community Edition.
   - Engine Version: Under default one (MySQL 8.0.43).
4. Templates: Choose **Free Tier**.
5. Availability and durability: Single-AZ DB instance deployment.

### Settings

- DB instance identifier: `mysql-database`
- Credentials settings:
  - Master username: `admin`
  - Credentials management: Choose self managed.
  - Master password: Something.
  - Confirm master password: Something same.

### Storage

- Instance configuration: `db.t3.micro` or `db.t4g.micro` (Free Tier).
- Storage Type: Choose General Purpose SSD `gp2`.
- Allocated Storage: `20 GB`.

### Additional Storage Configuration

- Maximum Storage threshold: `22`.
- Uncheck the Enable auto scaling.

### Connectivity

**Compute Resource:**
- Choose Don't connect to an EC2 compute resource.

**VPC:**
- VPC: Default (leave it).
- DB subnet Group: Default (leave it).
- Public Access: Choose Yes now.
- VPC security Group: Choose Create new and after creation uncheck the default security group there.

Leave the red content now.

Or create a security group in the EC2 security groups and deselect the default security group.

**Name:**
- Description:

Without any inbound rules, create empty security group.

- Security group name: `Backend-sg`
- Availability Zone: Select one.

**RDS Proxy:**
- Don't check it now.

**Additional Configuration:**
- 3306 (don't change it now; it will automatically come as port number 3306).

Later add inbound rule in the security group of EC2 instance here.

### Database Authentication

- Choose Password Authentication.

### Monitoring

- Database Insights – Standard.
- Additional Monitoring settings: Don't check anything here because it's chargeable.

### Additional Configuration

- Initial Database name: Provide `Accounts` (database name of your choice).
- DB parameter group: `default.mysql8.0` now.
- Option group: `default.mysql8.0` now.

### Backup

- Enable automated backup: Uncheck now.
- Enable Encryption: Uncheck it for now because it's chargeable now.

### Maintenance

- Check Enable auto minor version upgrade.
- Maintenance Window: Choose No preference.

Click **Create Database**.

Just click on the Close (X) button.

---

## Step 2 – Create an EC2 Instance

Create an EC2 instance now.

- Name: `DB-server`
- Ubuntu AMI.
- Key pair: Select.
- Security group: Existing one.

---

## Step 3 – Configure Security Groups

Go to Security Groups → Select DB-related security group.

### Inbound Rules

1. Type: MYSQL/Aurora  
   Source: My IP

2. MySQL/Aurora  
   Choose EC2 instance security group here.

**Note:** For PostgreSQL, port number `5432` – choose or attach EC2 instance security group there.

Save the rules.

---

## Step 4 – Connect to EC2 Using Git Bash

Copy the public IP.

Open Git Bash.

```bash
ssh -i Downloads/keypair.pem ubuntu@public-ip
```

Become the root user.

```bash
sudo -i
```

Update the packages.

```bash
apt update
```

Install MySQL client.

```bash
apt install mysql-client -y
```

Check the MySQL version.

```bash
mysql --version
```

---

## Step 5 – Connect to MySQL RDS Database

Now check whether the Database is in Available state or not in the Amazon Console.

1. Click on the created database.
2. Go to Connectivity and Security.
3. Endpoint and Port.
4. Endpoint: Copy the endpoint.

Go to Git Bash.

```bash
mysql -h paste-endpoint-here -u admin -p
```

Hit Enter.

Enter password: Type password here.

---
<img width="940" height="82" alt="image" src="https://github.com/user-attachments/assets/722a2fca-f0e9-4dc0-8e17-bbc4a48237f9" />

## Step 6 – Execute MySQL Database Commands

**Show databases.**
```sql
SHOW DATABASES;
```

**Use the Accounts database.**

```sql
USE Accounts;
```

**Show tables.**

```sql
SHOW TABLES;
```

**Create Employees table.**

```sql
CREATE TABLE Employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    department VARCHAR(100),
    salary NUMERIC(10,2)
);
```

**Show tables.**
```sql
SHOW TABLES;
```

**Clear.**

```sql
CLEAR
```

**Show tables.**

```sql
SHOW TABLES;
```

**Describe the table.**

```sql
DESCRIBE Employess;
```

**Exit.**

```sql
EXIT;
```

---
<img width="940" height="1195" alt="image" src="https://github.com/user-attachments/assets/bd4ab002-03f6-48ee-be56-8b0852579bd2" />

# Part 2 – MySQL RDS Database: Step-by-Step Summary

## Step 1 — Create MySQL RDS Database

1. Go to AWS Console → RDS → Databases → Create Database.
2. Creation method: Standard Create.
3. Engine type: MySQL.
   - Edition: MySQL Community Edition.
   - Engine version: Default (e.g., MySQL 8.0.43).
4. Template: Free Tier.
5. Availability & durability: Single-AZ DB instance deployment.

### Settings

- DB instance identifier: `mysql-database`
- Master username: `admin`
- Password: Choose your password and confirm.

### Storage

- Instance class: `db.t3.micro` or `db.t4g.micro` (Free Tier).
- Storage type: General Purpose SSD (`gp2`).
- Allocated storage: `20 GB`.
- Max storage: `22 GB`.
- Disable auto-scaling.

### Connectivity

- VPC: Default.
- DB subnet group: Default.
- Public access: Yes.
- VPC security group: Create new (later add inbound rules).
  - Name: `Backend-sg`
  - Create empty security group without inbound rules.

### Additional Configuration

- Port: `3306` (default for MySQL).
- Database authentication: Password.
- Initial database name: `Accounts` (your choice).
- Leave encryption, backup, monitoring unchecked (optional/chargeable).
- Enable auto minor version upgrade.
- Click Create Database.

---

## Step 2 — Create Ubuntu EC2 Instance

1. Go to EC2 → Launch Instances.
2. Name: `DB-server`.
3. AMI: Ubuntu.
4. Key pair: Select existing.
5. Security group: Use existing one (later attach the DB security group).

---

## Step 3 — Configure Security Groups

1. Go to EC2 → Security Groups → Select DB Security Group (`Backend-sg`).

### Inbound Rules

- Type: MySQL/Aurora
  - Source: My IP (for testing from your laptop).
- Type: MySQL/Aurora
  - Source: EC2 instance security group (so EC2 can access RDS).

**Note for PostgreSQL:** Use port `5432` instead of `3306`.

Save rules.

---

# Part 3 – Create a PostgreSQL Database

## Step 1 – Create PostgreSQL RDS Database

Follow only above steps but choose:

- Engine Type: PostgreSQL.
- Under Settings:
  - Master username: `postgres`
  - Provide your password.
- Port number is `5432`.

Follow the same as SQL database steps here.

---

## Step 2 – Configure PostgreSQL Security Group

DB-related security group add inbound rule as:

### Inbound Rules

- Type: PostgreSQL
  - Port: `5432`
  - Source: EC2 instance security group (so EC2 can access RDS).

Optional: Add your IP if you want to connect from your local machine.

---

## Step 3 – Connect to PostgreSQL RDS Using Git Bash

For PostgreSQL commands in Git Bash:

Connect to EC2.

```bash
ssh -i Downloads/amazonkey.pem ubuntu@public-ip-of-ec2
```

Become the root user.

```bash
sudo -i
```

Update packages.

```bash
apt update
```

Install PostgreSQL client.

```bash
apt install -y postgresql-client
```

This installs the `psql` command-line tool to connect to PostgreSQL.

### PostgreSQL Connection Syntax

```bash
psql -h RDS_ENDPOINT -U MASTER_USERNAME
```

Connect to PostgreSQL RDS.

```bash
psql -h postgress-sql-db.c1kqgqymavhd.eu-central-1.rds.amazonaws.com -U postgres
```

Enter your password here.

---

## Step 4 – Execute PostgreSQL Database Commands

Create a database.

```sql
CREATE DATABASE accounts;
```

Creates a database account with this.

Switch to a database named `accounts`.

```sql
\c accounts
```

Or:

```sql
CONNECT accounts;
```

Show the current database.

```sql
SELECT current_database();
```

Create Employees table.

```sql
CREATE TABLE Employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    department VARCHAR(100),
    salary NUMERIC(10,2)
);
```

List tables (if any) in your database.

```sql
\dt
```

Describe the table structure.

```sql
\d Employess
```

Quit PostgreSQL.

```sql
\q
```
<img width="940" height="492" alt="image" src="https://github.com/user-attachments/assets/8b72996e-1590-44bc-b43b-ea38672e292e" />

---

# Part 4 – Delete RDS Database

## How to Delete Database from Amazon Console

1. Select your created Database.
2. Go to Actions.
3. Uncheck the creation snapshot.
4. Check the **I acknowledge** option.
5. Press **Delete**.
