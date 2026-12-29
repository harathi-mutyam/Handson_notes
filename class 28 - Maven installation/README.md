# Maven Installation – Hands-on Practical Notes
<img width="940" height="452" alt="image" src="https://github.com/user-attachments/assets/33cd31d6-d5f5-4e45-ad1e-ab4e9ea81b0c" />
<img width="940" height="422" alt="image" src="https://github.com/user-attachments/assets/1199ca58-a83b-40d9-bfa3-642be3fa2009" />

## 1. Maven Installation (Through EC2 Instance)

### Launch EC2 Instance

Launch instance:in Frankfurt region

- Ec2→name: maven
- ubuntu
- instance type:t2 micro
- key:amazonkey.pem
- sg:existing Sg(MyCustom-SG)
- click on launch instance

Select ur instance→copy the public ip

### Connect to EC2 Instance

```bash
ssh -i Downloads/amazonkey.pem ubuntu@public-ip
sudo -i
apt update
```

### Install JDK 21

jdk17 and jdk21 are compatible with java for maven

```bash
apt search jdk | grep 21
apt install openjdk-21-jdk -y
java -version
```

### Install Maven

```bash
apt install maven -y
mvn -v
```

first install open jdk then install mvn

---

## 2. Clone GitHub Repository

open github https://github.com/hkhcoder/vprofile-project.git

fork it

in gitbash terminal

```bash
git clone <git code url>
```
```
ex:https://github.com/hkhcoder/vprofile-project.git
```

<img width="828" height="80" alt="image" src="https://github.com/user-attachments/assets/dd5c6c9b-adb8-400c-b9e9-aae190dac2ee" />

```bash
ls
cd vprofile-project/
ls
```

```text
# Jenkinsfile  README.md  ansible  pom.xml  src  vagrant
```

```bash
pwd
```

```text
#/root/vprofile-project
```

```bash
git status
```

```text
# On branch local .Your branch is up to date with 'origin/local'.
```

---

## 3. Maven Build Commands

### Maven Validate

```bash
mvn validate
```

checks project structure and POM correctness . u will see BUILD SUCCESS

### Maven Test

```bash
mvn test
```

runs unit tests

```bash
ls
```

```text
# Jenkinsfile  README.md  ansible  pom.xml  src  target  vagrant
```

Target folder created after mvn test

```bash
ls target/
```

test report will store under target folder or view build output folder.after run this command you can see

```text
classes
generated-sources
generated-test-sources
jacoco.exec
maven-status
surefire-reports
test-classes
```

### View Maven Local Dependency Cache

```bash
ls ~/.m2/repository
```

is to view Maven’s local dependency cache.

```text
backport-util-concurrent
ch
classworlds
com
commons-cli
commons-codec
commons-fileupload
commons-io
commons-logging
io
jakarta
joda-time
junit
log4j
mysql
net
org
```

### Maven Install

```bash
mvn install
```

generally compiles, packages, and installs the artifact (WAR file) into local Maven repository (~/.m2/repository) but Build may fail if instance has low memory (t2.micro requires at least 1 GB for Maven).

Fix memory issue:run below command

```bash
export MAVEN_OPTS="-Xmx1024m"
```

is to control how much memory (RAM) Maven is allowed to use when it runs.

```bash
mvn install
```

Build success and .war file created in target folder

```bash
ls target/
```

u can observe the .war file created.

```text
classes
generated-sources
generated-test-sources
jacoco.exec
maven-archiver
maven-status
site
surefire-reports
test-classes
vprofile-v2
vprofile-v2.war
```

### Maven Clean Install

```bash
mvn clean install
```

it is going the clear target folder and again creates a target folder don’t run this command now

---

## 4. Install and Switch Java Versions

### Search and Install JDK 17

```bash
apt search java | grep 17
apt install openjdk-17-jdk -y
```

Install JDK 17 if needed

```bash
java --version
```

### Update Default Java Version

```bash
sudo update-alternatives --config java
```

is used to select which installed Java version the system should use by default on Ubuntu/Debian. Use update-alternatives to select default Java version system-wide

Enter 1
<img width="940" height="169" alt="image" src="https://github.com/user-attachments/assets/65fd8b4b-d8b3-4d9f-8b6f-6d9ad813e096" />

```bash
java -version
mvn -v
```

check the java version now

---

## 5. Manual Maven Installation

**Website address:**

```text
archive.apache.org/dist/maven/maven-3/3.9.9/binaries/
```

Download maven from this link
<img width="940" height="313" alt="image" src="https://github.com/user-attachments/assets/8097ec4c-96f4-4ec8-970e-4327f3a894d9" />

Copy link address

### Download and Extract Maven

```bash
cd /tmp/
wget https://archive.apache.org/dist/maven/maven-3 paste the link address here
```

Download and extract specific Maven version manually

```bash
ls
tar -xzvf apache-maven-3.9.9-bin.tar.gz
```

This command extracts the Maven 3.9.9 binary archive so you can use or install Maven manually.

```bash
ls
```

All executable files are stored under bin folder in linux

### Move Maven to System-Wide Location

```bash
mv apache-maven-3.9.9 /usr/local/bin/maven3.9
```

move apache-maven-3.9.9 to destination folder /usr/local/bin/maven3.9 .Move it to a system-wide location

```bash
ls /usr/local/bin/maven3.9/bin/
```

mvn is under this bin folder

```bash
mvn --version
```

### Run Maven Using the Full Path

```bash
/usr/local/bin/maven3.9/bin/mvn --version
```

This command runs the specific Maven installation at /usr/local/bin/maven3.9 and displays its version along with the Java environment it uses.

### Build Project Using Manual Maven Installation

```bash
cd
ls
cd vrpofile-project/
ls target/
```

```bash
/usr/local/bin/maven3.9/bin/mvn clean install
```

deletes old build artifacts(war) from target/ rebuilds project and creates new WAR file

```bash
ls target/
history
```
<img width="940" height="425" alt="image" src="https://github.com/user-attachments/assets/cf2a214b-1a9b-4737-a07e-49ae57113382" />

Verify output in target/

Terminate the maven instnace in the aws console

---

# 6. CloudShell

In AWS CloudShell, the environment is an Amazon-managed Amazon Linux 2 shell.

So when you say “all executable files are stored under”, the relevant locations are the standard Linux executable directories.

## Main Directories That Contain Executables in AWS CloudShell

- `/usr/bin` – system-wide user executables
- `/bin` – essential user executables
- `/usr/local/bin` – user-installed or custom executables
- `/usr/sbin` and `/sbin` – system administration executables
- `~/bin` – optional user directory (added to `$PATH` if created)

## Typical $PATH in AWS CloudShell

You can confirm by running:

```bash
echo $PATH
```

It usually looks something like:

```text
/usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/sbin
```

If you want to add your own executables, place them in `~/bin` or `~/.local/bin` and they’ll be accessible automatically.

Users can access upto 10 concurrent shell be opened

---

## 7. AWS CloudShell / Environment Notes

Click on clodshell bottom left side

### Check PATH and OS Information

```bash
echo $PATH
cat /etc/os-release
```

- Check system PATH for executable locations
- Confirm OS and environment info

**Reminder:** CloudShell is temporary, data is deleted after 120 days.

---

## 8. Install Java 21 Amazon Corretto in CloudShell

### Search Java 21

```bash
sudo dnf search java | grep 21
```

correetto is related to aws java version

### Add the Amazon Corretto Repository

Add the Amazon Corretto repositoryusing rpm and curl commands before installing java 21 amazon corretto

```bash
sudo rpm --import https://yum.corretto.aws/corretto.key
sudo curl -Lo /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo
```

### Install Java 21 Amazon Corretto

```bash
sudo dnf install java-21-amazon-corretto -y
```

### Verify Java Version

```bash
java -version
```

installed openjdk version 21

---

## 9. Install Maven in AWS CloudShell

```bash
sudo dnf install maven -y
mvn -v
```

### Clone GitHub Repository

```bash
git clone <git repostitory code url>
```

ex:https://github.com/hkhcoder/vprofile-project.git

```bash
cd ~/vprofile-project
```

or

```bash
cd vprofile-project/
```

### Verify Maven and Project Files

```bash
mvn -v
ls
```

### Build Project

```bash
mvn install
```

creates .war file

```bash
ls
ls target/
```

list all contents under target folder including .war file

mvn can install from the local laptop or from ec2 instance or from aws cloud shell

after 120 days data in this cloud shell environment will deleted

if u want delete click on actions→delete→type delete
<img width="673" height="389" alt="image" src="https://github.com/user-attachments/assets/000470dc-4793-44d4-abd5-b8e388429f09" />

---

## 10. Reference Links

### AWS CloudShell Documentation

```text
Docs.aws.amazon.com/cloudshell
```

check this link for more information

### Apache Archive Distribution Directory

```text
https://archive.apache.org/dist/maven/maven-3
```

### Maven Build Life Cycle Link

```text
https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html
```

### AWS CloudShell Documentation for Reference Purpose

```text
https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html
```
