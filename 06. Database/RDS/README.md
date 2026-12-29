# Amazon RDS (Relational Database Service)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Amazon%20RDS-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

> Amazon RDS is a managed relational database service that simplifies database setup, operation, scaling, and maintenance in the AWS Cloud.

## 1. What is Amazon RDS?

**Amazon RDS (Relational Database Service)** is an AWS managed database service that allows users to create, operate, and scale relational databases without managing the underlying database infrastructure.

AWS handles routine database administration tasks such as automated backups, software patching, monitoring, and infrastructure maintenance.

## 2. Supported Database Engines

| Database Engine      | Description                                   |
| -------------------- | --------------------------------------------- |
| Amazon Aurora        | AWS-built relational database engine          |
| MySQL                | Open-source relational database               |
| PostgreSQL           | Advanced open-source relational database      |
| MariaDB              | Community-developed MySQL-compatible database |
| Oracle               | Commercial relational database                |
| Microsoft SQL Server | Microsoft relational database                 |

## 3. Amazon RDS Architecture

```mermaid
flowchart TB
    A[Application] --> B[VPC]
    B --> C[Private Subnet]
    C --> D[Amazon RDS]
    D --> E[(Database)]
    D --> F[Automated Backups]
    D --> G[CloudWatch Monitoring]
```

## 4. Key Features

| Feature             | Description                                               |
| ------------------- | --------------------------------------------------------- |
| Automated Backups   | Automatically backs up databases                          |
| Multi-AZ Deployment | Provides high availability through standby infrastructure |
| Read Replicas       | Improves read performance                                 |
| Automatic Patching  | Applies supported database maintenance updates            |
| Encryption          | Protects data at rest and in transit                      |
| Monitoring          | Integrates with Amazon CloudWatch                         |
| Storage Scaling     | Supports storage autoscaling                              |
| Snapshots           | Creates database backup snapshots                         |

## 5. RDS Deployment Options

### Multi-AZ Deployment

Multi-AZ provides high availability by maintaining a standby database in another Availability Zone.

```mermaid
flowchart TB
    A[Application] --> B[Primary RDS]
    B --> C[(Primary Database)]
    B -. Synchronous Replication .-> D[Standby RDS]
    D --> E[(Standby Database)]
    B --> F[Automatic Failover]
```

**Benefits:**

- High availability.
- Automatic failover.
- Improved disaster recovery readiness.

### Read Replicas

Read Replicas improve database read performance by replicating data from the primary database.

```mermaid
flowchart TB
    A[Application] --> B[Primary RDS]
    B --> C[(Primary Database)]
    B --> D[Read Replica 1]
    B --> E[Read Replica 2]
    D --> F[Read Traffic]
    E --> F
```

**Benefits:**

- Offloads read traffic.
- Improves read scalability.
- Supports reporting and analytics workloads.

## 6. Important RDS Components

| Component          | Description                               |
| ------------------ | ----------------------------------------- |
| DB Instance        | Virtual database environment              |
| DB Subnet Group    | Defines subnets used by RDS               |
| DB Parameter Group | Controls database engine configuration    |
| Option Group       | Enables supported database engine options |
| Security Group     | Controls network access                   |
| DB Snapshot        | Point-in-time database backup             |
| Endpoint           | Connection address for the database       |

## 7. RDS Security

- Deploy databases in private subnets.
- Restrict access using Security Groups.
- Enable encryption using AWS KMS.
- Use IAM database authentication where supported.
- Store database credentials in AWS Secrets Manager.
- Enable SSL/TLS connections.
- Follow the principle of least privilege.

## 8. RDS Best Practices

- Enable automated backups.
- Use Multi-AZ for production workloads requiring high availability.
- Use Read Replicas for read-heavy applications.
- Monitor CPU, memory, storage, and database connections.
- Enable CloudWatch alarms.
- Regularly test backup restoration.
- Choose appropriate instance and storage configurations.

## 9. Common Troubleshooting

| Issue                 | Possible Cause                         | Solution                               |
| --------------------- | -------------------------------------- | -------------------------------------- |
| Connection Timeout    | Security Group restrictions            | Verify inbound rules                   |
| Database Unavailable  | Instance failure or maintenance        | Check RDS events                       |
| High CPU Utilization  | Heavy database queries                 | Analyze query performance              |
| Storage Full          | Insufficient allocated storage         | Increase storage or enable autoscaling |
| Authentication Failed | Incorrect credentials                  | Verify username and password           |
| Slow Queries          | Missing indexes or inefficient queries | Analyze execution plans                |

## 10. RDS vs DynamoDB

| Feature        | Amazon RDS                         | Amazon DynamoDB                   |
| -------------- | ---------------------------------- | --------------------------------- |
| Database Type  | Relational                         | NoSQL                             |
| Data Model     | Tables and relationships           | Key-value and document            |
| Query Language | SQL                                | API-based operations              |
| Schema         | Structured                         | Flexible                          |
| Scaling        | Vertical and read replicas         | Automatic partition-based scaling |
| Best For       | Transactional relational workloads | High-scale key-value workloads    |

## 11. Official AWS Documentation

- [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [RDS Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
- [RDS Backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)

---

<p align="center">
  <b>☁️ Amazon RDS – Managed Relational Database Service on AWS</b>
</p>
