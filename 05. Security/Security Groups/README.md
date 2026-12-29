# AWS Security Groups

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Security%20Groups-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

## Overview

Security Groups are virtual firewalls associated with AWS resources such as EC2 instances and network interfaces.

They control inbound and outbound network traffic using security rules.

Security Groups are **stateful**, meaning return traffic is automatically allowed when the initiating traffic is permitted.

## 1. Security Group Architecture

```mermaid
flowchart TD
    A[Internet] --> B[VPC]
    B --> C[Security Group]
    C --> D[EC2 Instance]
    D --> E[Application]

    C --> F[Inbound Rules]
    C --> G[Outbound Rules]

    style C fill:#FF9900,color:#fff
```

## 2. Key Security Group Components

| Component         | Description                              |
| ----------------- | ---------------------------------------- |
| Inbound Rules     | Control incoming network connections.    |
| Outbound Rules    | Control outgoing network connections.    |
| Protocol          | TCP, UDP, ICMP, etc.                     |
| Port Range        | Specifies permitted ports.               |
| Source            | Defines allowed inbound traffic sources. |
| Destination       | Defines permitted outbound destinations. |
| Security Group ID | Unique identifier of the security group. |

## 3. Example Security Group Rules

| Type       | Protocol | Port | Source         | Purpose                   |
| ---------- | -------- | ---- | -------------- | ------------------------- |
| SSH        | TCP      | 22   | Admin IP       | Linux administration      |
| HTTP       | TCP      | 80   | 0.0.0.0/0      | Web application           |
| HTTPS      | TCP      | 443  | 0.0.0.0/0      | Secure web traffic        |
| Custom TCP | TCP      | 8080 | Application SG | Application communication |

## 4. Security Group Traffic Flow

```mermaid
flowchart TD
    A[Incoming Request] --> B[Security Group]
    B --> C{Inbound Rule Match?}
    C -->|Yes| D[Allow Traffic]
    C -->|No| E[Block Traffic]
    D --> F[EC2 Application]
    F --> G[Response]
    G --> H[Automatically Allowed Return Traffic]

    style D fill:#228B22,color:#fff
    style E fill:#D9534F,color:#fff
```

## 5. Hands-on Implementation

1. Open EC2 or VPC Console.
2. Navigate to Security Groups.
3. Click Create security group.
4. Enter the security group name.
5. Select the required VPC.
6. Configure inbound rules.
7. Configure outbound rules.
8. Add appropriate source or destination restrictions.
9. Create the security group.
10. Attach it to the required EC2 instance or network interface.
11. Verify application connectivity.

## 6. Security Group Best Practices

- Avoid opening SSH (22) and RDP (3389) to the entire internet.
- Allow only required ports.
- Use another security group as the source where appropriate.
- Apply least-privilege network access.
- Review unused rules regularly.
- Use separate security groups for different application tiers.

## 7. Security Group vs Network ACL

| Feature         | Security Group               | Network ACL                |
| --------------- | ---------------------------- | -------------------------- |
| Security Level  | Instance / Network Interface | Subnet                     |
| Stateful        | Yes                          | No                         |
| Rules           | Allow only                   | Allow and Deny             |
| Rule Evaluation | All applicable rules         | First matching rule        |
| Association     | Network interface            | Subnet                     |
| Return Traffic  | Automatically allowed        | Must be explicitly allowed |

## 8. Common Troubleshooting

| Issue                         | Resolution                           |
| ----------------------------- | ------------------------------------ |
| SSH Not Working               | Check inbound port 22.               |
| Website Not Accessible        | Verify HTTP/HTTPS rules.             |
| Application Port Blocked      | Allow the required application port. |
| Outbound Failure              | Review outbound rules.               |
| Access From Another EC2 Fails | Verify source security group rules.  |

## 9. Official Documentation

[AWS Security Groups Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)

<p align="center">
  <b>Control Network Access • Protect EC2 • Secure Applications</b>
</p>
