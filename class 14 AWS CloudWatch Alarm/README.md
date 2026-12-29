# AWS CloudWatch Alarm – EC2 CPU Utilization Monitoring & Stress Testing

To create a CloudWatch alarm that monitors EC2 instance CPU usage and test it by generating high CPU load using the stress tool.

## Step 1: Launch an EC2 Instance

1. Log in to AWS Console → EC2 → Launch Instances.
2. Select an Amazon Linux 2 AMI.
3. Choose an instance type, e.g., t2.micro.
4. Configure key pair: Create or select an existing .pem file.
5. Select subnet : here
6. Configure security group:select existing cutom created security group here
   - Note: group must have Allow SSH (22) from your IP or all ip4.
7. Launch the instance and copy or note the public IP and instance ID also.

---

## Step 2: Connect to the Instance

Open Git Bash (or terminal) and connect:

```bash
ssh -i ~/Downloads/linuxkeytest.pem ec2-user@<Public-IP>
sudo -i
```

---

## Step 3: Update and Install Stress Tool

```bash
yum update -y
yum install stress -y  # installs stress tool
stress –-version
stress –-help
```

**Purpose:** Install a tool to generate CPU load.

---

## Step 4: Run Stress Test

```bash
nohup stress -c 4 -t 300 &
```

- `-c 4` → 4 CPU cores
- `-t 300` → 300 seconds
- `nohup &` → run in background

**Purpose:** Simulate high CPU utilization.

---

## Step 5: Monitor CPU in CloudWatch

1. Go to AWS Console → EC2 → Select your instance→click on instance id
2. Monitoring. → click CPU Utilization → 3 dots → Enlarge.
3. Refresh to see the CPU spike.

---

## Step 6: Create CloudWatch Alarm

1. Go to CloudWatch → Alarms → Create Alarm.
2. Select Metric:
   - EC2 → Per-Instance Metrics→your instance id (paste in search box ) →select CPUUtilization.
3. Define Condition:
   - Threshold: CPU > 50% (or your choice)
   - Period: 5 minute (if detailed monitoring enabled)
4. Configure Actions:
   - Notification: select existing SNS topic or create new one(here provide sns topic name and email id.u will get mail from aws just confirm it)
   - Under EC2 Action: select Reboot the instance radio button when alarm triggers
5. Add Name/Description: e.g., HighCPU_Reboot_Alarm.
6. Review and create alarm.

---

## Step 7: Test the Alarm

1. Run CPU load again:in Git bash

```bash
nohup stress -c 4 -t 300 &
```

2. Observe alarm in CloudWatch → state should changed to In ALARM (from OK or insufficient date to In Alarm)
<img width="940" height="208" alt="image" src="https://github.com/user-attachments/assets/941b0986-963f-432d-9633-b8dbd055be1d" />

3. Verify EC2 action occurred (rebooted) and SNS notification received. Or in bash you can see the connection closed by remote host
<img width="940" height="153" alt="image" src="https://github.com/user-attachments/assets/ec818964-5ce3-4946-9250-c47d87765a11" />

---

## Step 8: Automate CPU Stress (Optional)

Instance was rebooted but the public IP Address is same again lauch the terminal using these commands again

```bash
ssh -i Downloads/linuxkeytest.pem ec2-user@<Public-IP>
sudo -i
```

### 1. Create a script:

```bash
vim stress.sh   # creates a stress script file
```

press i

Add content:

```bash
#!/bin/bash
sleep 60
stress -c 4 -t 60
sleep 60
stress -c 4 -t 200
sleep 30
stress -c 4 -t 500
```

press esc key and then :wq

### 2. Make it executable:

```bash
ls -al
chmod u+x stress.sh
ls -al
nohup ./stress.sh &
```

**Explanation:**

- `./stress.sh` → runs the script from current folder.
- `nohup` → keeps the script running even if you log out.
- `&` → runs the script in background so terminal is free.

**Purpose:** Automatically generate CPU load multiple times to continuously test alarm behavior.

---

## Step 9: Verify Alarm and EC2 Actions

1. Go to CloudWatch → All Alarms → select your alarm.

   Go to actions→edit→Next→under EC2 action change in alarm select the radio button stage from reboot this instance to stop this instance→ next→next→update alarm

2. Cloudwatch →all Alarms→ our Alarm→Check state (it changes from OK to In alarm) after some time.

3. Go to EC2 console → verify if the instance was stopped according to the alarm action. But it takes some time

4. After some time( for ex:5 mins because we gave time 300 seconds in shell script file) Ec2 instance stopped and alarm state again changed to insufficient data from In alarm state. (but it takes more time)

---

## Step 10: Summary of Workflow

1. Launch EC2 instance → configure SSH and security.
2. Install stress tool on instance.
3. Generate CPU load manually or via script.
4. Observe metrics in CloudWatch.
5. Create CloudWatch alarm on CPU utilization.
6. Test alarm triggers → EC2 actions & SNS notifications.
7. Automate CPU load with a script for repeated testing.

---

## Outcome:

- You have a full end-to-end project that demonstrates:
  - Creating an EC2 instance
  - Monitoring CPU metrics
  - Creating alarms
  - Triggering automated EC2 actions
  - Using stress tool for testing
