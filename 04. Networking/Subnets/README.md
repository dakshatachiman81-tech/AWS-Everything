# AWS Subnets

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Subnets-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/VPC-Networking-232F3E?style=for-the-badge" />
</p>

## 1. Overview

An **AWS Subnet** is a range of IP addresses within an Amazon VPC.

Subnets divide a VPC into smaller network segments, allowing resources to be organized based on security, availability, and network requirements.

Each subnet belongs to exactly one Availability Zone.

## 2. Subnet Architecture

```mermaid
flowchart TD
    A["AWS Region"] --> B["VPC - 10.0.0.0/16"]

    B --> C["Availability Zone 1"]
    B --> D["Availability Zone 2"]

    C --> E["Public Subnet - 10.0.1.0/24"]
    C --> F["Private Subnet - 10.0.2.0/24"]

    D --> G["Public Subnet - 10.0.3.0/24"]
    D --> H["Private Subnet - 10.0.4.0/24"]

    E --> I["Public Load Balancer"]
    F --> J["Application Server"]
    G --> K["NAT Gateway"]
    H --> L["Database Server"]

    style B fill:#FF9900,color:#fff
    style E fill:#D5F5E3,color:#232F3E
    style F fill:#D6EAF8,color:#232F3E
```

## 3. Types of Subnets

| Type           | Description                                          | Common Resources               |
| -------------- | ---------------------------------------------------- | ------------------------------ |
| Public Subnet  | Has a route to an Internet Gateway.                  | Load Balancers, Bastion Hosts  |
| Private Subnet | Does not have a direct route to an Internet Gateway. | Application Servers, Databases |

**Important:** A route to an Internet Gateway alone does not provide direct internet connectivity. For IPv4 internet communication, a resource generally also needs a public IPv4 address.

## 4. Public vs Private Subnet

| Feature                | Public Subnet                                | Private Subnet                               |
| ---------------------- | -------------------------------------------- | -------------------------------------------- |
| Internet Gateway Route | Yes                                          | No direct route                              |
| Direct Internet Access | Possible with public IP                      | No                                           |
| NAT Gateway            | Not required for inbound connectivity        | Used for outbound IPv4 internet access       |
| Security               | Controlled through Security Groups and NACLs | Controlled through Security Groups and NACLs |
| Example                | Public-facing web tier                       | Application and database tier                |

## 5. Subnet CIDR Example

Consider a VPC with CIDR `10.0.0.0/16`.

It can be divided into smaller subnet ranges:

| Subnet           | CIDR Block  | Available IPv4 Addresses\* |
| ---------------- | ----------- | -------------------------: |
| Public Subnet 1  | 10.0.1.0/24 |                        251 |
| Private Subnet 1 | 10.0.2.0/24 |                        251 |
| Public Subnet 2  | 10.0.3.0/24 |                        251 |
| Private Subnet 2 | 10.0.4.0/24 |                        251 |

<text color="secondary" size="xs">\*AWS reserves five IPv4 addresses in each subnet.</text>

## 6. How Subnets Work

```mermaid
flowchart TD
    A["VPC CIDR: 10.0.0.0/16"] --> B["Create Subnets"]
    B --> C["Public Subnet"]
    B --> D["Private Subnet"]

    C --> E["Route Table with IGW Route"]
    D --> F["Private Route Table"]

    E --> G["Internet-facing Resources"]
    F --> H["Internal Resources"]

    style A fill:#FF9900,color:#fff
```

## 7. Hands-on: Create a Subnet

1. Open AWS Management Console.
2. Search for **VPC**.
3. Select **Subnets**.
4. Click **Create subnet**.
5. Select the VPC.
6. Enter a subnet name.
7. Choose an Availability Zone.
8. Enter the subnet CIDR, for example `10.0.1.0/24`.
9. Create the subnet.
10. Associate the appropriate route table.

For a public subnet, configure a route to an Internet Gateway. For a private subnet, configure routing according to its connectivity requirements.

## 8. Security and Best Practices

- Use separate public and private subnets.
- Deploy resources across multiple Availability Zones for high availability.
- Avoid overlapping CIDR ranges.
- Keep databases in private subnets where appropriate.
- Restrict inbound and outbound traffic.
- Associate the correct route tables.
- Enable VPC Flow Logs for network visibility.
- Plan subnet CIDR ranges to allow future expansion.

## 9. Common Issues and Troubleshooting

| Issue                                   | Possible Cause                      | Resolution                       |
| --------------------------------------- | ----------------------------------- | -------------------------------- |
| Instance cannot access internet         | Missing IGW route or public IP      | Check routing and IP assignment. |
| Private instance cannot access internet | NAT Gateway or route issue          | Verify NAT and route table.      |
| Resource cannot communicate             | Security Group or NACL restrictions | Review network rules.            |
| Subnet creation fails                   | CIDR overlaps with existing subnet  | Choose a non-overlapping range.  |
| Resource cannot launch                  | Insufficient available IP addresses | Review subnet address capacity.  |

## 10. Official AWS Documentation

- [Amazon VPC Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [Subnet Basics](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html)
- [VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

---

<p align="center"><b>AWS Subnets – Network Segmentation and Resource Isolation</b></p>
