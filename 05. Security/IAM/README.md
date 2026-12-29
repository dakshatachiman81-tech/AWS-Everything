# AWS IAM (Identity and Access Management)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-IAM-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

## Overview

AWS Identity and Access Management (IAM) is a global AWS service used to securely manage users, groups, roles, and permissions.

It controls who can access AWS resources and what actions they can perform.

## 1. IAM Architecture

```mermaid
flowchart TD
    A[AWS IAM] --> B[Users]
    A --> C[Groups]
    A --> D[Roles]
    A --> E[Policies]
    B --> F[AWS Resources]
    C --> F
    D --> F
    E --> F
    style A fill:#FF9900,color:#fff
```

## 2. Key IAM Components

| Component         | Description                                        |
| ----------------- | -------------------------------------------------- |
| IAM User          | Identity created for an individual or application. |
| IAM Group         | Collection of IAM users sharing permissions.       |
| IAM Role          | Identity assumed by trusted users or AWS services. |
| IAM Policy        | JSON document defining permissions.                |
| MFA               | Additional authentication security layer.          |
| Identity Provider | External identity source for federated access.     |

## 3. Authentication vs Authorization

| Authentication        | Authorization               |
| --------------------- | --------------------------- |
| Verifies identity.    | Determines permissions.     |
| Confirms who you are. | Determines what you can do. |
| Password and MFA.     | Permission to access S3.    |

## 4. IAM Hands-on Implementation

1. Open AWS Management Console.
2. Navigate to IAM.
3. Select Users.
4. Click Create user.
5. Enter the username.
6. Configure the required access method.
7. Attach permissions or add the user to a group.
8. Review and create the user.
9. Enable MFA for additional security.

## 5. IAM Best Practices

- Follow the principle of least privilege.
- Enable MFA for privileged accounts.
- Avoid using the root account for daily activities.
- Prefer IAM roles and temporary credentials.
- Regularly review unused users and permissions.
- Use IAM Access Analyzer.

## 6. Common Troubleshooting

| Issue               | Resolution                    |
| ------------------- | ----------------------------- |
| Access Denied       | Review IAM permissions.       |
| Login Failure       | Verify credentials and MFA.   |
| Missing Permissions | Check attached policies.      |
| Unauthorized Access | Review IAM policy evaluation. |

## 7. Official Documentation

[AWS IAM Documentation](https://docs.aws.amazon.com/iam/)

<p align="center">
  <b>Secure Access • Manage Identities • Control Permissions</b>
</p>
