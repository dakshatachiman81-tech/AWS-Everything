# AWS Application Load Balancer (ALB) with EC2 Instances

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/AWS-Application%20Load%20Balancer-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white](https://img.shields.io/badge/AWS-Application%20Load%20Balancer-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/EC2-Compute-orange?style=for-the-badge&logo=amazonec2&logoColor=white](https://img.shields.io/badge/EC2-Compute-orange?style=for-the-badge&logo=amazonec2&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/HTTP-Port%2080-blue?style=for-the-badge](https://img.shields.io/badge/HTTP-Port%2080-blue?style=for-the-badge)" />
\</p>

## Project Overview

This project demonstrates how to configure an **AWS Application Load Balancer (ALB)** to distribute incoming HTTP traffic across multiple EC2 instances using two separate target groups.

An Application Load Balancer operates at Layer 7 (Application Layer) and supports intelligent traffic routing based on request information, including hostnames and URL paths.

The project covers EC2 instance creation, security group configuration, target group registration, ALB creation, listener configuration, and routing rules.

## 1. Project Architecture

```mermaid
flowchart TD
    A[Internet / Users] --> B[Application Load Balancer]
    B --> C[HTTP Listener - Port 80]
    C --> D{Listener Rules}
    D -->|Rule 1| E[Target Group 1]
    D -->|Rule 2| F[Target Group 2]
    E --> G[EC2 Instance 1]
    F --> H[EC2 Instance 2]
    G --> I[Web Application 1]
    H --> J[Web Application 2]
```

## 2. AWS Services Used

| AWS Service               | Purpose                                       |
| ------------------------- | --------------------------------------------- |
| Amazon EC2                | Hosts web applications                        |
| Application Load Balancer | Distributes incoming HTTP traffic             |
| Target Groups             | Group EC2 instances for traffic routing       |
| Security Groups           | Control inbound and outbound traffic          |
| Listener                  | Accepts incoming HTTP requests                |
| Listener Rules            | Forward requests to appropriate target groups |

## 3. Create EC2 Instances

Create two EC2 instances to host separate web applications.

**Instance Configuration:**

| Configuration    | Value                                     |
| ---------------- | ----------------------------------------- |
| Instance 1       | EC2-Web-Server-1                          |
| Instance 2       | EC2-Web-Server-2                          |
| Operating System | Amazon Linux                              |
| Instance Type    | t2.micro / eligible free-tier alternative |
| Protocol         | HTTP                                      |
| Application Port | 80                                        |

Install and configure a web server such as Apache on both instances.

Each instance should display a different web page to identify which server is responding to requests.

**Example output:**

- EC2 Instance 1: Welcome to Web Server 1
- EC2 Instance 2: Welcome to Web Server 2

## 4. Configure EC2 Security Group

Attach a security group to the EC2 instances.

**Inbound Rules:**

| Type | Protocol | Port | Source    |
| ---- | -------- | ---- | --------- |
| HTTP | TCP      | 80   | 0.0.0.0/0 |
| SSH  | TCP      | 22   | My IP     |

> Security Recommendation: For production environments, allow HTTP traffic from the ALB security group instead of exposing EC2 instances directly to the internet.

## 5. Create Target Groups

Create two separate target groups to register the EC2 instances.

### Target Group 1

| Configuration         | Value           |
| --------------------- | --------------- |
| Target Group Name     | TG-Web-Server-1 |
| Target Type           | Instances       |
| Protocol              | HTTP            |
| Port                  | 80              |
| Health Check Protocol | HTTP            |
| Health Check Path     | /               |

Register EC2-Web-Server-1.

### Target Group 2

| Configuration         | Value           |
| --------------------- | --------------- |
| Target Group Name     | TG-Web-Server-2 |
| Target Type           | Instances       |
| Protocol              | HTTP            |
| Port                  | 80              |
| Health Check Protocol | HTTP            |
| Health Check Path     | /               |

Register EC2-Web-Server-2.

**Target Health**

After registration, verify that both targets show a healthy status.

## 6. Create Application Load Balancer

Navigate to EC2 → Load Balancers → Create Load Balancer.

Select **Application Load Balancer**.

**Configuration:**

| Configuration      | Value                   |
| ------------------ | ----------------------- |
| Load Balancer Name | ALB-Web-Application     |
| Scheme             | Internet-facing         |
| IP Address Type    | IPv4                    |
| Listener           | HTTP                    |
| Port               | 80                      |
| VPC                | Select your VPC         |
| Availability Zones | Select at least two AZs |
| Security Group     | ALB-Security-Group      |

The ALB security group should allow inbound HTTP traffic on port 80 from the internet.

Configure the ALB to use the two previously created target groups through its listener rules.

## 7. Configure Listener Rules

Configure listener rules to forward incoming requests to the appropriate target groups.

**Example routing configuration:**

| Priority | Path Pattern       | Action                          |
| -------- | ------------------ | ------------------------------- |
| 1        | /app1/\*           | Forward to TG-Web-Server-1      |
| 2        | /app2/\*           | Forward to TG-Web-Server-2      |
| Default  | All other requests | Forward to default target group |

This enables path-based routing through a single Application Load Balancer.

For example:

- `http://ALB-DNS/app1/` → Web Server 1
- `http://ALB-DNS/app2/` → Web Server 2

Make sure the web applications serve the configured paths.

## 8. Traffic Flow

```mermaid
sequenceDiagram
    participant U as User
    participant ALB as Application Load Balancer
    participant L as Listener
    participant TG as Target Group
    participant EC2 as EC2 Instance

    U->>ALB: HTTP Request
    ALB->>L: Receive Request
    L->>TG: Evaluate Routing Rule
    TG->>EC2: Forward Request
    EC2-->>U: HTTP Response
```

## 9. Project Validation and Testing

After completing the configuration, perform the following checks:

1. Verify that the ALB state is Active.
2. Verify that both target groups are created successfully.
3. Check that registered EC2 instances are Healthy.
4. Verify that listener rules are configured correctly.
5. Copy the ALB DNS name.
6. Access the application using the ALB DNS name and configured paths.
7. Verify that each request reaches the expected web server.

**Expected Results:**

| Test                        | Expected Result       |
| --------------------------- | --------------------- |
| Access `/app1/`             | Web Server 1 response |
| Access `/app2/`             | Web Server 2 response |
| Target Group 1 health check | Healthy               |
| Target Group 2 health check | Healthy               |
| ALB status                  | Active                |

## 10. Security Best Practices

- Use separate security groups for ALB and EC2 instances.
- Allow inbound HTTP/HTTPS traffic through the ALB.
- Restrict EC2 inbound application traffic to the ALB security group.
- Restrict SSH access to trusted IP addresses.
- Use HTTPS with an SSL/TLS certificate through AWS Certificate Manager.
- Enable ALB access logs for traffic analysis.
- Monitor ALB metrics using Amazon CloudWatch.
- Deploy EC2 instances across multiple Availability Zones for high availability.

## 11. Troubleshooting

| Issue                   | Possible Cause                 | Solution                                  |
| ----------------------- | ------------------------------ | ----------------------------------------- |
| Target Unhealthy        | Incorrect health check path    | Verify application health endpoint        |
| ALB Not Accessible      | Incorrect security group       | Check ALB inbound rules                   |
| 502 Bad Gateway         | Backend application issue      | Check web server and target connectivity  |
| 503 Service Unavailable | No healthy registered targets  | Verify target health                      |
| Incorrect Routing       | Listener rule misconfiguration | Check path patterns and priorities        |
| Connection Timeout      | Network configuration issue    | Verify security groups, NACLs and routing |

## 12. Key Learnings

Through this project, I gained practical knowledge of:

- Creating and configuring EC2 instances.
- Configuring security groups and inbound rules.
- Creating and registering multiple target groups.
- Deploying an Application Load Balancer.
- Configuring HTTP listeners and listener rules.
- Implementing path-based routing.
- Understanding ALB health checks.
- Testing application availability through ALB DNS.
- Understanding high availability and traffic distribution.

## 13. AWS Documentation

- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Create an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html)
- [Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)
- [Listener Rules](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-update-rules.html)
- [EC2 Security Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)

---

\<p align="center"> \<b> AWS Cloud & DevOps Hands-on Project \</b> \<br/> Learning | Implementing | Automating | Improving \</p>
