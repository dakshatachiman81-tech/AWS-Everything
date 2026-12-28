# Amazon Route 53

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Route_53-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/DNS-Management-232F3E?style=for-the-badge" />
</p>

## 1. Overview

**Amazon Route 53** is a highly available and scalable Domain Name System (DNS) web service.

It translates domain names into IP addresses and routes user requests to applications running on AWS or external infrastructure.

## 2. Route 53 Architecture

```mermaid
flowchart TD
    A["User / Browser"] --> B["Domain Name"]
    B --> C["Amazon Route 53"]
    C --> D["DNS Query"]
    D --> E["DNS Records"]
    E --> F["Application Load Balancer"]
    F --> G["EC2 / Application"]

    style C fill:#FF9900,color:#fff
    style F fill:#232F3E,color:#fff
```

## 3. Key Components

| Component           | Description                                      |
| ------------------- | ------------------------------------------------ |
| Domain Registration | Registers and manages domain names.              |
| Hosted Zone         | Container for DNS records of a domain.           |
| DNS Records         | Define how domain queries are answered.          |
| Health Checks       | Monitor endpoint health.                         |
| Routing Policies    | Control how DNS queries are routed.              |
| Resolver            | Enables DNS resolution between networks and AWS. |

## 4. DNS Record Types

| Record | Description                                                      |
| ------ | ---------------------------------------------------------------- |
| A      | Maps a domain to an IPv4 address.                                |
| AAAA   | Maps a domain to an IPv6 address.                                |
| CNAME  | Maps one domain name to another.                                 |
| MX     | Defines mail servers for a domain.                               |
| TXT    | Stores text information, commonly used for verification.         |
| NS     | Identifies authoritative name servers.                           |
| SOA    | Contains authoritative DNS zone information.                     |
| Alias  | AWS-specific record type that points to supported AWS resources. |

## 5. Route 53 Routing Policies

| Routing Policy    | Description                                                       |
| ----------------- | ----------------------------------------------------------------- |
| Simple            | Routes traffic to a single resource or a set of records.          |
| Weighted          | Distributes traffic based on assigned weights.                    |
| Latency-based     | Routes users to the AWS Region with the lowest measured latency.  |
| Failover          | Routes traffic to primary or secondary resources based on health. |
| Geolocation       | Routes traffic based on the user's geographic location.           |
| Geoproximity      | Routes traffic based on geographic location and configured bias.  |
| Multivalue Answer | Returns multiple healthy record values.                           |

## 6. How Route 53 Works

```mermaid
sequenceDiagram
    participant U as User
    participant D as DNS Resolver
    participant R as Route 53
    participant A as Application

    U->>D: Request example.com
    D->>R: DNS Query
    R-->>D: Return DNS Answer
    D-->>U: Return IP / Target
    U->>A: Connect to Application
    A-->>U: Application Response
```

## 7. Route 53 with Application Load Balancer

```mermaid
flowchart TD
    A["User"] --> B["Domain: example.com"]
    B --> C["Amazon Route 53"]
    C --> D["Alias Record"]
    D --> E["Application Load Balancer"]
    E --> F["EC2 Instance 1"]
    E --> G["EC2 Instance 2"]

    style C fill:#FF9900,color:#fff
    style E fill:#232F3E,color:#fff
```

Route 53 can use an Alias record to route a domain to an Application Load Balancer without requiring the ALB's IP address.

## 8. Hands-on: Create a Hosted Zone

1. Open AWS Management Console.
2. Search for **Route 53**.
3. Select **Hosted zones**.
4. Click **Create hosted zone**.
5. Enter your domain name.
6. Select Public or Private hosted zone.
7. Create the hosted zone.
8. Add the required DNS records.
9. For a registered external domain, update its registrar name servers to the Route 53 hosted zone's assigned name servers.

## 9. Security and Best Practices

- Use appropriate DNS record types.
- Configure health checks for supported endpoints.
- Use failover routing for disaster recovery.
- Enable DNSSEC where appropriate.
- Restrict access through IAM policies.
- Use Alias records for supported AWS resources.
- Monitor DNS query activity where required.

## 10. Common Issues and Troubleshooting

| Issue                   | Possible Cause                   | Resolution                                      |
| ----------------------- | -------------------------------- | ----------------------------------------------- |
| Domain not resolving    | Incorrect DNS records            | Verify record configuration.                    |
| Website unavailable     | Incorrect ALB or endpoint target | Check DNS target and application health.        |
| DNS changes not visible | DNS caching and TTL              | Allow for caching and propagation.              |
| Domain not connected    | Incorrect name servers           | Verify registrar name server settings.          |
| Failover not working    | Health check configuration issue | Review health check status and routing records. |

## 11. Official AWS Documentation

- [Amazon Route 53](https://aws.amazon.com/route53/)
- [Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Route 53 Pricing](https://aws.amazon.com/route53/pricing/)

---

<p align="center"><b>Amazon Route 53 – Scalable DNS and Traffic Routing</b></p>
