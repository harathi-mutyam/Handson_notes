# Session 35 – Jenkins Master and Agent Setup

<img width="1001" height="469" alt="image" src="https://github.com/user-attachments/assets/5193435b-2f40-45ee-bb2c-e8df6d3a0b7c" />

<img width="867" height="487" alt="image" src="https://github.com/user-attachments/assets/5817143f-0fc8-40f6-b6dc-ed72bd759e24" />

## 1. Create a Jenkins Server

Go to AWS Console → Launch an Instance.

| Setting | Value |
|---|---|
| Name | Jenkins server |
| AMI | Ubuntu |
| Instance Type | t2 small |
| Key Pair | Select jenkinskey |
| Security Group | Select jenkins-sg |
| Inbound Rule 1 | SSH – My IP |
| Inbound Rule 2 | Custom TCP – 8080 |

Click on **Launch Instance**.

### 1.1 Connect to Jenkins Server Using Git Bash

```bash
ssh -i Downloads/jenkinskey.pem ubuntu@publicip-of-Jenkins-server
```

### 1.2 Create a Jenkins Shell Script File

```bash
vim jenkins.sh
```

Press `i` to go to insert mode.

Go to browser → GitHub Vprofile project public repository → Click on atom branch.

Repository:

```text
https://github.com/hkhcoder/vprofile-project/tree/atom
```

Click on userdata → Click on `jenkins-setup.sh` → Copy the code.

Go to Bash → Paste the code here (replace openjdk 17 with 21 and add maven install command also check the below code).

### 1.3 Jenkins Installation Shell Script

```bash
#!/bin/bash
sudo apt update

sudo apt install openjdk-21-jdk -y

sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update
sudo apt-get install jenkins -y
sudo apt-get install maven -y
```

Press `esc` and press `:wq`.

Run the Jenkins shell script file:

```bash
sh jenkins.sh
```

## 2. Create a Slave Server (Node1)

Go to AWS Console in browser → Create a slave server.

Click on **Launch Instance**.

| Setting | Value |
|---|---|
| Name | node1 |
| AMI | Ubuntu |
| Instance Type | t2 small |
| Key Pair | Create nodekey.pem |
| Security Group | Create a security group |
| SSH | My IP |
| SSH Source Type | Custom |
| Source | Jenkins-sg (SG of Jenkins master server) |
| Description | allow ssh from Jenkins server |

Click on **Launch Instance**.

## 3. Check Jenkins Server and Maven

Go to Git Bash:

```bash
clear
sudo systemctl status jenkins
mvn -v
```

Close the Git Bash window (terminal).

## 4. Configure Node1 Server

Again open Git Bash and try to connect node server.

### 4.1 Connect to Node Server

```bash
ssh -i Downloads/nodekey.pem ubuntu@public-ip-of-node-server
```

Switch to root user:

```bash
sudo -i
```

### 4.2 Install Java 21

```bash
apt update && apt install openjdk-21-jdk -y
```

### 4.3 Create DevOps User

```bash
adduser devops
```

New password: `devops1`

Retype new password: `devops1`

Enter enter enter enter enter y.

### 4.4 Enable Password Authentication

```bash
vim /etc/ssh/sshd_config
```

Enable password authentication for ubuntu.

```text
:set number
```

Press `i`.

At Line number 66 uncomment this line remove `#`.

Press `ecs` and `:wq`.

Open the second SSH configuration file:

```bash
vim /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
```

Change passwordauthentication from `no` to `yes`.

Press `i`.

Replace `no` with `yes`.

Press `esc` and `:wq`.

Restart the SSH service:

```bash
systemctl restart ssh
```

### 4.5 Create Jenkins Directory

```bash
mkdir /opt/jenkins
chown devops:ubuntu /opt/jenkins/
chmod 770 /opt/jenkins/
ls -ld /opt/jenkins/
```

Change read write permissions for the directory.

### 4.6 Exit and Connect Using DevOps User

```bash
exit
exit
clear
```

Connect to the user using password authentication:

```bash
ssh devops@public-ip-of-node-server
```

Enter password: `devops1`.

Now u are login with the devops user.

Exit:

```bash
exit
clear
```

Again connect to node server:

```bash
ssh -i Downloads/nodekey.pem ubuntu@public-ip-of-node-server
sudo -i
```

## 5. Add Node Server to Jenkins Server

### 5.1 Access Jenkins Server

Login to Jenkins server → Copy the public IP of Jenkins server → Go to browser → Paste the public IP of Jenkins server with port `8080`.

```text
<public-ip-of-Jenkins-server>:8080
```

Copy the following path:

```text
/var/lib/jenkins/secrets/initialAdminPassword
```

### 5.2 Connect to Jenkins Server Using Git Bash

```bash
ssh -i Downloads/jenkinskey.pem ubuntu@jenkins-server-public-ip
sudo -i
```

Get the initial admin password:

```bash
cat /var/lib/jenkins/secrets/initialAdminPassword
```

Displays the initial admin password for Jenkins after installation. To log in to Jenkins for the first time via the web UI.

Copy the password and paste in browser → Click on Continue → Select Install suggested plugins only.

### 5.3 Create First Admin User

| Setting | Value |
|---|---|
| Username | admin |
| Password | admin |
| Confirm Password | admin |
| Full Name | admin |
| Email Address | admin@gmail.com |

Jenkins URL:

```text
http://jenkins.engville.abc:8080
```

Save and Finish → Start using Jenkins.

## 6. Configure Jenkins Tools

First click on settings image (Manage Jenkins) → Tools.

### 6.1 Configure Maven

Add Maven.

| Setting | Value |
|---|---|
| Name | MAVEN3.9 |
| Version | 3.9.9 |

### 6.2 Configure JDK 21

Add JDK installation also → Add JDK.

| Setting | Value |
|---|---|
| Name | JDK21 |
| JAVA_HOME | /usr/lib/jvm/java-21-openjdk-amd64 |

Go to Git Bash:

```bash
ls /usr/lib/jvm
```

Copy the Java21 AMD path and paste it in browser JAVA_HOME.

Save.

## 7. Create a New Jenkins Node

Under Manage Jenkins (click on settings symbol) → Select Nodes → Click on New Node.

| Setting | Value |
|---|---|
| Node Name | testnode1 |
| Type | Select the permanent agent |

Click on **Create**.

### 7.1 Configure Node Details

| Setting | Value |
|---|---|
| Description | run Jenkins jobs on this node |
| Number of Executors | 1 |
| Remote root directory | /opt/jenkins |
| Labels | NODELABEL |
| Usage | only build jobs with label expressions matching this node |
| Launch method | Launch agents via SSH |

### 7.2 Configure Host

Go AWS Console in browser → Copy the private IP of node1 server.

Host: Paste the private IP of node1 server here (in Jenkins browser).

### 7.3 Configure Credentials

Credentials → Click on Add.

| Setting | Value |
|---|---|
| Domain | Global credentials (unrestricted) |
| Kind | username with password |
| Username | devops |
| Password | devops1 |
| ID | nodepasslogin |
| Description | nodepasslogin |

Click on Add.

Credentials: Select devops user credentials (whatever u have created).

Host Key Verification Strategy: Non verifying Verification Strategy.

Availability: Keep this agent online as much as possible.

Click on **Save**.

Now testnode1 is added.

### 7.4 Check Node Directory

Go to Git Bash of node server:

```bash
ls -l /opt/Jenkins/
```
![Uploading image.png…]()

Go to Jenkins browser → Click on created node (test node 1) → Click on Log (on left panel).

Now u can see agent successfully connected and online.

### 7.5 Disconnect the Node

Click on Disconnect (on left panel).

Now it disconnected (u can observe node 1 is offline).

## 8. Configure SSH Private Key Credentials

Click on Configure → Under Credentials → Click on Add.

| Setting | Value |
|---|---|
| Domain | Global credentials (unrestricted) |
| Kind | SSH username with private key |
| ID | node1keylogin |
| Description | node1keylogin |
| Username | ubuntu |
| Private Key | Select Enter directly |

Click on Add.

Go to Downloads folder → Copy the nodekey.pem content.

Paste it in Jenkins server browser → Click on Add.

Select the credentials: ubuntu (node1keylogin) → Click on Save.

Go to Logs and check it.

Agent successfully connected and online.

## 9. Create a Freestyle Job on Node1

Click on Jenkins → Click on New Item.

| Setting | Value |
|---|---|
| Name | BuildOnNode |
| Project Type | FreeStyle Project |

Click on OK.

### 9.1 Configure Job Details

Description: Build Job on Node1.

Select **Restrict where this project can be run**.

Label expression:

```text
NODELABEL
```

### 9.2 Source Code Management

Select Git.

Repository URL: Paste GitHub repository link.

```text
https://github.com/hkhcoder/vprofile-project.git
```

Branch Specifier:

```text
atom
```

### 9.3 Build Steps

Click on Add Build Step → Select Invoke Top level Maven targets.

| Setting | Value |
|---|---|
| Maven Version | MAVEN3.9 |
| Goals | install |

Click on Save.

### 9.4 Build the Job

Click on **Build Now**.

After build finished → Click on Console Output → Observe the output.

Click on Configure → Change the Maven version → Save it and build it again.

Build will fail (BuildonNode).

## 10. Create a New Pipeline Project

Click on Jenkins → Click on New Item.

| Setting | Value |
|---|---|
| Name | BuildOnPipeLine |
| Description | Build job using pipeline on Node1 |
| Pipeline Definition | Pipeline Script |

### 10.1 Pipeline Script

```groovy
pipeline {
    agent {
        label 'NODELABEL'
    }

    tools {
        maven 'MAVEN3.9'
        jdk 'JDK21'
    }

    stages {

        stage('Fetch Code') {
            steps {
                git url: 'https://github.com/hkhcoder/vprofile-project.git',
                    branch: 'atom'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn install -DskipTests'
            }
            post {
                success {
                    echo 'Now Archiving it....'
                    archiveArtifacts artifacts: '**/target/*.war'
                }
            }
        }
    }
}
```

Click on Save.

### 10.2 Build Pipeline

Click on **Build Now**.

Console Output.
