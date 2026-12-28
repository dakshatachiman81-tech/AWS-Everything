# Amazon EBS (Elastic Block Store)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EBS-orange?style=for-the-badge&logo=amazonec2&logoColor=white" />
  <img src="https://img.shields.io/badge/Block-Storage-232F3E?style=for-the-badge" />
</p>

## 1. Overview

**Amazon EBS** is a block storage service designed to provide persistent storage volumes for Amazon EC2 instances.

It is commonly used for operating systems, applications, databases, and workloads requiring low-latency block storage.

## 2. EBS Architecture

```mermaid
flowchart TD
    A["AWS Region"] --> B["Availability Zone"]
    B --> C["Amazon EC2 Instance"]
    C --> D["EBS Volume"]
    D --> E["File System"]
    E --> F["Application Data"]

    G["EBS Snapshot"] -.-> D

    style D fill:#FF9900,color:#fff
    style C fill:#232F3E,color:#fff
```

## 3. Key Components

| Component         | Description                                        |
| ----------------- | -------------------------------------------------- |
| EBS Volume        | Persistent block storage attached to EC2.          |
| EBS Snapshot      | Point-in-time backup of an EBS volume.             |
| IOPS              | Measures input/output operations per second.       |
| Throughput        | Amount of data transferred per second.             |
| Volume Attachment | Connects an EBS volume to an EC2 instance.         |
| Encryption        | Protects stored data and supported data transfers. |

## 4. EBS Volume Types

| Volume Type | Description                                          |
| ----------- | ---------------------------------------------------- |
| gp3         | General-purpose SSD with configurable performance.   |
| gp2         | Previous-generation general-purpose SSD.             |
| io2         | Provisioned IOPS SSD for high-performance workloads. |
| io1         | Previous-generation Provisioned IOPS SSD.            |
| st1         | Throughput-optimized HDD.                            |
| sc1         | Cold HDD for infrequently accessed data.             |

## 5. How EBS Works

```mermaid
flowchart LR
    A["Create EBS Volume"] --> B["Select Availability Zone"]
    B --> C["Attach to EC2"]
    C --> D["Format and Mount"]
    D --> E["Store Application Data"]
    E --> F["Create Snapshot Backup"]

    style C fill:#232F3E,color:#fff
    style A fill:#FF9900,color:#fff
```

**Important:** An EBS volume normally needs to be in the same Availability Zone as the EC2 instance to which it is attached.

## 6. EBS vs Instance Store

| Feature     | EBS                                                                                | Instance Store                   |
| ----------- | ---------------------------------------------------------------------------------- | -------------------------------- |
| Storage     | Network-attached block storage                                                     | Physically attached host storage |
| Persistence | Persistent independently of instance stop/termination, subject to volume lifecycle | Ephemeral                        |
| Snapshots   | Supported                                                                          | Not supported directly           |
| Use Case    | OS, databases, application data                                                    | Temporary cache and buffers      |

## 7. Hands-on: Create and Attach an EBS Volume

1. Open AWS Management Console.
2. Search for **EC2**.
3. Navigate to **Volumes** under Elastic Block Store.
4. Select **Create volume**.
5. Choose the volume type and size.
6. Select the Availability Zone of your EC2 instance.
7. Create the volume.
8. Select the volume and choose **Attach volume**.
9. Select the EC2 instance.

## 8. Security and Best Practices

- Enable EBS encryption.
- Create regular snapshots for important volumes.
- Monitor volume performance and utilization.
- Select appropriate volume types based on workload.
- Delete unused volumes to avoid unnecessary charges.
- Use snapshot lifecycle policies for automated backups.
- Ensure appropriate IAM permissions.

## 9. Common Use Cases

- EC2 root volumes.
- Database storage.
- Application storage.
- Boot volumes.
- High-performance workloads.
- Persistent data storage.

## 10. Official Documentation

- [Amazon EBS](https://aws.amazon.com/ebs/)
- [EBS User Guide](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [EBS Pricing](https://aws.amazon.com/ebs/pricing/)

---

<p align="center"><b>Amazon EBS – Persistent Block Storage</b></p>
