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
    style
```
