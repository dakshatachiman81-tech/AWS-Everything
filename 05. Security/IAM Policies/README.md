# AWS IAM Policies

<p align="center">
  <img src="https://img.shields.io/badge/AWS-IAM%20Policies-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

## Overview

IAM Policies are JSON-based permission documents that define which AWS actions are allowed or denied on specific resources.

They determine what an IAM user, group, or role can access.

## 1. IAM Policy Structure

| Element   | Description                                    |
| --------- | ---------------------------------------------- |
| Version   | Policy language version.                       |
| Statement | Contains permission rules.                     |
| Sid       | Optional statement identifier.                 |
| Effect    | Allow or Deny an action.                       |
| Principal | Identity specified in resource-based policies. |
| Action    | AWS operations permitted or denied.            |
| Resource  | AWS resource affected by the policy.           |
| Condition | Conditions for applying permissions.           |

## 2. IAM Policy Example

The following policy allows read-only access to a specific S3 bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadAccess",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"]
    }
  ]
}
```

## 3. Types of IAM Policies

| Policy Type             | Description                                      |
| ----------------------- | ------------------------------------------------ |
| AWS Managed Policy      | Predefined policies maintained by AWS.           |
| Customer Managed Policy | Custom policies created by customers.            |
| Inline Policy           | Policy embedded directly into an IAM identity.   |
| Identity-Based Policy   | Defines permissions associated with an identity. |
| Resource-Based Policy   | Defines permissions directly on a resource.      |

## 4. IAM Policy Evaluation

```mermaid
flowchart TD
    A[Access Request] --> B[Policy Evaluation]
    B --> C{Explicit Deny?}
    C -->|Yes| D[Access Denied]
    C -->|No| E{Applicable Allow?}
    E -->|Yes| F[Access Allowed]
    E -->|No| G[Implicit Deny]

    style D fill:#D9534F,color:#fff
    style F fill:#228B22,color:#fff
```

**Important:** Explicit Deny always overrides Allow. Access is implicitly denied by default.

## 5. Hands-on Implementation

1. Open AWS IAM Console.
2. Select Policies.
3. Click Create policy.
4. Select the required AWS service.
5. Choose the required actions.
6. Specify resources and conditions.
7. Review the generated JSON.
8. Create the policy.
9. Attach it to the required user, group, or role.

## 6. IAM Policy Best Practices

- Follow least-privilege permissions.
- Avoid unnecessary wildcard permissions.
- Use conditions to restrict access.
- Prefer reusable customer-managed policies.
- Review permissions regularly.
- Use IAM Access Analyzer to validate policies.

## 7. Common Troubleshooting

| Issue                   | Resolution                   |
| ----------------------- | ---------------------------- |
| Access Denied           | Check policy permissions.    |
| Policy Not Working      | Validate JSON syntax.        |
| Explicit Deny           | Identify the denying policy. |
| Resource Access Failure | Verify resource ARN.         |

## 8. Official Documentation

[AWS IAM Policies Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)

<p align="center">
  <b>Define Permissions • Control Access • Enforce Security</b>
</p>
