# AWS Elastic Load Balancing (ELB)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Elastic_Load_Balancing-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Networking-Traffic_Distribution-232F3E?style=for-the-badge" />
</p>

## 1. Overview

**Elastic Load Balancing (ELB)** is an AWS service that automatically distributes incoming application traffic across multiple targets, such as EC2 instances, containers, IP addresses, and supported AWS services.

It improves application availability, scalability, and fault tolerance by distributing traffic across multiple Availability Zones.

## 2. Elastic Load Balancing Architecture

```mermaid
flowchart TD
    A["Users"] --> B["Elastic Load Balancer"]

    B --> C["Availability Zone 1"]
    B --> D["Availability Zone 2"]

    C --> E["EC2 Instance 1"]
    C --> F["EC2 Instance 2"]

    D --> G["EC2 Instance 3"]
    D --> H["EC2 Instance 4"]

    style B fill:#FF9900,color:#fff
    style C fill:#232F3E,color:#fff
    style D fill:#232F3E,color:#fff
```

## 3. Key Features

| Feature                  | Description                                                                               |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| Traffic Distribution     | Automatically distributes incoming traffic across registered targets.                     |
| High Availability        | Supports deployment across multiple Availability Zones.                                   |
| Health Checks            | Monitors target health and routes traffic to healthy targets.                             |
| Automatic Scaling        | Load balancer capacity adjusts to traffic demands.                                        |
| SSL/TLS Termination      | Supports encrypted connections and certificate management.                                |
| Session Stickiness       | Supports routing requests from a client to the same target when configured and supported. |
| Path-Based Routing       | ALB supports routing based on URL paths.                                                  |
| Host-Based Routing       | ALB supports routing based on hostnames.                                                  |
| Monitoring               | Integrates with Amazon CloudWatch.                                                        |
| Access Logging           | Supports access logs for supported load balancer types.                                   |
| Auto Scaling Integration | Works with EC2 Auto Scaling Groups.                                                       |
| Container Integration    | Supports application traffic distribution to container workloads.                         |

## 4. Key Components

| Component           | Description                                                                  |
| ------------------- | ---------------------------------------------------------------------------- |
| Load Balancer       | Distributes incoming traffic across registered targets.                      |
| Listener            | Checks for connection requests using configured protocols and ports.         |
| Listener Rules      | Define how requests are forwarded, redirected, or handled.                   |
| Target Group        | Logical group of registered targets receiving traffic.                       |
| Targets             | EC2 instances, IP addresses, Lambda functions, or other supported resources. |
| Health Checks       | Monitor the health of registered targets.                                    |
| Availability Zones  | Provide infrastructure-level availability and fault tolerance.               |
| SSL/TLS Certificate | Enables secure HTTPS connections.                                            |

## 5. Types of Elastic Load Balancers

| Load Balancer                   | Description                                                                         | OSI Layer   |
| ------------------------------- | ----------------------------------------------------------------------------------- | ----------- |
| Application Load Balancer (ALB) | Handles HTTP/HTTPS traffic and supports content-based routing.                      | Layer 7     |
| Network Load Balancer (NLB)     | Handles high-performance TCP, UDP, and TLS traffic.                                 | Layer 4     |
| Gateway Load Balancer (GWLB)    | Distributes traffic to virtual network appliances.                                  | Layer 3     |
| Classic Load Balancer (CLB)     | Legacy load balancer supporting basic application and network traffic distribution. | Layer 4 / 7 |

## 6. How Elastic Load Balancing Works

```mermaid
sequenceDiagram
    participant U as User
    participant LB as Load Balancer
    participant TG as Target Group
    participant EC2 as EC2 Instance

    U->>LB: Application Request
    LB->>TG: Check Healthy Targets
    TG-->>LB: Return Healthy Targets
    LB->>EC2: Forward Request
    EC2-->>LB: Application Response
    LB-->>U: Return Response
```

1. A user sends an application request.
2. The Load Balancer receives the request through a configured listener.
3. The Load Balancer evaluates listener rules.
4. It selects a healthy registered target.
5. The target processes the request.
6. The response is returned to the user through the Load Balancer.

## 7. Application Load Balancer with Auto Scaling Group

```mermaid
flowchart TD
    A["Users"] --> B["Application Load Balancer"]

    B --> C["Target Group"]

    C --> D["EC2 Instance 1"]
    C --> E["EC2 Instance 2"]
    C --> F["EC2 Instance 3"]

    G["Auto Scaling Group"] -.-> D
    G -.-> E
    G -.-> F

    style B fill:#FF9900,color:#fff
    style C fill:#232F3E,color:#fff
    style G fill:#FF9900,color:#fff
```

- ALB distributes incoming HTTP/HTTPS requests.
- Target Groups contain registered EC2 instances.
- Health checks identify healthy and unhealthy targets.
- Auto Scaling Group automatically adjusts EC2 capacity based on configured scaling policies.
- New instances can automatically register with the Target Group.
- Unhealthy targets are removed from normal traffic routing until they recover.

## 8. Comparison: ALB vs NLB vs GWLB

| Feature      | ALB                    | NLB                              | GWLB                      |
| ------------ | ---------------------- | -------------------------------- | ------------------------- |
| OSI Layer    | Layer 7                | Layer 4                          | Layer 3                   |
| Traffic      | HTTP/HTTPS             | TCP/UDP/TLS                      | IP traffic                |
| Routing      | Host/path-based        | Network-level                    | Appliance-based           |
| Performance  | Application-aware      | High-performance network traffic | Network appliance traffic |
| Use Case     | Web applications       | High-performance networking      | Security appliances       |
| Target Types | Instances, IPs, Lambda | Instances, IPs, ALB              | Instances, IPs            |

## 9. Hands-on: Create an Application Load Balancer

1. Open AWS Management Console.
2. Search for **EC2**.
3. Select **Load Balancers**.
4. Click **Create Load Balancer**.
5. Select **Application Load Balancer**.
6. Enter a Load Balancer name.
7. Select Internet-facing or Internal.
8. Select the required VPC.
9. Select at least two Availability Zones and subnets.
10. Configure Security Groups.
11. Create or select a Target Group.
12. Register EC2 instances.
13. Configure the HTTP/HTTPS listener.
14. Configure listener rules if required.
15. Create the Load Balancer.
16. Wait until its state becomes Active.
17. Verify target health under Target Groups.
18. Test application access using the Load Balancer DNS name.

## 10. Security and Best Practices

- Deploy load balancers across multiple Availability Zones.
- Configure appropriate health checks.
- Use HTTPS listeners with valid SSL/TLS certificates.
- Use AWS Certificate Manager (ACM) for certificate management.
- Restrict access using appropriate Security Groups.
- Use AWS WAF with supported Application Load Balancers.
- Enable access logs for monitoring and troubleshooting.
- Use Auto Scaling Groups for dynamic application capacity.
- Monitor load balancer metrics through Amazon CloudWatch.
- Apply appropriate listener rules and routing configurations.
- Avoid exposing backend instances directly to the internet unnecessarily.

## 11. Common Issues and Troubleshooting

| Issue                       | Possible Cause                      | Resolution                                       |
| --------------------------- | ----------------------------------- | ------------------------------------------------ |
| Target unhealthy            | Application or health check failure | Verify health check path and application status. |
| HTTP 502 error              | Backend connection failure          | Check target application and connectivity.       |
| HTTP 503 error              | No healthy registered targets       | Verify Target Group health.                      |
| HTTP 504 error              | Backend response timeout            | Investigate application response time.           |
| Load balancer not reachable | Security Group restriction          | Verify listener and subnet security rules.       |
| Traffic not distributed     | Incorrect listener rules            | Review listener and Target Group configuration.  |
| SSL error                   | Incorrect certificate configuration | Verify ACM certificate and HTTPS listener.       |
| Target registration failure | Incorrect target configuration      | Check VPC, target port, and registration status. |

## 12. Official AWS Documentation

- [Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing/)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Gateway Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html)
- [Elastic Load Balancing Pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)

---

<p align="center"><b>AWS Elastic Load Balancing – Scalable and Highly Available Traffic Distribution</b></p>
