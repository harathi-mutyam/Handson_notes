# Hosting a Static Website on AWS EC2

## Part 1: Hosting a Static Website on an EC2 Ubuntu Instance

### Goal
Hosting a static website on an EC2 Ubuntu instance using Apache Web Server.

---

## 🧭 1. Launch an EC2 Ubuntu Instance

### Steps:

1. Go to AWS Console → EC2 → Instances → Launch Instance.
2. **Name and Tags:**

   Example: `StaticWebServer`

3. **AMI (Amazon Machine Image):**

   Choose Ubuntu Server 22.04 LTS.

4. **Instance Type:**

   Select `t2.micro` (Free Tier).

5. **Key Pair:**

   Choose an existing key pair (e.g., `linuxkeytest.pem`).

6. **Network Settings:**

   - Select an existing custom created security group that group must have a port number (80) so I selected `cutomcreatedsecuritygroup`.
   - Ensure it has port 80 (HTTP) open.

   (This allows web traffic to reach your site.)

7. Click **Launch Instance**.

---

## 🔑 2. Connect to Your EC2 Instance

After the instance is running:

1. Copy its Public IP address.
2. Open Git Bash (or any SSH terminal).
3. Run the SSH command:

```bash
ssh -i Downloads/linuxkeytest.pem ubuntu@<public-ip>

# Purpose:
# Connects to the EC2 Ubuntu instance using the specified private key.
# Replace <public-ip> with your EC2's actual public IP address.
```

4. When prompted, type `yes`.
5. Switch to root user and clear screen:

```bash
sudo -i

# Purpose:
# Switches to the root user.
```

```bash
clear

# Purpose:
# Clears the terminal screen.
```

---

## ⚙️ 3. Install Apache Web Server

Run the following commands:

```bash
apt update && apt install apache2 unzip -y

# Purpose:
# Updates the Ubuntu package information.
# Installs Apache2 and unzip.
```

### Check Apache Status

```bash
systemctl status apache2

# Purpose:
# Checks the status of the Apache web server.
#
# Expected Status:
# active (running)
```

You should see:

```text
active (running)
```

If not, start Apache manually:

```bash
systemctl start apache2

# Purpose:
# Starts the Apache web server.
```

---

## 🧱 4. Download a Website Template

Example: From https://www.tooplate.com/

1. Visit the website.
2. Choose a free template (e.g., Barista Cafe).
3. Right-click → Inspect → Go to Network tab.
4. Click Download.
5. Find and copy the Request URL (the `.zip` link), e.g.:

```text
https://www.tooplate.com/zip-templates/2137_barista_cafe.zip
```

---

## 📦 5. Download and Extract the Template in EC2

In your terminal (Git Bash connected to EC2):

```bash
wget https://www.tooplate.com/zip-templates/2137_barista_cafe.zip

# Purpose:
# Downloads the website template ZIP file from the provided URL.
```

### List the Downloaded File

```bash
ls

# Purpose:
# Lists files and directories in the current directory.
```

### Unzip the Downloaded File

```bash
unzip 2137_barista_cafe.zip

# Purpose:
# Extracts the contents of the downloaded ZIP file.
```

### List Extracted Contents

```bash
ls

# Purpose:
# Displays the extracted website directory and files.
```

---

## 📂 6. Deploy Website Files to Apache Directory

Copy all template files to Apache's web root directory:

```bash
cp -r 2137_barista_cafe/* /var/www/html/

# Purpose:
# Copies all files and directories from the extracted website template
# into Apache's default web root directory.
```

Now check if files are copied:

```bash
ls /var/www/html/

# Purpose:
# Lists the files and directories deployed to Apache's web root.
#
# Expected Files:
# index.html
# css
# images
# js
```

You should see files like:

- `index.html`
- `css`
- `images`
- `js`

---

## 🔍 7. Verify Apache and Port 80

Check if Apache is running:

```bash
ps -ef | grep apache2

# Purpose:
# Displays Apache-related running processes.
#
# Expected Output:
# root      2260     1  0 10:00 ?  00:00:00 /usr/sbin/apache2 -k start
# www-data  2261  2260  0 10:00 ?  00:00:00 /usr/sbin/apache2 -k start
```

Find the root process ID (PID) — for example: `2260`.

Then check the port Apache is listening on:

```bash
ss -tunlp | grep 2260

# Purpose:
# Checks the listening network sockets associated with the Apache
# root process ID.
#
# Expected Output:
# tcp   LISTEN   0   511   *:80   *:*   users:(("apache2",pid=2260,fd=4))
```

If you see:

```text
*:80
```

Apache is correctly serving on port 80.

---

## 🌍 8. Access Your Website

1. Go to your AWS EC2 console.
2. Copy your instance's Public IPv4 address.
3. Paste it into your browser like this:

```text
http://<public-ip>:80
```

Example:

```text
http://18.220.74.56:80
```

You should now see your static website (the Tooplate template).

---

## 🚪 9. Exit the Instance

After testing, exit SSH.

Go to Git Bash:

```bash
exit

# Purpose:
# Exits the current SSH session and returns to the local terminal.
```

---

# Running Notes: How to Host a Static Website in an EC2 Instance

## 10. Create an EC2 Ubuntu Instance

Create an EC2 Ubuntu instance.

For this:

1. Under **Name and Tags**, provide a name.
2. Select Ubuntu.
3. Select an existing Key Pair.
4. Under **Network Settings**, select an existing security group.
5. That group must have a port number (80), so I selected `cutomcreatedsecuritygroup`.
6. Check the below image.
<img width="940" height="409" alt="image" src="https://github.com/user-attachments/assets/d99777d2-04ce-4b4a-8b4d-b6a4a9e4c686" />

In this security group I have created all ports with inbound rules. Check the above notes How to create custom created security group.

Finally select **Create Instance**.

## 11. Connect to the EC2 Instance

Go to **Instances** → Select the recently created instance and copy the Public IP.

**Now go to Git Bash.**

```bash
ssh -i Downloads/linuxkeytest.pem ubuntu@<public-ip>

# Purpose:
# Connects to the EC2 Ubuntu instance using the private key.
# Replace <public-ip> with the actual public IP address.
```

```bash
yes

# Purpose:
# Accepts the SSH host authenticity confirmation when prompted.
# Type yes at the SSH confirmation prompt.
```

```bash
sudo -i

# Purpose:
# Switches to the root user.
```

```bash
clear

# Purpose:
# Clears the terminal screen.
```

## 12. Install Apache and Unzip

```bash
apt update && apt install apache2 unzip -y

# Purpose:
# Updates package information and installs Apache2 and unzip.
```

### Check Apache Status

```bash
systemctl status apache2

# Purpose:
# Checks whether the Apache service is running.
```
<img width="940" height="312" alt="image" src="https://github.com/user-attachments/assets/4fbd84bc-65d9-4176-9744-72ecd84fb066" />

## 13. Download a Website Template from Tooplate

Go to `tooplate.com`.

1. Select and choose one template.
2. Go down to see or observe the Download option.
3. After seeing that, right-click somewhere.
4. Select **Inspect**.
5. Go to the **Network** tab.
6. Click Download.
7. Copy the URL of the ZIP file.
<img width="940" height="423" alt="image" src="https://github.com/user-attachments/assets/5a42dc83-209d-4494-b366-58e472c4c6e9" />

Copy the Request URL, for example:

```text
https://www.tooplate.com/zip-templates/2137_barista_cafe.zip
```

## 14. Download the ZIP File in Git Bash
open Gitbash 
<img width="940" height="326" alt="image" src="https://github.com/user-attachments/assets/c039a27c-6aff-4ef0-99cc-9740c6d06205" />

```bash
wget https://www.tooplate.com/zip-templates/2137_barista_cafe.zip

# Purpose:
# Downloads the website ZIP file to the current EC2 directory.
```

### List Files

```bash
ls

# Purpose:
# Lists the downloaded ZIP file.
```

### Extract the ZIP File

```bash
unzip 2137_barista_cafe.zip

# Purpose:
# Extracts the downloaded website template.
```

### List Extracted Files

```bash
ls

# Purpose:
# Displays the extracted directory and files.
```

## 15. Copy Website Files to Apache Web Root

```bash
cp -r 2137_barista_cafe/* /var/www/html/

# Purpose:
# Copies all files and directories from the website template
# into the Apache web root directory.
```

`/var/www/html/` all files of website saved in that location.
<img width="940" height="114" alt="image" src="https://github.com/user-attachments/assets/09071dcd-3ade-40cc-8bd4-05c45905c462" />

### List Apache Web Root Files

```bash
ls /var/www/html/

# Purpose:
# Lists all website files saved in the Apache web root directory.
```
<img width="940" height="56" alt="image" src="https://github.com/user-attachments/assets/64a8f0d9-3a84-4eab-8e13-bef5a2d3e54c" />

## 16. Verify Apache Processes

```bash
ps -ef | grep apache2

# Purpose:
# Displays the Apache processes.
```
<img width="940" height="92" alt="image" src="https://github.com/user-attachments/assets/fb8c56df-e1e5-45f2-8b5b-5fd4ec0d147c" />

Copy the root user process ID. Here it is `2260`.

### Check the Port Number of the Root Process

```bash
ss -tunlp | grep 2260

# Purpose:
# Checks the listening port associated with the Apache root process ID.
```
<img width="940" height="60" alt="image" src="https://github.com/user-attachments/assets/7c183623-5f62-4ad0-8ca1-651eb63791de" />

If you get `*:80` after running the above command, the procedure was successful.

## 17. Test the Website in a Browser

1. Go to the current EC2 instance.
2. Copy the Public IP.
3. Paste it into a browser.
4. Put:

```text
http://<public-ip>:80
```
<img width="940" height="135" alt="image" src="https://github.com/user-attachments/assets/4fcbb34e-71d3-44b5-a0a2-9d9c01115452" />
<img width="940" height="299" alt="image" src="https://github.com/user-attachments/assets/c783f277-322e-4ab2-839d-4179525a868e" />

## 18. Exit from Git Bash

```bash
exit

# Purpose:
# Exits the SSH connection to the EC2 instance.
```

These are the commands we followed to host a static website in an EC2 instance from the command-line interface (Git Bash).

---

# Part 2: Hosting a Static Website on AWS EC2 (Amazon Linux)

### Goal

Launch an Amazon Linux EC2 instance, install a web server, and host a static website.

---

## Step 1 — Launch an EC2 Instance

1. AWS Console → EC2 → Launch Instance.
2. **Name:**

   `staticwebpagehost-amazon-linux-practice`

3. **AMI:**

   Amazon Linux (latest version).

4. **Key Pair:**

   Select an existing key or create a new one.

5. **Network Settings → Edit Subnet:**

   - Choose subnet in `us-east-1a` (or default if unsure).

6. **Security Group:**

   - Select existing security group with port 80 open (HTTP).

7. Click **Launch Instance**.

---

## Step 2 — Connect to EC2 Instance (Git Bash)

### Connect to Instance Using Your Key

```bash
ssh -i Downloads/linuxkeytest.pem ec2-user@<EC2_Public_IP>

# Purpose:
# Connects to the Amazon Linux EC2 instance using the specified private key.
# Replace <EC2_Public_IP> with the instance's actual public IP address.
```

### Switch to Root User

```bash
sudo -i

# Purpose:
# Switches to the root user.
```

`ec2-user` is the default user for Amazon Linux.

---

## Step 3 — Install Web Server (Apache)

### Update Packages and Install httpd, wget and unzip

```bash
yum install httpd wget unzip -y

# Purpose:
# Installs Apache (httpd), wget, and unzip using the yum package manager.
```

### Check Apache Status

```bash
systemctl status httpd

# Purpose:
# Checks the status of the Apache httpd service.
# Press q to exit the status screen.
```

### Start Apache Service

```bash
systemctl start httpd

# Purpose:
# Starts the Apache web server.
```

### Enable Apache to Start on Boot

```bash
systemctl enable httpd

# Purpose:
# Configures Apache to start automatically when the instance boots.
```

### Confirm Apache Is Running

```bash
systemctl status httpd

# Purpose:
# Checks whether the Apache web server is active.
```

### Important Terms

| Term | Description |
|---|---|
| `yum` | Package manager used by the Amazon Linux version in this exercise. |
| `httpd` | Apache web server package and service name. |
| `systemctl` | Command used to manage system services. |

---

## Step 4 — Download a Website Template

1. Go to `tooplate.com`.
2. Choose a template.
3. Copy the download URL.
4. Use `wget` to download the ZIP file.

### Download the Template

```bash
wget https://www.tooplate.com/zip-templates/2103_central.zip

# Purpose:
# Downloads the Central website template ZIP file.
```

### List Files

```bash
ls

# Purpose:
# Displays the downloaded ZIP file.
```

### Unzip the Downloaded Template

```bash
unzip 2103_central.zip

# Purpose:
# Extracts the contents of the downloaded ZIP file.
```

### List Extracted Contents

```bash
ls

# Purpose:
# Displays the extracted website directory and files.
```

---

## Step 5 — Copy Website Files to Apache Root

### Change Directory to Apache Root

```bash
cd /var/www/html/

# Purpose:
# Changes the current directory to Apache's default web root.
```

### Copy All Template Files to Web Server Root

```bash
cp -r /home/ec2-user/2103_central/* /var/www/html/

# Purpose:
# Copies all files and directories from the extracted template
# into Apache's web root directory.
```

### List Files in Web Root

```bash
ls /var/www/html/

# Purpose:
# Lists the website files deployed to Apache's web root.
```

`/var/www/html/` is the default web root for Apache on Amazon Linux.

---

## Step 6 — Verify Apache Is Running

### Check Running Processes for httpd

```bash
ps -ef | grep httpd

# Purpose:
# Displays the Apache httpd processes currently running.
```

Open a browser and enter your EC2 Public IP. You should see the static website.

---

## Step 7 — Optional Commands

### Restart Apache

```bash
systemctl restart httpd

# Purpose:
# Restarts the Apache web server.
```

### Check Website Content

```bash
ls /var/www/html/

# Purpose:
# Lists the files and directories in the Apache web root.
```

### Remove Old Files if Needed

```bash
rm -rf /var/www/html/*

# Purpose:
# Removes all non-hidden files and directories inside Apache's web root.
# This is a destructive command.
```

---

# Final Summary

| Activity | Ubuntu EC2 | Amazon Linux EC2 |
|---|---|---|
| Default SSH user | `ubuntu` | `ec2-user` |
| Package manager | `apt` | `yum` |
| Apache package | `apache2` | `httpd` |
| Apache service | `apache2` | `httpd` |
| Web root | `/var/www/html/` | `/var/www/html/` |
| Start Apache | `systemctl start apache2` | `systemctl start httpd` |
| Check Apache | `systemctl status apache2` | `systemctl status httpd` |
| Enable on boot | `systemctl enable apache2` | `systemctl enable httpd` |

**End of Practical: Hosting a Static Website on AWS EC2**
