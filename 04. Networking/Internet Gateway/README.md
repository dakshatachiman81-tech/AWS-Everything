# Amazon Internet Gateway (IGW)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Internet_Gateway-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Networking-Public_Connectivity-232F3E?style=for-the-badge" />
</p>

## 1. Overview

**Amazon Internet Gateway (IGW)** is a horizontally scaled, redundant, and highly available VPC component that enables communication between resources in a Virtual Private Cloud (VPC) and the public internet.

It allows resources with appropriate public IP addressing and routing configuration to communicate with the internet.

## 2. Internet Gateway Architecture

```mermaid
flowchart TD
    A["Internet"] --> B["Internet Gateway"]
    B --> C["VPC Route Table"]
    C --> D["Public Subnet"]
    D --> E["EC2 Instance"]
    E --> F["Application"]

    style B fill:#FF9900,color:#fff
    style C fill:#232F3E,color:#fff
```

## 3. Key Features

| Feature                      | Description                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------ |
| Internet Connectivity        | Enables communication between a VPC and the public internet.                                     |
| High Availability            | Horizontally scaled and redundant AWS infrastructure.                                            |
| Managed Service              | AWS manages the underlying infrastructure.                                                       |
| IPv4 Support                 | Performs one-to-one NAT for instances with public IPv4 addresses.                                |
| IPv6 Support                 | Supports IPv6 internet connectivity without IPv4-style address translation.                      |
| VPC Integration              | Can be attached to a VPC.                                                                        |
| Route-Based Connectivity     | Uses route tables to direct internet-bound traffic.                                              |
| No Additional Gateway Charge | No separate hourly charge for an Internet Gateway; applicable data transfer charges still apply. |

## 4. Key Components

| Component           | Description                                     |
| ------------------- | ----------------------------------------------- |
| Internet Gateway    | Connects a VPC to the internet.                 |
| VPC                 | Provides an isolated virtual network.           |
| Public Subnet       | Subnet with a route to the Internet Gateway.    |
| Route Table         | Directs internet-bound traffic to the IGW.      |
| Public IPv4 Address | Enables IPv4 internet communication.            |
| Elastic IP          | Provides a static public IPv4 address.          |
| Security Group      | Controls inbound and outbound instance traffic. |
| Network ACL         | Controls inbound and outbound subnet traffic.   |

## 5. Internet Gateway Requirements

| Requirement    | Description                                                                        |
| -------------- | ---------------------------------------------------------------------------------- |
| VPC Attachment | Internet Gateway must be attached to a VPC.                                        |
| Route Table    | Public subnet must have a route to the IGW.                                        |
| Public IP      | Resource needs a public IPv4 address or Elastic IP for IPv4 internet connectivity. |
| Security Group | Must allow the required traffic.                                                   |
| Network ACL    | Must allow the required inbound and outbound traffic.                              |

## 6. How Internet Gateway Works

```mermaid
sequenceDiagram
    participant U as Internet User
    participant IGW as Internet Gateway
    participant RT as Route Table
    participant EC2 as Public EC2

    U->>IGW: Send Request
    IGW->>RT: Route Traffic
    RT->>EC2: Forward Request
    EC2-->>IGW: Application Response
    IGW-->>U: Return Response
```

1. An internet user sends a request to a public IP address.
2. The Internet Gateway handles the internet-facing communication.
3. VPC routing directs traffic to the destination subnet.
4. Security Groups and Network ACLs evaluate the traffic.
5. The EC2 instance processes the request.
6. The response is returned through the Internet Gateway.

## 7. Internet Gateway with Public and Private Subnets

```mermaid
flowchart TD
    A["Internet"] --> B["Internet Gateway"]

    subgraph VPC["Amazon VPC"]
        subgraph Public["Public Subnet"]
            C["EC2 Instance - Public IP"]
        end

        subgraph Private["Private Subnet"]
            D["EC2 Instance - Private IP"]
            E["NAT Gateway"]
        end

        C --> B
        D --> E
        E --> B
    end

    style B fill:#FF9900,color:#fff
    style E fill:#232F3E,color:#fff
```

- Public subnet resources can communicate directly with the internet when correctly configured.
- Private subnet resources use a NAT Gateway for outbound IPv4 internet connectivity.
- An Internet Gateway alone does not make a subnet public.
- Public and private subnet classification depends on route table configuration.

## 8. Hands-on: Create an Internet Gateway

1. Open AWS Management Console.
2. Search for **VPC**.
3. Select **Internet Gateways**.
4. Click **Create internet gateway**.
5. Enter an Internet Gateway name.
6. Click **Create internet gateway**.
7. Select the created Internet Gateway.
8. Click **Actions → Attach to VPC**.
9. Select your VPC.
10. Click **Attach internet gateway**.
11. Open **Route Tables**.
12. Select the public subnet route table.
13. Add a route:
    - Destination: `0.0.0.0/0`
    - Target: Internet Gateway ID.
14. For IPv6 internet routing, configure `::/0` to the IGW where required.
15. Save the route table.

## 9. Security and Best Practices

- Use public IP addresses only for resources that require internet access.
- Keep application and database servers in private subnets where possible.
- Configure Security Groups with least-privilege access.
- Use Network ACLs as an additional subnet-level security layer.
- Monitor network traffic using VPC Flow Logs.
- Use NAT Gateways for private subnet outbound IPv4 connectivity.
- Avoid exposing sensitive workloads directly to the internet.
- Review IPv4 and IPv6 routing configurations.

## 10. Common Issues and Troubleshooting

| Issue                     | Possible Cause                 | Resolution                                |
| ------------------------- | ------------------------------ | ----------------------------------------- |
| EC2 not reachable         | Missing public IP              | Assign a public IP or Elastic IP.         |
| Internet not working      | Missing IGW route              | Check route table configuration.          |
| IGW not working           | Not attached to VPC            | Attach IGW to the correct VPC.            |
| Connection timeout        | Security Group restriction     | Verify inbound and outbound rules.        |
| Traffic blocked           | Network ACL rules              | Review NACL rules.                        |
| Instance not accessible   | Incorrect subnet configuration | Verify subnet route table association.    |
| IPv6 connectivity failure | Missing IPv6 route             | Verify `::/0` routing and security rules. |

## 11. Official AWS Documentation

- [Internet Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [Amazon VPC](https://aws.amazon.com/vpc/)
- [Amazon VPC Pricing](https://aws.amazon.com/vpc/pricing/)

---

<p align="center"><b>Amazon Internet Gateway – Connecting VPCs to the Internet</b></p>
