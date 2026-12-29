# Host Website on EC2 Using Route 53, Elastic Beanstalk and CloudFront – Hands-on Practical Notes

## 1. Host Website in EC2 Instance Using Route 53

### Create a Private Hosted Zone

- Create a private hosted zone
- Region for our VPC
- Create a record
- We create a EC2 instance in the same VPC zone
- In the security hggroup give rdp
<img width="940" height="520" alt="image" src="https://github.com/user-attachments/assets/1e8f2956-cf11-49f1-a781-a930134a0c87" />

### Terminate EC2 Instance

- Terminate the ec2 insatnce
- Web-server remains same
- Delete first a record
- Delete the zone

---

## 2. Create a Public Hosted Zone

### Domain Name

First go to godaddy.com

- Go to my products → engvil.xyz
- Click on domain → copy the domain name

In the r53

- Domain name:www.engville.xyz
- Save changes

### Add New Records in GoDaddy

Go back again to website dcc.godaddy

New records:

- Name health values: name server reord error ns-1660-ddsg
- Add one more record
- type: ns
- nam,e:www
- values : ns server record

### Create A Record in Route 53

Navigate to route 53 console:

- Create A record
- selectwebserver public address ip
- paste it here

---

## 3. Elastic Beanstalk: To Deploying Purpose We Will Use It

### Create Application

- Create application
- application namr: java-python-swap
- Description
- create the application

### Create an Environment

- Create a environamme
- tier:webserver environmenrt
- Name: java-env
- Domain:enggville
 <img width="940" height="87" alt="image" src="https://github.com/user-attachments/assets/ae8d8781-3027-4587-94b0-edd056b3c9ff" />

- Platform : tomcat
- Application code : sample
- Presets: single instance free tier eligible
- (for testing purpose we are use that one)

Next → service role:aws-elastibeanstalkrole-

Go to iam console → roles → and check the roles created or not
<img width="940" height="163" alt="image" src="https://github.com/user-attachments/assets/adac4031-f6fe-45a7-a515-cf5e1bd77e22" />
<img width="940" height="336" alt="image" src="https://github.com/user-attachments/assets/c7d06221-008d-4b05-bfbd-df41a01d5461" />

### Environment Configuration

- Ec2keypair-mumbaikey
- Vpc: default vpc
- Public ip address don’t enable it
- Instance subnets: select 2 subnets

**Security group:** leave it don’t choose eny one

**Instance types:** 2 are required

- Monitoring: system : basic
- Manage updates: disable it
- Leave it all

```text
Engvix#
```

### Create One More Environment

Create one more environemt: now

- nowname of environment: python-env
- monitoring:basic
- Manage updates: disable it don’t enable it here

Only one bucket was created because

### Check Environment

After status of environment is green → click on environment id → cop y the dns name → paste it in browser and check it noe

### Swap Environment Domain

Go to applications → go java env → actions → swap env domain →

Choose environment: here where u want to change

### Delete Environments

First delete environments → then delete the application

---

## 4. CloudFront

If the application is int us region and user is trying to access from the Mumbai it will takes some time high latency

To avoid to that we will maintain cached memory to avoid low latency

### CDN

Cloud front → create distribution →

---

# Host a Website on EC2 Using Route 53

## Step 1: Create EC2 Instance

1. Go to EC2
2. Create instance → Select Amazon Linux / Ubuntu
3. Add security group:
   - HTTP (80)
   - HTTPS (443)
   - SSH (22)

Instance now has a Public IP (example: 13.232.11.22)

---

## Step 2: Create a PUBLIC Hosted Zone

A public hosted zone allows people on the internet to open your website.

1. Go to Route 53 → Hosted Zones
2. Click Create Hosted Zone
3. Domain name:
4. engville.xyz
5. Type: Public Hosted Zone

AWS will show 4 name servers (NS records).

Keep this page open — you will paste them into GoDaddy.

---

## Step 3: Add AWS Name Servers in GoDaddy

1. Go to GoDaddy.com
2. Go to My Products
3. Select your domain engville.xyz
4. Click Manage DNS
5. Under Nameservers → Change → set custom nameservers
6. Copy the 4 values from AWS Route 53 and paste here

**Example (don’t use these, yours will be different):**

```text
ns-113.awsdns-05.com
ns-850.awsdns-44.net
ns-1012.awsdns-20.org
ns-1735.awsdns-24.co.uk
```

Save.

---

## Step 4: Create A Record in Route 53

Now make your domain point to your EC2 instance.

In Route 53 → Your domain → Create Record

- Record name: www
- Record type: A
- Value: your EC2 public IP

Example: 13.232.11.22

Save.

✔️ Now your website opens using

```text
www.engville.xyz
```

---

# 🌱 PART 2: PRIVATE HOSTED ZONE (Beginner Explanation)

This is used ONLY inside your VPC (internal company network).

### Steps

1. Route 53 → Create Hosted Zone
2. Choose Private Hosted Zone
3. Select your VPC
4. Create an A record that points to EC2 private IP
5. EC2 instances inside VPC can access it

**Example:**

```bash
ping webserver.internal
```

If you delete EC2, DNS stops working.

---

# 🌱 PART 3: Elastic Beanstalk (Very Simple)

Elastic Beanstalk = Service that automatically creates:

- EC2
- Load balancer
- Auto scaling
- CloudWatch
- S3 for code

You just upload code — AWS handles setup.

## Step 1: Create Application

1. Go to Elastic Beanstalk
2. Click Create Application
3. Application name:
4. java-python-swap

## Step 2: Create Java Environment

1. Create Environment → Web Server
2. Name:
3. java-env
4. Platform: Tomcat
5. Application code: Sample
6. Preset: Single instance (free tier)
7. Leave all default settings
8. Create environment

Wait until it becomes Green.

**Test:**

- Copy the Environment URL
- Paste in browser

## Step 3: Create Python Environment

1. Create another environment
2. Name:
3. python-env
4. Platform: Python
5. Application code: Sample
6. Create environment

Test it in browser after it turns Green.

---

# 🌱 PART 4: Swap Environment URLs (Very Easy)

Suppose:

- Java is old version
- Python is new version

You want to make Python the live environment.

### Steps

1. Go to Elastic Beanstalk → Applications
2. Select the application
3. Click java-env
4. Actions → Swap environment URLs
5. Select python-env → Confirm

Now:

- python-env becomes production
- java-env becomes staging

---

# 🌱 PART 5: CloudFront (Very Easy Explanation)

CloudFront is used for:

- Faster website loading
- Caching
- Low latency

**Example:**

- Your server is in US
- User is in India
- Without CloudFront: Slow
- With CloudFront: Fast (cached copy in Mumbai)

---

# 🌱 PART 6: When Finished

Delete:

- Elastic Beanstalk environments
- Elastic Beanstalk application
- EC2 instance (optional)
- Hosted zones (if not needed)
