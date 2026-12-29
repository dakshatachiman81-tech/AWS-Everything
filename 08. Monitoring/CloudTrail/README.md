# AWS CloudTrail

<p align="center">
  <img src="https://img.shields.io/badge/AWS-CloudTrail-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Category-Auditing%20%26%20Governance-blue?style=for-the-badge" />
</p>

> AWS CloudTrail is an auditing and governance service that records API activity and account actions across your AWS environment.

## 1. What is AWS CloudTrail?

**AWS CloudTrail** provides visibility into activities performed within an AWS account.

It records actions performed by:

- IAM users
- IAM roles
- AWS services
- Applications using AWS APIs

CloudTrail helps identify who performed an action, what action was performed, when it occurred, and which AWS resource was affected.

## 2. CloudTrail Architecture

```mermaid
flowchart TD
    A[AWS Account Activity] --> B[CloudTrail]
    A1[IAM Users] --> B
    A2[IAM Roles] --> B
    A3[AWS Services] --> B
    A4[Applications] --> B

    B --> C[Management Events]
    B --> D[Data Events]
    B --> E[Insights Events]

    C --> F[S3 Bucket]
    D --> F
    E --> F

    B --> G[CloudWatch Logs]
    B --> H[EventBridge]

    F --> I[Audit and Investigation]
    H --> J[Automated Response]
```

## 3. Key Components and Features

| Component           | Description                                                                            |
| ------------------- | -------------------------------------------------------------------------------------- |
| Trails              | Records AWS account activity and delivers events to configured destinations.           |
| Event History       | Provides a searchable history of management events for the last 90 days per Region.    |
| Management Events   | Records management operations such as creating, deleting, or modifying resources.      |
| Data Events         | Records data-level operations such as S3 object access and Lambda function invocation. |
| Insights Events     | Identifies unusual API activity patterns.                                              |
| CloudTrail Lake     | Provides managed event data stores and SQL-based querying.                             |
| Organization Trail  | Records activity across AWS accounts in an organization.                               |
| Log File Validation | Helps verify the integrity of delivered CloudTrail log files.                          |

## 4. Types of CloudTrail Events

| Event Type        | Description                       | Example                          |
| ----------------- | --------------------------------- | -------------------------------- |
| Management Events | Records control-plane operations. | Create EC2, Delete S3 Bucket     |
| Data Events       | Records data-plane operations.    | S3 GetObject, PutObject          |
| Insights Events   | Detects unusual API activity.     | Unexpected increase in API calls |

## 5. CloudTrail Workflow

```mermaid
sequenceDiagram
    participant U as IAM User
    participant A as AWS Service
    participant C as CloudTrail
    participant S as S3 Bucket

    U->>A: Perform API Action
    A->>C: Record API Activity
    C->>C: Generate Event
    C->>S: Deliver Log File
    S->>S: Store Audit Records
```

## 6. Important CloudTrail Event Fields

| Field             | Description                                  |
| ----------------- | -------------------------------------------- |
| eventTime         | Time when the event occurred.                |
| eventSource       | AWS service associated with the event.       |
| eventName         | API operation performed.                     |
| awsRegion         | AWS Region where the event occurred.         |
| sourceIPAddress   | Source IP address of the request.            |
| userIdentity      | Identity that performed the action.          |
| requestParameters | Parameters supplied with the request.        |
| responseElements  | Response information from the API operation. |
| errorCode         | Error code when an API operation fails.      |

## 7. Hands-on: Create a CloudTrail Trail

1. Open AWS Management Console.
2. Search for **CloudTrail**.
3. Navigate to Trails.
4. Click Create Trail.
5. Enter a trail name.
6. Select whether the trail applies to all Regions.
7. Configure an S3 bucket for log delivery.
8. Configure management and data event collection.
9. Enable log file validation.
10. Create the trail.

## 8. CloudTrail vs CloudWatch

| Feature         | CloudTrail               | CloudWatch                    |
| --------------- | ------------------------ | ----------------------------- |
| Primary Purpose | Auditing API activity    | Monitoring performance        |
| Tracks          | User and service actions | Metrics and logs              |
| Main Focus      | Who did what?            | How is the system performing? |
| Data            | API events               | Metrics, logs, alarms         |
| Use Case        | Security investigation   | Performance monitoring        |

## 9. Security and Best Practices

- Enable multi-Region trails.
- Use organization trails for centralized auditing.
- Store logs in a dedicated S3 bucket.
- Enable log file validation.
- Enable encryption for log storage.
- Apply restrictive S3 bucket policies.
- Enable appropriate data event logging.
- Monitor suspicious API activity.
- Use CloudTrail Insights where appropriate.
- Retain audit logs according to compliance requirements.

## 10. Common Troubleshooting

| Issue                           | Possible Solution                                    |
| ------------------------------- | ---------------------------------------------------- |
| Events not appearing            | Check Region and event selectors.                    |
| Logs not delivered to S3        | Verify S3 bucket policy and permissions.             |
| Data events missing             | Configure the required data event selectors.         |
| Trail not recording all Regions | Enable multi-Region trail configuration.             |
| CloudTrail Lake query fails     | Check SQL syntax and event data store configuration. |
| Log validation fails            | Investigate file integrity and digest validation.    |

## 11. CloudTrail Use Cases

- Track who created or deleted EC2 instances.
- Identify unauthorized AWS API activity.
- Investigate IAM permission changes.
- Audit S3 bucket access.
- Monitor security-related activities.
- Support compliance and governance.
- Investigate production incidents.

## 12. Official Documentation

- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [CloudTrail Event History](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- [CloudTrail Trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-trails.html)
- [CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html)
- [CloudTrail Security](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/security.html)

---

<p align="center">
  <b>☁️ Track • Audit • Investigate • Secure</b>
</p>
