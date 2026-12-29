# AWS Config

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Config-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Category-Configuration%20Management-blue?style=for-the-badge" />
</p>

> AWS Config is a configuration management and compliance monitoring service that continuously records and evaluates the configurations of supported AWS resources.

## 1. What is AWS Config?

**AWS Config** helps organizations monitor, assess, and audit the configuration of AWS resources.

It maintains configuration history and evaluates resources against defined configuration rules.

It helps DevOps and Cloud Engineers:

- Track configuration changes.
- Identify non-compliant resources.
- Maintain infrastructure governance.
- Monitor security configurations.
- Support compliance requirements.

## 2. AWS Config Architecture

```mermaid
flowchart TD
    A[AWS Resources] --> B[AWS Config]
    A1[EC2] --> B
    A2[S3] --> B
    A3[IAM] --> B
    A4[VPC] --> B

    B --> C[Configuration Recorder]
    C --> D[Configuration Items]
    D --> E[Configuration History]
    D --> F[Configuration Snapshots]

    B --> G[AWS Config Rules]
    G --> H{Compliance Evaluation}

    H -->|Compliant| I[Compliant Resource]
    H -->|Non-Compliant| J[Non-Compliant Resource]

    J --> K[SNS Notification]
    J --> L[Systems Manager Automation]
```

## 3. Key Components and Features

| Component               | Description                                                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| Configuration Recorder  | Records configuration changes for supported resources.                                        |
| Configuration Items     | Captures the configuration state of a resource at a particular point in time.                 |
| Configuration History   | Maintains historical configuration information.                                               |
| Configuration Snapshots | Provides a point-in-time view of recorded resource configurations.                            |
| Config Rules            | Evaluates resource configurations against desired conditions.                                 |
| Conformance Packs       | Groups Config rules and remediation actions for compliance requirements.                      |
| Remediation Actions     | Helps correct non-compliant resource configurations.                                          |
| Aggregator              | Provides a centralized view of configuration and compliance data across accounts and Regions. |
| Resource Relationships  | Shows relationships between supported AWS resources.                                          |

## 4. AWS Config Rules

AWS Config evaluates resource configurations using rules.

There are two main types of rules:

| Rule Type         | Description                                           |
| ----------------- | ----------------------------------------------------- |
| AWS Managed Rules | Predefined rules provided by AWS.                     |
| Custom Rules      | User-defined rules created using AWS Lambda or Guard. |

**Examples of AWS Config Rules:**

| Rule                                    | Purpose                                                       |
| --------------------------------------- | ------------------------------------------------------------- |
| s3-bucket-public-read-prohibited        | Checks whether S3 buckets allow public read access.           |
| encrypted-volumes                       | Checks whether EBS volumes are encrypted.                     |
| restricted-ssh                          | Checks whether security groups allow unrestricted SSH access. |
| iam-password-policy                     | Checks IAM account password policy requirements.              |
| required-tags                           | Checks whether required tags are applied to resources.        |
| ec2-instance-managed-by-systems-manager | Checks Systems Manager management status of EC2 instances.    |

## 5. AWS Config Compliance Workflow

```mermaid
flowchart TD
    A[AWS Resource Created] --> B[AWS Config Records Configuration]
    B --> C[Configuration Item Generated]
    C --> D[Config Rule Evaluation]
    D --> E{Resource Compliant?}

    E -->|Yes| F[Compliant]
    E -->|No| G[Non-Compliant]

    G --> H[Notification]
    H --> I[Remediation Action]
    I --> J[Resource Configuration Corrected]
    J --> D
```

## 6. AWS Config vs CloudTrail vs CloudWatch

| Feature         | AWS Config               | CloudTrail            | CloudWatch         |
| --------------- | ------------------------ | --------------------- | ------------------ |
| Main Purpose    | Configuration management | API auditing          | Monitoring         |
| Tracks          | Resource configurations  | API activities        | Metrics and logs   |
| Historical Data | Configuration history    | Event history         | Metrics and logs   |
| Compliance      | Yes                      | Audit support         | Monitoring support |
| Example         | Check EBS encryption     | Track who created EBS | Monitor EC2 CPU    |

## 7. Hands-on: Enable AWS Config

1. Open AWS Management Console.
2. Search for **AWS Config**.
3. Navigate to Settings.
4. Choose the resources to record.
5. Select all supported resources or specific resource types.
6. Enable the configuration recorder.
7. Configure an S3 bucket for configuration history and snapshots.
8. Configure an SNS topic if notifications are required.
9. Create or select AWS Config Rules.
10. Review resource compliance.

## 8. Configuration Compliance Example

**Scenario:** Ensure all EBS volumes are encrypted.

```mermaid
flowchart TD
    A[EBS Volume] --> B[AWS Config Rule]
    B --> C{Encrypted?}
    C -->|Yes| D[Compliant]
    C -->|No| E[Non-Compliant]
    E --> F[Alert / Remediation]
```

Expected result:

| EBS Volume | Encryption | Compliance    |
| ---------- | ---------- | ------------- |
| Volume-01  | Enabled    | Compliant     |
| Volume-02  | Disabled   | Non-Compliant |
| Volume-03  | Enabled    | Compliant     |

## 9. Security and Best Practices

- Enable AWS Config in required Regions.
- Record all relevant resource types.
- Use managed rules wherever possible.
- Create custom rules for organization-specific requirements.
- Use conformance packs for centralized compliance.
- Configure notifications for non-compliant resources.
- Use remediation actions carefully.
- Protect configuration history stored in S3.
- Use an aggregator for multi-account visibility.
- Review compliance results regularly.

## 10. Common Troubleshooting

| Issue                          | Possible Solution                                           |
| ------------------------------ | ----------------------------------------------------------- |
| Resources not recorded         | Verify configuration recorder settings.                     |
| Rules not evaluating           | Check rule configuration and supported resource types.      |
| Resources marked non-compliant | Review rule parameters and resource configuration.          |
| Configuration history missing  | Check recorder status and S3 delivery permissions.          |
| Aggregator not showing data    | Verify source account authorization and Region settings.    |
| Remediation failed             | Check IAM permissions and remediation action configuration. |

## 11. AWS Config Use Cases

- Monitor security group configurations.
- Check EBS volume encryption.
- Detect publicly accessible S3 buckets.
- Track resource configuration changes.
- Enforce resource tagging standards.
- Monitor IAM configuration compliance.
- Support infrastructure governance.
- Maintain compliance across multiple AWS accounts.

## 12. Official Documentation

- [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [AWS Config Rules](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config.html)
- [Configuration Recorder](https://docs.aws.amazon.com/config/latest/developerguide/manage-recorder.html)
- [Conformance Packs](https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html)
- [AWS Config Aggregator](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html)

---

<p align="center">
  <b>☁️ Record • Evaluate • Govern • Comply</b>
</p>
