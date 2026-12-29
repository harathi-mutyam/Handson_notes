# Hands-on Jenkins – Jenkins Server Setup and Job Configuration
<img width="940" height="384" alt="image" src="https://github.com/user-attachments/assets/390fc4f9-4887-41d9-abb0-1a54995741ac" />
<img width="940" height="421" alt="image" src="https://github.com/user-attachments/assets/d5efbfc3-d381-4063-8049-6e15932fa562" />
<img width="940" height="298" alt="image" src="https://github.com/user-attachments/assets/35ea792f-48f1-47db-b454-a589613cd0f8" />

## Part 1: Jenkins Server Setup

### 1. Launch an EC2 Instance

Launch instance with the following details:

| Setting | Value |
|---|---|
| Name | ubuntu (free server) |
| Instance Type | t2 small |
| Key Pair | Jenkins.pem |
| Security Group Name | jenkin-testg |
| Inbound Rule 1 | SSH from My IP |
| Inbound Rule 2 | Custom TCP, Port Range: 8080, My IP |

Click on **Launch Instance**.

### 2. Connect to the EC2 Instance Using Git Bash

```bash
ssh -i Downloads/jenkinskey.pem ubuntu@3.75.186.144
```

Switch to the root user:

```bash
sudo -i
```

### 3. Install Java 21

In browser:

`jenkins.io/doc` → Download → Ubuntu

Update command here check it later.

```bash
sudo apt update
sudo apt install openjdk-21-jdk -y   # installing java 21
java -version
```
<img width="940" height="118" alt="image" src="https://github.com/user-attachments/assets/8e3f3643-6c57-48b6-a90a-fc49419832a3" />

### 4. Install Jenkins

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update

sudo apt install Jenkins
```

Press `y`.

Ubuntu will give very much flexibility with Jenkins that’s why we are using this.

### 5. Check Jenkins Status

```bash
systemctl status jenkins
```

Home directory for Jenkins is `/var/lib/Jenkins/`.

```bash
ls /var/lib/jenkins/
```

### 6. Access Jenkins in Browser

Go to browser and paste the public IP address of EC2 instance with port `8080`.

```text
<public-ip>:8080
```
<img width="940" height="251" alt="image" src="https://github.com/user-attachments/assets/f830e226-6054-4700-8bba-dca9f2de5c95" />

### 7. Get the Initial Admin Password

Go to Git Bash:

```bash
cat /var/lib/jenkins/secrets/initialAdminPassword
```

Displays the initial admin password for Jenkins after installation. To log in to Jenkins for the first time via the web UI.

Copy the password and paste in browser.

### 8. Install Jenkins Plugins

- Click on **Select plugins**.
- Check the **Dashboard view** checkbox.
- Under Build Tool, select **NodeJS**.
- Click on **Install**.

### 9. Create First Admin User

| Field | Value |
|---|---|
| Name | harathi |
| Password | mutyam |
| Confirm Password | mutyam |
| Full Name | harathi A |
| Email-id Address | ahmutyam@gmail.com |

Click on **Save and Continue**.
<img width="499" height="93" alt="image" src="https://github.com/user-attachments/assets/1579e5a2-8374-46f1-9ff6-34adec7c62d6" />

### 10. Configure Jenkins URL

Change Jenkins URL to dummy domain name:

```text
http://jenkins.ehmutyam.xyz
```

Click on **Save and Finish** → Click on **Start using Jenkins** button.

### 11. Configure Jenkins Tools

Under Jenkins Dashboard:

- Click on **Manage Jenkins**.<img width="103" height="92" alt="image" src="https://github.com/user-attachments/assets/2f4f18dd-f9d1-42d0-9041-ee2cf21daaed" />

- Click on **System <img width="78" height="108" alt="image" src="https://github.com/user-attachments/assets/ecfe1375-d4ee-4cde-8eca-2130fe532b5c" />
Configuration**.
- Jenkins URL: `http://jenkins.ehmutyam.xyz/`.
- You can change URL in real time now no need to change it.
- Then click on **Tools** and observe.

#### Configure Maven

- Click on Maven.
- Name: `MAVEN3.9`.
- Select Version: `3.9.9`.
- Click on **Install Automatically**.

#### Configure JDK 17

- Click on JDK.
- Name: `JDK17`.
- JAVA_HOME:

Before giving Java Home, go to Git Bash.

```bash
apt install openjdk-17-jdk -y
java -version
```

Here we can see only Java 21 version.

```bash
ls /usr/lib/jvm/
```

Is used to list all installed Java versions (JDKs/JREs) on the system.

Copy the `/usr/lib/jvm/java-17-openjdk-amd64` and paste in browser JDK tools Java_Home settings. Check it above.

```text
java_home: /usr/lib/jvm/java-17-openjdk-amd64
```

Click on **Install** → **Save**.

---

## Part 2: Jenkins Access and Basic Job Understanding

### 12. Access Jenkins Server

Copy the public IP of Jenkins-server (EC2 instance).

Login in browser with port number `8080`.

```text
<public-ip>:8080
```

### 13. Change Jenkins URL

Jenkins →<img width="85" height="55" alt="image" src="https://github.com/user-attachments/assets/58afef69-d217-4973-a12e-c97165a59636" />
 Manage Jenkins → System → Change the Jenkins URL from public IP to dummy URL → Save.

### 14. First Job – Understanding Jenkins Execution Context

Click on **New Item** or **Create a Job** for creating a job.

| Setting | Value |
|---|---|
| Name | first-job |
| Description | learning Jenkins jobs |
| Build Steps | Add Build Step |
| Build Step | Execute shell |

Enter the following commands:

```bash
whoami
pwd
w
```

`w` gives the details of user.

Click on **Build Now** and observe it.

### 15. Add Another Build Step

Click on **Configure** → Add one more Build Step.

Command:

```bash
sudo apt update
```

Click on **Save** → Build this job.

Its failed.

### 16. Modify the Job

Git Bash → SSH public IP Jenkins user.

```bash
sudo -i
```

Go Jenkins browser → Change the job → Remove `sudo apt update`.

And add:

```bash
cat /proc/cpuinfo > cpuinfo.txt
```

Save it.

### 17. Create a Custom Workspace

Before building, create a new custom workspace.

Go to Git Bash (create custom workspace):

```bash
mkdir devops
```

Now to browser → first job → Configure → Under General click on Advanced → Click on Use custom workspace.

| Setting | Value |
|---|---|
| Directory | /root/devops |
| Display Name | devops |

Save.

Now build this again (it again failed).

### 18. Change Workspace Permissions

Go to Git Bash:

```bash
cd /
chown jenkins:jenkins /root
chown jenkins:jenkins /root/devops
```

Jenkins must have read/write permissions on its workspace.

Go to browser → Click again on Build.

Go to Workspace → first job → Click on `cpuinfo.txt` → Observe the text.
<img width="987" height="302" alt="image" src="https://github.com/user-attachments/assets/1f963ff4-2a35-4a89-add1-b5d2c1b01f83" />

If u see this symbol some builds are failed.
<img width="873" height="205" alt="image" src="https://github.com/user-attachments/assets/48f23f9a-0bdf-4a4f-9dc9-a88115292834" />

### 19. Create Vprofile Build Job

Jenkins → New Item.

| Setting | Value |
|---|---|
| Name | Vprofile Build |
| Project Type | Freestyle Project |

Click on **OK**.

### 20. Configure JDK 21

Click on Tools → Click on JDK Installations → Click on Add JDK.

| Setting | Value |
|---|---|
| Name | JDK21 |
| JAVA_HOME | /usr/lib/jvm/ |

Go to Git Bash:

```bash
cd
ls /usr/lin/jvm/
```

Copy the `java-21-openjdk-amd64`.

Go to Jenkins server:

```text
/usr/lib/jvm/java-21-openjdk-amd64
```

Save it.

### 21. Create Vprofile Build Job

Then create a new job.

| Setting | Value |
|---|---|
| Name | vprofile build |
| Description | build am artifact from vprofileproject source code |
| JDK | choose JDK21 |

#### Source Code Management

- Select **Git**.
- Repository URL: Paste GitHub repository link.
- Branch Specifier (blank for 'any'):

```text
*/atom
```

#### Build Steps

- Add Build Step.
- Click on **Invoke top-level Maven targets**.
- Maven Version: `MAVEN3.9`.
- Goals: `install`.

Click on **Save**.

### 22. Build the Project

Click on **Build Now** (to build the project).
<img width="414" height="86" alt="image" src="https://github.com/user-attachments/assets/802a94e2-3786-4520-8f17-54ed5c7b90c8" />

- Click on `1`.
- Click on Console Output line and check it there.
- Build the project again.

### 23. Archive the Artifacts

Click on Configure.

Under Configure → Post-build Actions → Add Post-build Action.

Select **Archive the artifacts**.

```text
**/*.war
```

Save.

### 24. Wipe Out Current Workspace

Go to Workspace → Wipe out current workspace (workspace was deleted).

Click on **Build Now**.

Click on Workspace → Observe new workspace was created.

Again Wipe out current workspace.

After deleting the workspace also new artifact war file was created. Observe under status.

### 25. Configure Default Maven

General → Build Steps → Select default Maven → Save.

Click on **Build Now**.

Build will fail now.

### 26. Install Maven Using Git Bash

Go to Git Bash:

```bash
apt update && apt install maven -y
mvn -v
```

Go to browser → Again Build Now → And check it now.

Build will success.
