# Amazon EC2

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Amazon%20EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Service-Compute-232F3E?style=for-the-badge" />
</p>

## 1. Overview

Amazon Elastic Compute Cloud (Amazon EC2) is an AWS service that provides scalable virtual servers in the cloud.

EC2 instances allow users to run applications, host websites, process data, and deploy workloads without maintaining physical servers.

### Key Features

- Resizable compute capacity.
- Multiple instance types.
- Flexible pricing options.
- Integration with other AWS services.
- High availability and scalability.
- Security through key pairs and security groups.

## 2. Why Amazon EC2?

Amazon EC2 helps organizations run applications with flexible compute resources.

| Benefit           | Description                                            |
| ----------------- | ------------------------------------------------------ |
| Scalability       | Increase or decrease compute capacity based on demand. |
| Flexibility       | Choose instance types based on workload requirements.  |
| Availability      | Deploy instances across multiple Availability Zones.   |
| Security          | Control access using security groups and IAM.          |
| Cost optimization | Select suitable pricing models.                        |
| Automation        | Automate infrastructure provisioning and management.   |

## 3. EC2 Instance Launch Workflow

The following diagram represents the basic workflow for launching an EC2 instance.

```mermaid
flowchart TD
    A([Start]) --> B[Open AWS Management Console]
    B --> C[Select EC2 Service]
    C --> D[Launch Instance]
    D --> E[Choose AMI]
    E --> F[Select Instance Type]
    F --> G[Configure Key Pair]
    G --> H[Configure Network and Security Group]
    H --> I[Review Configuration]
    I --> J[Launch Instance]
    J --> K[Instance Running]
```

## 4. Important EC2 Concepts

### 4.1 Amazon Machine Image (AMI)

An Amazon Machine Image (AMI) is a template used to launch EC2 instances.

It contains the information required to configure an instance, including the operating system and preconfigured software.

**Common AMI examples:**

- Amazon Linux
- Ubuntu
- Red Hat Enterprise Linux
- Windows Server

### 4.2 Instance Types

EC2 instance types determine the compute, memory, storage, and networking capacity available to an instance.

| Instance Family       | Purpose                                  | Example |
| --------------------- | ---------------------------------------- | ------- |
| General Purpose       | Balanced compute, memory, and networking | t3, m6i |
| Compute Optimized     | High-performance CPU workloads           | c6i     |
| Memory Optimized      | Memory-intensive applications            | r6i     |
| Storage Optimized     | High-performance local storage workloads | i4i     |
| Accelerated Computing | GPU and machine learning workloads       | g5, p5  |

### 4.3 Key Pair

A key pair is used to securely connect to an EC2 instance.

It consists of:

- **Public key:** Stored on the EC2 instance.
- **Private key:** Downloaded and securely maintained by the user.

For Linux instances, SSH commonly uses the private key for authentication.

For Windows instances, the key pair can be used to decrypt the administrator password.

### 4.4 Security Groups

A Security Group acts as a virtual firewall that controls inbound and outbound traffic for an EC2 instance.

| Rule Type        | Purpose               |
| ---------------- | --------------------- |
| SSH – Port 22    | Linux remote access   |
| RDP – Port 3389  | Windows remote access |
| HTTP – Port 80   | Web traffic           |
| HTTPS – Port 443 | Secure web traffic    |

**Important:** Security groups are stateful. Return traffic for an allowed connection is automatically permitted.

### 4.5 Elastic IP

An Elastic IP is a static public IPv4 address designed for dynamic cloud computing.

It can be associated with an EC2 instance and reassociated with another resource when required.

### 4.6 User Data

EC2 User Data allows users to execute startup scripts when launching an instance.

It is commonly used to automate initial configuration tasks, such as:

- Installing software.
- Updating packages.
- Configuring web servers.
- Running initialization scripts.

## 5. EC2 Instance Lifecycle

An EC2 instance moves through different states during its lifecycle.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running
    Running --> Stopping
    Stopping --> Stopped
    Stopped --> Pending: Start
    Running --> Rebooting
    Rebooting --> Running
    Running --> ShuttingDown: Terminate
    Stopped --> ShuttingDown: Terminate
    ShuttingDown --> Terminated
```

### Instance States

| State         | Description                                     |
| ------------- | ----------------------------------------------- |
| Pending       | Instance is being prepared for launch.          |
| Running       | Instance is active and available.               |
| Stopping      | Instance is in the process of stopping.         |
| Stopped       | Instance is shut down but can be started again. |
| Shutting-down | Instance is being terminated.                   |
| Terminated    | Instance has been permanently terminated.       |

## 6. EC2 Pricing Models

AWS provides different pricing options based on workload requirements.

| Pricing Model      | Description                                                           | Suitable For                           |
| ------------------ | --------------------------------------------------------------------- | -------------------------------------- |
| On-Demand          | Pay for compute capacity without long-term commitment.                | Short-term and unpredictable workloads |
| Reserved Instances | Commit to a one-year or three-year term for eligible EC2 usage.       | Predictable workloads                  |
| Savings Plans      | Commit to a consistent amount of compute usage per hour.              | Long-term compute usage                |
| Spot Instances     | Use spare AWS capacity at discounted prices, subject to interruption. | Fault-tolerant workloads               |
| Dedicated Hosts    | Use a physical server dedicated to your use.                          | Licensing and compliance requirements  |

## 7. EC2 Architecture

### Basic EC2 Architecture

```mermaid
flowchart TB
    U[Users] --> IGW[Internet Gateway]
    IGW --> VPC[AWS VPC]
    VPC --> SG[Security Group]
    SG --> EC2[EC2 Instance]
    EC2 --> APP[Application]
```

### EC2 with Application Load Balancer

An Application Load Balancer distributes incoming application traffic across multiple EC2 instances.

```mermaid
flowchart TD
    U[Users] --> ALB[Application Load Balancer]
    ALB --> EC2A[EC2 Instance 1]
    ALB --> EC2B[EC2 Instance 2]
    EC2A --> APP[Application]
    EC2B --> APP
```

**Benefits:**

- Distributes incoming traffic.
- Improves application availability.
- Supports multiple EC2 instances.
- Helps avoid overloading a single instance.

## 8. Hands-on Practical: Launch an EC2 Instance

### Objective

Launch an EC2 Linux instance and host a basic web page using Apache HTTP Server.

### Step 1: Open EC2

1. Sign in to the AWS Management Console.
2. Search for EC2.
3. Select **Launch Instance**.

### Step 2: Configure the Instance

- Instance name: `My-Web-Server`
- AMI: Amazon Linux
- Instance type: `t2.micro` or an eligible alternative
- Select or create a key pair.
- Configure the network settings.
- Allow HTTP traffic on port 80.

### Step 3: Add User Data

Use the following script in the Advanced Details section:

```bash
#!/bin/bash
dnf update -y
dnf install httpd -y
systemctl start httpd
systemctl enable httpd

echo "<h1>Welcome to Amazon EC2</h1>" > /var/www/html/index.html
```

### Step 4: Launch the Instance

Select **Launch Instance** and wait until the instance reaches the Running state.

### Step 5: Access the Web Server

1. Select the running EC2 instance.
2. Copy its public IPv4 address.
3. Open a browser.
4. Enter the public IP address.

Expected output:

```text
Welcome to Amazon EC2
```

## 9. Security and Cost Optimization

### Security Best Practices

- Allow only required ports in Security Groups.
- Avoid opening SSH or RDP access to the entire internet.
- Use IAM roles instead of storing AWS credentials on instances.
- Keep operating systems and applications updated.
- Monitor instance activity using Amazon CloudWatch.
- Use private subnets for resources that do not require direct internet access.

### Cost Optimization

- Stop unused instances when they are not required.
- Select instance types based on workload requirements.
- Use Auto Scaling for variable workloads.
- Consider Spot Instances for fault-tolerant applications.
- Monitor costs using AWS Cost Explorer and AWS Budgets.

## 10. Troubleshooting Common EC2 Issues

| Issue                      | Possible Cause                          | Solution                                              |
| -------------------------- | --------------------------------------- | ----------------------------------------------------- |
| Cannot connect through SSH | Port 22 is blocked                      | Verify inbound Security Group rules.                  |
| Website is not accessible  | HTTP port 80 is blocked                 | Allow HTTP traffic in the Security Group.             |
| Instance is unreachable    | Incorrect network configuration         | Check subnet, route table, and Internet Gateway.      |
| Instance is running slowly | Insufficient resources                  | Review CPU and memory utilization.                    |
| Instance launch fails      | Invalid configuration or capacity issue | Review launch configuration and AWS service messages. |
| User Data script fails     | Script error or package issue           | Check User Data execution logs.                       |

## 11. Best Practices

- Select the right instance type for the workload.
- Follow the principle of least privilege.
- Use IAM roles for instance permissions.
- Deploy production workloads across multiple Availability Zones when appropriate.
- Enable monitoring and logging.
- Use Auto Scaling for changing workloads.
- Apply regular security updates.
- Review resource utilization and costs regularly.

## Official AWS Documentation

- [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
- [EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
- [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Amazon Machine Images](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [EC2 User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)

---

<p align="center">
  <b>Amazon EC2 | AWS Compute Service</b>
</p>
