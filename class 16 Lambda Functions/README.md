# Lambda Functions

# 🚀 Step-by-Step: Start/Stop EC2 Instances with Lambda + EventBridge

## Step 1: Create 2 EC2 Instances

- Go to EC2 Console → Instances → Launch instances
- Choose:
  - AMI: Amazon Linux 2 (or any you prefer)
  - Instance type: t2.micro (for testing)
  - Key pair: Choose or create one
  - Network: Default VPC
- Launch 2 instances and note their Instance IDs (e.g. i-0123456789abcdef0, i-0fedcba9876543210)

---

## Step 2: Create IAM Policy

Path: IAM → Policies → Create policy → JSON

Paste this policy (you already have it correct):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "arn:aws:logs:*:*:*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:Start*",
                "ec2:Stop*"
            ],
            "Resource": "*"
        }
    ]
}
```

- Name: StartAndStopEC2Policy
- Description: Allows Lambda to start/stop EC2 instances and write logs.

Click Create policy.

---

## Step 3: Create IAM Role for Lambda

Path: IAM → Roles → Create role

- Trusted entity type: AWS Service
- Use case: select Service or use case: Lambda
- Click Next
- Attach the policy: select the created policy here (StartAndStopEC2Policy)
- Name the role: LambdaStartStopEC2Role
- Click Create role

---

## Step 4: Create Lambda Functions

### Stop Function

Path: Lambda → Create function → Author from scratch

- Function name: StopEC2Instances
- Runtime: Python 3.10
- Permissions: Use an existing role → Select ur role here (LambdaStartStopEC2Role
- Click Create function

### Code:

```python
import boto3

region = 'eu-central-1'  # Replace with your region
instances = ['i-0653b3932bc56fbc9', 'i-03f53f547eeea592d']  # Replace with your instance IDs
ec2 = boto3.client('ec2', region_name=region)

def lambda_handler(event, context):
    ec2.stop_instances(InstanceIds=instances)
    print(f'Stopped instances: {instances}')
```

Click Deploy

### To Test Lambda Function

- Click on Test (under Deploy)
- Create a new test event provide EventName : stopec2 test (leave the JSON as is)
- Click on Save
- Go To your Lambda function→ Test tab →Click Test
- Go to the EC2 Console → Instances, verify that:
  - Running instances stop when you test the stop function

---

### Start Function

Create another function the same way, but name it StartEC2Instances and paste:

Path: Lambda → Create function → Author from scratch

- Function name: StartEC2Instances
- Runtime: Python 3.10
- Permissions: Use an existing role → Select ur role here (LambdaStartStopEC2Role
- Click Create function

```python
import boto3

region = 'eu-central-1'  # Replace with your region
instances = ['i-0653b3932bc56fbc9', 'i-03f53f547eeea592d']  # Replace with your instance IDs
ec2 = boto3.client('ec2', region_name=region)

def lambda_handler(event, context):
    ec2.start_instances(InstanceIds=instances)
    print(f'Started instances: {instances}')
```

Click Deploy

Go to Lamda→ Functions Tab.-->Check the Functions

---

## Step 5: Test Lambda Functions

- Go to your Lambda function → Test tab
- Create a new test event provide Event Name: startec2test (leave the JSON as is)
- Click on save
- Go to your Lambda function → Test tab
- Click Test
- Go to the EC2 Console → Instances, verify that:
  - Stopped instances start when you test the start function

---

## Step 6: Automate with EventBridge (Scheduler)

Path: EventBridge → Rules → Create rule

### Example 1 — Stop at 8 PM UTC

- Rule name: StopEC2Instances
- Dicription : To Stop the instance
- Rule type: Schedule
- Select Continue to create rule
- Choose A fine-grained schedule that runs at a specific time, such as 8:00 a.m. PST on the first Monday of every month.
- Schedule pattern: Cron expression

Example:

```text
0 20 * * ? *
```

Every day at 8 PM UTC

UTC mins hours cron ( mins hours DayofMonth Month Dayofweek year)
<img width="940" height="185" alt="image" src="https://github.com/user-attachments/assets/94db1c49-fa83-4f31-bbac-eea62e91cf64" />

- Next
- Under Select targets →

  choose Target types : AWS Service,

  choose select a target : Lambda function ( dropdown list).

  Function : StopEC2function (select ur function here to start or stop the insatnces)

  Execution role : choose Create a new role for this specific resource

  Provide Role name: Amazon_EventBridge_Invoke_Lambda_387232947 Or choose the existing role

- Choose Skip to review and create, and then choose Create.
- Create new execution role (or use existing)
- Click Create rule

After Particular given time it will automatically called the lamda function and it stops the ec2 instances

### Example 2 — Start at 8 AM UTC

- Rule name: StartEC2Instances
- Cron expression:

```text
0 8 * * ? *
```

- Target: Lambda function → StartEC2Instances
- Click Create rule

Now go to Lamda→Functions→ select ur StartEC2instances (our startfunctionname)

→click on Add Trigger button→

Trigger configuration: select Event Bridge Cloud Watch Events

Rule : choose Create a new rule

Rule name : Startec2Rule

Rule description : To start a EC2 insatnce

Rule type: choose Schedule expression

Schedule expression:

```text
cron(12 15 * * ? *)
```

Click on Add

It will automatically starts the Ec2 instances

Cloudwatch→Log groups→select one log group→Log streams→select one log stream→observe the log events

Cloud Trail service:to monitor all the cloud

---

## Step 7: View Lambda Logs in CloudWatch

### 1. Go to CloudWatch

- Open the AWS Management Console.
- In the search bar, type CloudWatch, then open it.

### 2️. Access Log Groups

- In the left navigation pane, choose Log groups.
- You’ll see a list of log groups automatically created by Lambda.
  - Each Lambda function creates its own log group.
  - The format looks like this:

```text
/aws/lambda/StopEC2Instances
/aws/lambda/StartEC2Instances
```

### 3️. Select a Log Group

- Click on the log group for the Lambda function you want to inspect.

For example:

```text
/aws/lambda/StopEC2Instances
```

### 4️. Open a Log Stream

- Inside the log group, you’ll see one or more log streams.
  - Each log stream corresponds to one specific Lambda invocation.
  - The name looks like:

```text
2025/11/13/[$LATEST]d8a2f90b2b234fd68f13e5a7e736ac3d
```

- Click on the most recent log stream (it’s usually at the top).

### 5️. Observe the Log Events

Inside the log stream, you’ll see detailed entries like this:

```text
START RequestId: 5c81c1fa-xxxx-xxxx-xxxx-xxxxxxxxxxxx Version: $LATEST
Stopped instances: ['i-0123456789abcdef0', 'i-0fedcba9876543210']
END RequestId: 5c81c1fa-xxxx-xxxx-xxxx-xxxxxxxxxxxx
REPORT RequestId: 5c81c1fa-xxxx-xxxx-xxxx-xxxxxxxxxxxx Duration: 1254.47 ms Billed Duration: 1300 ms Memory Size: 128 MB Max Memory Used: 75 MB
```

If you see a line like:

```text
Stopped instances: ['i-0123456789abcdef0', 'i-0fedcba9876543210']
```

or

```text
Started instances: ['i-0123456789abcdef0', 'i-0fedcba9876543210']
```

<text color="success" weight="medium">that means your Lambda function executed successfully!</text>

CloudTrail records all API calls made in your AWS account — including actions from:

- AWS Console,
- AWS CLI,
- SDKs,
- and services like Lambda.

---

## Step 8: Verify Lambda Activity in CloudTrail

### 🧩 Step-by-Step: Verify Lambda Activity in CloudTrail

### 1️. Open the CloudTrail Console

- In the AWS Management Console, search for CloudTrail and open it.

### 2. Go to Event History

- In the left-hand navigation panel, select Event history.

This shows a record of all API calls made in your AWS account within the past 90 days.

### 3️. Filter Events by Lambda Activity

You can filter events to find exactly what you want:

- In the Lookup attributes dropdown, choose Event name.
- In the search bar, type:

```text
StopInstances
```

or

```text
StartInstances
```

### 4️. View Matching Events

You should now see events like this:

| Event time (UTC) | Event name | Username | Resource type | Resource name |
|---|---|---|---|---|
| 2025-11-13 08:00:00 | StopInstances | LambdaStartStopEC2Role | AWS::EC2::Instance | i-0123456789abcdef0 |
| 2025-11-13 20:00:00 | StartInstances | LambdaStartStopEC2Role | AWS::EC2::Instance | i-0123456789abcdef0 |

<text color="success" weight="medium">This confirms that your Lambda functions successfully invoked the EC2 API to start or stop your instances.</text>

### 5️. Drill Into Event Details

- Click on a specific event (for example, StopInstances).
- The Event record section shows:
  - Event source: ec2.amazonaws.com
  - Event name: StopInstances
  - User identity: your Lambda role (e.g., LambdaStartStopEC2Role)
  - Resources: instance IDs affected
  - Event time
  - Request parameters and response elements

### 6️. Optional — Filter by Lambda User

You can also filter by Username to see all EC2 actions performed by your Lambda role:

- Select Username from the filter.
- Enter your Lambda role name, for example:

```text
LambdaStartStopEC2Role
```

This shows all actions that role performed, including both StartInstances and StopInstances events.
