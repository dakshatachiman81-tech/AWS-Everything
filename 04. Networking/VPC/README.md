# Amazon VPC (Virtual Private Cloud)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-VPC-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Networking-Cloud-232F3E?style=for-the-badge" />
</p>

## 1. Overview

**Amazon VPC** is a logically isolated virtual network within AWS where you can launch and manage AWS resources.

It allows you to control IP address ranges, subnets, routing, network connectivity, and security.

## 2. VPC Architecture

```mermaid
flowchart TD
    A["AWS Region"] --> B["Amazon VPC - 10.0.0.0/16"]

    B --> C["Availability Zone 1"]
    B --> D["Availability Zone 2"]

    C --> E["Public Subnet"]
    C --> F["Private Subnet"]

    D --> G["Public Subnet"]
    D --> H["Private Subnet"]

    E --> I["Application Load Balancer"]
    F --> J["Private EC2 Instance"]
    G --> K["NAT Gateway"]
    H --> L["Private Application"]

    style B fill:#FF9900,color:#fff
    style E fill:#D5F5E3,color:#232F3E
    style F fill:#D6EAF8,color:#232F3E
```

## 3. Key Components

| Component              | Description                                                                     |
| ---------------------- | ------------------------------------------------------------------------------- |
| VPC                    | Isolated virtual network in AWS.                                                |
| Subnet                 | Divides a VPC IP range into smaller networks.                                   |
| Route Table            | Controls network traffic routing.                                               |
| Internet Gateway (IGW) | Enables internet connectivity for eligible VPC resources.                       |
| NAT Gateway            | Allows private subnet resources to initiate outbound IPv4 internet connections. |
| Security Group         | Stateful virtual firewall for network interfaces.                               |
| Network ACL            | Stateless firewall applied at subnet level.                                     |
| VPC Peering            | Connects two VPCs privately.                                                    |
| VPC Endpoint           | Provides private connectivity to supported AWS services.                        |

## 4. Public vs Private Subnet

| Feature          | Public Subnet                                   | Private Subnet                               |
| ---------------- | ----------------------------------------------- | -------------------------------------------- |
| Route to IGW     | Yes                                             | No direct route                              |
| Internet Access  | Possible with appropriate routing and public IP | Through NAT or other configured connectivity |
| Public IP        | Required for direct IPv4 internet communication | Not required                                 |
| Common Resources | Public Load Balancer, Bastion Host              | Application Servers, Databases               |

## 5. VPC Traffic Flow

```mermaid
flowchart TD
    A["Internet"] --> B["Internet Gateway"]
    B --> C["Public Subnet"]
    C --> D["Application Load Balancer"]
    D --> E["Private Subnet"]
    E --> F["Application EC2"]
    F --> G["NAT Gateway"]
    G --> B

    style B fill:#FF9900,color:#fff
    style E fill:#D6EAF8,color:#232F3E
```

**Note:** The NAT Gateway provides outbound IPv4 internet access for private subnet resources. Internet-bound return traffic is allowed, but unsolicited inbound internet connections are not.

## 6. Important Networking Concepts

| Concept       | Description                                                           |
| ------------- | --------------------------------------------------------------------- |
| CIDR          | Defines an IP address range, such as `10.0.0.0/16`.                   |
| Route         | Determines where network traffic is directed.                         |
| DNS           | Resolves domain names into IP addresses.                              |
| Elastic IP    | Static public IPv4 address allocated to your AWS account.             |
| ENI           | Elastic Network Interface attached to an instance.                    |
| VPC Flow Logs | Captures information about IP traffic to and from network interfaces. |

## 7. VPC Connectivity Options

- **VPC Peering:** Connects two VPCs privately.
- **Transit Gateway:** Connects multiple VPCs and on-premises networks.
- **Site-to-Site VPN:** Establishes encrypted connectivity between AWS and on-premises networks.
- **AWS Direct Connect:** Provides dedicated network connectivity to AWS.
- **VPC Endpoints:** Connects to supported AWS services without requiring internet access.

## 8. Hands-on: Create a VPC

1. Open AWS Management Console.
2. Search for **VPC**.
3. Select **Create VPC**.
4. Choose VPC only.
5. Enter the VPC name and IPv4 CIDR, for example `10.0.0.0/16`.
6. Create public and private subnets in different Availability Zones.
7. Create and attach an Internet Gateway.
8. Configure route tables.
9. Create a NAT Gateway if private subnet resources require outbound IPv4 internet access.
10. Configure Security Groups and Network ACLs.

## 9. Security Best Practices

- Use private subnets for application and database resources where appropriate.
- Apply least-privilege Security Group rules.
- Restrict Network ACL rules to required traffic.
- Avoid unnecessary public IP assignments.
- Enable VPC Flow Logs.
- Use VPC Endpoints for supported private AWS service connectivity.
- Monitor network traffic and routing configurations.

## 10. Common Issues and Troubleshooting

| Issue                              | Possible Cause                         | Resolution                                  |
| ---------------------------------- | -------------------------------------- | ------------------------------------------- |
| EC2 cannot access internet         | Missing route or IGW configuration     | Check route table and public IP.            |
| Private EC2 cannot access internet | NAT Gateway or route issue             | Verify NAT Gateway and private route table. |
| SSH connection failure             | Incorrect Security Group rules         | Verify inbound rules and network access.    |
| VPC Peering not working            | Missing routes or overlapping CIDRs    | Check CIDR ranges and both route tables.    |
| DNS resolution failure             | DNS settings or resolver configuration | Verify VPC DNS attributes.                  |

## 11. Official AWS Documentation

- [Amazon VPC](https://aws.amazon.com/vpc/)
- [VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC Pricing](https://aws.amazon.com/vpc/pricing/)
- [VPC Networking](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

---

<p align="center"><b>Amazon VPC – Secure and Scalable Cloud Networking</b></p>
