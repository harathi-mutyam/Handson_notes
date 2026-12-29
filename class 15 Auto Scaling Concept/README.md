# Step-by-Step: Auto Scaling Concept

# Beginner-Friendly AWS Tooplate Website Project

---

## Step 1 — Launch an EC2 Instance

1. Go to AWS Console → EC2 → Launch Instance
2. Configure:
   - Name: tooplate-web-server
   - AMI: Amazon Linux 2 (64-bit, x86)
   - Instance type: t2.micro (Free Tier)
   - Key pair: Choose your saved(.pem file)
3. Network:
   - VPC: Default →Sub net :Availability Zone( 1-a)→Auto-assign Public IP: Enable
4. Security group → Select Existing group

   Allow SSH (22) myip ,HTTP with (80) All IPv4 , HTTP with (80) All IPv6

5. Click Launch Instance

<text color="success" weight="medium">Wait until instance state = “Running”.</text>

## Step 2 — Add and Attach EBS Volume

1. AWS Console → EC2 → Volumes → Create Volume
   - Size: 5 GiB→Type: gp3→Availability Zone: same as EC2 instance
2. Attach volume to instance as /dev/xvdf follow the below steps

   Ec2→Volumes→Select the Volume

   - Choose the volume you want to attach.
   - Click Actions → Attach volume.
   - Select the Instance → Instance filed : select ur ec2 instance .In the Instance field, choose the instance you want to attach the volume to.
   - Specify Device Name→Set the device name as /dev/sdf.( From f to p.It comes as xvdf-xvdp)
   - Click Attach.

### Verify Attachment

- Go to EC2 → Instances.
- Select the instance and check Storage to ensure the volume is attached.

## Step 3 — Connect to EC2 Instance

```bash
ssh -i your-key.pem ec2-user@<EC2-Public-IP> #this is used to connect to ec2-server remotely
```

---

## Step 4— Install Apache & Host Tooplate Website

```bash
sudo -i
yum install httpd wget unzip -y  #This installs apache web server , wget for downlading files and unzip for extracting ZIP files

systemctl start httpd  #  This starts the Apache web server service.
systemctl enable httpd   #this makes apache start automatically whenever server reboots
systemctl status httpd
cd /home/ec2-user   # sudo su
wget https://www.tooplate.com/zip-templates/2110_character.zip  #Download Tooplate template
unzip 2110_character.zip
cp -r 2110_character/* /var/www/html/  # Copy website files to Apache website directory
systemctl restart httpd
```

Test: http://<EC2-Public-IP> — website should appear.

### 2️ Now switch to root before working with the EBS volume

```bash
sudo -i          #  switch to root user
fdisk -l         # list all partitions on all disks # see disks This shows all attached disks on the server so I can identify my new EBS volume
fdisk /dev/xvdf  # create new partition I used fdisk to create one new partition on the EBS volume
```

Inside fdisk: n → p → 1 → <enter> → <enter> → w

Explanation: Inside fdisk:

- n → new partition
- p → primary
- 1 → partition number
- <Enter> key → default first sector
- <Enter> key → default last sector
- w → write changes and exit

```bash
fdisk -l              #list
mkfs -t ext4 /dev/xvdf1     or mkfs.ext4 /dev/xvdf1  #make file system create filesystem on our partition
mkdir -p /mnt/data  or mkdir /mnt/data  #
mount /dev/xvdf1 /mnt/data  # mount from source to destination folder
df -h # verify mount This shows mounted disks in human-readable format to confirm the volume is attached
rsync -av /var/www/html/ /mnt/data/  #this is nothing but copy command with permissions
umount /mnt/data  # Unmount before permanent mount
mv /var/www/html /var/www/html.bak  #rename html to html.bak for backup purpose
mkdir -p /var/www/html  #create directory
blkid /dev/xvdf1  #copy the UUID #this command displays the unique ID of the partition
vim /etc/fstab  #All auto-mounting settings are configured in fstab for permanent mounting
```

press i

```text
UUID=<UUID paste here> /var/www/html ext4 defaults,nofail 0 2
```

Syntax: UUID of partition mount path for EBS we use ext4 defaults,nofail 0 2

```bash
:wq   #save and exit
mount -a   #making permanent mount
df -h
ls -l /var/www/html
systemctl restart httpd
```

optional

```bash
curl localhost
```

if you get any error run these commands change the permssions

```bash
chown -R apache:apache /mnt/data
chmod -R 755 /mnt/data
```

If you get the html tags output format you are getting result

```bash
sudo reboot
```

check the security group inbound rules ssh: source:my ip has port number or not wait 30 seconds and check it again

---

## Step 8 — Create an AMI

1. EC2 → Instances → Select your instance
2. Actions → Image and Templates → Create Image
3. Name: tooplate-web-ami
4. Provide tags key and value
5. Wait until Available

<text color="success" weight="medium">Base AMI ready for scaling.it create snap shots also by default</text>

## Step 9 — Create Launch Template

1. EC2 → Launch Templates → Create
2. Name: tooplate-launch-template
3. Discription: here
4. AMI: select My AMIs → owned by me→tooplate-web-ami
5. Instance type: select t2.micro
6. Key pair: select ur keypair here
7. Networksettings →Subnet : default or select ur subnet same as ec2 instance
8. Availability Zone: select availability zone same as subnet zone here
9. Security group: same as original instance
10. Create Launch Template.

### Steps to Launch Instances from a Launch Template

1. Go to EC2 Dashboard → Launch Templates.
2. Select the checkbox of your newly created launch template.
3. Click Actions → Launch instance from template.
4. In the Number of instances field, enter 2.
5. Review the settings (instance type, key pair, subnet, etc.).
6. Click Launch instance.
7. Go to Instances in the EC2 Dashboard and confirm that 2 instances are running.

Copy the ec2 public id and check it in webbrowser

<text color="success" weight="medium">Any new instance launched will automatically use EBS for website files.</text>

## Step 10 — Create Target Group

1. Click Target Groups (under Load Balancing).
2. Click Create target group.
3. Choose Target type (e.g., Instances).
4. Enter a Name,optional: select Protocol, Port, and VPC.
5. Set Health check settings (or keep default).
6. Click Next.
7. Click Next
8. Click Create target group.

---

## Step 11— Create Application Load Balancer (ALB)

### Steps to Create an Application Load Balancer (ALB)

1. Navigate to Load Balancers

   Go to EC2 → Load Balancers → Create → Application Load Balancer.

2. Specify Basic Configuration
   - Name: tooplate-alb → Scheme: Internet-facing
3. Select Subnets

   Choose at least two public subnets in different Availability Zones.

4. Configure Security Groups

   Note: Delete the default security group that is automatically created.

   Create a new security group and attach it to the load balancer.

   Do not use the instance security group here.U must create a new one

   Steps:
   - Click Create a new security group.
   - Security group name: alb-sg
   - Description: (Provide an appropriate description.)
   - Inbound rules:
     - Type: HTTP
     - Source: Anywhere (0.0.0.0/0)
     - Click Add rule.
     - Type: Custom TCP port range: 80
     - Click the search icon next to the Description text box and select your instance-related security group (your custom instance security group).
   - Click Create security group.

5. Configure Listener
   - Protocol: HTTP
   - Port: 80

6. Configure Target Group
   - Select your existing target group: tooplate-targets
   - Target type: Instances
   - Port: 80

7. Create Load Balancer

   Click Create Load Balancer to finalize setup.

---

## Step 12 — Create Auto Scaling Group (ASG)

1. EC2 → Auto Scaling Groups → Create
2. Name: tooplate-asg
3. Launch Template: tooplate-launch-template
4. Select VPC(optional here) select Availability Zones and subnets(atleast 2 or 3)
5. Click on next
6. Select Attach to an existing Load Balancer → choose from your load balancer Target Groups
7. Select your target group here
8. Under Health Checks select Turn on Elastic Load Balancing health checks
9. Click on Next
10. Set desired capacity:
    - Desired capacity : 2
    - Min desired capacity : 1
    - Max desired capacity: 3

    under Automatic Scaling select Target tracking scaling policy here

11. Next
12. Click on Add Notification →create a Topic→Provide Send a notification to:sns here

    With these recipients:email id provide here (first Time)

    Or use the existing topic second time

13. Provide Key and Value under tags
14. Next
15. Create ASG

<text color="success" weight="medium">Auto Scaling launches instances with website files</text>

### Check Website on Auto Scaling Instances and load balancer DNS name

1. Go to EC2 → Instances.
2. Find the instance launched by the Auto Scaling Group.
3. Copy the Public IP of that instance.
4. Open a web browser and go to:

   ```text
   <Public-IP>:80
   ```

   Or http://<Public-IP>:80

5. Verify that the website is working.
6. Copy the DNS name of the created load balancer check it in browser

### To Test Auto Scaling Group

- Then, create an Auto Scaling Group by following the steps below:
  - The Auto Scaling Group will automatically launch and register new instances in the target group.check the health status

### Test the Load Balancer

- Copy the DNS name of the created load balancer (e.g.,

  ```text
  alb-webserver-77126953.us-east-1.elb.amazonaws.com
  ```

- Paste it into your browser to verify the website loads successfully.

## Process of deletion of auto scaling

First delete auto sacling group→ load balancer security group remove the inbound rule realated to security group→delete load balancer→ delete the target group →instances

### Process to Delete Auto Scaling and Related Resources

1. Delete the Auto Scaling Group
   - Go to EC2 → Auto Scaling Groups.
   - Select the Auto Scaling Group and click Actions → Delete.
   - Confirm the deletion.

   Instances created by the Auto Scaling Group will be terminated automatically.

2. Update Load Balancer Security Group
   - Go to EC2 → Security Groups.
   - Select the security group associated with the Load Balancer.
   - Remove any inbound rules related to the instance security group.

3. Delete the Load Balancer
   - Go to EC2 → Load Balancers.
   - Select the Load Balancer and click Actions → Delete.
   - Confirm deletion.

4. Delete the Target Group
   - Go to EC2 → Target Groups.
   - Select the target group and click Actions → Delete.
   - Confirm deletion.

5. Verify Instances
   - Go to EC2 → Instances.
   - Ensure all instances created by the Auto Scaling Group are terminated.

6. Delete Launch template
7. Deregister AMI , delete related snapshots of ami
8. Delete snapshots and volumes
