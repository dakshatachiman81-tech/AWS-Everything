# Amazon S3 (Simple Storage Service)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-S3-orange?style=for-the-badge&logo=amazons3&logoColor=white" />
  <img src="https://img.shields.io/badge/Object-Storage-232F3E?style=for-the-badge" />
</p>

## 1. Overview

**Amazon S3** is an object storage service used to store and retrieve data from anywhere over the internet.

It provides scalability, high durability, security, and flexible storage options.

## 2. S3 Architecture

```mermaid
flowchart TD
    A["User / Application"] --> B["Amazon S3"]
    B --> C["S3 Bucket"]
    C --> D["Objects"]
    D --> E["Files and Metadata"]

    B --> F["Versioning"]
    B --> G["Lifecycle Policies"]
    B --> H["Access Management"]

    style B fill:#FF9900,color:#fff
    style C fill:#232F3E,color:#fff
```

## 3. Key Components

| Component        | Description                                     |
| ---------------- | ----------------------------------------------- |
| Bucket           | Container used to store objects.                |
| Object           | File stored inside a bucket.                    |
| Key              | Unique identifier of an object within a bucket. |
| Versioning       | Maintains multiple versions of objects.         |
| Lifecycle Policy | Automates object transitions and expiration.    |
| Bucket Policy    | Controls bucket-level access.                   |

## 4. S3 Storage Classes

| Storage Class                 | Use Case                                       |
| ----------------------------- | ---------------------------------------------- |
| S3 Standard                   | Frequently accessed data.                      |
| S3 Intelligent-Tiering        | Data with changing or unknown access patterns. |
| S3 Standard-IA                | Infrequently accessed data.                    |
| S3 One Zone-IA                | Infrequent access with single-AZ storage.      |
| S3 Glacier Instant Retrieval  | Archive data requiring immediate access.       |
| S3 Glacier Flexible Retrieval | Long-term archival.                            |
| S3 Glacier Deep Archive       | Long-term, rarely accessed archival.           |

## 5. How S3 Works

```mermaid
flowchart LR
    A["User Uploads File"] --> B["S3 Bucket"]
    B --> C["Object Stored"]
    C --> D["Access Through Authorized Request"]
    D --> E["Download / Retrieve File"]

    style B fill:#FF9900,color:#fff
```

## 6. Important Features

- High durability.
- Versioning and object recovery.
- Lifecycle management.
- Cross-Region Replication (CRR).
- Same-Region Replication (SRR).
- Static website hosting.
- Server-side encryption.
- Event notifications.

## 7. Hands-on: Create an S3 Bucket

1. Open AWS Management Console.
2. Search for **S3**.
3. Select **Create bucket**.
4. Enter a globally unique bucket name.
5. Select the AWS Region.
6. Configure versioning and encryption if required.
7. Review public access settings.
8. Create the bucket and upload an object.

## 8. Security and Best Practices

- Keep Block Public Access enabled unless public access is explicitly required.
- Use IAM policies and bucket policies.
- Enable versioning for important data.
- Enable encryption at rest.
- Use lifecycle policies to optimize storage costs.
- Enable access logging or CloudTrail data events where required.
- Apply least-privilege access.

## 9. Common Use Cases

- Backup and disaster recovery.
- Application file storage.
- Static website hosting.
- Log storage.
- Data lakes and analytics.
- Media and document storage.

## 10. Official Documentation

- [Amazon S3](https://aws.amazon.com/s3/)
- [S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 Pricing](https://aws.amazon.com/s3/pricing/)

---

<p align="center"><b>Amazon S3 – Scalable Object Storage</b></p>
