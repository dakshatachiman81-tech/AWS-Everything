# Amazon Aurora

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Amazon%20Aurora-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

> Amazon Aurora is a fully managed relational database engine compatible with MySQL and PostgreSQL, designed for high performance, availability, and scalability.

## 1. What is Amazon Aurora?

**Amazon Aurora** is an AWS-built relational database engine available through Amazon RDS.

It combines the performance and availability of commercial databases with the simplicity and cost-effectiveness of open-source databases.

Aurora is compatible with MySQL and PostgreSQL, allowing applications to use familiar database tools and drivers.

## 2. Aurora Architecture

Amazon Aurora separates compute and storage, allowing database storage to scale independently of the database instances.

```mermaid
flowchart TB
    A[Application] --> B[Aurora Cluster Endpoint]
    B --> C[Writer Instance]
    B --> D[Reader Instance]
    C --> E[Aurora Shared Storage]
    D --> E
    E --> F[Storage Replicas Across AZs]
    C --> G[CloudWatch Monitoring]
```

## 3. Key Features

| Feature                  | Description                                                      |
| ------------------------ | ---------------------------------------------------------------- |
| MySQL Compatibility      | Supports MySQL-compatible workloads                              |
| PostgreSQL Compatibility | Supports PostgreSQL-compatible workloads                         |
| High Availability        | Replicates storage across multiple AZs                           |
| Automatic Backups        | Continuous backup to Amazon S3                                   |
| Read Replicas            | Supports read scaling                                            |
| Auto Scaling             | Aurora Auto Scaling can adjust reader capacity                   |
| Serverless               | Aurora Serverless supports automatic compute capacity adjustment |
| Encryption               | Supports encryption using AWS KMS                                |
| Fast Failover            | Supports automated failover to an available reader               |
| Monitoring               | Integrates with Amazon CloudWatch                                |

## 4. Aurora Cluster Components

| Component         | Description                                             |
| ----------------- | ------------------------------------------------------- |
| DB Cluster        | Collection of Aurora database instances                 |
| Writer Instance   | Handles read and write operations                       |
| Reader Instance   | Handles read operations                                 |
| Cluster Endpoint  | Connects to the current writer                          |
| Reader Endpoint   | Distributes read connections across readers             |
| Instance Endpoint | Connects to a specific DB instance                      |
| Shared Storage    | Distributed cluster storage                             |
| Backtrack         | Rewinds a database to an earlier point, where supported |

## 5. Aurora Replication Architecture

Aurora maintains multiple copies of data across Availability Zones.

```mermaid
flowchart TB
    A[Aurora Cluster] --> B[Availability Zone 1]
    A --> C[Availability Zone 2]
    A --> D[Availability Zone 3]
    B --> E[Storage Copy]
    C --> F[Storage Copy]
    D --> G[Storage Copy]
```

Aurora storage is designed for fault tolerance, with six copies of data across three Availability Zones.

## 6. Aurora Endpoints

| Endpoint          | Purpose                                             |
| ----------------- | --------------------------------------------------- |
| Cluster Endpoint  | Connects to the primary writer instance             |
| Reader Endpoint   | Distributes read connections among reader instances |
| Instance Endpoint | Connects to a specific DB instance                  |
| Custom Endpoint   | Groups selected DB instances for specific workloads |

## 7. Aurora Deployment Options

### Aurora Provisioned

- Uses manually configured database instances.
- Provides control over compute capacity.
- Suitable for predictable workloads.

### Aurora Serverless

- Automatically adjusts database compute capacity based on demand.
- Reduces the need for manual capacity management.
- Suitable for variable or intermittent workloads.

| Feature    | Aurora Provisioned             | Aurora Serverless               |
| ---------- | ------------------------------ | ------------------------------- |
| Compute    | Configured instances           | Automatically adjusted capacity |
| Management | More manual control            | More automated                  |
| Workload   | Predictable                    | Variable                        |
| Scaling    | Manual or supported automation | Automatic capacity scaling      |

## 8. Aurora High Availability and Failover

Aurora supports automatic failover to an available reader instance if the writer becomes unavailable.

```mermaid
flowchart TB
    A[Application] --> B[Writer Instance]
    B --> C[(Aurora Storage)]
    B -. Failure .-> D[Reader Instance]
    D --> E[New Writer]
    E --> F[Application Reconnection]
```

**Benefits:**

- Improved availability.
- Automated failover.
- Distributed storage architecture.
- Read scalability.

## 9. Aurora Security

- Deploy Aurora clusters in private subnets.
- Configure Security Groups.
- Enable encryption using AWS KMS.
- Use IAM database authentication where supported.
- Store credentials in AWS Secrets Manager.
- Enable SSL/TLS connections.
- Apply least-privilege IAM permissions.

## 10. Aurora Best Practices

- Use the cluster endpoint for writer connections.
- Use reader endpoints for read-heavy workloads.
- Enable automated backups.
- Configure Multi-AZ storage architecture.
- Monitor CPU, connections, and storage.
- Use CloudWatch alarms.
- Test failover and backup restoration.
- Select the appropriate Aurora engine version.

## 11. Common Troubleshooting

| Issue                  | Possible Cause                       | Solution                    |
| ---------------------- | ------------------------------------ | --------------------------- |
| Connection Failure     | Incorrect endpoint or Security Group | Verify connectivity         |
| High CPU               | Heavy queries                        | Optimize SQL queries        |
| Reader Lag             | Replication workload                 | Monitor replica lag         |
| Failover Issues        | Reader availability                  | Check cluster events        |
| Authentication Failure | Incorrect credentials                | Verify database credentials |
| Slow Queries           | Inefficient execution plans          | Analyze query performance   |

## 12. RDS vs Aurora

| Feature           | Amazon RDS                   | Amazon Aurora                           |
| ----------------- | ---------------------------- | --------------------------------------- |
| Database Engine   | Multiple supported engines   | MySQL and PostgreSQL compatible         |
| Architecture      | Engine-dependent             | Distributed storage architecture        |
| Storage           | Engine-dependent             | Shared distributed cluster storage      |
| Replication       | Read Replicas                | Aurora Replicas                         |
| High Availability | Multi-AZ deployment          | Built-in multi-AZ storage and failover  |
| Scaling           | Instance and storage scaling | Independent compute and storage scaling |
| Best For          | General relational workloads | High-performance relational workloads   |

## 13. Official AWS Documentation

- [Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/Aur
