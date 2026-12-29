# Elastic Beanstalk Hands-On Guide: Tomcat & Python

## Step 0: IAM Roles Setup (Required First)

Before creating environments, create 2 IAM roles:

### 1️⃣ EC2 Role

- Role Name: aws-elasticbeanstalk-ec2-role
- Trusted Entity (TE): EC2
- Permissions:
  - AWSElasticBeanstalkWorkerTier
  - AWSElasticBeanstalkWebTier
  - AWSElasticBeanstalkMulticontainerDocker

### 2️⃣ Service Role

- Role Name: aws-elasticbeanstalk-service-role
- TE: Elastic Beanstalk
- Permissions:
  - AWSElasticBeanstalkService
  - AWSElasticBeanstalkEnhancedHealth

---

## Step 1: Create Tomcat Environment

1. Login to AWS Console → Elastic Beanstalk
2. Click Create Application

3. **Configuration:**
   - Environment Type: Web server environment
   - Application Name: my-web-app-elasticbeanstalk
   - Environment Name: my-web-app-elasticbeanstalk-tomcat-env
   - Domain: same as environment name → check availability
   - Platform: Tomcat (Java platform)
   - Application Code: Sample Application
   - Presets: Single Instance (Free tier)

4. **Service Access:**
   - Existing Service Role: aws-elasticbeanstalk-service-role
   - EC2 Instance Profile: aws-elasticbeanstalk-ec2-role
   - EC2 Key Pair: your saved keypair

5. Networking, Database, Tags → Optional, skip

6. **Instance Traffic & Scaling:**
   - Root Volume Type: General Purpose SSD (gp3)
   - Size: 10 GB
   - Instance Type: select t2.micro or t3.micro only (those are free tier)
   - Monitoring: Basic
   - Managed Updates: Uncheck Activated

7. Click Next → Submit
8. Wait a few minutes → AWS launches environment
9. Once ready → Check the Tomcat URL in browser

---

## Step 2: Create Python Environment

Follow the same steps as Tomcat, but change these:

- Environment Name: my-web-app-elasticbeanstalk-python-env
- Domain: same as environment name → check availability
- Platform: Python
- Everything else remains the same

Now You have 2 environments under the same application.

---

## Step 3: Swap Between Environments (Optional)

Elastic Beanstalk allows CNAME swap (blue/green deployment):

1. Go to Elastic Beanstalk → Environments
2. Select one environment (e.g., Tomcat)
3. Click Actions → Swap Environment
4. Choose the environment to swap with (e.g., Python)
5. Confirm

### ✅ Result:

- Tomcat gets Python’s URL
- Python gets Tomcat’s URL
- Zero downtime deployment

---

## Save Environment Configuration

- Go to Elastic Beanstalk → Your Environment
- Click Actions → Save Configuration
- Give it a name → Click Save

✅ This stores your environment settings (like instance type, platform, key pair, scaling).

❌ It does not save your application code.

---

## 2️⃣ Load / Use Saved Configuration

- Go to Elastic Beanstalk → Create Environment
- Choose Saved Configuration
- Pick the config you saved
- Give a new Environment Name and Domain → Click Create

✅ AWS launches a new environment with the same settings as your saved config.
