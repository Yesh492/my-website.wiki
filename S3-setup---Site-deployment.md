# Deploying a Static Website on AWS S3

## Overview

Amazon Simple Storage Service (S3) is a scalable storage solution that allows users to host static websites with HTML, CSS, JavaScript, and media files. This guide provides a step-by-step process to set up an S3 bucket, configure permissions, enable static hosting, and deploy your website.

***
1. Prerequisites

Before deploying a website on AWS S3, ensure you have:

An AWS account ([Sign up here](https://aws.amazon.com/))

A website with static files (HTML, CSS, JS)

AWS CLI installed (optional, but useful for automation)

***
2. Create an S3 Bucket

Login to AWS Console and navigate to S3.

Click Create bucket.

Enter a unique bucket name (e.g., my-website).

Select a Region close to your users.

Disable Block Public Access (this allows public access to your site).

Click Create bucket.

***
3. Enable Static Website Hosting

Open your S3 bucket and navigate to Properties.

Scroll down to Static website hosting.

Click Edit → Enable.

Choose "Host a static website".

Set the index document as index.html.

Set an optional error document (e.g., error.html).

Click Save changes.

***
4. Upload Website Files

Navigate to your S3 bucket.

Click Upload.

Drag and drop all HTML, CSS, JavaScript, and media files.

Click Upload.

***
5. Set Public Read Permissions

By default, AWS restricts public access. To allow public access:

Navigate to Permissions → Bucket Policy.

PASTE THE FOLLOWING BUCKET POLICY:

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::my-website-s/*"
        }
    ]
}


Click Save changes.

***
Open your S3 bucket URL: http://my-website-files-s.s3-website-us-east-1.amazonaws.com/


***

# SCREENSHOTS
![image](https://github.com/user-attachments/assets/8f64e006-3301-425d-bb2a-da42fba21168)
![image](https://github.com/user-attachments/assets/199a3df0-5ce7-4f39-a2dc-4dfc12699331)
![image](https://github.com/user-attachments/assets/9d6a658f-a2ae-44f4-9b12-5794b3da6d74)
![image](https://github.com/user-attachments/assets/708c59dc-22c7-4ea2-9206-68e56c11ec76)
![image](https://github.com/user-attachments/assets/52bd917d-b848-4189-9725-124c79f0411f)
![image](https://github.com/user-attachments/assets/88adfd96-dd2e-40f3-aa96-b7f90b1b14ed)
![image](https://github.com/user-attachments/assets/2753bec8-410d-4745-bee4-a070069b72c0)

