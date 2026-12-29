# AWS Project Refactoring – Hands-on Practical Notes

## Session 30 (AWS Project Refactoring)

**Prerequesties:** create a SSL certifacte in ACM(AWS Cerification Manager)

<img width="818" height="240" alt="image" src="https://github.com/user-attachments/assets/eac5c4ae-b9d3-47a2-9b3e-b48f74866760" />

<img width="884" height="480" alt="image" src="https://github.com/user-attachments/assets/02d37853-d149-4e50-af89-578e28ba31c2" />

<img width="940" height="546" alt="image" src="https://github.com/user-attachments/assets/82a38563-66ae-4e8a-b345-d0ab5c547a7e" />

---

## High-Level Overview

The diagram represents a web application architecture deployed on AWS, using Elastic Beanstalk as the primary application platform, supported by multiple AWS services for routing, caching, messaging, monitoring, and storage.

---

## Flow Breakdown

### 1. Users → Route53

- End users access the application through a domain managed in Amazon Route53, which handles DNS resolution.

### 2. Route53 → CloudFront

- Requests are passed to Amazon CloudFront, a CDN that caches and accelerates delivery of static/dynamic content.

### 3. CloudFront → Elastic Beanstalk (Application Tier)

- CloudFront forwards the request to an Application Load Balancer (ALB) inside Elastic Beanstalk.
- The ALB distributes incoming traffic to backend EC2 instances managed inside an Auto Scaling Group (ASG).

### 4. Application Instances

- The instances appear to run an application server (Apache Tomcat-like icon shown).
- These instances:
  - Receive artifacts stored in an S3 bucket.
  - Are monitored by Amazon CloudWatch.
  - Run within an App Security Group (SG) for inbound/outbound rule control.

### 5. Backend Services (Inside same VPC / Security Group)

**Amazon RDS (MySQL)**

- Provides relational database support for the application.

**Elastic Cache**

- Likely Redis or Memcached.
- Used for caching queries and improving application performance.

**Amazon MQ**

- A managed message broker (ActiveMQ / RabbitMQ) for asynchronous messaging.

### 6. Monitoring and Logging

- Amazon CloudWatch monitors the entire application lifecycle:
  - Instance health
  - Logs and metrics
  - Scaling triggers

### 7. Artifact Storage

- Application artifacts (e.g., deployments, static assets) are stored in an S3 bucket, shown on the right side of the architecture.

---

## Key Characteristics of This Architecture

- Highly scalable due to ALB + Elastic Beanstalk + ASG.
- Performance-optimized using CloudFront and Elastic Cache.
- Secure with separate security groups and private service communication.
- Decoupled using Amazon MQ for message-driven tasks.
- Monitored via CloudWatch for health and operational metrics.
- Centralized storage for deployment artifacts in S3.

---

<img width="940" height="636" alt="image" src="https://github.com/user-attachments/assets/ce16b760-9cb4-49ef-bec4-c87f5ca97467" />

## 1. Create Key-pair for Beanstalk Instance Login

First create a new keypair→Name : vprorearch-beanstalk-key.pem

## 2. Create Security Group for ElastiCache, RDS & ActiveMQ

create a security group →rearch-backend-sg

Give tags backend-sg then without inbound rules.

## 3. Update SG of Backend to Allow Internal Traffic

All traffic, custom, attach to itself

## 4. Create RDS, Amazon ElastiCache, Amazon Active MQ

### Create a My SQL Data Database

#### A) Create a Parameter Group

go to aurora and RDS→parameter groups→create parameter group

- Parameter group name = vprofile-rearch-paragrp
- Description = vprofile-rearch-paragrp
- Engine type = MySQL Community
- mysql8.0
- Type = DB Parameter group

create

#### B) Create a Subnet Group

go to aurora and RDS→subnet groups→create subnet group

- Name = vprofile-reach-subgrp
- vpc = Default VPC (3 subnets ; 3 AZs)
- AZs = select 3 AZs
- subnets:ap-south 1a,1b,1c

Click create

#### C) Create Database

click on Databases:→create database→full configuration

- choose MySQL
- Engine version = mysql 8.0 43
- free tier
- single AZ
- vprofile-rearch-rds
- Master username= admin
- master pwd:admin123
- choose burstable classes
- dbt4g.micro
- storage: gp3
- 20gb
- Additional Storage Confirguration→enable auto scaling uncheck
- DB subnetgrp : select your created subnet grp
- public access:yes
- sg = reach-backend-sg
- az :no preference
- click on Additional Configuration
- initial database name = accounts
- Enable automated backup uncheck it
- enable encryption leave it as it as
- maintenance window = no preference

click on create a database

### Create a Elastic Cache for Caching

Elastic cache→get started→

#### A) Create a Parameter Group

- name:vprofile-rearch-paragrp-cache
- discription : vprofile-rearch-paragrp-cache
- Family = memcached1.6
- provide tags Name = Name , value = vprofile

create

#### B) Create Subnet Group

- name:vprofile-rearch-subnet-grp-cache
- discription : vprofile-rearch-subnet-grp-cache
- click on manage (optional)
- choose(optional)

create

Click on memcached caches

- Engine = choose Memcached
- Deployment option = choose Node -based cluster
- creation method = choose cluster cache
- Cluster info : Name = vprofile-rearch-memcache
- Catche settings : port = 11211
- Parameter groups = ur vprofile-rearch-paragrp-cache
- Node type = cache.t3.micro
- Connectivity : subnet groups : choose existing subnet group
- subnet groups = select your created subnet grp cache here (vprofile-rearch-subnet-grp-cache)
- next
- Advanced settings : security group = rearch-backend-sg
- next

click on create

### Create Rabbitmq (Amazon MQ for Message Brokering)

Amazon mq→get started→choose RabbitMq→next

- choose single instance broker
- next
- broker name: vprofile-rearch-rabbitmq
- Broker instance type = mq.t3.micro
- username = rabbit
- password=rabbitmq123456
- additional settings : Broker engine version = 3.13
- Network settings =choose private access
- Select existing security groups = rearch-backend-sg

next→create

---

## Login to the Instance and Initialize RDS DB

Check RDS database is available or not if available :to initialise Database create a EC2 instance

create a EC2 instance →

- Name = dbinitialiser
- Ubuntu
- instance type : t2.micro
- amazonkey.pem
- select existing sg : your ec2-instance related sg (mycustom-sg)with ssh and http

click on launch instance

### Launch Instance in Git Bash Now

```bash
ssh -i Downloads/amazonkey.pem ubuntu@publicip
sudo -i
apt update && apt install mysql-client git -y
```

go to aws console →copy the endpoint of the database (vprofile-rearch-rds (under connectivity & security tab))

```bash
git -v
mysql --version
```

In aws console →update inbound rules in backend-sg→ add→ mysql/aurora,(port number : 3306) custom,mycustom-sg attach ec2-sg→save changes

**Syntax:**

```bash
mysql -h endpoint url -u admin -p accounts
```

```bash
mysql -h vprofile-reachh-rds.c1kqgqymavhd.eu-central-1.rds.amazonaws.com -u admin -p accounts
```

enter ur password:admin123

#You are login into sql server

```bash
exit
```

---

## Clone GitHub Repository

Go to github copy the repository url from this URL: https://github.com/hkhcoder/vprofile-project.git


<img width="828" height="444" alt="image" src="https://github.com/user-attachments/assets/a7e9201b-7d81-4e09-9461-04408d0cd8e9" />


<img width="844" height="369" alt="image" src="https://github.com/user-attachments/assets/a09ec578-aaf2-4d03-b98b-8f5836272589" />

```bash
git clone https://github.com/hkhcoder/vprofile-project.git
ls
cd vprofile-project
git checkout awsrefactor
git branch
ls src/main/resources/
```

check whether db_backup.sql file is present or not

```bash
mysql -h vprofile-rearch-rds.c1kqgqymavhd.eu-central-1.rds.amazonaws.com -u admin -p accounts < src/main/resources/db_backup.sql
```

`<` input redirection symbol and This command imports the SQL backup file (db_backup.sql) into the accounts database on your AWS RDS MySQL server.

Enter your password:admin123

```bash
mysql -h vprofile-rearch-rds.c1kqgqymavhd.eu-central-1.rds.amazonaws.com -u admin -p accounts
```

enter your password: admin123 and hit enter

```sql
show tables;
exit
```

```bash
exit
```

Go to instances→ terminate instance dbintiliser

Check whether Elastic memcache and rabbitmq broker services or running or not in aws console

---

## 7. Create Elastic Beanstalk Environment

Before creating environments in Beanstalk , create 2 IAM roles:

### Step 0: IAM Roles Setup (Required First)

#### 1️) EC2 Role

- Role Name: vprofile-rearch-elasticbeanstalk-ec2-role
- Trusted Entity (TE): EC2
- Permissions:
  - AdministratorAccess-AWSElasticBeanstalk
  - AWSElasticBeanstalkCustomPlatformforEC2Role
  - AWSElasticBeanstalkRoleSNS
  - AWSElasticBeanstalkWebTier

#### 2️) Service Role

- Role Name: aws-elasticbeanstalk-service-role
- TE: Elastic Beanstalk
- Permissions:
  - AWSElasticBeanstalkEnhancedHealth
  - AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy

### Steps to Create Elastic Beanstalk Environment

Create a elastic beanstalk environment→create application→Select web server environment

- application name = vprofile-rearch-beanapp
- Environment name = vprofile-rearch-beanapp-prod
- Domain = engvillerearch
- check availability
- platform = tomcat
- next
- service role = aws-elasticbeanstalk-service-role
- ec2 instance profile = vprofile-rearch-elasticbeanstalk-ec2-role
- EC2 key pair = vprorearch-beanstalk-key.pem
- next
- vpc : select ur default vpc here
- public IP address : enable (check the check box)
- instance subnets : select atleast 2 sub net groups(a,b)
- next
- EC2 security groups = don’t choose any thing here Beanstalk will create

**Capacity:**

- Environment Type = Load balanced
- min instances = 1
- max instances = 2
- instance types: t3.micro,t2.micro

**Listeners:**

- click on add listener
- Listener port : 443
- listener protocol : HTTPS

**SSL settings:**


- ssl certificate :<img width="662" height="75" alt="image" src="https://github.com/user-attachments/assets/312c25d3-579e-4ffd-bdf3-874cdbdb71ed" />

- ssl policy : ELBSecurityPolicy-TLS13-1.3.2021-06

Go to roles →create role→aws elastic enhanced health, do this procedure later after creating the beanstalk environment do this procedure

→next

**Monitoring:**

- system : choose Basic

**Managed updates:**

- uncheck enable-

**Application Deployments:**

- Deployment policy = Rolling
- Deployment batch size = 50

next→create

### Environment Overview

Health: wait until green

Copy the Domain :engvillerearch.eu-central-1.elasticbeanstalk.com and check it in browser

Go to ec2 instances→and observe 1 ec2 instance created→select new EC2-sg-id→copy the security group id→go to security group→2 SGs(one for vpc sg and another for load balancer sg) are created

---

## 8. Update SG of Backend to Allow Traffic from Beanstalk SG

select backend-sg→inbound rules→add rule

- all traffic
- custom
- beanstalk-AWSEB-sg(select here beanstalk vpc sg or paste it here copied from the ec2 instance sg)
- allow from beansstalkec2 sg

delete the inbound rule MYSQL/Aurora mycustom-sg inbound rule i.e attached from ec2 instance→save

if Beanstalk environment is ready→ When environment health is green then check the domain in browser

---

## 9. Add Listener in Beanstalk

Beanstalk→environments→select your environment→configuration(on left hand side)→instance traffic scaling : listeners→add listener

- 443 – HTTPS
- SSL certificate(*.ehmuytam.xyz)
- SSL Policy : ELBSecurityPolicy-TLS13-1-2-2021-06

save

**Process:**

select default→actions→Edit→health check→

- path : /

save→apply

Go to instances→and observe ec2 instances are created from elastic beanstalk→

---

## 10. To Build Artifact: Build Artifact with Backend Information

Go to d drive create a new folder→awsrefactor→go to that folder→right click more options→open that folder with code→ (optional)

Open visual studio code→click on new window→clone symbol→clone git repository→go to git hub and get the url of aws refactor→paste URL→select folder→open

### Switch to awsrefactor Branch

(check it in bottom)Switch local to awsrefactor branch: (go on top search box)from the search and select it


we are under aws refactor<img width="320" height="54" alt="image" src="https://github.com/user-attachments/assets/d3564487-309d-4d07-9ade-1f305122a27b" />


### Update application.properties

Src→main→resources→application.properities→

Get RDS End point → Go to aws console→RDS copy end point of rds→

Replace db01 with endpoint url(paste it here) in VS Code

<img width="940" height="74" alt="image" src="https://github.com/user-attachments/assets/6517c45c-7657-4aa8-ad0b-fbc621dc753a" />

Get end point of memchache→Go to console→

go to end point of memchache→copy configuration end point of memcache→Replace the host with end point and remove from : and port number in VS Code

Go to Rabbitmq→brokers→select rabbitmq→under connections copy the endpoint→and paste in VS code rabbitmq.address make some changes here

- amqps:// remove that part
- b-6ba4afda-9be8-40d7-b914-70d3285ae880.mq.eu-central-1.on.aws
- and remove :5671
- replace port number with endpoint port number
- remove it from address : and port number

Change username : rabbit

Password : rabbit123456

ctrl + s

<img width="744" height="142" alt="image" src="https://github.com/user-attachments/assets/aa696f4f-1ac0-4bd4-b5a3-e4fda89441ad" />

### Build Artifact

Now target folder has created

Artifact not yet finished

Go to terminal→new terminal→gitbash in VS code→/d/harathi/Devops/awsrefactor/vprofile-project(awsrefactor)

```bash
mvn -v
mvn install
```

Then u can observe classes and vprofile-v2 and vprofile-v2.war archive was created

vprofile-v2.war should be deployed in beanstalk environment

now health status is red but upload war file using the below procedure

---

## 11. Deploy Artifact to Beanstalk

In aws Console→Beanstalk environment→click on upload and deploy→under environment console→choose file

```text
d:/awsrefactor/vprofile-project/target/vprofile-v2.war
```

- version label : vprofile -rearch-beanapp-version-1.9
- deploy

wait until health is green

if it is red run this in mvn clean install if u make any changes in the application.properities file .It creates again a version warfile.and deploy it in the console environment of beanstalk

click on domain→now tomcat updated with our application.

- Username : admin_vp
- Password : admin_vp

Copy the environment domain name

---

## 12. Update Entry in GoDaddy DNS Zones

Create a CNAME record in Godaddy

Go to godaddy→create a cname with the domain name→my prodcuts→domain→dns→add new record

- Type : cname
- Name : vprofilerearch
- Value: paste the environment domain name

save record

Go to browser→ vprofilerearch.ehmuyam.xyz (name.yourdomainname here)

<img width="631" height="113" alt="image" src="https://github.com/user-attachments/assets/2a0add08-1f0a-4993-a18e-74a9dae36846" />
Near by Mumbai location it has low latency for users
But from other location may be those are not getting low latency. With cloud front It will possible


---

## 13. Create CloudFront

Near by Mumbai location it has low latency for users

But from other location may be those are not getting low latency. With cloud front It will possible

Cloud front: is a global service

CDN - Content Delivery Network

Cloudfront→ Create a distribution→select free→next

- name:vprofilerearchCDN
- description: vprofilerearchCDN
- single
- next
- choose Elastic Load Balancer(ELB)
- browse load balancer (choose Region : Mumbai , select your load balancer click on choose)
- Settings : origin : Customize origin settings
- choose match viewer(HTTP , HTTPS , TLSI)
- cache settings : choose custom cache settings
- http and https
- next
- next
- create distribution

---

## 14. Update Entry in GoDaddy DNS Zones with CloudFront Distribution Domain Name

Copy distribution domain name of cloud front→go to godaddy.com→

edit cname vprofilerearch record→delete value(old value domain name)→paste the cloudfront distribution domain name here→save

Cloud front→Distributions→and observe that it created a new distribution

### Add Domain to CloudFront Distribution

Select the enabled distribution→go general tab→add domain

- add Domains to serve: vprofilerearch.ehmutyam.xyz
- next
- next
- add domain

### Verify CloudFront

Open new window in browser→ before pasting rightclick inspect→console→vprofilerearch.ehmutyam.xyz→ click on network→under domain header section→(scroll down)via→later u can observe it was come from cloud front

The data is cached in edge locations to decrease latency and can access from any region.

---

## Removal Process

- Disable Distribution(cloud front)→ later delete Distribution (from free tier)
- delete the RDs→delete subnet groups→ delete parameter groups→
- delete elastic memcache→subnets→parameter groups→memcached servers
- delete rabitmq
- delete – parameter groups , subnet groups
- Remove backend sg inbound rule
- Remove Beanstalk
- Remove bucket policy permissions in s3 – Empty –Remove bucket
- Remove keypairs and windows
- Delete cname of cloud front from the go daddy also

Go with pay as you go
