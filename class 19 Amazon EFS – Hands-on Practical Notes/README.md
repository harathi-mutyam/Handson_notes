# Amazon EFS – Hands-on Practical Notes

## 1. EFS Concept – Hands-on

### Goal

- ✔ Create EFS
- ✔ Create EC2
- ✔ Serve static website
- ✔ Mount EFS (temporary + permanent)
- ✔ Test EFS shared storage
- ✔ Create AMI and recreate EC2
- ✔ Use EFS Access Point
- ✔ Verify shared access between instances

For EFS we need a security group with NFS protocol.

---

## 2. Create Security Groups

### 2.1 Create Security Group for EC2

EC2 → Security Groups → Click on Create a security group.

- Security group name: `Mumbaiec2-sg`
- Description: security group for EC2 instances

**Add Rule in Inbound Rules**

| Type | Source |
|---|---|
| SSH | My IP |
| HTTP | All IPv4 |

### 2.2 Create Security Group for EFS

EC2 → Security Group → Create a Security Group.

- Security group name: `efs-sg`
- Description: allowing NFS from EC2 instances

**Inbound Rule**

| Type | Port Range | Source |
|---|---:|---|
| NFS | 2049 | EC2 security group (Mumbaiec2-sg) |

Whatever we created for EC2, select that security group and create that rule.

---

## 3. Create an EFS File System

Go to EFS → Create file system.

- Name: `Health Website-Efs`
- Click on Customize.
- File system type: Regional.
- Automatic backups: Check it now (checkbox check ayyi undali).
- Life cycle management: Leave the rest ones.
- Click on Next.

### Network Access

- Mount targets → Security group.
- Select here `EFS-sg` (EFS-related security group) and remove the default security group.
- Select `EFS-sg` for each and every zone.
- Click on Next → Click on Next → Create.

---

## 4. Create an EC2 Instance – webserver1

Go to EC2 → Launch an instance.

- Name: `webserver1`
- AMI: Amazon Linux.
- Key pair: Create a new key pair (`mumbaikey`).
- Security group: EC2 security group created by us (`Mumbaiec2-sg`).

### User Data under Advanced Settings

Provide the below content.

```bash
#!/bin/bash
yum install httpd wget unzip -y
systemctl start httpd
systemctl enable httpd
wget https://www.tooplate.com/zip-templates/2107_new_spot.zip
unzip 2107_new_spot.zip
cp -r 2107_new_spot/* /var/www/html/
systemctl restart httpd
```

Click on Launch Instance.

---

## 5. Connect to EC2 Using Git Bash

Go to Git Bash: Connect to the EC2 instance.

```bash
ssh -i Downloads/mumbaikey.pem ec2-user@public-ip-of-ec2
```

```bash
sudo -i
```

```bash
systemctl status httpd
```

### Check Whether the Website Is Working or Not

Go to EC2 instance → Security Group → Edit inbound rules.

- HTTP: Allow from All IPv4.

Go to browser: Paste the public IP and `:80` → Then check it now.

---

## 6. Mount EFS on EC2 Instance

Again go to Git Bash.

Install EFS utilities.

```bash
yum install -y amazon-efs-utils
```

List website files.

```bash
ls /var/www/html
```

These are files related to the website.

```bash
cd /var/www/html/
```

```bash
ls img/
```

Create a backup directory.

```bash
mkdir /tmp/images-backup
```

**Move images to the backup directory.**

```bash
mv img/* /tmp/images-backup/
```

```bash
ls img/
```

Go to EFS → Click on your file → Click on Attach → Observe the EFS mount command.
<img width="940" height="267" alt="image" src="https://github.com/user-attachments/assets/2b47466f-3fbc-4f7d-a472-a7c417caac55" />

---

## 7. Permanent Mounting in Git Bash

For permanent mounting in Git Bash:

```bash
vim /etc/fstab
```

Press `I` key and go to the end and paste this one and replace file-system-id with your file system ID (Copy File-system-id from EFS console).

### Syntax

```text
file-system-id:/ efs-mount-point efs _netdev,noresvport,tls 0 0
```

Replace `file-system-id`, `efs-mount-point`.

### Example

```text
fs-075189fe8af66ba7e:/ /var/www/html/img efs _netdev,noresvport,tls 0 0
```

Press `Esc` key → `:wq`.

Mount EFS.

```bash
mount -fav
```

Check mounted file system.

```bash
df -h
```

You can observe file was mounted with IP address.

```bash
ls img/
```

Move from source to destination folder.

```bash
mv /tmp/images-backup/* img/
```

```bash
ls img/
```

You can see all images.

---

## 8. Launch One More EC2 Instance – webserver2

Launch one more EC2 instance.

- Name: `webserver2`
- AMI: Amazon Linux.
- Key pair: `mumbaikey`.
- Security group: `Mumbaiec2-sg` (EC2 security group created by us).

### Additional Settings → User Data

```bash
#!/bin/bash
yum install httpd -y
systemctl start httpd
systemctl enable httpd
```

Click on Launch Instance.

Copy the public IP and open another Git Bash.

---

## 9. Mount EFS on the Second EC2 Instance Using NFS

Using NFS concept, mount the data to the instance.

Connect to the second EC2 instance.

```bash
ssh -i Downloads/mumbaikey.pem ec2-user@3.111.36.86
```

```bash
sudo -i
```

```bash
systemctl status httpd
```

```bash
ls /var/www/html
```

No content there in that file.

Change to the directory.

```bash
cd /var/www/html/
```

Create a directory.

```bash
mkdir img
```

```bash
ls img/
```

No content in that folder `img`.

Install NFS utilities.

```bash
yum install nfs-utils -y
```

Go to file system → Copy the DNS Name.

### NFS Mount Syntax

```bash
mount -t nfs4 paste-the-dns-name-here:/ /var/www/html/Images/
```

Below one is the command.

```bash
mount -t nfs4 fs-075189fe8af66ba7e.efs.ap-south-1.amazonaws.com:/ /var/www/html/img/
```

Check the mounted file system.

```bash
df -h
```

You can see that was mounted one with the DNS name.

```bash
ls img/
```

You can see all images related to that website here.

### Unmount EFS

```bash
umount img/
```

```bash
df -h
```

You can observe DNS name was unmounted.

---

## 10. Create Access Point in EFS

Steps to create access point in EFS:

Go to EFS → Access points → Create an access point.

- File system ID: Select it.
- Name: `healthweb-accesspoint`.
- Click on Create an access point.

Click on created access point → Copy the access point ID.

Copy the file system ID from EFS file system.

Open the second webserver Git Bash now.

Install EFS utilities.

```bash
yum install amazon-efs-utils -y
```

Open the fstab file.

```bash
vim /etc/fstab
```

Press `i` key.

Add the following entry.

```text
fs-075189fe8af66ba7e:/ /var/www/html/img efs _netdev,noresvport,tls,accesspoint=fsap-0537984d11a90015b 0 0
```

### Syntax

```text
file-system-id:/ efs-mount-point efs _netdev,noresvport,tls,accesspoint=access-point-id 0 0
```

Replace `file-system-id`, `efs-mount-point` and `access-point-id`.
<img width="940" height="148" alt="image" src="https://github.com/user-attachments/assets/82fb4084-06a0-451b-a6bc-e7bbd7d8ae86" />

---

## 11. Mount and Verify Access Point

```bash
mount -fav
```

```bash
df -h
```

```bash
cd img/
```

Create a file.

```bash
touch file1.jpg
```

```bash
ls
```

Now go to server1 and check it.

```bash
ls img/
```

You can see the image whatever you created in server2.

Go to second EC2 Git Bash, unmount it and you can create once more mount point at EFS folder.
<img width="727" height="353" alt="image" src="https://github.com/user-attachments/assets/a0cb8aeb-8cc9-46fd-9f09-6a397ab54105" />

```bash
cd
```

Press space key and Enter key.

```bash
umount /var/www/html/img/
```

```bash
df -h
```

Create a directory.

```bash
mkdir efs/
```

Mount EFS.

```bash
mount -t nfs4 dnsname-of-filesystem:/ efs/
```

```bash
df -h
```

```bash
cd efs/
```

```bash
ls
```

```bash
cd
```

Press space key and Enter key.

---

# Part 2 – EFS with AMI and Access Point Hands-on

## 12. LAB GOAL

- Create EFS.
- Create an EC2 instance.
- Mount EFS.
- Store data in EFS.
- Create an AMI + Snapshot.
- Stop and recreate the EC2 instance using the AMI.
- Verify that EFS data still exists.
- Add some content in that recreated EC2 instance.
- Later create an access point for that file system.
- Try to access EFS through access point.

---

## 13. Create Two Security Groups

### Security Group for EC2

Create one security group for EC2.

EC2 → Security Groups → Click on Create a security group.

- Security group name: `Mumbaiec2-sg`
- Description: security group for EC2 instances.

**Add Rule in Inbound Rules**

| Type | Source |
|---|---|
| SSH | My IP |
| HTTP | All IPv4 |

### Security Group for EFS

Steps to create one security group for EFS.

EC2 → Security Group → Create a Security Group.

- Security group name: `efs-sg`
- Description: allowing NFS from EC2 instances.

**Inbound Rule**

| Type | Port Range | Source |
|---|---:|---|
| NFS | 2049 | EC2 security group (Mumbaiec2-sg) |

Whatever we created for EC2, select that security group and create that rule.

---

## 14. Create an EFS File System

Go to EFS → Create file system.

- Name: `Health Website-Efs`
- Click on Customize.
- File system type: Regional.
- Automatic backups: Check it now (checkbox check ayyi undali).
- Life cycle management: Leave the rest ones.
- Click on Next.

### Network Access

- Mount targets → Security group.
- Select here `EFS-sg` (EFS-related security group) and remove the default security group.
- Select `EFS-sg` for each and every zone.
- Click on Next → Click on Next → Create.

---

## 15. Create EC2 Instance

Go to EC2 → Launch an instance.

- Name: `webserver1`
- AMI: Amazon Linux.
- Key pair: Create a new key pair (`mumbaikey`).
- Security group: EC2 security group created by us (`Mumbaiec2-sg`).

### User Data

User data under Advanced settings: Provide the below content.

```bash
#!/bin/bash
yum install httpd wget unzip -y
systemctl start httpd
systemctl enable httpd
wget https://www.tooplate.com/zip-templates/2107_new_spot.zip
unzip 2107_new_spot.zip
cp -r 2107_new_spot/* /var/www/html/
systemctl restart httpd
```

Go to Git Bash: Connect to the EC2 instance.

```bash
ssh -i Downloads/mumbaikey.pem ec2-user@public-ip-of-ec2
```

```bash
sudo -i
```

```bash
systemctl status httpd
```

---

## 16. Mount EFS on the EC2 Instance

Install EFS utilities.

```bash
yum install -y amazon-efs-utils
```

```bash
ls /var/www/html
```

These are files related to the website.

```bash
cd /var/www/html/
```

```bash
ls img/
```

Create a backup directory.

```bash
mkdir /tmp/images-backup
```

Move images to the backup directory.

```bash
mv img/* /tmp/images-backup/
```

```bash
ls img/
```

### Permanent Mounting in Git Bash

```bash
vim /etc/fstab
```

Add the following entry.

```text
fs-075189fe8af66ba7e:/ /var/www/html/img efs _netdev,noresvport,tls 0 0
```

Syntax:

```text
file-system-id:/ efs-mount-point efs _netdev,noresvport,tls 0 0
```

Mount EFS.

```bash
mount -fav
```

Check whether it is mounted or not.

```bash
df -h
```

```bash
ls img/
```

Move images from the backup directory.

```bash
mv /tmp/images-backup/* img/
```

```bash
ls img/
```

```bash
cd img
```

Create a file.

```bash
touch file1.jpg
```

```bash
ls
```

---

## 17. Create an AMI from the EC2 Instance

1. EC2 → Instances → Select your instance.
2. Actions → Image and templates → Create image (AMI).
3. Name: `EFS-AMITest`.
4. Click Create.

This creates:

- AMI.
- EBS Snapshot of root volume.

Check the AMI status changed to active or not from pending.

---

## 18. Terminate or Stop the EC2 Instance

Terminate or stop the original EC2 instance.

EFS data will not be lost, because EFS is a separate network file system.

---

## 19. Launch a New EC2 Instance Using the AMI

1. Go to AMIs → Select AMI you created.
2. Attach same security group and key pair as last EC2 instance (must allow NFS to EFS).

---

## 20. Check Whether EFS Was Mounted to New Instance or Not

Connect to the new instance.

```bash
ssh -i Downloads/keypair.pem ec2-user@public-ip
```

```bash
sudo -i
```

You can check that EFS volume was mounted in this instance also.

```bash
df -h
```

You can see all the images in EFS are here also.

```bash
ls /var/www/html/img
```

Unmount it and later try to connect with access point.

```bash
umount /var/www/html/img/
```

---

## 21. Create an Access Point for the File System

Create an access point for the file in AWS Console.

Steps to create access point in EFS:

Go to EFS → Access points → Create an access point.

- File system ID: Select it.
- Name: `healthweb-accesspoint`.
- Click on Create an access point.

---

## 22. Mount EFS Using Access Point

In Git Bash:

Install EFS utilities.

```bash
yum install amazon-efs-utils -y
```

```bash
df -h
```

Open the fstab file.

```bash
vim /etc/fstab
```

Remove old permanent mount commands and add the below access point-related commands in that file.

```text
fs-075189fe8af66ba7e:/ /var/www/html/img efs _netdev,noresvport,tls,accesspoint=fsap-0537984d11a90015b 0 0
```

### Syntax

```text
file-system-id:/ efs-mount-point efs _netdev,noresvport,tls,accesspoint=access-point-id 0 0
```

Mount EFS.

```bash
mount -fav
```

```bash
df -h
```

Go to the directory.

```bash
cd /var/www/html/img/
```

Create a file.

```bash
touch file2.jpg
```

Open first EC2 instance and observe `file2.jpg` was created.

---

# Part 3 – EFS Basic Hands-on Practice

## 23. Create Security Groups

First create a security group with:

| Type | Source |
|---|---|
| SSH | My IP |
| HTTP | All IPv4 |

Create a security group for EFS with NFS and including security group of EC2 as a description.

---

## 24. Create an EC2 Instance with User Data for Static Website

Create an EC2 instance with user data for static website.

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "Hello from EC2!" > /var/www/html/index.html
systemctl restart httpd
```

---

## 25. Connect to EC2 Instance Using Git Bash

Try launch an EC2 instance.

In Git Bash:

```bash
#!/bin/bash
```

Using SSH.

```bash
sudo -i
```

Check HTTPD status.

```bash
systemctl status httpd
```

Install EFS utilities.

```bash
yum install -y amazon-efs-utils
```

List website files.

```bash
ls /var/www/html
```

These are files related to the website.

```bash
cd /var/www/html/
```

Create a directory.

```bash
mkdir img
```

```bash
cd img
```

Create a file.

```bash
touch file1.img
```

Go back to the parent directory.

```bash
cd ..
```

```bash
ls img/
```

Create a backup directory.

```bash
mkdir /tmp/images-backup
```

Move images to the backup directory.

```bash
mv img/* /tmp/images-backup/
```

```bash
ls img/
```

---

## 26. Permanent Mounting in Git Bash

Open the fstab file.

```bash
vim /etc/fstab
```

Add the following entry.

```text
fs-075189fe8af66ba7e:/ /var/www/html/img efs _netdev,noresvport,tls 0 0
```

Mount EFS.

```bash
mount -fav
```

Check the mounted file system.

```bash
df -h
```

Go to the EFS directory.

```bash
cd /var/www/html/img/
```

Create another file.

```bash
touch file2.jpg
```

---

# Part 4 – EFS Concept – Hands-on Notes (Formatted)

## 27. Create Security Groups

### Security Group for EC2

EC2 → Security Groups → Create Security Group.

- Security group name: `Mumbaiec2-sg`
- Description: security group for EC2 instances.

**Inbound rules**

| Type | Source |
|---|---|
| SSH | My IP |
| HTTP | All IPv4 |

### Security Group for EFS

EC2 → Security Groups → Create Security Group.

- Security group name: `efs-sg`
- Description: allowing NFS from EC2 instances.

**Inbound rule**

| Type | Port Range | Source |
|---|---:|---|
| NFS | 2049 | EC2 security group (Mumbaiec2-sg) |

---

## 28. Create EFS File System

EFS → Create file system.

- Name: `Health Website-Efs`
- Click Customize.
- File system type: Regional.
- Automatic backups: Enable.
- Lifecycle management: Leave default.
- Click Next.

### Network Access

- Mount targets → Security group: Select `efs-sg`.
- Remove default security group.
- Select `efs-sg` for every AZ.
- Click Next → Next → Create.

---

## 29. Create EC2 Instance (webserver1)

EC2 → Launch instance.

- Name: `webserver1`
- AMI: Amazon Linux.
- Key pair: Create new (`mumbaikey`).
- Security group: `Mumbaiec2-sg`.

### User Data (Advanced Settings)

```bash
#!/bin/bash
yum install httpd wget unzip -y
systemctl start httpd
systemctl enable httpd
wget https://www.tooplate.com/zip-templates/2107_new_spot.zip
unzip 2107_new_spot.zip
cp -r 2107_new_spot/* /var/www/html/
systemctl restart httpd
```

Launch instance.

---

## 30. Connect from Git Bash

```bash
ssh -i Downloads/mumbaikey.pem ec2-user@<EC2-PUBLIC-IP>
```

```bash
sudo -i
```

```bash
systemctl status httpd
```

### Allow Website Access

EC2 → Instance → Security group → Edit inbound rules.

- HTTP → Allow from All IPv4.

Open browser → Paste EC2 Public IP → Website loads.

---

## 31. Mount EFS on EC2 Instance

Install EFS utilities.

```bash
yum install -y amazon-efs-utils
```

```bash
ls /var/www/html
```

```bash
cd /var/www/html/
```

```bash
ls img/
```

```bash
mkdir /tmp/images-backup
```

```bash
mv img/* /tmp/images-backup/
```

```bash
ls img/
```

### Permanent Mount Using /etc/fstab

EFS console → Copy file system ID.

```bash
vim /etc/fstab
```

Add:

```text
fs-075189fe8af66ba7e:/ /var/www/html/img efs _netdev,noresvport,tls 0 0
```

Syntax:

```text
file-system-id:/ efs-mount-point efs _netdev,noresvport,tls 0 0
```

Mount EFS.

```bash
mount -fav
```

```bash
df -h
```

```bash
ls img/
```

Move images from backup directory.

```bash
mv /tmp/images-backup/* img/
```

```bash
ls img/
```

```bash
cd img
```

```bash
touch file1.jpg
```

```bash
ls
```

---

## 32. Create an AMI from EC2 Instance

EC2 → Instances → Select instance → Actions → Image and templates → Create Image.

- Name: `EFS-AMITest`
- Click Create.

This creates:

- AMI.
- EBS snapshot.

---

## 33. Terminate or Stop EC2 Instance

EFS data not lost — stored separately.

---

## 34. Launch a New EC2 Instance From AMI

- Go to AMIs → Select AMI.
- Launch instance.
- Attach:
  - Same security group (`Mumbaiec2-sg`).
  - Same key pair.

SSH into new instance.

```bash
sudo -i
```

```bash
df -h
```

```bash
ls /var/www/html/img
```

Unmount EFS.

```bash
umount /var/www/html/img/
```

---

## 35. Create Access Point (EFS)

EFS → Access points → Create Access Point.

- File system ID: Select.
- Name: `healthweb-accesspoint`.
- Click Create.

Copy:

- File system ID.
- Access point ID.

---

## 36. Mount EFS Using Access Point

On EC2 (second instance):

Install EFS utilities.

```bash
yum install amazon-efs-utils -y
```

```bash
df -h
```

Open the fstab file.

```bash
vim /etc/fstab
```

Replace old mount entry with:

```text
fs-075189fe8af66ba7e:/ /var/www/html/img efs _netdev,noresvport,tls,accesspoint=fsap-0537984d11a90015b 0 0
```

Syntax:

```text
file-system-id:/ efs-mount-point efs _netdev,noresvport,tls,accesspoint=access-point-id 0 0
```

Mount EFS.

```bash
mount -fav
```

```bash
df -h
```

Go to the directory.

```bash
cd /var/www/html/img/
```

Create a file.

```bash
touch file2.jpg
```

### Check on server1

```bash
ls /var/www/html/img/
```

You can see `file2.jpg` from server2.
