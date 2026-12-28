# AWS Global Infrastructure

## Overview

AWS Global Infrastructure is the worldwide network of AWS Regions, Availability Zones, Data Centers, Edge Locations, and other infrastructure locations used to deliver cloud services.

It allows organizations to deploy applications closer to users, improve performance, achieve high availability, and support disaster recovery.

## 1. AWS Global Infrastructure Components

AWS Global Infrastructure consists of several important components.

| Component           | Description                                                                   |
| ------------------- | ----------------------------------------------------------------------------- |
| Region              | Geographical area where AWS operates its infrastructure.                      |
| Availability Zone   | Isolated infrastructure location within a Region.                             |
| Data Center         | Physical facility containing servers, storage, and networking equipment.      |
| Edge Location       | Location used to deliver content closer to end users.                         |
| Regional Edge Cache | Larger CloudFront caching location between Edge Locations and origins.        |
| Local Zone          | Extends selected AWS services closer to specific population centers.          |
| Wavelength Zone     | AWS infrastructure embedded within telecommunications providers' 5G networks. |

## 2. AWS Regions

An AWS Region is a separate geographical area where AWS operates its cloud infrastructure.

Each Region contains multiple Availability Zones.

### Examples of AWS Regions

| Region      | Region Code      |
| ----------- | ---------------- |
| Mumbai      | `ap-south-1`     |
| Hyderabad   | `ap-south-2`     |
| Singapore   | `ap-southeast-1` |
| Tokyo       | `ap-northeast-1` |
| Frankfurt   | `eu-central-1`   |
| N. Virginia | `us-east-1`      |
| London      | `eu-west-2`      |

**Example:** An organization operating in India can deploy its application in the Mumbai Region (`ap-south-1`).

## 3. Availability Zones (AZs)

An Availability Zone consists of one or more physically separate data centers within an AWS Region.

Each AZ has independent power, networking, and connectivity infrastructure.

### Purpose

- Improve application availability.
- Provide fault isolation.
- Support Multi-AZ architecture.
- Reduce the impact of infrastructure failures.

**Example:**

- Mumbai Region: `ap-south-1`
- Availability Zones: `ap-south-1a`, `ap-south-1b`, `ap-south-1c`.

_Note: Availability Zone names are account-specific mappings._

## 4. Data Centers

AWS Data Centers are physical facilities that provide the underlying infrastructure for AWS services.

### Main Components

- Servers and computing hardware.
- Storage systems.
- Networking equipment.
- Power and cooling systems.
- Physical security infrastructure.

Data Centers form the physical foundation of AWS cloud infrastructure.

## 5. Edge Locations

Edge Locations are infrastructure locations used by services such as Amazon CloudFront to deliver content closer to end users.

They help reduce latency by caching eligible content closer to users.

### Example

Suppose a website is hosted in the Mumbai Region, but users access it from different countries.

CloudFront can cache eligible content at Edge Locations closer to users, reducing the distance requests travel to retrieve that content.

## 6. Regional Edge Caches

Regional Edge Caches are larger caching locations between CloudFront Edge Locations and origin servers.

They help retain less frequently accessed content closer to users for longer than individual edge caches, where supported.

## 7. AWS Local Zones

AWS Local Zones extend selected AWS services closer to large population and industry centers.

They support applications that require very low-latency access to compute and other supported AWS services.

**Use Cases:**

- Media production.
- Interactive applications.
- Real-time processing.

## 8. AWS Wavelength Zones

AWS Wavelength embeds AWS infrastructure within telecommunications providers' 5G networks.

It is designed for applications requiring very low latency through 5G networks.

**Use Cases:**

- Real-time gaming.
- Connected vehicles.
- Latency-sensitive applications.

## 9. AWS Global Infrastructure Architecture

The following architecture illustrates how AWS Global Infrastructure components work together.

```mermaid
flowchart TB
    U["Global Users"]
    I["Internet"]
    CF["Amazon CloudFront"]

    U --> I
    I --> CF

    CF --> E1["Edge Location 1"]
    CF --> E2["Edge Location 2"]

    E1 --> R["Origin - AWS Region"]
    E2 --> R

    subgraph M["Mumbai Region - ap-south-1"]
        R --> VPC["Amazon VPC"]
        VPC --> ALB["Application Load Balancer"]

        ALB --> AZ1
        ALB --> AZ2

        subgraph AZ1["Availability Zone 1"]
            EC1["EC2 Instance 1"]
        end

        subgraph AZ2["Availability Zone 2"]
            EC2["EC2 Instance 2"]
        end

        EC1 --> DB["Amazon RDS"]
        EC2 --> DB
    end

    R -.-> DR["Backup / Disaster Recovery Region"]

    style CF fill:#FF9900,color:#fff,stroke:#232F3E
    style VPC fill:#FFF3E0,stroke:#FF9900,color:#232F3E
    style ALB fill:#FF9900,color:#fff,stroke:#232F3E
    style AZ1 fill:#FFF3E0,stroke:#FF9900,color:#232F3E
    style AZ2 fill:#FFF3E0,stroke:#FF9900,color:#232F3E
    style DB fill:#E8F0FE,color:#232F3E
    style DR fill:#E8F0FE,color:#232F3E
```

### Architecture Explanation

1. Users access the application through the internet.
2. CloudFront delivers cached content through Edge Locations.
3. Requests requiring origin processing reach the application hosted in the Mumbai Region.
4. The Application Load Balancer distributes traffic across multiple Availability Zones.
5. EC2 instances process application requests.
6. Amazon RDS stores application data.
7. Backups and a disaster recovery environment can be maintained in another Region.

**Note:** This is a conceptual architecture. Actual routing, caching, database replication, and disaster recovery configurations depend on application requirements.

## 10. Region vs Availability Zone vs Edge Location

| Feature       | Region              | Availability Zone                 | Edge Location                       |
| ------------- | ------------------- | --------------------------------- | ----------------------------------- |
| Meaning       | Geographical area   | Isolated location within a Region | Content delivery location           |
| Purpose       | Regional deployment | High availability                 | Reduce content delivery latency     |
| Contains      | Multiple AZs        | One or more data centers          | Caching and delivery infrastructure |
| Example       | Mumbai              | ap-south-1a                       | CloudFront Edge Location            |
| Service usage | EC2, S3, RDS        | EC2, RDS Multi-AZ                 | CloudFront                          |

### Easy Way to Remember

- **Region:** Where your AWS infrastructure is geographically deployed.
- **Availability Zone:** Where your resources run within a Region.
- **Edge Location:** Where cached content is delivered closer to users.

## 11. Hands-on Practical: Explore AWS Global Infrastructure

### Objective

Explore AWS Regions, Availability Zones, and CloudFront through the AWS Management Console.

### Prerequisites

- AWS account.
- AWS Management Console access.
- IAM permissions to describe Regions and Availability Zones.
- AWS CLI installed (optional).

### Practical 1: Explore AWS Regions

1. Log in to the AWS Management Console.
2. Open the Region selector at the top-right.
3. Explore available AWS Regions.
4. Identify the Mumbai Region.
5. Note its Region code: `ap-south-1`.

### Practical 2: Explore Availability Zones

1. Open the EC2 Dashboard.
2. Select the Mumbai Region.
3. Navigate to **EC2 → Network & Security → Subnets**.
4. Check the Availability Zone column.
5. Explore available AZs.

### Practical 3: Explore Amazon CloudFront

1. Open the AWS Management Console.
2. Search for CloudFront.
3. Open the CloudFront Dashboard.
4. Explore distributions and configuration options.
5. Understand origins, caching, and Edge Locations.

**Cost Warning:** Creating CloudFront distributions and other AWS resources can incur charges. Check current AWS pricing before provisioning resources.

## 12. AWS CLI Commands

### 1. List Available AWS Regions

```bash
aws ec2 describe-regions \
    --query "Regions[*].[RegionName,Endpoint]" \
    --output table
```

### 2. List Availability Zones in Mumbai

```bash
aws ec2 describe-availability-zones \
    --region ap-south-1 \
    --query "AvailabilityZones[*].[ZoneName,State]" \
    --output table
```

### 3. Check Current AWS Identity

```bash
aws sts get-caller-identity
```

### 4. Check Default AWS Region

```bash
aws configure get region
```

### 5. List S3 Buckets

```bash
aws s3 ls
```

**Important:** S3 is global in its service naming and management experience, but individual buckets are created in specific AWS Regions.

## 13. Security and Cost Considerations

### Security

- Select Regions based on business and compliance requirements.
- Follow IAM least-privilege principles.
- Enable encryption for sensitive data.
- Configure Security Groups and Network ACLs.
- Enable CloudTrail to monitor account activity.
- Maintain appropriate backup and disaster recovery strategies.
- Restrict public access to S3 buckets unless explicitly required.

### Cost

- AWS service pricing can vary between Regions.
- Cross-Region data transfer may incur charges.
- Cross-AZ data transfer may incur charges.
- CloudFront pricing depends on data transfer, requests, and usage.
- Deploying resources in multiple Regions increases infrastructure costs.
- Storage and backup costs depend on usage and retention.

### Cost Optimization

- Use AWS Cost Explorer to analyze spending.
- Configure AWS Budgets and alerts.
- Remove unused resources.
- Select suitable storage classes.
- Optimize CloudFront caching.
- Review cross-Region and cross-AZ data transfer.

## 14. Troubleshooting

| Issue                                     | Possible Cause                                | Resolution                                           |
| ----------------------------------------- | --------------------------------------------- | ---------------------------------------------------- |
| AWS service unavailable in a Region       | Service not supported in that Region          | Check Regional service availability.                 |
| EC2 instance cannot launch                | Instance type or capacity unavailable         | Try another supported AZ or instance type.           |
| High application latency                  | Resources are far from users                  | Evaluate Regional deployment and CloudFront caching. |
| Cross-Region communication failure        | Network or security configuration issue       | Verify routing and connectivity.                     |
| Application unavailable during AZ failure | No redundant application instances            | Deploy across multiple AZs.                          |
| Unexpected AWS bill                       | Resources or data transfer generating charges | Review Cost Explorer and billing details.            |
| CloudFront not serving cached content     | Cache or origin configuration issue           | Review cache policies and origin settings.           |

## 15. Best Practices

- Choose Regions based on application users and business requirements.
- Use multiple Availability Zones for production workloads where appropriate.
- Use CloudFront for global content delivery.
- Implement appropriate backup and disaster recovery strategies.
- Monitor infrastructure using CloudWatch.
- Review Regional service availability before deployment.
- Understand cross-Region and cross-AZ data transfer costs.
- Follow AWS security best practices.
- Regularly test application recovery procedures.

## 16. Official AWS Documentation

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html)
- [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [AWS Local Zones](https://aws.amazon.com/about-aws/global-infrastructure/localzones/)
- [AWS Wavelength](https://aws.amazon.com/wavelength/)
- [AWS Regional Services](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/)
- [AWS Pricing](https://aws.amazon.com/pricing/)

---

**Documentation Category:** AWS Global Infrastructure

**AWS Region Used in Examples:** Asia Pacific (Mumbai) — `ap-south-1`
