# Amazon EFS (Elastic File System)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EFS-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/File-Storage-232F3E?style=for-the-badge" />
</p>

## 1. Overview

**Amazon EFS** is a fully managed, elastic file storage service for Linux-based workloads.

It provides shared file storage that multiple EC2 instances and supported compute services can access simultaneously.

## 2. EFS Architecture

```mermaid
flowchart TD
    A["AWS Region"] --> B["Amazon EFS File System"]
    B --> C["Mount Target - AZ 1"]
    B --> D["Mount Target - AZ 2"]
    B --> E["Mount Target - AZ 3"]

    C --> F["EC2 Instance 1"]
    D --> G["EC2 Instance 2"]
    E --> H["EC2 Instance 3"]

    F --> I["Shared Files"]
    G --> I
    H --> I

    style B fill:#FF9900,color:#fff
    style I fill:#232F3E,color:#fff
```

## 3. Key Components

| Component            | Description                                                         |
| -------------------- | ------------------------------------------------------------------- |
| File System          | Main storage resource containing files and directories.             |
| Mount Target         | Network endpoint used to connect to EFS.                            |
| Access Point         | Application-specific entry point with configurable access settings. |
| NFS                  | Network File System protocol used to access EFS.                    |
| Lifecycle Management | Moves files between storage classes based on access patterns.       |

## 4. EFS Storage Classes

| Storage Class   | Use Case                                     |
| --------------- | -------------------------------------------- |
| EFS Standard    | Frequently accessed files.                   |
| EFS Standard-IA | Infrequently accessed files.                 |
| EFS One Zone    | Frequently accessed data stored in one AZ.   |
| EFS One Zone-IA | Infrequently accessed data stored in one AZ. |

## 5. How EFS Works

```mermaid
flowchart LR
    A["Create EFS File System"] --> B["Create Mount Targets"]
    B --> C["Configure Security Groups"]
    C --> D["Connect EC2 Instances"]
    D --> E["Mount EFS"]
    E --> F["Access Shared Files"]

    style A fill:#FF9900,color:#fff
    style F fill:#232F3E,color:#fff
```

**Key Point:** Multiple EC2 instances can access the same EFS file system simultaneously, enabling shared storage across Availability Zones.

## 6. EFS vs EBS vs S3

| Feature               | EFS                | EBS                                    | S3                           |
| --------------------- | ------------------ | -------------------------------------- | ---------------------------- |
| Storage Type          | File               | Block                                  | Object                       |
| Access                | Shared file system | Attached to EC2                        | API/HTTP-based object access |
| Protocol              | NFS                | Block device                           | S3 API                       |
| Multi-instance Access | Yes                | Limited; supported configurations only | Yes, through API             |
| Common Use            | Shared files       | OS and databases                       | Backups and objects          |

## 7. Hands-on: Create an EFS File System

1. Open AWS Management Console.
2. Search for **EFS**.
3. Select **Create file system**.
4. Enter a name and choose the VPC.
5. Configure mount targets across required Availability Zones.
6. Configure security groups to allow NFS traffic on TCP port 2049 from authorized clients.
7. Create the file system.
8. Connect supported EC2 Linux instances and mount the file system.

## 8. Security and Best Practices

- Use security groups to restrict NFS access.
- Enable encryption at rest and in transit.
- Use IAM authorization where applicable.
- Configure EFS access points for application-level access.
- Use lifecycle management to reduce storage costs.
- Monitor performance and storage utilization.
- Use appropriate backup policies.

## 9. Common Use Cases

- Shared application storage.
- Web server shared directories.
- Container persistent storage.
- Content management systems.
- Machine learning workloads.
- Shared development environments.

## 10. Official Documentation

- [Amazon EFS](https://aws.amazon.com/efs/)
- [EFS User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [EFS Pricing](https://aws.amazon.com/efs/pricing/)

---

<p align="center"><b>Amazon EFS – Scalable Shared File Storage</b></p>
