# AWS Lift And Shift Project – Hands-on Practical Notes
<img width="940" height="342" alt="image" src="https://github.com/user-attachments/assets/15432df4-174d-446a-a742-3e12175b7ce3" />
<img width="940" height="392" alt="image" src="https://github.com/user-attachments/assets/bfdb027c-e38d-46a3-b738-67d8c1b8e1fc" />
<img width="940" height="519" alt="image" src="https://github.com/user-attachments/assets/76ba4f0e-f84f-452f-9950-e4896fd048fe" />
<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/537061aa-7328-4f86-a42d-702dc5ec9d18" />
<img width="940" height="442" alt="image" src="https://github.com/user-attachments/assets/8736a878-4013-43e0-8d4b-62bf8237c425" />

Apache tomcat is application server in our application

Artifacts is the final product of our source code
<img width="940" height="606" alt="image" src="https://github.com/user-attachments/assets/b3fdb71d-61a1-4e2e-bfde-8dff05284723" />
<img width="897" height="664" alt="image" src="https://github.com/user-attachments/assets/62f65daa-d72f-4eef-84f2-dd0804348839" />

---

## STEP 1 — Create Security Groups

### 1️st SG: vprofile-elb-sg

- name: vprofile-elb-sg
- Description : vprofile-elb-sg
- VPC: Default vpc

**Inbound Rules:**

- HTTP (80) – IPv4: 0.0.0.0/0
- HTTP (80) – IPv6: ::/0
- HTTPS (443) – IPv6: ::/0

**TAG:** Add Key = Name , Value =ELB-sg

### 2️nd SG: vprofile-app-sg

- name = vprofile-app-sg
- Description = vprofile-app-sg

**Inbound Rules:**

- SSH (22) – My IP
- Type = Custom TCP , PortRange = 8080 attach : vprofile-elb-sg (allow from elb-sg)because ELB sends traffic to Tomcat

**TAG:** Add Key = Name , Value = app -sg

### 3️rd SG: vprofile-backend-sg

- name = vprofile-backend-sg
- Description= vprofile-backend-sg

**Inbound Rules:**

- Type : SSH (22) – My IP
- Type : MySQL/Aurora (3306) - attach: vprofile-app-sg(allow from elb-sg)
- Type: Custom TCP 11211 (Memcached) – attach: vprofile-app-sg
- Type: Custom TCP 5672 (RabbitMQ) – attach: vprofile-app-sg

**Tags:**

- Add Key = Name , Value =backend-sg
- Key = Name , Value =backend-sg

➡️ After creation of backend-sg, edit inbound rules again and add:

- Type : All Traffic – custom attach :vprofile-backend-sg (itself)

(backend services can talk to each other)

---

## STEP 2 — Create Keypair

- Name: vprofilekey
- Format: PEM

---

## STEP 3 — Launch EC2 Instances with user Data(Bash scripts)

### 1st Instance: DB Server (MariaDB)

- Name: db01 , amazon linux
- Tags:
  - Key = Name ; Value = db01
  - Key = Project ; Value = vprofile
- Keypair : vprofilekey
- Security Group: vprofile-backend-sg
- (example: mysql_install.sh)

Go to this url : https://github.com/hkhcoder/vprofile-project

Get the userdata from there→awsliftandshift→userdata→mysql.sh

Get the userdata code from your GitHub repo →mysql.sh

**Userdata:**

```bash
#!/bin/bash
DATABASE_PASS='admin123'
sudo dnf update -y
sudo dnf install git zip unzip -y
sudo dnf install mariadb105-server -y

# starting & enabling mariadb-server
sudo systemctl start mariadb
sudo systemctl enable mariadb
cd /tmp/
git clone -b main https://github.com/hkhcoder/vprofile-project.git

# This command clones a specific branch from a GitHub repository. Clones the main branch of the vprofile-project repository into a local folder named vprofile-project.restore the dump file for the application

sudo mysqladmin -u root password "$DATABASE_PASS"
sudo mysql -u root -p"$DATABASE_PASS" -e "ALTER USER 'root'@'localhost' IDENTIFIED BY '$DATABASE_PASS'"
sudo mysql -u root -p"$DATABASE_PASS" -e "DELETE FROM mysql.user WHERE User='root' AND Host NOT IN ('localhost', '127.0.0.1', '::1')"
sudo mysql -u root -p"$DATABASE_PASS" -e "DELETE FROM mysql.user WHERE User=''"
sudo mysql -u root -p"$DATABASE_PASS" -e "DELETE FROM mysql.db WHERE Db='test' OR Db='test\_%'"
sudo mysql -u root -p"$DATABASE_PASS" -e "FLUSH PRIVILEGES"
sudo mysql -u root -p"$DATABASE_PASS" -e "create database accounts"
sudo mysql -u root -p"$DATABASE_PASS" -e "grant all privileges on accounts.* TO 'admin'@'localhost' identified by 'admin123'"
sudo mysql -u root -p"$DATABASE_PASS" -e "grant all privileges on accounts.* TO 'admin'@'%' identified by 'admin123'"
sudo mysql -u root -p"$DATABASE_PASS" accounts < /tmp/vprofile-project/src/main/resources/db_backup.sql
sudo mysql -u root -p"$DATABASE_PASS" -e "FLUSH PRIVILEGES"
```

### 2nd Instance: Memcached Server (Memcached)

- Name: mc01 , amazon linux
- Tags:
  - Key = Name ; Value = mc01
  - Key = Project ; Value = vprofile
- Keypair : vprofilekey
- Security Group: vprofile-backend-sg

Go to this url : https://github.com/hkhcoder/vprofile-project

Get the userdata from there→awsliftandshift→userdata→memcache.sh

Get the userdata code from your GitHub repo→ memcache.sh

**Userdata:**

```bash
#!/bin/bash
sudo dnf install memcached -y
sudo systemctl start memcached
sudo systemctl enable memcached
sudo systemctl status memcached
sed -i 's/127.0.0.1/0.0.0.0/g' /etc/sysconfig/memcached
sudo systemctl restart memcached
sudo memcached -p 11211 -U 11111 -u memcached -d
```

### 3rd Instance: Rabbitmq Server (Rabbitmq)

- Name: mc01 , amazon linux
- Tags:
  - Key = Name ; Value = rmq01 , resource type : instance and volume
  - Key = Project ; Value = vprofile , resource type : instance and volume
- Keypair : vprofilekey
- Security Group: vprofile-backend-sg

Go to this url : https://github.com/hkhcoder/vprofile-project

Get the userdata from there→awsliftandshift→userdata→rabbitmq.sh

Get the code from your GitHub repo→ rabbitmq.sh

**Userdata:**

```bash
#!/bin/bash
## primary RabbitMQ signing key
rpm --import 'https://github.com/rabbitmq/signing-keys/releases/download/3.0/rabbitmq-release-signing-key.asc'

## modern Erlang repository
rpm --import 'https://github.com/rabbitmq/signing-keys/releases/download/3.0/cloudsmith.rabbitmq-erlang.E495BB49CC4BBE5B.key'

## RabbitMQ server repository
```

---

## Checking Services (SSH Validation)

### DB Server

Go it git bash after launch ssh for DB server

```bash
ssh -i vprofilekey.pem ec2-user@<DB01_PUBLIC_IP>
sudo -i
systemctl status mariadb
mysql -u admin -p accounts
```

enter password : admin123

```sql
SHOW TABLES;
DESCRIBE user_role;
exit
```

```bash
exit
exit
```

clear

### Memcached Server

copy the pulibc ip mc01 server(memcachedserver)

```bash
ssh -i vprofilekey.pem ec2-user@<mc01_PUBLIC_IP>
sudo -i
systemctl status memcached
exit
exit
```

### Rabbitmq Server

copy the pulibc ip rmq01 server(rabbitmqserver)

```bash
ssh -i vprofilekey.pem ec2-user@<rmq01_PUBLIC_IP>
sudo -i
systemctl status rabbitmq-server
q
exit
exit
```

### Note

in realtime u must use private ip not public ip.but here for practice purpose I used public ip

---

## APP SERVER (Ubuntu + Tomcat)

in aws console lauch one more instance

- name : app-server
- add additional keys
- Name , app-server , instances & volumes
- Project vprofile ,instances and linux
- AMI : select ubuntu
- Key : vprofilekey
- Sg:vprofile-app-sg

Go to this url : https://github.com/hkhcoder/vprofile-project

Get the userdata from there→awsliftandshift→userdata→tomatcat_ubuntu.sh

Get the code from your GitHub repo→ tomatcat_ubuntu.sh

**Userdata : (it’s a java based project)**

```bash
#!/bin/bash
sudo apt update
sudo apt upgrade -y
sudo apt install openjdk-17-jdk -y
sudo apt install tomcat10 tomcat10-admin tomcat10-docs tomcat10-common git -y
```

---

## Route 53

Map private addresses of backend servers with their names in the route 53

### Create a Hosted Zone

- name = vprofile.in
- Discription : hosted zone for private servers
- Type : private hosted zone
- Region : select ur ec2 instances region , vpc : select ur vpc
- Tags : key : project , value:vprofile

It will creates 2 records one is NS and SOA

### Create Records

Create one record →click on create record

**Record 1:**

- Record name : db01
- Record Type: A -Routes traffic to an IPV4 address and some AWS resouces
- Value : db01 server private ip address paste here (ex:172.31.16.34)

**Record 2:**

- Record name : mc01
- Record Type: A -Routes traffic to an IPV4 address and some AWS resouces
- Value : mc01 server private ip address paste here

**Record 3:**

- Record name : rmq01
- Record Type: A -Routes traffic to an IPV4 address and some AWS resouces
- Value : rmq01server private ip address paste here

| Record Name | Type | Value (Private IP) |
|---|---|---|
| db01 | CNAME | 172.x.x.x (db01) |
| mc01 | CNAME | 172.x.x.x (mc01) |
| rmq01 | CNAME | 172.x.x.x (rmq01) |

### Connectivity Test (From App Server)

For testing the connectivity of these servers : we are using the ping commands

Log in to app server→ copy the public ip→go to git bash

```bash
ssh -i vprofilekey.pem ubuntu@<app-server_PUBLIC_IP>
sudo -i
ping -c 4 db01.vprofile.in
```

Note: u can ping with ip address or recordname of db server from r53.

**If ping fails:**

Add in vprofile-backend-sg:

- Type = All ICMP – IPv4, custom, Source: vprofile-app-sg

if ping command not works add all ICMP-ipv4 rule in backend-sg→awsconsole→then go backend-sg→edit inbound rules→type: all ICMP-ipv4 ,custom , attach app-sg

**in gitbash**

```bash
ping -c 4 db01.vprofile.in
ping -c 4 mc01.vprofile.in
ping -c 4 rmq01.vprofile.in
```

---

## Install AWS CLI, Maven & JDK on Windows

let install awscli in our windows laptop

maven in a build tool that is used to build a java project

book a domain in godaddy.com my domain name is ehmutyam.xyz

### Create a Certificate for Your Domain

go to aws console→aws certificate manager→ request →Request a public certificate→provide *.urdomainname from godaddy.com( *.ehmutyam.xyz) → provide tags →click on request→after request u will get a cname name and cname value →copy that cname name(but remove the . ehmutyam.xyz(for example domain name including dot here)) and cname value (copy that cname value but remove the ENDING dot ONLY)→value and

make changes in godaddy.com

go to godaddy.com →select doman→DNS→ Add New Record →choose Type: CNAME ,Name : cname name and value: cname value paste there in godaddy.com

I have so many doubts r53 in this section later I will check it
<img width="940" height="562" alt="image" src="https://github.com/user-attachments/assets/6c51cf18-9d6d-454e-ace3-189066266ceb" />

### Install Tools Using Chocolatey

Chocletti is a windows package manager

Open→power shell as a administrator→

```bash
choco install awscli -y
choco install maven -y
choco install corretto17jdk -y
choco install vscode -y
```

---

## Create an IAM User

IAM→user→create user→

- username: s3adminuser
- select attach policies directly
- policy : select Amazons3fullaccess
- next→create user

### Create Access Key

Select the created user→select security access credentials tab→create access key→select CL→

Confirmation select check box→ next→Discription tag value: s3acess→create access

Download the .csv file or copy the the access key and secret key

### Create IAM Role

- Trusted Entity Type: EC2
- Role Name = s3admin
- Permissions: Amazons3FullAccess

With keys and role both ways we required a Amazons3fullaccess

---

## Create S3 Bucket

General purpose bucket→name: vprofile-artifact-lift→leave other settings as it is→create bucket

---

## Clone Source Code (Local Machine)

### Create an Artifact for Our Application

Artifact is nothing but final product of source code

copy this url https://github.com/hkhcoder/vprofile-project.git from git hub

go to D Drive create a folder with name awsliftandshift folder

Go to visual studio code→click on source Control symbol <img width="47" height="63" alt="image" src="https://github.com/user-attachments/assets/33c332c5-d666-4e81-8eb7-372c6e82f2be" />
→click on clone repository →paste the url https://github.com/hkhcoder/vprofile-project.git here in search box→select ur location where u have created in d folder awsliftandshift →open→u will get the vprofile project here

### Modify application.properties

Under project→src→main→resources→application.properities(here all the details of applications)→

In R53 name is like db01.vprofile.in so replace at jdbc.url section dbo1 with db01.vprofile.in of application.properties
<img width="678" height="91" alt="image" src="https://github.com/user-attachments/assets/f8702ff9-01c5-4d2b-aa5e-637d584c09ca" />
<img width="940" height="59" alt="image" src="https://github.com/user-attachments/assets/51e3a043-ce6d-475d-ab86-f45a5cc1304c" />

replace mc01 with mc01 with mc01.vprofile.in

replace rmq01 with rmq01 with rmq01.vprofile.in

- db01 → db01.vprofile.in
- mc01 → mc01.vprofile.in
- rmq01 → rmq01.vprofile.in

press ctrl s to save

click on local <img width="47" height="63" alt="image" src="https://github.com/user-attachments/assets/f3844d1e-9eab-4cdb-8927-dcd473869c07" />
on bottom → search box on the top→select awsliftandshift cloud related one →<img width="193" height="106" alt="image" src="https://github.com/user-attachments/assets/fc887210-8855-4ad8-b1ce-bbde5ef38a5a" />


target folder was created observe it

go to target→classess→u r getting web archive of ur java project here→ctrl s

---

## Build the Artifact (WAR File)

click on terminal→new Terminal→select gitbash→

```bash
mvn - -version
aws - -version
aws configure
```

give ur access key id and secret access key here,enter your region (eu-central-1),output format :json or press enter key if region and json are there

```bash
~/.aws/credentials
```

to check the credentials

If u get error open new git bash window→and give these commands

```bash
harathi@HARATHI_HOME MINGW64 ~ vim ~/.aws/credentials
ls ~/.aws/
cat ~/.aws/config
cat ~/.aws/credentials
```

if u want to edit the access keys go to this path ~/.aws/credentials and edit here

go back to vscode

```bash
mvn install
```

in the left hand side panel→under project(vprofile-project)→target→vprofile-v2→under web-inf→clasess→application.properities are updated just observe it→vprofile-v2.war

observe it

in the git bash of vs code press

```bash
ls target
aws s3 cp target/vprofile-v2.war s3://vprofile-artifact-lift/
```

syntax : aws s3 cp source-folder-name with path s3://bucketname/

```bash
aws s3 ls s3://vprofile-artifact-lift
```

go to aws console →s3→select ur bucket→ur project archive file was copies here observe it
<img width="940" height="725" alt="image" src="https://github.com/user-attachments/assets/a9e54eb6-5a40-433b-9af2-42feb1228c7a" />

Upto this step was completed

---

## Deploy WAR on App Server

Ec2→app-server→actions→security→modify iam role→select s3admin role→update

Go to gitbash window→connect to app-server

```bash
ssh -i Downloads/vprofilekey.pem ubuntu@publicip of app-server
sudo -i
snap install aws-cli - -classic
aws - -version
```

go s3→click ur bucketname→select vprofile-v2.war→copy the s3 URI of vprofile-v2.war object

syntax : aws s3 cp paste s3 URI /tmp/

```bash
aws s3 cp s3://vprofile-artifact-lift/vprofile-v2.war /tmp/
```

download s3 bucket content to tmp folder

```bash
ls /var/lib/tomcat10/webapps/
systemctl stop tomcat10
systemctl status tomcat10
rm -rf /var/lib/tomcat10/webapps/ROOT
ls /var/lib/tomcat10/webapps/
cp /tmp/vprofile-v2.war /var/tmp/lib/tomcat10/webapps/ROOT.war
ls /var/lib/tomcat10/webapps/
systemctl start tomcat10
systemctl status tomcat10
ls /var/lib/tomcat10/webapps/
```

- all ready ROOT is there so u must delete it before deleting u must tomcat server
- to stop tomcat server
- remove ROOT forcefully
- u cannt see the ROOT directory now.it was removed
- copy source to destination
- u can observe ROOT.war is there
- press q
- ROOT,ROOT.war after start the Tomcat server u will observe ROOT and ROOT.war because ROOT.war was extracted

check wheather it is working or not in the browser →paste the public ip of app-server:8080 in browser→and check

---

## Create a Target Group

create a taeget group

select instances→name : vprofile-tg→protocol : HTTP and port number : 8080→
<img width="940" height="352" alt="image" src="https://github.com/user-attachments/assets/8e9ba864-7e20-4950-b413-4234d5f9c718" />

Advanced health check settings:choose override →8080→next→select app-server→include as pending below→next→create a target group

---

## Steps to Create Load Balancer

select application load balancer→name:vprofile-elb→AZ and subnets: select 2 AZ →Security groups: remove default one and select vprofile-elb-sg→taget group : select ur target group here→ (in realtime application Target group stickiness must be turn on but here in our application not required to check the chekbox)

click on Add listener button→ protocol : select HTTPS Target group: your target group here

Secure listener settings:Default SSL/TLS server certificate :Certificate(from ACM) = select ur certificate(*.ehmutyam.xyz)→click on create load balancer button

### Connect Custom Domain to ALB

Copy the DNS name of application load balacer(ALB) You create the CNAME record so your custom domain (vprofile.ehmuyam.xyz) points to the ALB DNS name, allowing users to access your app through your domain instead of the long AWS ALB URL.

So go to godaddy.com in browser→login→my products→Domains→click on DNS→click on ADD a new record→

- Type: CNAME
- name : vprofile
- value: paste the DNS name of ALB
- save

Check the ALB state is active or not.if active

Go to browser →http://dnsname of ALB

it shows connection is not secured

Go to browser →vprofile.ehmuyam.xyz

Wait some time and check it later

These steps are done to check whether the ALB is working and whether your domain is correctly pointing to it with HTTPS.

### Breakdown in Simple Terms

- Opening the ALB DNS (http://ALB-DNS) → checks if the load balancer is running, even though it is not secure.
- Opening vprofile.ehmuyam.xyz → checks if your domain is correctly linked to the ALB through the CNAME record.
- Waiting some time → allows DNS propagation so the domain starts working properly with HTTPS.

---

## Create an AMI for app-server Instance

Select app-server→actions→image and templates→create image→

- image name: vprofile-ami
- image Discription: vprofile image
- add new tag → key:project Value: vprofile
- Add new tag → key:Name value:vprofile-ami

create image

Go to browser →http://dnsname of ALB check it again is it secured or not and working or not

Go to browser →paste the app-server public ip:8080

If u are not reaching the webpage or you getting error

Your app-server instance SG(app-sg [vprofile-app-sg]) add inbound rule→ type : custom TCP , Port:8080 , source: anywhere IPv4 0.0.0.0/0

If this rule is missing → ALB can reach the instance, but the public internet cannot.so add it.Then it will work

Later enter →username: admin_vp password: admin_vp

### RabbitMQ and Cache Testing

Click on Rabbitmq and click on all users→click on any user→ For first time

YOU will get this
<img width="940" height="136" alt="image" src="https://github.com/user-attachments/assets/20750fd8-d752-466e-8819-ec3ef40661eb" />

Go back and Click on same user again.u will get data from cache
<img width="940" height="207" alt="image" src="https://github.com/user-attachments/assets/c39c7ea7-1a31-4fea-a7f6-b56416a3ad1d" />

---

## Create a Launch Template

name = vprofile-app-template

- select My AMIs
- instantance type = t2-micro
- key pair = vprofile
- subnet :ur ec2 instance AZ
- availability zone = ur ec2 instnace zone (eu-central-1a)
- Security group = select vprofile-app-sg
- Resource Tags : Key = Name , Value = asg-app-server ,Resource types = select instances and volumes
- add one more key
- key =project, Value = vprofile resource type = select volumes

**Advanced Details:**

IAM instance profile = s3admin(it’s a role name) →create launch template

---

## Create Auto Scaling Group

Remove target from the target group

- Name:vprofile-asg
- launch template: vprofile-app-template
- next
- select 2 availabilityzones
- next
- choose attach to existing load balancer
- select existing load balancer target group (vprofile-tg)
- turron on health checks
- desired capacity :
- 2 min 1 max 2
- don’t add any notification now
- tags: key = project , value = vprofile
- click on create auto scaling group button

Wait until status changed to – from provisioning

### Verify Auto Scaling Group

Go to EC2 → Instances.

You should see 2 instances created by the Auto Scaling Group.

Copy the public ip of auto scaling group instance and open it in the web browser using port number 8080

```text
<public-ip>:8080
```

---

## Verify Domain Access

After some time, the domain vprofile.ehmutyam.xyz should become accessible securely (HTTPS).

If it is not secure, update the inbound rules for the ELB security group (vprofile-elb-sg):

Add the following rules:

- Type: HTTPS ; Port: 443 ; Source: Anywhere (IPv4) 0.0.0.0/0
- Type: HTTPS ; Port: 443 ; Source: Anywhere (IPv6) ::/0 (optional)

Test the domain again in the browser: vprofile.ehmuyam.xyz

If it still does not load securely, type the full URL manually:

```text
https:// vprofile.ehmuyam.xyz
```

Once it loads, you can simply type vprofile.ehmuyam.xyz and it will automatically redirect to the secure HTTPS version.

---
<img width="940" height="562" alt="image" src="https://github.com/user-attachments/assets/9bd5bcbf-1bce-4a14-b182-018fbd34e411" />

## CLEANUP PROCESS

First delete auto scaling group→the delete application load balancer→ delete target group→delete s3 bucket→delete ec2 instances→delete security group links→delete key pair→delete R53 records→delete r53 hosted zone→delete certificate from certificate manager→empty the created s3 bucket→later delete the bucket→delete user and access keys →delete roles
