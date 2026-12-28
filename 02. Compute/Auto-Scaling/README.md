# AWS Auto Scaling

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Auto%20Scaling-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Service-Compute-232F3E?style=for-the-badge" />
</p>

## 1. Overview

**AWS Auto Scaling** automatically adjusts the number of compute resources based on application demand.

Amazon EC2 Auto Scaling helps maintain application availability by automatically launching or terminating EC2 instances according to defined scaling policies and capacity requirements.

It helps applications handle changing workloads while optimizing infrastructure costs.

### Key Features

- Automatically launches and terminates EC2 instances.
- Maintains the required number of instances.
- Supports dynamic and scheduled scaling.
- Replaces unhealthy instances.
- Distributes instances across multiple Availability Zones.
- Integrates with Elastic Load Balancing.
- Supports automatic capacity adjustments.

## 2. Why Auto Scaling?

Auto Scaling helps organizations maintain application performance and availability during changing workloads.

| Benefit           | Description                                                        |
| ----------------- | ------------------------------------------------------------------ |
| High Availability | Maintains application capacity across multiple Availability Zones. |
| Scalability       | Automatically adjusts the number of instances.                     |
| Cost Optimization | Reduces unnecessary compute capacity during low demand.            |
| Fault Recovery    | Replaces unhealthy EC2 instances.                                  |
| Performance       | Adds capacity when application demand increases.                   |
| Automation        | Reduces manual infrastructure management.                          |

## 3. Auto Scaling Architecture

The following architecture demonstrates how EC2 Auto Scaling works with an Application Load Balancer.

```mermaid
flowchart TB
    U["Users"] --> ALB["Application Load Balancer"]

    subgraph ASG["EC2 Auto Scaling Group"]
        subgraph AZ1["Availability Zone A"]
            EC1["EC2 Instance 1"]
            EC2["EC2 Instance 2"]
        end

        subgraph AZ2["Availability Zone B"]
            EC3["EC2 Instance 3"]
            EC4["EC2 Instance 4"]
        end
    end

    ALB --> EC1
    ALB --> EC2
    ALB --> EC3
    ALB --> EC4

    CW["Amazon CloudWatch"] --> POLICY["Scaling Policy"]
    POLICY --> ASG

    style ALB fill:#FF9900,color:#fff,stroke:#232F3E
    style ASG fill:#FFF3E0,stroke:#FF9900,color:#232F3E
    style AZ1 fill:#FFF3E0,stroke:#FF9900
    style AZ2 fill:#FFF3E0,stroke:#FF9900
    style CW fill:#E8F0FE,stroke:#4285F4
    style POLICY fill:#E8F0FE,stroke:#4285F4
```

### Architecture Components

| Component                 | Description                                            |
| ------------------------- | ------------------------------------------------------ |
| EC2 Instance              | Virtual server that runs the application.              |
| Launch Template           | Defines the configuration for launching EC2 instances. |
| Auto Scaling Group        | Manages a collection of EC2 instances.                 |
| Application Load Balancer | Distributes incoming application traffic.              |
| Amazon CloudWatch         | Monitors metrics such as CPU utilization.              |
| Scaling Policy            | Defines when and how capacity should change.           |
| Availability Zone         | Provides infrastructure isolation and availability.    |

## 4. Important Auto Scaling Concepts

### 4.1 Launch Template

A Launch Template contains the configuration required to launch EC2 instances.

It defines parameters such as:

- Amazon Machine Image (AMI).
- Instance type.
- Key pair.
- Security groups.
- Network configuration.
- IAM instance profile.
- User Data.

**Purpose:** Ensures that new EC2 instances launched by an Auto Scaling Group use a consistent configuration.

### 4.2 Auto Scaling Group (ASG)

An Auto Scaling Group manages a collection of EC2 instances.

It automatically maintains the desired number of instances based on configured capacity settings and scaling policies.

### Capacity Settings

| Setting          | Description                                                |
| ---------------- | ---------------------------------------------------------- |
| Minimum Capacity | Minimum number of instances that must be maintained.       |
| Desired Capacity | Target number of instances that the group should maintain. |
| Maximum Capacity | Maximum number of instances the group can launch.          |

**Example:**

- Minimum Capacity: 2
- Desired Capacity: 2
- Maximum Capacity: 5

The Auto Scaling Group maintains at least 2 instances and can increase capacity up to 5 instances.

### Capacity Diagram

```mermaid
flowchart TD
    A["Auto Scaling Group"]

    A --> B["Minimum: 2"]
    A --> C["Desired: 2"]
    A --> D["Maximum: 5"]

    C --> E["Current Capacity"]
```
