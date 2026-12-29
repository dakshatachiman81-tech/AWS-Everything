# Amazon DynamoDB

<p align="center">
  <img src="https://img.shields.io/badge/AWS-DynamoDB-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

> Amazon DynamoDB is a fully managed, serverless NoSQL database service designed to deliver high performance at any scale.

## 1. What is Amazon DynamoDB?

**Amazon DynamoDB** is a fully managed NoSQL database service that supports key-value and document data models.

It provides single-digit millisecond performance, automatic scaling, built-in security, and high availability across multiple Availability Zones.

Unlike relational databases, DynamoDB does not require traditional table relationships or a fixed relational schema.

## 2. DynamoDB Architecture

```mermaid
flowchart TB
    A[Application] --> B[Amazon DynamoDB]
    B --> C[Partition 1]
    B --> D[Partition 2]
    B --> E[Partition 3]
    C --> F[(Data)]
    D --> G[(Data)]
    E --> H[(Data)]
    B --> I[Global Secondary Index]
    B --> J[CloudWatch Monitoring]
```

## 3. Key Features

| Feature                | Description                                     |
| ---------------------- | ----------------------------------------------- |
| Serverless             | No database server management                   |
| Automatic Scaling      | Adjusts capacity based on workload              |
| High Availability      | Data replicated across multiple AZs             |
| Global Tables          | Multi-Region, multi-active replication          |
| Point-in-Time Recovery | Restores table data to a selected point in time |
| Encryption             | Supports encryption at rest using AWS KMS       |
| DynamoDB Streams       | Captures changes to table data                  |
| Backup and Restore     | Supports on-demand backups                      |
| TTL                    | Automatically deletes expired items             |

## 4. DynamoDB Core Components

| Component     | Description                         |
| ------------- | ----------------------------------- |
| Table         | Collection of data                  |
| Item          | Individual record in a table        |
| Attribute     | Individual data element             |
| Partition Key | Primary key used to distribute data |
| Sort Key      | Optional key used to organize items |
| GSI           | Global Secondary Index              |
| LSI           | Local Secondary Index               |
| Streams       | Captures table data modifications   |

## 5. DynamoDB Data Structure

```mermaid
flowchart TB
    A[DynamoDB Table] --> B[Item 1]
    A --> C[Item 2]
    A --> D[Item 3]
    B --> E[Partition Key]
    B --> F[Sort Key]
    B --> G[Attributes]
```

**Example:**

| UserID (Partition Key) | OrderID (Sort Key) | Status    |
| ---------------------- | ------------------ | --------- |
| U101                   | O1001              | Completed |
| U101                   | O1002              | Pending   |
| U102                   | O1003              | Shipped   |

## 6. DynamoDB Capacity Modes

### Provisioned Capacity

- Specify read and write capacity units.
- Supports auto scaling.
- Suitable for predictable workloads.

### On-Demand Capacity

- Automatically handles read and write requests.
- No need to provision capacity manually.
- Suitable for unpredictable workloads.

| Feature      | Provisioned         | On-Demand             |
| ------------ | ------------------- | --------------------- |
| Capacity     | Manually configured | Automatically managed |
| Cost Model   | Capacity-based      | Request-based         |
| Workload     | Predictable         | Variable              |
| Auto Scaling | Supported           | Not required          |

## 7. Primary Keys and Indexes

### Primary Keys

| Key Type              | Description                     |
| --------------------- | ------------------------------- |
| Partition Key         | Uniquely identifies an item     |
| Composite Primary Key | Uses partition key and sort key |

### Secondary Indexes

| Index | Description                                                         |
| ----- | ------------------------------------------------------------------- |
| GSI   | Supports queries using alternative partition and sort keys          |
| LSI   | Supports alternative sort-key queries within the same partition key |

## 8. DynamoDB Streams

DynamoDB Streams captures changes made to items in a table.

```mermaid
flowchart LR
    A[Application] --> B[DynamoDB Table]
    B --> C[DynamoDB Streams]
    C --> D[AWS Lambda]
    D --> E[Downstream Application]
```

**Use Cases:**

- Event-driven applications.
- Real-time data processing.
- Notifications.
- Data synchronization.

## 9. DynamoDB Security

- Use IAM policies to control access.
- Enable encryption at rest.
- Use HTTPS for data in transit.
- Apply least-privilege permissions.
- Enable point-in-time recovery.
- Use VPC endpoints for private connectivity where required.
- Enable CloudTrail for API activity auditing.

## 10. DynamoDB Best Practices

- Design efficient partition keys.
- Avoid hot partitions.
- Use appropriate indexes.
- Choose the correct capacity mode.
- Enable point-in-time recovery.
- Monitor read and write throttling.
- Use TTL for expiring data.
- Optimize queries to minimize unnecessary reads.

## 11. Common Troubleshooting

| Issue                     | Possible Cause                         | Solution                                 |
| ------------------------- | -------------------------------------- | ---------------------------------------- |
| Throttling                | Insufficient capacity or hot partition | Review capacity and partition-key design |
| Access Denied             | IAM permission issue                   | Verify IAM policies                      |
| High Latency              | Inefficient query patterns             | Optimize keys and indexes                |
| Missing Items             | Incorrect key values                   | Verify partition and sort keys           |
| Stream Processing Failure | Lambda processing errors               | Check Lambda logs                        |
| High Cost                 | Excessive read/write requests          | Optimize data access patterns            |

## 12. RDS vs DynamoDB

| Feature       | RDS                         | DynamoDB                        |
| ------------- | --------------------------- | ------------------------------- |
| Type          | Relational                  | NoSQL                           |
| Query         | SQL                         | DynamoDB API                    |
| Schema        | Structured                  | Flexible                        |
| Scaling       | Instance-based and replicas | Managed partition-based scaling |
| Relationships | Supports joins              | No traditional joins            |
| Best For      | Relational applications     | High-scale applications         |

## 13. Official AWS Documentation

- [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB Tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithTables.html)
- [DynamoDB Indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html)
- [DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)
- [DynamoDB Backup and Restore](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BackupRestore.html)

---

<p align="center">
  <b>☁️ Amazon DynamoDB – Serverless NoSQL Database on AWS</b>
</p>
