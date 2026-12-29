# AWS EC2 Database Server Setup & Snapshot Management

## 1. Launch EC2 Instance (DB Server)

1. Go to AWS → EC2 → Launch Instance
2. Name: DB-server
3. AMI: Amazon Linux
4. Instance Type: t2.micro (or as needed)
5. Key Pair: Choose existing or create new
6. Network Settings: Select default or custom VPC/subnet(us-east-1e) and security group(exiting custom security group)
7. Security Group: Allow SSH (22) and MySQL (3306) inbound
8. Launch the instance

**Note:** Take Public IP of the instance for SSH access.

## 2. Create & Attach EBS Volume

1. Go to EC2 → Elastic Block Store → Volumes → Create Volume

   - Size: e.g., 5 GB
   - Availability Zone: same as your EC2 instance(us-east-1e)

2. Provide Tag:
3. Key: Name
4. Value: db-add-vol
5. click on create volume button
6. Select the volume → Actions → Attach Volume → choose the running EC2 instance → Device name: /dev/sdh (it will shown as in gitbash /dev/xvdh)
7. Click on attach volume button

**Note:** Newer Linux kernels may rename your devices to /dev/xvdf through /dev/xvdp internally, even when the device name entered here (and shown in the details) is /dev/sdf through /dev/sdp.

Now got instances→click on running EC2 instance id →go to storage tab→observe volume was attached

## 3. SSH into the EC2 Instance

In git bash

```bash
ssh -i ~/Downloads/keypair.pem ec2-user@<PUBLIC-IP>
sudo -i
```

---

## 4. Partition & Format the New Volume

```bash
fdisk -l                     # list all disks
df -h
fdisk /dev/xvdh              # start partitioning Inside fdisk give the below
```

Inside fdisk give the below

```bash
n   # new partition
p   # primary
1   # partition number
Enter # first sector (default)
enter      # last sector (default)
           p   # print partition table
w   # write changes and exit
```

```bash
fdisk -l                     # verify partition
df -h
mkfs.xfs /dev/xvdh1          # format with XFS filesystem for mysql
```

## 5. Mount Volume for MySQL Data

```bash
mkdir /var/lib/mysql         # create MySQL data directory
ls /var/lib/mysql
mount /dev/xvdh1 /var/lib/mysql #mount destination source
df -h                        # verify mount
```

All MySQL data will now be stored on the new volume.

## 6. Install & Start MariaDB

```bash
dnf install mariadb105-server -y   # install MariaDB/MySQL using dnf
systemctl status mariadb  # u will get error after run this command
ls /var/lib/mysql
systemctl start mariadb
ls /var/lib/mysql   # u will see the all sql files here
systemctl enable mariadb
systemctl status mariadb
q
ls /var/lib/mysql   (all red color are optional commands here)
```

## 7. Backup: Create a Snapshot

1. Go to EC2 → Volumes → Select( newly created )Volume → Actions → Create Snapshot
2. Provide Tag:
3. Key: Name
4. Value: db-add-vol-snap
5. Go to Snapshots to verify snapshot size

## 8. Simulate Data Loss & Restore from Snapshot

Go to gitbash

Remove MySQL data (simulate accidental deletion):

```bash
rm -rf /var/lib/mysql/*  # remove all files from the folder
ls /var/lib/mysql
systemctl restart mariadb  # will fail
```

To unmount the mysql storage using the below command

```bash
Umount /var/lib/mysql   # unmount the storage or disk data
```

## 9. Delete and Recreate the Volume in AWS Console

Detach and delete the existing EBS volume:go to aws console

- EC2→Volumes → select your volume→Actions → Detach Volume → Delete Volume

Restore from snapshot:

- Go to Snapshots → Select your snapshot → Actions → Create Volume from snap shot → select availiability zone must be same as ec2 zone→
- Assign key:Name ,value →(some name(snap-shot-volume-attach))
- Click on Create volume button

## 10. Attach the Restored Volume in amazon console

Again go to volumes follow the below procedure

Volumes→select Volume→actions→attach volume→under Instnace : Choose your running EC2 instance)→ Set Device Name (e.g.from f-p /dev/sdi, /dev/sdf, /dev/sdg, etc.)anyone is ok here
<img width="940" height="306" alt="image" src="https://github.com/user-attachments/assets/a605ade6-52d9-4a01-8f71-7abbb11cb552" />

## 11. Mount the Restored Volume

Again go back to gitbash

```bash
ls /var/lib/mysql  # u can not see any data there
mount /dev/xvdi1 /var/lib/mysql
df -h
ls /var/lib/mysql # after mounting u can see the data
```

## 12. Restart the Database these commands are optional

```bash
systemctl start mariadb
systemctl status mariadb
```

## 13. Copy Snapshot to Another Region

1. Go to Snapshots → Select Snapshot → Actions → Copy Snapshot
2. Select Destination Region (e.g., Mumbai)
3. Add Tags: name and value

   Key: Name

   Value: copy-snap

4. Verify snapshot appears in the destination region(mumbai)
<img width="940" height="170" alt="image" src="https://github.com/user-attachments/assets/36af5d28-3fe8-4b60-b83f-b325cc715fa5" />

Click on green link then u can see the copied snapshots

5. Delete snapshot in the destination if they are not needed

## 14. Share snapshots with other AWS accounts

### Step 1: Make sure your snapshot is un-encrypted

🔒 Encrypted snapshots cannot be shared publicly — they can only be shared with specific AWS accounts that have permissions to use the same KMS key.

To check:

1. Go to EC2 → Snapshots
2. Select your snapshot
3. In the details pane, look at “Encryption”
   - If it says “Not encrypted”, you’re good to go.
   - If it is encrypted, skip to the section “If your snapshot is encrypted” below.

### Step 2: Modify permissions to share the snapshot

From User A’s AWS account (the owner):

1. Open EC2 → Snapshots
2. Select the snapshot you want to share
3. Click Actions → Modify Permissions
4. Under Shared accounts, click Add account ID
5. Enter the 12-digit AWS Account ID of User B (no hyphens or spaces)
6. Click Save

✅ Now, the other user (User B) can see the shared snapshot in their EC2 → Snapshots → “Private Snapshots” list.

### Step 3: User B (recipient) copies the snapshot

In User B’s AWS account:

1. Go to EC2 → Snapshots
2. Click “Private Snapshots” on the left
3. Find the shared snapshot (it will show Owner = User A’s ID)
4. Select it → Actions → Copy Snapshot
5. Choose the region where your EC2 instance lives
6. Click Copy Snapshot

After a few minutes, the snapshot will appear as available under User B’s own account — now they fully own this copy and can create volumes from it.
