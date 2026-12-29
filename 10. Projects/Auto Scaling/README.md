# AWS EC2 Auto Scaling Group (ASG)

![AWS](https://img.shields.io/badge/AWS-EC2%20Auto%20Scaling-orange?logo=amazonaws&logoColor=white)
![EC2](https://img.shields.io/badge/Compute-EC2-blue)
![ALB](https://img.shields.io/badge/Load%20Balancing-ALB-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Overview

This project demonstrates the implementation of **AWS EC2 Auto Scaling** using a Launch Template and an existing Application Load Balancer (ALB).

An Auto Scaling Group (ASG) automatically launches additional EC2 instances based on scaling requirements, helping maintain application availability and handle changing workloads.

## 1. Architecture

The project uses an Application Load Balancer integrated with an EC2 Auto Scaling Group across two Availability Zones.

```mermaid
flowchart TD
    A[Internet Users] --> B[Application Load Balancer]
    B --> C[Target Group]
    C --> D[Auto Scaling Group]

    D --> E[EC2 Instance 1]
    D --> F[EC2 Instance 2]
    D -.-> G[Additional EC2 Instances]

    H[High CPU Utilization] --> D
```

## 2. AWS Services Used

| AWS Service               | Purpose                                     |
| ------------------------- | ------------------------------------------- |
| Amazon EC2                | Hosts application instances                 |
| Launch Template           | Defines EC2 instance configuration          |
| Auto Scaling Group        | Automatically manages EC2 capacity          |
| Application Load Balancer | Distributes incoming traffic                |
| Target Group              | Registers EC2 instances for traffic routing |
| Availability Zones        | Provides infrastructure distribution        |
| Amazon VPC                | Provides network infrastructure             |

## 3. Launch Template Configuration

Created a Launch Template using an existing EC2 instance.

The Launch Template defines the configuration used when Auto Scaling launches new instances.

**Configuration includes:**

- AMI from the existing instance
- Instance type
- Security group
- Storage configuration
- Other required instance settings

## 4. Create Auto Scaling Group

Created an Auto Scaling Group using the previously configured Launch Template.

**Network Configuration**

| Parameter      | Configuration          |
| -------------- | ---------------------- |
| VPC            | Default VPC            |
| Subnets        | Two Availability Zones |
| Load Balancing | Attach to existing ALB |
| Target Group   | Existing Target Group  |

**Group Size Configuration**

| Parameter        | Value |
| ---------------- | ----: |
| Desired Capacity |     2 |
| Minimum Capacity |     1 |
| Maximum Capacity |     5 |

## 5. Load Balancer Integration

Integrated the Auto Scaling Group with an existing Application Load Balancer.

- Selected the existing ALB.
- Attached the existing Target Group.
- Enabled automatic registration of newly launched EC2 instances.
- Allowed the ALB to distribute incoming application traffic across healthy registered instances.

## 6. Initial Auto Scaling Deployment

After creating the Auto Scaling Group, AWS automatically launched two EC2 instances to maintain the desired capacity.

**Initial Deployment:**

- Desired capacity: 2
- Running EC2 instances: 2
- Minimum capacity: 1
- Maximum capacity: 5

## 7. Scaling on High CPU Utilization

Configured and tested scaling behavior under increased CPU utilization.

When average CPU utilization becomes high (for example, above 50%), Auto Scaling can launch additional EC2 instances when a corresponding scaling policy is configured.

**Observed Result:**

- CPU utilization increased.
- Additional EC2 instances were launched.
- Two new instances were created during the test.
- The Auto Scaling Group increased its instance capacity to handle the workload.

> Note: The CPU threshold is an example from this project. The actual scaling action depends on the configured scaling policy and CloudWatch metric evaluation.

## 8. Auto Scaling Workflow

```mermaid
flowchart TD
    A[Monitor EC2 CPU Utilization] --> B{CPU Above Threshold?}
    B -->|No| C[Maintain Existing Capacity]
    B -->|Yes| D[Scaling Policy Triggered]
    D --> E[Auto Scaling Launches EC2 Instances]
    E --> F[Instances Register with Target Group]
    F --> G[ALB Distributes Traffic]
    G --> H[Application Handles Increased Load]
```

## 9. Key Benefits

- **Automatic Scaling:** Adjusts EC2 capacity based on workload.
- **High Availability:** Distributes instances across multiple Availability Zones.
- **Load Distribution:** Integrates with ALB to distribute application traffic.
- **Fault Recovery:** Replaces unhealthy instances based on health checks.
- **Cost Optimization:** Scales capacity according to application demand.
- **Flexible Capacity:** Supports minimum, desired, and maximum instance limits.

## 10. Best Practices

- Deploy instances across multiple Availability Zones.
- Configure appropriate CPU-based scaling policies.
- Use ALB health checks to monitor instance health.
- Set suitable minimum and maximum capacity limits.
- Use IAM roles instead of hardcoded AWS credentials.
- Monitor scaling activities using Amazon CloudWatch.
- Use private subnets for application instances where appropriate.

## 11. Project Outcome

Successfully implemented an AWS EC2 Auto Scaling Group integrated with an existing Application Load Balancer.

The deployment maintained two EC2 instances initially and demonstrated automatic instance scaling by launching two additional instances during a high CPU utilization test.

This project demonstrates practical knowledge of AWS compute services, load balancing, infrastructure availability, and automatic scaling.

## 12. Official AWS Documentation

- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Launch Templates](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-templates.html)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [CloudWatch Monitoring](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)

---

<p align="center">
  <b>Built with AWS | Learn • Implement • Automate</b>
</p>
