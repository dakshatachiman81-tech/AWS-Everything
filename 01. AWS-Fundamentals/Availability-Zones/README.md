# AWS Availability Zones (AZs)

## Overview

An **Availability Zone (AZ)** is one or more physically separate data centers within an AWS Region. Each AZ has independent power, networking, and connectivity infrastructure.

Availability Zones help improve application availability, fault isolation, and infrastructure reliability.

Each AWS Region contains multiple Availability Zones.

## 1. AWS Region and Availability Zones

For example, the Mumbai Region (`ap-south-1`) contains multiple Availability Zones.

- `ap-south-1a`
- `ap-south-1b`
- `ap-south-1c`

**Architecture:**

```mermaid
flowchart TB
    A["AWS Region<br/>Mumbai (ap-south-1)"]

    A --> B["Availability Zone 1"]
    A --> C["Availability Zone 2"]
    A --> D["Availability Zone 3"]

    B --> E["Data Center"]
    C --> F["Data Center"]
    D --> G["Data Center"]

    style A fill:#FF9900,color:#fff,stroke:#232F3E
    style B fill:#FFF3E0,stroke:#FF9900,color:#232F3E
    style C fill:#FFF3E0,stroke:#FF9900,color:#232F3E
    style D fill:#FFF3E0,stroke:#FF9900,color:#232F3E
```

**Note:** Availability Zone names are account-specific mappings. The same AZ name may represent different physical locations across AWS accounts.

## 2. Why Availability Zones Are Used

Availability Zones help organizations build reliable and highly available cloud applications.

| Benefit             | Description                                                  |
| ------------------- | ------------------------------------------------------------ |
| High Availability   | Keeps applications available during infrastructure failures. |
| Fault Isolation     | Isolates failures between Availability Zones.                |
| Redundancy          | Maintains resources across multiple AZs.                     |
| Load Distribution   | Distributes application traffic across resources.            |
| Disaster Resilience | Reduces the impact of a single AZ failure.                   |
| Business Continuity | Helps maintain critical business operations.                 |

## 3. How Availability Zones Work

AWS allows resources to run across multiple Availability Zones within the same Region.

**Example: Multi-AZ Application Architecture**

```mermaid
flowchart TB
    U["Users"] --> ALB["Application Load Balancer"]

    ALB --> AZ1
    ALB --> AZ2

    subgraph AZ1["Availability Zone 1"]
        EC2A["EC2 Instance 1"]
        SUB1["Public / Private Subnet"]
        EC2A --- SUB1
    end

    subgraph AZ2["Availability Zone 2"]
        EC2B["EC2 Instance 2"]
        SUB2["Public / Private Subnet"]
        EC2B --- SUB2
    end

    EC2A --> DB["Database / Shared Dependencies"]
    EC2B --> DB

    style ALB fill:#FF9900,color:#fff,stroke:#232F3E
    style AZ1 fill:#FFF3E0,stroke:#FF9900,color:#232F3E
    style AZ2 fill:#FFF3E0,stroke:#FF9900,color:#232F3E
    style DB fill:#E8F0FE,color:#232F3E
```

### Workflow

1. Create a VPC in an AWS Region.
2. Create subnets in different Availability Zones.
3. Launch EC2 instances in each AZ.
4. Configure an Application Load Balancer.
5. Register EC2 instances as targets.
6. Configure health checks.
7. Route incoming traffic to healthy instances.

If one Availability Zone becomes unavailable, traffic can be routed to healthy resources in the remaining AZs, provided the application and its dependencies are also available.

## 4. Key AWS Concepts

| Concept           | Description                                                    |
| ----------------- | -------------------------------------------------------------- |
| Region            | Geographical area where AWS operates.                          |
| Availability Zone | Isolated infrastructure location within a Region.              |
| Data Center       | Physical facility containing servers and networking equipment. |
| VPC               | Logically isolated virtual network in AWS.                     |
| Subnet            | IP address range associated with one AZ.                       |
| Multi-AZ          | Deployment across multiple Availability Zones.                 |
| High Availability | Minimizing application downtime.                               |
| Fault Tolerance   | Continuing operation despite component failures.               |
| Failover          | Switching to a healthy standby resource.                       |
| Redundancy        | Maintaining duplicate resources.                               |

### Region vs Availability Zone

| AWS Region                        | Availability Zone                          |
| --------------------------------- | ------------------------------------------ |
| Geographical area.                | Isolated location within a Region.         |
| Contains multiple AZs.            | Contains one or more data centers.         |
| Example: Mumbai.                  | Example: ap-south-1a.                      |
| Provides geographical deployment. | Provides availability and fault isolation. |

## 5. Practical: Identify Availability Zones

### Objective

Explore the Availability Zones available in the Mumbai Region (`ap-south-1`).

### Method 1: AWS Management Console

1. Log in to the AWS Management Console.
2. Select the Mumbai Region (`ap-south-1`).
3. Search for **EC2**.
4. Open the EC2 Dashboard.
5. Navigate to **Network & Security → Subnets**.
6. Check the Availability Zone column.
7. You can also explore AZs while launching an EC2 instance.

### Method 2: AWS CLI

List available Availability Zones:

```bash
aws ec2 describe-availability-zones \
    --region ap-south-1 \
    --query "AvailabilityZones[*].[ZoneName,State]" \
    --output table
```

### Check EC2 Instance Availability Zone

```bash
aws ec2 describe-instances \
    --region ap-south-1 \
    --query "Reservations[].Instances[].[InstanceId,Placement.AvailabilityZone,State.Name]" \
    --output table
```

### List Subnets and Availability Zones

```bash
aws ec2 describe-subnets \
    --region ap-south-1 \
    --query "Subnets[*].[SubnetId,AvailabilityZone,CidrBlock]" \
    --output table
```

## 6. AWS CLI Commands Reference

| Operation               | AWS CLI Command                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------- |
| List Availability Zones | `aws ec2 describe-availability-zones --region ap-south-1`                                                 |
| List AZ Names           | `aws ec2 describe-availability-zones --region ap-south-1 --query "AvailabilityZones[*].ZoneName"`         |
| Check AZ State          | `aws ec2 describe-availability-zones --region ap-south-1 --query "AvailabilityZones[*].[ZoneName,State]"` |
| Check EC2 AZ            | `aws ec2 describe-instances --region ap-south-1`                                                          |
| List Subnets            | `aws ec2 describe-subnets --region ap-south-1`                                                            |

## 7. Security and Cost Considerations

### Security

- Configure Security Groups to control network traffic.
- Use Network ACLs for subnet-level traffic control.
- Follow IAM least-privilege principles.
- Use encryption for sensitive data.
- Monitor infrastructure using Amazon
