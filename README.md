Watch Me Build The Lab HERE

https://www.loom.com/share/68c04249123b49ad9c51df1c1b6f3097?sid=42dac994-86db-40f8-a8bc-43bcc08b4d68

# AWS S3 Bucket Static Webite  
Hands on lab demonstrating how to create an AWS S3 Bucket with Static Website Hosting

Created an S3 Bucket using the AWS Console and upload the index.html file
Modify the S3 bucket so that it can host a static website and can be reachable through the internet
Verify the internet access using the Bucket website endpoint and not by the Object URL

# AWS Lab: Hosting a Static Website on Amazon S3

## Objective
Set up a static website using Amazon S3 and verify public access through the S3 bucket website endpoint.

## Steps Performed

### 1. Create an S3 Bucket
- Accessed the **AWS Management Console**.
- Navigated to the **S3** service.
- Created a new S3 bucket with a globally unique name.

### 2. Upload `index.html` to the Bucket
- Opened the newly created bucket.
- Clicked on **Upload**, selected `index.html`, and uploaded it to the bucket.

### 3. Configure the Bucket for Static Website Hosting
- Navigated to the **Properties** tab of the bucket.
- Enabled **Static website hosting**.
- Set `index.html` as the **Index document**.

### 4. Make the Website Public
- Went to the **Permissions** tab.
- Disabled **Block all public access** (unchecked the box).
- Added a **Bucket Policy** to allow public read access:
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "PublicReadGetObject",
        "Effect": "Allow",
        "Principal": "*",
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::<your-bucket-name>/*"
      }
    ]
  }
### 5. Verify Website Access
- Accessed the Bucket website endpoint provided under the Static website hosting section.
- Confirmed the site was accessible and loading index.html.
