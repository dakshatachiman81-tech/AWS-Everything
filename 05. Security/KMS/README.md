# AWS KMS (Key Management Service)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-KMS-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

## Overview

AWS Key Management Service (KMS) is a managed AWS service used to create, manage, and control cryptographic keys.

It helps encrypt and decrypt sensitive information stored in AWS services and applications.

## 1. KMS Architecture

```mermaid
flowchart TD
    A[User or AWS Service] --> B[AWS KMS]
    B --> C[Customer Managed Key]
    C --> D[Encryption / Decryption]
    D --> E[Encrypted Data]
    E --> F[AWS Storage Services]

    style B fill:#FF9900,color:#fff
```

## 2. Key KMS Components

| Component            | Description                                    |
| -------------------- | ---------------------------------------------- |
| KMS Key              | Logical representation of a cryptographic key. |
| Customer Managed Key | Key created and managed by the customer.       |
| AWS Managed Key      | Key managed by AWS for a specific service.     |
| AWS Owned Key        | Key owned and managed by AWS.                  |
| Key Policy           | Controls access to a KMS key.                  |
| Key Rotation         | Changes key material periodically.             |
| Grants               | Provides delegated access to a KMS key.        |

## 3. Types of KMS Keys

| Key Type       | Description                                      |
| -------------- | ------------------------------------------------ |
| Symmetric Key  | Uses the same key for encryption and decryption. |
| Asymmetric Key | Uses public and private key pairs.               |
| HMAC Key       | Used for message authentication codes.           |

## 4. KMS Encryption Workflow

```mermaid
flowchart TD
    A[Plaintext Data] --> B[Data Encryption Key]
    B --> C[Encrypted Data]
    B --> D[Encrypted Data Key]
    C --> E[Storage]
    D --> E
    E --> F[Decryption Request]
    F --> G[AWS KMS]
    G --> H[Decrypted Data Key]
    H --> I[Plaintext Data]

    style G fill:#FF9900,color:#fff
```

**Note:** KMS commonly uses envelope encryption. A data encryption key encrypts the actual data, while KMS protects the data encryption key.

## 5. AWS Services Integrated with KMS

| AWS Service | Encryption Use                   |
| ----------- | -------------------------------- |
| Amazon S3   | Object encryption.               |
| Amazon EBS  | Volume encryption.               |
| Amazon RDS  | Database encryption.             |
| AWS Lambda  | Environment variable encryption. |
| Amazon EFS  | File system encryption.          |

## 6. Hands-on Implementation

1. Open AWS Management Console.
2. Navigate to AWS KMS.
3. Select Customer managed keys.
4. Click Create key.
5. Select Symmetric or Asymmetric.
6. Choose key usage.
7. Configure key administrators.
8. Configure key users.
9. Add alias and description.
10. Review and create the key.
11. Enable automatic rotation where supported.

## 7. KMS Best Practices

- Restrict access to KMS keys.
- Use appropriate key policies.
- Enable automatic rotation for eligible keys.
- Monitor key usage through CloudTrail.
- Avoid deleting keys protecting important data.
- Encrypt sensitive data at rest.

## 8. Common Troubleshooting

| Issue              | Resolution                           |
| ------------------ | ------------------------------------ |
| KMS Access Denied  | Review IAM and key policies.         |
| Encryption Failure | Verify key permissions and status.   |
| Decryption Failure | Check key access and encrypted data. |
| Key Unavailable    | Verify key state and region.         |

## 9. Official Documentation

[AWS KMS Documentation](https://docs.aws.amazon.com/kms/)

<p align="center">
  <b>Encrypt Data • Manage Keys • Protect Information</b>
</p>
