# AWS S3 Beginner Step-by-Step Guide

## Step 1: Create a Public Bucket

1. Open S3 Console
   - Go to AWS Management Console → Services → S3.
2. Click “Create bucket”
3. Bucket Basics
   - Bucket Name: Enter a unique name (e.g., my-public-bucket-2025)
   - Region: Choose your preferred AWS region
4. Object Ownership:
   - Select ACLs enabled
5. Access Settings (Public Bucket)
   - Scroll to Block Public Access settings
   - Uncheck “Block all public access”
   - Acknowledge the warning by ticking the checkbox
6. Other Settings (optional)
   - Versioning: You can enable or leave disabled
   - Default encryption: Leave disabled for simplicity
   - Advanced settings: Leave default
7. Create Bucket
   - Click Create bucket

<text color="success" weight="medium">Now you have a public bucket.</text>

---

## Step 2: Upload Objects to the Bucket

1. Open the created bucket by clicking its name.
2. Click Upload → Add files
   - Select the files you want to upload (e.g., images, documents)or drag and drop it
3. Click Upload
4. Optional Settings Before Upload:
   - Storage class: Standard, Standard-IA, or One Zone-IA
   - Encryption: SSE-S3 if needed
   - Metadata: Add key-value info about the object
   - Tags: For organizing objects

<text color="success" weight="medium">Files are now uploaded to the bucket and can be accessed publicly (since the bucket is public).</text>

---

## Step 3: Access the Uploaded Objects

- Click on an uploaded object → Object URL → Open in browser
- Since it’s a public bucket, anyone with the link can view/download it

If I am trying to open particular object by clicking on open its working but I am trying to click on copy url I got the below error

```xml
<Error>
<Code>AccessDenied</Code>
<Message>Access Denied</Message>
</Error>
```

means that even though the bucket is public, the object or bucket permissions are still preventing access. This is a very common issue in AWS S3, because making a bucket public doesn’t automatically make its objects publicly accessible

To fix this write one policy

### Fixing AccessDenied for S3 Public Bucket

#### Step 1: Check Block Public Access Settings

1. Go to the S3 Console → your bucket → Permissions.
2. Scroll to Block public access (bucket settings).
3. Ensure all relevant blocks are turned off, especially:
   - Block public ACLs
   - Block public bucket policies
4. Save changes if you made updates.

#### Step 2: Add a Bucket Policy for Public Access

Even if Block Public Access is disabled, objects may still not be public. You need a bucket policy:

1. Go to Permissions → Bucket policy → Edit.
2. Paste this policy (replace YOUR_BUCKET_NAME with your bucket name):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```

3. Save the policy.

<text color="success" weight="medium">This allows anyone to read objects in the bucket.</text>

### Step 4: Test Access

1. Click on the object → Copy Object URL
2. Open it in a browser
3. You should now see the file instead of the AccessDenied error.

---

## Step 4: Delete an Object

1. Go to the object list in the bucket.
2. Select the object you want to delete → Click Delete
3. Confirm deletion

<text color="success" weight="medium">Object is removed from the bucket.</text>

---

## Step 5: Enable and View Versioning

- Versioning keeps multiple versions of objects.
- Enable Versioning:
  1. Go to bucket → Properties → Bucket Versioning → edit→ Enable→Save changes
- Deleted objects remain as previous versions
- <img width="940" height="113" alt="image" src="https://github.com/user-attachments/assets/11e12e1b-4388-4366-a792-c82031a20edb" />


- <img width="245" height="67" alt="image" src="https://github.com/user-attachments/assets/cbf3826d-a53c-4923-9523-fe5f1f0e9a82" /> click on Show Version enable
- Show Versions: Click Show versions in the bucket to view old objects
- <img width="940" height="161" alt="image" src="https://github.com/user-attachments/assets/bab3b934-32fb-4517-bab4-36452667f2a0" />

- Later select the Delete maker object and permently delete it
- Then select the mp4 file delete it

---

## Step 6: Change Object Properties

1. Select an object → Click Properties
2. You can change:
   - Storage class: Move object to Standard-IA or Glacier
   - default encryption:Edit→ SSE-S3, SSE-KMS
   - Metadata: Add or edit key-value pairs
   - Tags: Organize or categorize objects
3. Click Save changes

---

## Step 7: Observations & Notes

- Public Bucket: Files are accessible to anyone with the link.
- Private Bucket: Only you and authorized users can access objects.
- Versioning: Protects data from accidental deletion.
- Storage Class: Helps optimize cost for frequently or infrequently accessed objects.
- Object Properties: Can be modified anytime for encryption, metadata, and storage class.

# How to Change a Public Bucket to Private

## Step 1: Block Public Access

1. Go to AWS S3 Console → Select your bucket → Permissions tab.
2. Scroll to Block public access (bucket settings).
3. Enable all the options:
   - Block all public access
   - Block public ACLs
   - Block public bucket policies
   - Block cross-account access
4. Click Save changes and acknowledge the warning.

<text color="success" weight="medium">This immediately prevents new public access.</text>

---

## Step 2: Remove Public Bucket Policy (if any)

1. In the Permissions tab, go to Bucket policy → Edit.
2. Delete any policy that grants "Principal": "*" or public read access.
3. Save the bucket policy.

---

## Step 3: Remove Public Access from Objects (Optional)

1. Go to Objects → Select an object → Permissions → Access Control List (ACL).
2. Remove Everyone (public access) → Read object if enabled.

**Note:** If you have many objects, you can use S3 Batch Operations or CLI to remove public access in bulk.

---

## Step 4: Verify Bucket is Private

1. Try accessing the Object URL in a browser.
   - You should now get Access Denied (which is expected).
2. Only authenticated AWS IAM users or roles with permission can access the bucket.

---

## Key Notes

- Bucket policies and ACLs determine access, but Block Public Access settings override them.
- Once you enable all block public access settings, your bucket and objects are effectively private.
- Private buckets are safer for sensitive data, logs, or backups.

# Deploy a Static Website on Amazon S3 + Enable Access Logging (Hands on)

## 1. Create Website Bucket

1. S3 → Create bucket
2. Name: my-public-website
3. ACLs enabled
4. Disable Block all public access
5. Versioning: enable
6. Create bucket

### Upload Website Files

1. Open bucket → Upload → Add files
2. Select all website files(drag and drop here click on open) → Upload
3. Select all objects → Actions → Make public using ACL → Confirm

## 2. Enable Static Website Hosting

1. Bucket(my-public-website) → Properties
2. Static website hosting → Edit
3. Enable
4. Index: index.html
5. Error: error.html (optional)
6. Save
7. Copy website endpoint

## 3. Create Log Bucket

1. S3 → Create bucket
2. Name: my-website-access-logs
3. ACLs enabled
4. Block public access: enabled (private bucket when it is enabled)
5. Versioning: enabled
6. Create bucket

## 4. Add Bucket Policy (Log Bucket)

1. Log bucket → Permissions → Bucket policy→edit
2. Paste policy (update bucket name)

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "S3ServerAccessLogsPolicy",
            "Effect": "Allow",
            "Principal": {
                "Service": "logging.s3.amazonaws.com"
            },
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::my-website-access-logs-bucket/*"
        }
    ]
}
```

Or below ploicy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3ServerAccessLogsPolicy",
      "Effect": "Allow",
      "Principal": { "Service": "logging.s3.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::your-log-bucket/AWSLogs/*",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "Your-Amazon-Account-ID" }
      }
    }
  ]
}
```

Change the aws account id and bucket name and arn

3. Save

## 5. Create Logs Folder

1. Log bucket → Create folder → logs/

## 6. Enable Access Logging

1. Website bucket → Properties
2. Server access logging → Edit
3. Enable
4. Destination bucket: my-website-access-logs(log bucket)
5. Prefix/folder: logs (choose uupto log folder)
6. Save

## 7. Verify Logs

1. Open websitebucket→properities→Static website hosting→copy the bucket website endpoint website url and paste in the browser
2. Open website endpoint in browser
3. Refresh a few times
4. Open log bucket → logs/
5. View generated log files

# With Explanation

## 1. Create an S3 Bucket for the Static Website

1. Open S3 → Buckets → Create bucket
2. Bucket name: choose a unique name (example: my-public-website)
3. Region: choose your preferred region(optional)
4. Object Ownership:
   - Select ACLs enabled
5. Block Public Access:
   - Disable Block all public access
   - Confirm the warning
6. Bucket versioning: optional, can be left disabled
7. Bucket key: enabled (default)
8. Click Create bucket

### Upload your static website files

1. Open the bucket
2. Click Upload → Add files
   - Select your static website files (e.g., downloaded from Tooplate)Note:Select all from the folder drag and drop it and the click on open button
3. Click Upload

### Make objects public

1. Select all uploaded objects
2. Click Actions → Make public using ACL
3. Click on Make public
4. Confirm

---

## 2. Enable Static Website Hosting

1. Go to the bucket → Properties tab
2. Scroll to Static website hosting
3. Click Edit
4. Enable website hosting
5. Index document: index.html
6. Error document: (optional) error.html
7. Save changes

You will now see the Bucket website endpoint URL.

Copy the URL and open it in your browser — your website should load.

---

## 3. Create a Bucket for Access Logs

You need another S3 bucket where Amazon stores your access logs.

1. Go to S3 → Create bucket
2. Bucket name: for example my-website-access-logs
3. Region: must be the same region as the website bucket
4. Object Ownership: ACLs enabled
5. Block all public access: KEEP ENABLED (this bucket must stay private)
6. Bucket versioning: enabled
7. Create bucket

---

## 4. Add Bucket Policy to the Log Bucket

1. Open the log bucket
2. Go to Permissions → Bucket policy → Edit
3. Use this policy (replace your-log-bucket-name with your own):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "S3ServerAccessLogsPolicy",
            "Effect": "Allow",
            "Principal": {
                "Service": "logging.s3.amazonaws.com"
            },
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::my-website-access-logs-bucket/*"
        }
    ]
}
```

Or below ploicy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3ServerAccessLogsPolicy",
      "Effect": "Allow",
      "Principal": { "Service": "logging.s3.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::your-log-bucket/AWSLogs/*",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "Your-Amazon-Account-ID" }
      }
    }
  ]
}
```

4. Save changes.

---

## 5. Create Logs Folder

In the log bucket:

1. Open bucket → Create folder
2. Name it: logs/

If you used this prefix, set it in the website bucket logging settings.

Access the website in the browser

---

## 6 Enable Server Access Logging on the Website Bucket

1. Go to your website bucket
2. Open Properties
3. Scroll to Server access logging
4. Click Edit → Enable
5. Destination bucket: choose your log bucket (my-website-access-logs)
6. Choose logs folder
7. Save changes

---

## 7. Verify Logs

1. Open websitebucket→properities→Static website hosting→copy the bucket website endpoint website url and paste in the browser
2. Open your website multiple times to generate traffic
3. After a few minutes, open the log bucket
4. You should see log files under the logs/ folder or root

These log files will contain details about every access request to your S3 website.

# S3 Bucket Lifecycle Management – Simple Practical Steps

## S3 Lifecycle – Simple Steps

1. AWS Console → S3 → Open bucket
2. Management tab → Create lifecycle rule
3. Rule name: CostEffectivenessTrans
4. Apply to all objects (check both boxes)
5. Enable all lifecycle actions
6. Current version transition → Standard-IA → 30 days
7. Noncurrent version transition → Standard-IA → 30 days
8. Expire current versions → 35 days
9. Delete noncurrent versions → 35 days
10. Enable delete incomplete multipart uploads
11. Click on create role

## With explanation for lifecycle management

### STEP 1 — Open Your S3 Bucket

1. Login to AWS Console
2. Open S3
3. Click the bucket where you want the rule
4. Go to the Management tab
5. Scroll down and click Create lifecycle rule

---

### STEP 2 — Lifecycle Rule Configuration

A. Enter Rule Name: CostEffectivenessTrans

B. Choose Rule Scope

Select:

✔ Apply to all objects in the bucket

Also check:

✔ I acknowledge that this rule will apply to all objects in the bucket.

Click Next if applicable, or continue on the same page.

---

### STEP 3 — Select Lifecycle Actions: Enable all actions

✔ Transition current versions of objects

✔ Transition noncurrent versions of objects

✔ Expire current versions

✔ Permanently delete noncurrent versions

✔ Delete expired object delete markers or incomplete multipart uploads

Below that, check:

✔ I acknowledge that this lifecycle rule will incur a transition cost per request.

---

### STEP 4 — Configure Current Version Transition

Under Transition current versions of objects:

- Choose storage class: Standard-IA
- Days after object creation: 30

---

### STEP 5 — Configure Noncurrent Version Transition

Under Transition noncurrent versions of objects:

- Choose storage class: Standard-IA
- Days after objects become noncurrent: 30

---

### STEP 6 — Set Expiration for Current Versions

Under Expire current versions of objects:

- Days after object creation: 35

---

### STEP 7 — Delete Old/Noncurrent Versions

Under Permanently delete noncurrent versions of objects:

- Days after objects become noncurrent: 35

---

### STEP 8 — Cleanup Multipart Uploads

Under:

Delete expired object delete markers or incomplete multipart uploads

Enable:

✔ Delete incomplete multipart uploads

(No number of days needed unless AWS asks; usually enabled by default.)
<img width="940" height="403" alt="image" src="https://github.com/user-attachments/assets/fa15649c-9881-4b4b-9b12-6699100040d5" />

---

### STEP 9 — Create Rule

Scroll down and click: Create rule

Go to S3→ur bucket→management tab →ur lifecycle rule was created

Your lifecycle configuration is now active.

# Hands-On: Create S3 Replication Rule (Disaster Recovery) on Same Region or in Different Region

## Simple Flow Steps

### 1. Create Destination Bucket

- Create new bucket (public bucket) Name : data-replication-bucket
- Enable ACLs
- Enable Versioning

---

### 2. Set Up Replication on Source Bucket

1. Open source bucket : my-public-website
2. Management → Replication rules → Create rule
3. Rule name: DisasterRecovery
4. Enable rule
5. Apply to all objects
6. Choose destination bucket : data-replication-bucket
7. Create new IAM role
8. Enable Replicate existing objects
9. Save

---

### 3. Test Replication

1. Upload a file to source bucket
2. Open destination bucket
3. Confirm file is replicated

## With Explanation

### 1. Create A Desination Bucket

I created here in a different region in irland region.go s3 →change the region on top→

Create one new public bucket(for replicaton purpose) with ACLs enabled and Bucket Versioning Enabled for replicaton purpose in the same region or in other region.

### STEP 1 — Open S3 & Choose Source Bucket

2. Go to Amazon S3 in AWS Console
3. From the bucket list, click:

   my-public-website-bucket

3. Go to the Management tab
4. Scroll down to Replication rules
5. Click Create replication rule

---

### STEP 2 — Replication Rule Basic Configuration

Replication rule name : DisasterRecovery

Status : enabled

Choose Rule Scope : Apply to all objects in the bucket

Choose Destination:Choose a bucket in this account

Then click Browse S3. Or copy from the desitination location (irland here) for example ireland regionpaste ur desitnation bucket name

```text
s3://my-replication-bucket1527
```

(s3://destination bucket name)

Pick your destination bucket (replication bucket name): or paste it .it will automatically selects the destination bucket region

my-dr-bucket-ohio

B. Destination region

This auto-populates based on chosen bucket

Example:

US East (Ohio) – us-east-2

IAM ROLE:Create new role

Click on save

On the page Existing objects → select yes,Replicate existing objects

Click on submit

Go to Desination: Click on Browse S3

Or paste the s3://destination bucketname

Choose the replication Bucket name here→click on choose path

Permissions→choose a Create new Role→Save

### STEP 3 — TEST THE REPLICATION

#### A. Upload an object to the source bucket

1. Go to:

   my-public-website-bucket

2. Click Upload
3. Upload any file (example: index.html)

---

#### B. Verify replication

1. Open your destination bucket (example: my-dr-bucket-ohio)
2. Check if uploaded file appears there
3. This confirms CRR is working

# Hands-On: Create & Use an S3 Access Point (Console Only)

---

## STEP 1 — Create an S3 Bucket

1. Log in to AWS Console
2. Search for S3
3. Click Create bucket
4. Fill:
   - Bucket name:
   - my-accesspoint-demo-bucket
   - Region: Keep default
5. Leave all other settings as default (public access blocked)
6. Click Create bucket

---

## STEP 2 — Create an Access Point

1. In the S3 dashboard left menu → click Access Points
2. Click Create Access Point
3. Enter:
   - Name:
   - my-demo-accesspoint
4. Select bucket: my-accesspoint-demo-bucket
5. Network origin

   For beginners, choose:

   ✔ Internet

   (Means any AWS service/user can access if allowed by policy)

6. Leave all other settings default
7. Click Create Access Point

<text color="success" weight="medium">Access Point is created.</text>

---

## STEP 3 — View Access Point Details

Click your access point.

Here you will see:

- ARN
- Access Point Alias
- Bucket it connects to
- Network origin (internet / VPC)

Nothing else to do here yet.

---

## STEP 4 — Upload a File Into the Bucket (Console)

1. Go to Buckets
2. Open my-accesspoint-demo-bucket
3. Click Upload
4. Add any file → Upload

<text color="success" weight="medium">File uploaded.</text>

---

## STEP 5 — Use the Access Point (Console Only)

You will “use” the access point by setting permissions so only specific users/services can access via this access point.

Here’s how:

1. Go to Access Points → my-demo-accesspoint
2. Click Access Point Policy
3. Click Edit
4. Paste the simple policy below:

### Beginner-Friendly Read-Only Policy

This allows any IAM user in your account to read objects using the access point.

Replace <ACCOUNT-ID> with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:us-east-1:<ACCOUNT-ID>:accesspoint/my-demo-accesspoint/object/*"
    }
  ]
}
```

Click Save changes.

---

## STEP 6 — Test Access (Console Only)

Since we are NOT using CLI:

You test access by assigning a permission to another IAM user.

Example test:

Create a new test IAM user:

1. Go to IAM
2. Create user:
3. test-read-user
4. Give no S3 bucket permissions (important!)
5. Log in as this user (use IAM sign-in link)

Now test:

1. Go to S3
2. Try to open the bucket directly → ❌ Access denied
3. Go to Access Points → my-demo-accesspoint
4. Click Objects
5. You will now see the objects → ✔ Access granted via Access Point

<text color="success" weight="medium">This proves the Access Point works and provides access separately from the bucket.</text>

---
<img width="940" height="522" alt="image" src="https://github.com/user-attachments/assets/c610325f-d1ec-4903-b4dc-acf0d8f6a986" />

## IAM User Policy
<img width="834" height="578" alt="image" src="https://github.com/user-attachments/assets/5acda085-8bc0-4f77-be80-8b8a8d0219f2" />

## Bucket Policy
<img width="940" height="467" alt="image" src="https://github.com/user-attachments/assets/e69a31f5-d53a-487e-8c66-b89a4241f030" />

## Access Point Policy
<img width="940" height="337" alt="image" src="https://github.com/user-attachments/assets/ac105b9b-86b7-42f8-b744-05afc25863de" />


### Policy 1 (List & AccessPoint Permissions — for iam user)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "VisualEditor0",
      "Effect": "Allow",
      "Action": [
        "s3:GetAccessPoint",
        "s3:ListAllMyBuckets",
        "s3:ListAccessPoints",
        "s3:ListMultiRegionAccessPoints",
        "s3:ListBucket"
      ],
      "Resource": "*"
    }
  ]
}
```

---

### Policy 2 (Bucket Access With Conditions for bucket opolicy)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "*"
      },
      "Action": "*",
      "Resource": [
        "arn:aws:s3:::demo-bucket-permissions",
        "arn:aws:s3:::demo-bucket-permissions/*"
      ],
      "Condition": {
        "StringEquals": {
          "s3:DataAccessPointAccount": "364657694739"
        }
      }
    }
  ]
}
```

---

### Policy 3 (Specific User Access to Access Point — for access point policy)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Statement1",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::364657694739:user/datauser1"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:us-east-1:364657694739:accesspoint/datauser1-ap/object/dataset1/*"
    }
  ]
}
```

---

If you want these formatted, explained, or converted into IAM Role policies, Bucket policies, or Access Point policies, just tell me!
