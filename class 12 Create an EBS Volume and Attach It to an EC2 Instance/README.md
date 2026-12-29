# How to Create an EBS Volume and Attach It to an EC2 Instance

# 🧱 Host Web Server Images on a New EBS Volume (Amazon Linux EC2)

---

## 🌐 1 | Create an EBS Volume

1. Go to **EC2 → Elastic Block Store → Volumes → Create Volume**.
2. **Size:** 5 GB.
3. **Availability Zone:** Same as your EC2 instance (e.g. `us-east-1a`).
4. **Tags:** Key = `Name`, Value = `webvol`.
5. Click **Create Volume**.

<text color="success" weight="medium">EC2 and EBS must be in the same Availability Zone.</text>

---

## 📎 2 | Attach the Volume to Your Instance

1. Volumes → Select your `webvol` → Actions → Attach Volume.
2. Choose your running EC2 instance.
3. **Device name:** `/dev/sdf` (from f to p I can select).
4. Click **Attach Volume**.

---

## 💻 3 | Connect to EC2 (SSH) – Go to Git Bash

```bash
ssh -i ~/Downloads/linuxkeytest.pem ec2-user@<PUBLIC-IP>

sudo -i
```

---

## ⚙️ 4 | Check Web Server and Existing Data

```bash
yum install httpd wget unzip -y

systemctl status httpd
```

Press `q`.

```bash
systemctl start httpd

systemctl enable httpd
```

Go to `tooplate.com` and copy the URL (check on EC2 hands-on concept).

```bash
wget https://www.tooplate.com/zip-templates/2103_central.zip

ls

unzip 2103_central.zip
# To unzip purpose: Unzip content

ls

ls /var/www/html/

cp -r 2103_central/* /var/www/html/

ls /var/www/html/
# List the content in html folder

ls /var/www/html/images/
# Check the content in images folder
```

---

## 🧮 5 | Detect and Partition the New Disk

```bash
fdisk -l
# List disks

fdisk /dev/xvdf
# Start partition tool
```

Inside `fdisk`, type the following keys in order:

```text
p
n
p
[Enter]
[Enter]
[Enter]
w
```

- `p` for primary partition.
- `n`: New.
- `p`: Print.
- `w`: Save.

Then verify:

```bash
fdisk -l
# You can find the partition was created.
```

```bash
mkfs
```

Press **Tab 2 times** (optional).

```bash
mkfs.ext4 /dev/xvdf1
# Format the New Partition
```

### Backup Existing Images

```bash
mkdir /tmp/img-backup
# Backup Existing Images purpose: Create a folder
```

```bash
mv /var/www/html/images/* /tmp/img-backup/
# Move the content
```

```bash
ls /var/www/html/images/
# It is empty now
```

---

## 🔗 6 | Mount the New Volume

```bash
mount /dev/xvdf1 /var/www/html/images

df -h
```

---

## 🔁 7 | Restore Images and Restart Apache

```bash
mv /tmp/img-backup/* /var/www/html/images/

systemctl restart httpd

df -h
```

### Unmount Later – Do Permanent Mount

```bash
umount /var/www/html/images/
# Unmount the volume
```

```bash
df -h
# You can observe it was unmounted.
```

---

## 🧷 8 | Make the Mount Permanent

1. Open the fstab file:

```bash
vi /etc/fstab
```

2. Press `i` key.
3. Add this line at the end:

```text
/dev/xvdf1   /var/www/html/images   ext4   defaults   0 0
```

4. Save and exit (`Esc` → `:wq`).

### Then Again Mount Test

```bash
mount -a
# Mount command after permanent mount
```

```bash
df -h
# You can observe now it was mounted.
```

---

## 🧹 9 | Detach and Delete the Volume (Safely)

1. Backup any data you need.
2. Unmount on EC2:

```bash
umount /var/www/html/images
```

3. Remove the entry from `/etc/fstab` (using `vi /etc/fstab`).
4. In AWS Console:

   - Volumes → Select → Actions → Detach Volume.
   - If stuck, use Force Detach.
   - Then Delete Volume.

5. Confirm in EC2 → Storage that only the root volume remains.

---

# Running Notes with Pictures

## 10 | Create an EBS Volume

Select **Create Volume** → Give size `5GB` → Select availability zone where EC2 instance created, for example: `us-east-1a` → Under Tags provide key as `Name` and value `webvol` → Create Volume.

See the below images.
<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/ab9301c5-3d18-45bf-b9ae-01919b7adda4" />
<img width="940" height="215" alt="image" src="https://github.com/user-attachments/assets/43648a52-a8c3-48a9-a5cd-ff7f7c752b8a" />

EC2 instance and volume must be in the same Availability Zone.
<img width="940" height="295" alt="image" src="https://github.com/user-attachments/assets/32c05ba0-0033-4c2d-982c-e5f652cee314" />
<img width="940" height="237" alt="image" src="https://github.com/user-attachments/assets/80f92521-9de9-496f-be57-8e98c0a44384" />


## 11 | Attach the Volume

Go to **Volumes** → Check the volume whatever you created here, select whether my `Webvol` is there or not → Next select the created volume (Checkbox) → Go to **Actions** → **Attach Volume** → Select current running instance (for example, whatever you created recently in AWS instances) → Select Device Name `/dev/sdf` → Click on **Attach Volume**.

Check the below images for reference.
<img width="940" height="240" alt="image" src="https://github.com/user-attachments/assets/1019b460-5d59-48e9-bfc5-84b2f24f26dc" />
<img width="940" height="343" alt="image" src="https://github.com/user-attachments/assets/bcbeeddf-6067-43e7-b85e-39486d69a637" />

## 12 | How to Check the Volume Attached or Not

Go to **Instances** → Click on the instance you are using → Go to **Storage**.
<img width="940" height="359" alt="image" src="https://github.com/user-attachments/assets/f1d88ede-72d9-4799-9c08-9b20cc6ac649" />

---

# Attach and Mount a New Volume to Store Web Server Images Without Losing Existing Data from CLI

## 13 | How to Attach and Use a New Disk Volume for Web Server Images

**Question:**

How do you set up a new disk partition and mount it to store web server images without losing the existing image files?

Here are the steps and explanation:

### Check Apache Status

```bash
systemctl status httpd
```

### Check Existing Web Server Files

```bash
ls /var/www/html/

ls /var/www/html/images/
```

### Check Disks and Available Storage

```bash
fdisk -l

df -h
```

### Start the Partition Tool

```bash
fdisk /dev/xvdf
```

### Verify Partition

```bash
fdisk -l
```

### Check Available Filesystem Formatting Commands

```bash
mkfs
```

Press **Tab 2 times** here and observe.

### Format the New Partition

```bash
mkfs.ext4 /dev/xvdf1
```

### Clear the Terminal

```bash
clear
```

### Check Existing Images

```bash
ls /var/www/html/images/
```

### Create Backup Directory

```bash
mkdir /tmp/img-backup
```

### Move Existing Images to Backup

```bash
mv /var/www/html/images/* /tmp/img-backup/
```

### Check the Images Directory

```bash
ls /var/www/html/images/
```

### Mount the New Volume

```bash
mount /dev/xvdf1 /var/www/html/images
```

### Check Disk Usage

```bash
df -h
```

### Restore the Backup Images

```bash
mv /tmp/img-backup/* /var/www/html/images/
```

### Restart Apache

```bash
systemctl restart httpd
```

### Unmount the Volume

```bash
umount /var/www/html/images/
```

### Check Disk Usage Again

```bash
df -h
```

### Edit fstab

```bash
vi /etc/fstab
```

Add the following line:

```text
/dev/xvdf1   /var/www/html/img   ext4   defaults   0 0
```

### Check Disk Usage

```bash
df -h
```

### Mount All Entries from fstab

```bash
mount -a
```

### Verify Mounting

```bash
df -h
```

### View Command History

```bash
history
```

---

# Steps: Check These Steps for Permanent Mounting Using Rupa Code

## 14 | Connect to EC2

```bash
ssh -i your-key.pem ec2-user@<EC2-Public-IP>

sudo -i
```

## 15 | Install Apache and Required Packages

```bash
yum install httpd wget unzip -y
```

## 16 | Start and Enable Apache

```bash
systemctl start httpd

systemctl enable httpd

systemctl status httpd
```

## 17 | Check Existing Web Root

```bash
ls /var/www/html/
```

## 18 | Download Website Template

```bash
wget https://www.tooplate.com/ziptemplates/2110_character.zip

unzip 2110_character.zip

cp -r 2110_character/* /var/www/html/

ls /var/www/html/

systemctl restart httpd
```

## 19 | Create Backup Directory and Move Existing Website Files

```bash
mkdir /tmp/backup

mv /var/www/html/* /tmp/backup/
```

## 20 | Detect and Partition the New Disk

```bash
fdisk -l

fdisk /dev/xvdf
```

Inside `fdisk`, enter:

```text
n
p
1
1
w
```

## 21 | Verify and Format the Partition

```bash
fdisk -l

mkfs.ext4 /dev/xvdf1
```

## 22 | Mount the New Volume to Apache Web Root

```bash
mount /dev/xvdf1 /var/www/html

df -h
```

## 23 | Restore Website Files

```bash
mv /tmp/backup/* /var/www/html/

ls /var/www/html/
```

## 24 | Unmount the Volume

```bash
umount /var/www/html/

ls /var/www/html/

df -h
```

## 25 | Make the Mount Permanent

```bash
vim /etc/fstab
```

Add the following line:

```text
/dev/xvdf1   /var/www/html/   ext4   defaults   0 0
```

### Mount All Entries

```bash
mount -a

df -h
```

### Restart Apache

```bash
systemctl restart httpd
```

### View Command History

```bash
history
```

---

# Important Practical Notes

## 26 | Fdisk Key Instructions

At line number 7:

Press `m`, `p`, `n`, `p`, `Enter`, `Enter`, `Enter`, `w` keys.

After 8th step press `mkfs` and Tab button 2 times: then you can see the list of mkfs files.

## 27 | Permanent Mounting Using vi Editor

Line number 22 `vi /etc/fstab`: This process is to make permanent MOUNTING using VI editor.

Add the below lines in vim editor at the end of all lines in vim editor:

```text
/dev/xvdf1   /var/www/html/img   ext4   defaults   0 0
```

Then press `Esc` key and then press `:wq`.

If the process is running we cannot unmount it. We must stop the process then unmount it.

---

# Part 28 | From User Interface
<img width="940" height="404" alt="image" src="https://github.com/user-attachments/assets/d8e008a6-c058-4dc2-8eec-27048019c1a7" />

When the volume is detached then only we can delete the extra volume.

If detach is not working, you can force detach the volume (from Actions).

Now you can delete the volume.

Check the volumes list.

Go to EC2 instance and check how many volumes are attached to the EC2 instance now.

You can observe now only one volume is there.

After deleting the volumes, you must delete from the vim also.

### Open fstab

```bash
vi /etc/fstab
```
<img width="553" height="150" alt="image" src="https://github.com/user-attachments/assets/f3d8424a-0179-45f7-bdcf-b9bf9edf5496" />

From the vim editor we must delete whatever we added:

1. Press `i`.
2. Delete the content.
3. Press `Esc`.
4. Press `:wq`.

---

# Part 29 | Important Terms

## What Is httpd?

`Httpd` means HTTP daemon.

## What Is a Snapshot?

Snapshot is nothing but backup of the volume.

A snapshot in AWS (specifically an EBS snapshot) is a point-in-time backup of an Amazon EBS volume.


### Snapshots (Backup)

- A Snapshot is a point-in-time backup of an EBS volume.
- You can create it from the Volume page → Actions → Create Snapshot.
- Snapshots are stored in S3 and can be used to recreate volumes later.

---
<img width="553" height="150" alt="image" src="https://github.com/user-attachments/assets/3092ec11-1c59-45e5-9f82-f8aaa5fd8a29" />
# Part 30 | Distribution and Package Manager

To know the detailed information (name, version, etc.) about the distribution, we use:

```bash
cat /etc/os-release
```

---

# Part 31 | Snapshots (Backup)

- A Snapshot is a point-in-time backup of an EBS volume.
- You can create it from the Volume page → Actions → Create Snapshot.
- Snapshots are stored in S3 and can be used to recreate volumes later.

---

# End of Practical Notes
