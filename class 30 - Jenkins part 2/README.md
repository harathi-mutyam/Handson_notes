# Jenkins Part 2 – Advanced Jenkins Job Configuration, Build Automation & CI/CD Pipelines


### 1. Managing Jenkins Plugins

Managed Jenkins → Plugins → Installed Plugins.

If u want to install plugins go to Available plugins → search it → install.

Searchbox of available plugins → S3 publisher → install.

For deletion → first disable the main plugin → then only its possible.

### 2. Variables

Variables: variables are stored values that changed frequently.
<img width="925" height="531" alt="image" src="https://github.com/user-attachments/assets/53e51a98-a0b3-4b67-a289-3fd4a794091f" />


#### 2.1 Local Variables

Jenkins server → Create a new item → test → Click on General → Description: create local variables → Under Build Steps → Add Build Step → Execute Shell.

```bash
name=admin
echo “hai my name is $name, $name is teaching devops”
```

Save → Build Now → Click on Build Output → Console Output → Check the result.

Workspace → Wipe out workspace → Delete the project.

#### 2.2 Global Variables

Managed Jenkins → System → Global Properties: Environment Variables → Add.

Name: now I am not providing any global variables now.

#### 2.3 Jenkins Environment Variables

For documentation → Go to browser → jenkins.io → Documentation → Pipeline → Using Jenkins file.

### 3. Versioning of Build Artifacts

Versioning is a simple way to keep track of changes by giving each update a new number or name, so you can see what changed, go back to older versions, and manage different releases easily.

#### 3.1 Versioning of Build Artifacts – Freestyle Project

Jenkins → New Item → Name: build artifact → Select Free style Project → Copy from: Vprofile Build → OK.

Change Git repository to your repository name.

Steps:

- Go to browser → https://github.com/hkhcoder/vprofile-project.git
- Click on Fork.
- Go to your repositories → https://github.com/harathi-mutyam/vprofile-project.git

Branch:

```text
/*local
```

Build Steps: Maven Version: Select `MAVEN3.9`.

Add one more build step: Execute Shell.

```bash
mkdir -p versions
cp target/vprofile-v2.war versions/vpro$BUILD_ID.war
```

Under Post-build Actions: Remove Post-build Action → Save → Build Now.

Build it 2 more times.

Workspace → versions → vpro1.war, vpro2.war, vpro3.war (versions are created under versions folder).

### 4. Parameterized Builds

Go to build artifact → Configure → General → Select **This project is parameterized** → Select String Parameter.

| Setting | Value |
|---|---|
| Name | VERSION |
| Default Value | |

Execute Shell: We are taking parameter as a variable.

```bash
mkdir -p versions
cp target/vprofile-v2.war versions/vpro$VERSION.war
```
<img width="495" height="117" alt="image" src="https://github.com/user-attachments/assets/a1a1d801-adb0-4928-8c91-772c17a036c0" />

Save.

Click on **Build with Parameters** → Version: `2.3.4`.
<img width="466" height="205" alt="image" src="https://github.com/user-attachments/assets/e12185f3-3cfd-47ad-8195-f3e878ca7089" />

### 5. Timestamp Plugin

Go to Managed Jenkins on top → Managed Jenkins → Plugins → Available Plugins → Search timestamp → Select Buildtimestap → Install.

Reboot the Jenkins server AWS console → Login again in browser → Instance.

Go to job (build artifacts) → Configure → Generals → Remove or uncheck **This project is parameterized** → Save.

Go to Managed Jenkins → System → Under Enable BUILD_TIMESTAMP.

Pattern:

```text
ddmmyy_HHmm
```

Save.

Go to job → Jenkins → Build artifact → Configure → Generals → Execute Shell.

```bash
mkdir -p versions
#cp target/vprofile-v2.war versions/vpro$BUILD_ID.war
#cp target/vprofile-v2.war versions/vpro$VERSION.war
cp target/vprofile-v2.war versions/vpro$BUILD_TIMESTAMP.war
```
<img width="872" height="219" alt="image" src="https://github.com/user-attachments/assets/3fc29a7b-16c1-4ee9-a912-b6c6254a7ace" />

Save → Build Now → Go to Workspace → Observe versions folder.
<img width="642" height="111" alt="image" src="https://github.com/user-attachments/assets/6452c342-1c5a-45c9-9123-1be788279e17" />

### 6. Jenkins Disk Space Issue

Manage Jenkins → Nodes → If u get disk space issue → then go to console.

Go Amazon console → Server → Storage → Root Volume → Actions → Increase the size of root volume.

Go to Git Bash: Check with `df -h`.

```bash
df -h
```

### 7. Build Triggers

#### 7.1 Build Periodically

Jenkins → Build artifact → Configure → Under Triggers → Select Build periodically (provides cron like feature) → Click on question mark and observe.
<img width="297" height="64" alt="image" src="https://github.com/user-attachments/assets/66d404ea-d6b9-45ef-bff9-338e3a397300" />  -->
<img width="483" height="245" alt="image" src="https://github.com/user-attachments/assets/372528a9-048f-4264-8c60-eedfb67e77d9" />


```text
* * * * *
```
--> 
Save.

Workspace → versions → Observe it one more artifact created.

#### 7.2 Poll SCM

Go to Configure → Triggers → Uncheck Build periodically → Remove `* * * * *`.

Select Poll SCM.

```text
* * * * *
```

(Practice purpose in real time we are give the UTC zone time.)

Save.

Go to browser → GitHub → Your repository → Save some changes in Jenkins file → Commit changes → Commit.

In Jenkins server → New build will created.

Workspace → Wipe out current workspace.

Build artifact → Configure → Uncheck Poll SCM → Save.

Limitation of Poll SCM means if changes are happened in our code then only it will committed at particular time.

#### 7.3 Difference between Poll SCM and Build Periodically

| Poll SCM | Build Periodically |
|---|---|
| Checks the source code for changes | Runs a build on a fixed schedule |
| Builds only if code has changed | Builds whether or not code changed |
| Used for change-based triggering | Used for time-based triggering |
| Example: build when new commit is detected | Example: nightly or weekly builds |
| More efficient than periodic builds | Can waste resources if no changes |

### 8. GitHub Webhook Integration

In real time we are go with GitHub hook for.

Webhooks are used to automatically trigger actions in real time when an event occurs.

#### 8.1 Configure GitHub Webhook

Go to browser → Go to GitHub account → Your project → Jenkinsfile → Settings → (left side) Webhooks → Add webhook.

Give password: `Mutyam1203`.

Payload URL: our Jenkins server.

```text
http://publicURL:8080/github-webhook/
```

Content type:

```text
application/json
```

Add webhook.

In Jenkins server → Configure → Triggers: Select **GitHub hook trigger for GITScm polling** → Save.

Go to GitHub account → README.md → Make some changes → Commit changes → Save.

Go to Jenkins server → New build must be created.
<img width="940" height="142" alt="image" src="https://github.com/user-attachments/assets/c45d81f4-8d27-4730-8db8-7607d5e5e649" />

#### 8.2 Security Group Configuration for Webhook

If u get any error change security group in AWS console for Jenkins server.

In Jenkins server security group → Add inbound rule → HTTP all IPs → And edit change custom TCP port range: 8080 from My IP to Anywhere IPv4 → Save changes and check it again.

Custom TCP:

| Setting | Value |
|---|---|
| Port | 8080 |
| Source | 87.183.231.201/32 (My IP) |

This means:

- YOU can access :8080.
- GitHub CANNOT access :8080.
- GitHub’s webhook servers come from many different IPs, not your IP. That’s why GitHub says: failed to connect to host.

Your inbound rules of Jenkins server security group should look like:

| Type | Port | Source |
|---|---:|---|
| HTTP | 80 | 0.0.0.0/0 |
| SSH | 22 | My IP |
| Custom TCP | 8080 | 0.0.0.0/0 |

Change some changes in GitHub README.md or any file → Go to Jenkins server → Then observe → Build will created.
<img width="916" height="167" alt="image" src="https://github.com/user-attachments/assets/055e34d1-bc52-40a8-b952-9c258bf2b867" />

### 9. Clear Jenkins Workspaces and Projects

First clear all workspaces → Workspace → Wipe out current workspace.

Go to GitHub → Save some changes in README.md or Jenkins file → Save commitment → Go to Jenkins server in browser → Observe new version file created.

Go to Git Bash → Login to Jenkins server using SSH → `sudo -i`.

```bash
ls /var/lib/Jenkins/workspace
rm -rf /var/lib/Jenkins/workspace
```

From browser → Delete the projects (build artifact, vprofile build) from Jenkins server.

In Git Bash:

```bash
systemctl restart jenkins
```

In browser go to Node → Steps are Managed Jenkins → Go to Nodes.

### 10. Jenkins Pipeline
<img width="940" height="671" alt="image" src="https://github.com/user-attachments/assets/fae1d89b-81b2-46e4-a1a3-1513d5acb181" />
<img width="487" height="353" alt="image" src="https://github.com/user-attachments/assets/005f5889-abf8-443b-8994-eb2cc68ee324" />
<img width="506" height="480" alt="image" src="https://github.com/user-attachments/assets/4257d58e-e6a2-490f-8902-af343a255dd2" />
PASSS
<img width="514" height="442" alt="image" src="https://github.com/user-attachments/assets/5bdbcddd-60f7-4585-84e8-0420177513e0" />
<img width="622" height="444" alt="image" src="https://github.com/user-attachments/assets/21782c0d-aeb6-4413-815f-a1e15f47e908" />

#### 10.1 Install Jenkinsfile Support in VS Code

Open VS Code → Go to Extensions<img width="78" height="67" alt="image" src="https://github.com/user-attachments/assets/b74c67bc-af7f-4db2-8979-eb9820806a77" />
 → Search JenkinsFile → Jenkinsfile support (Extension provides basic Jenkinsfile support) → Install.

Click on File → New Text File → Save it in Desktop `Jenkinsfile.txt`.

#### 10.2 Jenkins Pipeline Script

```groovy
pipeline{
    agent any
    tools{
        maven 'MAVEN3.9' //Configures Maven 3.9 and JDK 21
        jdk 'JDK21'
    }
    stages{
        stage('Fetch Code')
        {
            steps{
                //Fetches code from GitHub
                git branch:'local' , url:'https://github.com/harathi-mutyam/vprofile-project.git'
            }
        }
        stage('Unit Test'){
            steps{
                sh 'mvn test' //Runs unit tests
            }
        }
        stage('Build'){
            steps{
                //This runs Maven twice.
                sh 'mvn clean package -DskipTests'
            }
            post{
                success{
                    echo 'Build completed successfully.'
                    archiveArtifacts artifacts '**/*.war'
                }
            }
        }
    }
}
```

#### 10.3 Jenkins Pipeline Script – Version 2

```groovy
pipeline {
    agent any

    tools {
        maven 'MAVEN3.9'
        jdk 'JDK21'
    }

    stages {

        stage('Fetch Code') {
            steps {
                git url: 'https://github.com/harathi-mutyam/vprofile-project.git',
                    branch: 'local'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
            post {
                success {
                    echo 'Build completed successfully.'
                    archiveArtifacts artifacts: '**/*.war'
                }
            }
        }
    }
}
```

Copy the code.

Jenkins dashboard → Name: vprofile pipeline → Select Pipeline → OK.

Configurations → Description: Build an archive artifacts → Pipeline: Definition: Pipeline script → Script: Paste the script code here → Save.

Build it now → Stages → Observe it.

In browser Jenkins.io → Documentation → Pipeline → Using a Jenkinsfile.

---

## Jenkins Part 3 – Additional Notes

### 11. Managing Jenkins Plugins

#### Procedure

- Go to Manage Jenkins → Plugins.
- Check Installed plugins.
- To install new plugins:
  - Go to Available plugins.
  - Search plugin name (e.g., S3 Publisher).
  - Click Install.
- To delete a plugin:
  - First disable the main plugin.
  - Then delete it.

#### Why we use plugins

- Jenkins is plugin-based.
- Core Jenkins is minimal.
- Plugins extend Jenkins features like:
  - GitHub integration.
  - AWS S3 uploads.
  - Timestamps.
  - Pipelines.
- Without plugins, Jenkins cannot perform CI/CD tasks.

### 12. Jenkins Variables

#### Why variables are needed

- Variables store values that change frequently.
- Avoid hardcoding values.
- Make jobs dynamic and reusable.

#### Local Variables

**Procedure**

- Jenkins Dashboard → New Item.
- Job name: `test`.
- General → Description: create local variables.
- Build Steps → Execute Shell.

```bash
name=admin
echo "hai my name is $name, $name is teaching devops"
```

- Save → Build Now → Console Output.

**Why local variables**

- Exist only inside a job.
- Useful for:
  - Temporary values.
  - Script execution.
  - Testing.
- Faster and safer than global variables.

#### Global Variables

**Procedure**

- Manage Jenkins → System.
- Global Properties → Environment Variables.
- Add name/value (optional).

**Why global variables**

- Available to all jobs.
- Used for:
  - Common paths.
  - Environment names.
  - Credentials references.
- Avoid repetition across jobs.

### 13. Jenkins Workspace Management

**Procedure**

- Workspace → Wipe Out Workspace.
- Delete project if needed.

**Why workspace management**

- Prevents:
  - Old artifacts.
  - Cache issues.
  - Build failures.
- Ensures clean builds.

### 14. Versioning of Build Artifacts

**Why versioning**

- Tracks changes in builds.
- Helps:
  - Rollback.
  - Debug.
  - Release management.
- Every build produces a unique artifact.

#### Procedure – Freestyle Job

- New Item → Freestyle Project.
- Copy from: Vprofile Build.
- Change Git repo to:

```text
https://github.com/harathi-mutyam/vprofile-project.git
```

- Branch:

```text
*/local
```

- Build Step:
  - Maven Version: MAVEN3.9.
- Execute Shell:

```bash
mkdir -p versions
cp target/vprofile-v2.war versions/vpro$BUILD_ID.war
```

- Build multiple times.

**Why BUILD_ID**

- Jenkins auto-generated number.
- Ensures unique artifact per build.

### 15. Parameterized Builds

**Procedure**

- Configure job.
- Select This project is parameterized.
- Add String Parameter:
  - Name: VERSION.
- Execute Shell:

```bash
mkdir -p versions
cp target/vprofile-v2.war versions/vpro$VERSION.war
```

- Build with parameters.

**Why parameterized builds**

- Allows user input.
- Used in:
  - Releases.
  - Version control.
  - Manual deployments.

### 16. Timestamp Plugin

**Procedure**

- Manage Jenkins → Plugins → Available.
- Install Build Timestamp.
- Reboot Jenkins.
- Manage Jenkins → System.
- Enable BUILD_TIMESTAMP.

```text
ddmmyy_HHmm
```

**Why timestamps**

- Provides:
  - Exact build time.
  - Unique artifact names.
  - Audit trail.
- Avoids overwriting artifacts.

### 17. Build Triggers

#### Build Periodically

```text
* * * * *
```

**Why**

- Time-based builds.
- Used for:
  - Nightly builds.
  - Scheduled jobs.

#### Poll SCM

```text
* * * * *
```

**Why**

- Checks code changes.
- Builds only if changes exist.
- More efficient than periodic builds.

#### Poll SCM vs Build Periodically

| Poll SCM | Build Periodically |
|---|---|
| Change-based | Time-based |
| Efficient | Can waste resources |
| Triggers on commit | Triggers always |

### 18. GitHub Webhook Integration

**Why webhooks**

- Real-time triggering.
- No waiting for polling.
- Faster CI/CD.

### 19. AWS Security Group Fix

**Problem**

Custom TCP 8080 → My IP.

**Why it fails**

- GitHub IPs ≠ Your IP.
- GitHub cannot reach Jenkins.

**Correct Rules**

| Type | Port | Source |
|---|---:|---|
| HTTP | 80 | 0.0.0.0/0 |
| SSH | 22 | My IP |
| Custom TCP | 8080 | 0.0.0.0/0 |

### 20. Jenkins Pipeline (Declarative)

**Why Pipeline**

- Code as configuration.
- Version controlled.
- Repeatable CI/CD.
- Industry standard.

#### Final Working Jenkins Pipeline

```groovy
pipeline {
    agent any

    tools {
        maven 'MAVEN3.9'
        jdk 'JDK21'
    }

    stages {

        stage('Fetch Code') {
            steps {
                git url: 'https://github.com/harathi-mutyam/vprofile-project.git',
                    branch: 'local'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
            post {
                success {
                    echo 'Build completed successfully.'
                    archiveArtifacts artifacts: '**/*.war'
                }
            }
        }
    }
}
```

### 21. Summary – Why We Used Everything

- Plugins → Extend Jenkins.
- Variables → Dynamic values.
- Versioning → Artifact tracking.
- Parameters → Manual control.
- Timestamps → Unique builds.
- Triggers → Automation.
- Webhooks → Real-time CI.
- Pipelines → Modern CI/CD.

---

# JENKINS PART-3 — EXAM NOTES

## 1. Jenkins Plugins

**What are Jenkins plugins?**

Plugins extend Jenkins functionality and allow integration with external tools.

**Why plugins are required?**

- Jenkins core is minimal.
- Features like Git, Maven, Pipeline, AWS, timestamps require plugins.

**Plugin management steps:**

- Manage Jenkins → Plugins.
- Installed Plugins → View plugins.
- Available Plugins → Install new plugins.
- Disable plugin before deleting it.

## 2. Jenkins Variables

**What are variables?**

Variables store values that change frequently during execution.

**Types of variables:**

1. Local variables.
2. Global variables.
3. Jenkins built-in variables.

### Local Variables

- Defined inside a job or shell script.
- Scope limited to the job.

**Example:**

```bash
name=admin
echo "hai my name is $name"
```

**Use case:**

- Temporary data.
- Script execution.

### Global Variables

- Defined under:
  - Manage Jenkins → System → Global Properties.
- Accessible to all jobs.

**Use case:**

- Environment paths.
- Shared configurations.

### Built-in Jenkins Variables

**Examples:**

- BUILD_ID
- BUILD_NUMBER
- WORKSPACE
- BUILD_TIMESTAMP

**Used for:**

- Artifact versioning.
- Build tracking.

## 3. Jenkins Workspace

**What is Jenkins workspace?**

Directory where Jenkins:

- Checks out code.
- Runs builds.
- Stores artifacts.

**Why wipe workspace?**

- Avoid old files.
- Ensure clean builds.
- Fix build failures.

## 4. Artifact Versioning

**What is artifact?**

Output of build process (e.g., .war, .jar).

**Why versioning?**

- Track changes.
- Rollback support.
- Release management.

**Example:**

```bash
cp target/app.war versions/app$BUILD_ID.war
```

## 5. Parameterized Builds

**What is parameterized build?**

Allows users to pass values at build time.

**Example parameter:**

- VERSION = 2.3.4

**Why used?**

- Manual releases.
- Environment selection.
- Dynamic artifact naming.

## 6. Jenkins Build Triggers

### Build Periodically

- Time-based execution.
- Uses cron syntax.

**Example:**

```text
* * * * *
```

### Poll SCM

- Checks source code for changes.
- Builds only when changes occur.

### Poll SCM vs Build Periodically

| Poll SCM | Build Periodically |
|---|---|
| Change-based | Time-based |
| Efficient | Less efficient |
| Triggers on commit | Triggers always |

## 7. GitHub Webhooks

**What is a webhook?**

A webhook is a mechanism to notify Jenkins in real time when an event occurs in GitHub.

**Why webhooks?**

- Faster than Poll SCM.
- Real-time builds.
- No resource waste.

**Webhook URL:**

```text
http://<public-ip>:8080/github-webhook/
```

## 8. AWS Security Group for Jenkins

**Required inbound rules:**

- HTTP → 80 → 0.0.0.0/0.
- SSH → 22 → My IP.
- Custom TCP → 8080 → 0.0.0.0/0.

**Why port 8080 must be public?**

- Jenkins runs on 8080.
- GitHub webhook servers use different IPs.

## 9. Jenkins Pipeline

**What is Jenkins Pipeline?**

Pipeline is a code-based CI/CD definition written using Groovy.

**Why pipeline?**

- Version controlled.
- Reusable.
- Automated.
- Industry standard.

### Declarative Pipeline Structure

```groovy
pipeline {
    agent any
    tools {}
    stages {
        stage() {
            steps {}
        }
    }
}
```

---

# JENKINS PART-3 — INTERVIEW QUESTIONS & ANSWERS

### Q1. What is Jenkins?

**Answer:**

Jenkins is an open-source CI/CD tool used to automate building, testing, and deploying applications.

### Q2. Why do we use Jenkins plugins?

**Answer:**

Plugins extend Jenkins functionality and enable integrations with tools like Git, Maven, Docker, AWS, and GitHub.

### Q3. What is a Jenkins workspace?

**Answer:**

Workspace is the directory where Jenkins checks out source code, runs builds, and stores build artifacts.

### Q4. What are Jenkins variables?

**Answer:**

Variables store dynamic values used during build execution.

### Q5. Difference between local and global variables?

**Answer:**

| Local Variables | Global Variables |
|---|---|
| Job-specific | Available to all jobs |
| Defined in shell | Defined in Jenkins system |
| Temporary | Persistent |

### Q6. What is BUILD_ID?

**Answer:**

BUILD_ID is a Jenkins built-in variable that uniquely identifies each build.

### Q7. What is artifact versioning?

**Answer:**

Artifact versioning means assigning unique identifiers to build outputs to track and manage releases.

### Q8. What is a parameterized build?

**Answer:**

Parameterized build allows users to pass inputs such as version numbers during build execution.

### Q9. Difference between Poll SCM and Build Periodically?

**Answer:**

- Poll SCM triggers build only when code changes.
- Build periodically runs at fixed time intervals.

### Q10. What is GitHub webhook?

**Answer:**

A webhook is a real-time event notification mechanism that triggers Jenkins builds when changes occur in GitHub.

### Q11. Why is port 8080 opened to 0.0.0.0/0?

**Answer:**

GitHub webhook servers use multiple IPs, so Jenkins must allow traffic from all IPs on port 8080.

### Q12. What is Jenkins Pipeline?

**Answer:**

Jenkins Pipeline is a Groovy-based DSL that defines CI/CD workflows as code.

### Q13. Difference between Freestyle job and Pipeline?

**Answer:**

| Freestyle Job | Pipeline |
|---|---|
| UI-based | Code-based |
| Hard to version | Easy to version |
| Limited automation | Advanced automation |

### Q14. Why use Declarative Pipeline?

**Answer:**

Declarative pipelines are simpler, structured, and easier to maintain compared to scripted pipelines.

### Q15. What is “GitHub hook trigger for GITScm polling”?

**Answer:**

It enables Jenkins to accept GitHub webhook events and trigger builds automatically.
