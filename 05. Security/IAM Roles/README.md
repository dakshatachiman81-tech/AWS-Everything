# AWS IAM Roles

<p align="center">
  <img src="https://img.shields.io/badge/AWS-IAM%20Roles-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

## Overview

An IAM Role is an AWS identity that provides temporary security credentials to trusted users, AWS services, or external identities.

Roles are commonly used by EC2, Lambda, and other AWS services to access resources securely without storing permanent access keys.

## 1. IAM Role Architecture

```mermaid
flowchart TD
    A[AWS Service or User] --> B[Assume IAM Role]
    B --> C[Trust Policy]
    C --> D[Temporary Credentials]
    D --> E[Permission Policies]
    E --> F[AWS Resources]

    style B fill:#FF9900,color:#fff
    style D fill:#228B22,color:#fff
```

## 2. Key IAM Role Components

| Component             | Description                              |
| --------------------- | ---------------------------------------- |
| Trust Policy          | Defines who can assume the role.         |
| Permission Policy     | Defines actions the role can perform.    |
| Temporary Credentials | Short-term security credentials.         |
| Role ARN              | Unique identifier of the role.           |
| Session               | Period during which the role is assumed. |

## 3. Common IAM Role Types

| Role Type             | Purpose                                                 |
| --------------------- | ------------------------------------------------------- |
| EC2 Role              | Allows EC2 instances to access AWS services.            |
| Lambda Execution Role | Allows Lambda functions to access AWS resources.        |
| Cross-Account Role    | Provides access between AWS accounts.                   |
| Service Role          | Allows AWS services to perform operations.              |
| Federated Role        | Provides access to externally authenticated identities. |

## 4. EC2 IAM Role Architecture

```mermaid
flowchart LR
    A[EC2 Instance] --> B[Attached IAM Role]
    B --> C[Temporary Credentials]
    C --> D[S3 Bucket]
    D --> E[Authorized Access]

    style B fill:#FF9900,color:#fff
```

## 5. Hands-on Implementation

1. Open AWS IAM Console.
2. Select Roles.
3. Click Create role.
4. Select AWS service as trusted entity.
5. Choose EC2 as the use case.
6. Attach the required permission policy.
7. Enter the role name.
8. Review and create the role.
9. Navigate to EC2 Console.
10. Select the EC2 instance.
11. Choose Actions → Security → Modify IAM role.
12. Attach the newly created role.

## 6. IAM Users vs IAM Roles

| IAM Users                                 | IAM Roles                                          |
| ----------------------------------------- | -------------------------------------------------- |
| Represent an identity.                    | Represent an assumable identity.                   |
| Can have long-term credentials.           | Provide temporary credentials.                     |
| Commonly used for individual identities.  | Commonly used for AWS services.                    |
| Credentials require lifecycle management. | Temporary credentials are managed through AWS STS. |

## 7. IAM Role Best Practices

- Use IAM roles for AWS service access.
- Configure appropriate trust relationships.
- Avoid hardcoding access keys.
- Apply least-privilege permissions.
- Review cross-account trust relationships.
- Use appropriate session durations.

## 8. Common Troubleshooting

| Issue                  | Resolution                                      |
| ---------------------- | ----------------------------------------------- |
| Role Cannot Be Assumed | Check trust policy.                             |
| EC2 Cannot Access S3   | Verify role permissions.                        |
| Access Denied          | Review attached policies.                       |
| Invalid Credentials    | Check role session and credential availability. |

## 9. Official Documentation

[AWS IAM Roles Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)

<p align="center">
  <b>Assume Roles • Use Temporary Credentials • Secure AWS Access</b>
</p>
