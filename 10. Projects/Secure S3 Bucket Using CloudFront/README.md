# Secure S3 Bucket Using CloudFront (CDN)

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon-S3-569A31?logo=amazons3&logoColor=white)
![CloudFront](https://img.shields.io/badge/Amazon-CloudFront-8C4FFF?logo=amazonaws&logoColor=white)
![Security](https://img.shields.io/badge/Security-OAC%20Enabled-success)

## Project Overview

This project demonstrates how to securely store static content in an **Amazon S3 bucket** and deliver it globally using **Amazon CloudFront (CDN)**.

The S3 bucket is configured with all public access blocked. CloudFront accesses the private S3 bucket through **Origin Access Control (OAC)**, ensuring that users can access content only through the CloudFront distribution.

## Architecture

```mermaid
flowchart TD
    A[User / Browser] -->|HTTPS Request| B[Amazon CloudFront]
    B -->|Signed Request using OAC| C[Private S3 Bucket]
    C -->|Return Static Content| B
    B -->|Deliver Content| A

    style A fill:#E8F1FF,stroke:#2874A6,color:#000
    style B fill:#EDE5FF,stroke:#8C4FFF,color:#000
    style C fill:#E4F5E9,stroke:#239B56,color:#000
```

### Architecture Components

| Component                   | Description                                                     |
| --------------------------- | --------------------------------------------------------------- |
| Amazon S3                   | Stores static website files, images, and other content.         |
| Amazon CloudFront           | CDN that delivers content with low latency.                     |
| Origin Access Control (OAC) | Secures communication between CloudFront and S3.                |
| S3 Bucket Policy            | Allows access only from the authorized CloudFront distribution. |
| HTTPS                       | Encrypts communication between users and CloudFront.            |

## 1. Create and Configure S3 Bucket

1. Open the AWS Management Console.
2. Navigate to **Amazon S3**.
3. Click **Create bucket**.
4. Enter the bucket name.
5. Keep all Block Public Access settings enabled.
6. Create the bucket.
7. Open the bucket and upload your static content (HTML, CSS, images, etc.).

### Configuration

| Parameter           | Value                   |
| ------------------- | ----------------------- |
| Bucket Name         | Your unique bucket name |
| AWS Region          | Your preferred region   |
| Block Public Access | Enabled                 |
| Object Ownership    | ACLs disabled           |
| Bucket Visibility   | Private                 |

**Screenshot:**

![S3 Bucket Configuration](images/01-s3-bucket-configuration.png)

## 2. Create CloudFront Distribution

1. Navigate to **Amazon CloudFront**.
2. Select **Create Distribution**.
3. Under Origin Domain, select your S3 bucket.
4. Select the S3 REST endpoint, not the S3 static website endpoint.
5. Configure the origin settings.

### Origin Configuration

| Parameter     | Value                       |
| ------------- | --------------------------- |
| Origin Domain | Your S3 bucket              |
| Origin Type   | Amazon S3                   |
| Origin Path   | Leave empty                 |
| Origin Access | Origin Access Control (OAC) |

**Important:** Select the S3 bucket origin directly, not the S3 website endpoint. OAC does not support S3 website endpoints.

**Screenshot:**

![CloudFront Distribution](images/02-cloudfront-distribution.png)

## 3. Create Origin Access Control (OAC)

Origin Access Control provides secure access between CloudFront and a private S3 bucket.

### Steps

1. Navigate to CloudFront → Distributions.
2. Select your distribution.
3. Open the Origins tab.
4. Select your S3 origin and click Edit.
5. Under Origin Access, select Origin Access Control settings.
6. Click Create New OAC.

### OAC Configuration

| Parameter        | Value             |
| ---------------- | ----------------- |
| Name             | S3-CloudFront-OAC |
| Origin Type      | S3                |
| Signing Behavior | Sign requests     |
| Signing Protocol | SigV4             |

7. Create the OAC.
8. Attach it to the S3 origin.
9. Save the origin configuration.

**Screenshot:**

![Origin Access Control](images/03-origin-access-control.png)

## 4. Update S3 Bucket Policy

After configuring OAC, update the S3 bucket policy to allow access only from the authorized CloudFront distribution.

Navigate to:

**S3 → Your Bucket → Permissions → Bucket Policy**

Add the following policy after replacing the placeholders.

### S3 Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontOnly",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID"
        }
      }
    }
  ]
}
```

### Replace the Following Values

| Placeholder      | Description                     |
| ---------------- | ------------------------------- |
| YOUR_BUCKET_NAME | Your actual S3 bucket name      |
| ACCOUNT_ID       | Your AWS account ID             |
| DISTRIBUTION_ID  | Your CloudFront distribution ID |

**How It Works:**

- Allows CloudFront to retrieve objects from S3.
- Restricts access to the specified CloudFront distribution.
- Prevents direct public access to S3 objects.
- Uses AWS Signature Version 4 for signed origin requests.

**Screenshot:**

![S3 Bucket Policy](images/04-s3-bucket-policy.png)

## 5. Access Content Through CloudFront

Once the CloudFront distribution is deployed, copy its domain name.

Example:

```text
https://YOUR_CLOUDFRONT_DOMAIN/your-file.jpg
```

Open the URL in a browser.

**Expected Result:**

- Content is successfully delivered through CloudFront.
- CloudFront retrieves the object from the private S3 bucket.
- Users can access content without making the S3 bucket public.

**Screenshot:**

![CloudFront Content Access](images/05-cloudfront-access.png)

## 6. Verify S3 Bucket Security

Try accessing the same object directly through its S3 URL.

Example:

```text
https://YOUR_BUCKET_NAME.s3.amazonaws.com/your-file.jpg
```

**Expected Result:**

- Direct S3 object access is denied.
- The browser returns `403 Access Denied` when the request is unauthenticated.
- Content remains accessible through the authorized CloudFront distribution.

**Screenshot:**

![S3 Direct Access Denied](images/06-s3-access-denied.png)

## 7. Final Project Output

| Test Case               | Expected Result        |
| ----------------------- | ---------------------- |
| S3 Bucket Public Access | Blocked                |
| CloudFront Distribution | Deployed               |
| OAC Configuration       | Enabled                |
| CloudFront Access       | Successful             |
| Direct S3 Access        | Access Denied          |
| S3 Bucket Policy        | CloudFront-only access |

## Security Best Practices

- Keep all S3 Block Public Access settings enabled.
- Use Origin Access Control instead of public bucket access.
- Allow only the required CloudFront distribution in the bucket policy.
- Enable HTTPS for CloudFront viewers.
- Use AWS IAM roles and least-privilege permissions.
- Enable S3 versioning when object recovery is required.
- Enable CloudFront logging for access monitoring.
- Configure appropriate cache policies and invalidations.

## Troubleshooting

| Issue                        | Possible Solution                              |
| ---------------------------- | ---------------------------------------------- |
| CloudFront returns 403       | Verify OAC attachment and S3 bucket policy.    |
| S3 direct URL works publicly | Check Block Public Access and bucket policies. |
| CloudFront returns 404       | Verify the object key and file path.           |
| Changes are not visible      | Create a CloudFront invalidation.              |
| Distribution is not deployed | Wait for CloudFront deployment to complete.    |

## AWS Services Used

- Amazon S3
- Amazon CloudFront
- Origin Access Control (OAC)
- AWS IAM
- S3 Bucket Policy

## Learning Outcomes

- Understanding Amazon S3 bucket security.
- Configuring CloudFront distributions.
- Implementing Origin Access Control (OAC).
- Securing private S3 origins.
- Managing resource-based bucket policies.
- Understanding CDN-based content delivery.
- Testing public and private resource access.

## Official AWS Documentation

- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)
- [Amazon CloudFront Documentation](https://docs.aws.amazon.com/cloudfront/)
- [CloudFront Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [S3 Bucket Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html)

---

<p align="center">
  <b>Built as a hands-on AWS Cloud & Infrastructure Security Project</b><br>
  Learning | Implementing | Securing | Automating
</p>
