# AWS Secure VPC Architecture Project

## Overview

This project demonstrates the implementation of a **secure and isolated AWS VPC architecture** using public and private subnets, an Internet Gateway, NAT Gateway, Bastion Host, Security Groups, and private MariaDB EC2 instances.

The architecture provides controlled internet connectivity, secure administrative access to private instances, and network-level isolation.

### Project Objectives

- Create a custom AWS VPC with CIDR `10.0.0.0/16`.
- Configure public and private subnets across two Availability Zones.
- Enable internet connectivity using an Internet Gateway.
- Configure private subnet outbound connectivity using a NAT Gateway.
- Deploy a Bastion Host for secure SSH access.
- Launch two private MariaDB EC2 instances.
- Configure Security Groups to restrict database access.
- Install and configure NGINX and MariaDB.
- Validate network connectivity and application access.

---

## 1. Architecture

### AWS VPC Architecture Diagram

```mermaid
flowchart TB
    Internet((Internet))

    subgraph AWS["AWS Cloud - ap-south-1"]
        subgraph VPC["VPC: 10.0.0.0/16"]
            IGW["Internet Gateway"]

            subgraph AZ1["Availability Zone: ap-south-1a"]
                PUB["Public Subnet<br/>10.0.1.0/24"]
                BASTION["Bastion Host<br/>Amazon Linux 2023<br/>NGINX"]
                PRIV1["Private Subnet 1<br/>10.0.2.0/24"]
                DB1["MariaDB Server 1<br/>Private EC2"]
            end

            subgraph AZ2["Availability Zone: ap-south-1b"]
                PRIV2["Private Subnet 2<br/>10.0.3.0/24"]
                DB2["MariaDB Server 2<br/>Private EC2"]
            end

            NAT["NAT Gateway<br/>Elastic IP"]
            PUBRT["Public Route Table"]
            PRIVRT["Private Route Table"]
        end
    end

    Internet <--> IGW
    IGW <--> PUB
    PUBRT --> PUB
    PUB --> BASTION

    PUB --> NAT
    NAT --> PRIVRT
    PRIVRT --> PRIV1
    PRIVRT --> PRIV2

    BASTION -. "SSH / Port 22" .-> DB1
    BASTION -. "SSH / Port 22" .-> DB2

    BASTION -. "MariaDB / Port 3306" .-> DB1
    BASTION -. "MariaDB / Port 3306" .-> DB2

    NAT -. "Outbound Internet" .-> DB1
    NAT -. "Outbound Internet" .-> DB2

    style VPC fill:#fff4e6,stroke:#ff9900,stroke-width:2px
    style BASTION fill:#e6f3ff,stroke:#1473e6
    style DB1 fill:#e6f3ff,stroke:#1473e6
    style DB2 fill:#e6f3ff,stroke:#1473e6
    style NAT fill:#fff0d9,stroke:#ff9900
```

### Architecture Components

| Component          | Configuration            |
| ------------------ | ------------------------ |
| AWS Region         | ap-south-1               |
| Availability Zones | ap-south-1a, ap-south-1b |
| VPC                | 10.0.0.0/16              |
| Public Subnet      | 10.0.1.0/24              |
| Private Subnet 1   | 10.0.2.0/24              |
| Private Subnet 2   | 10.0.3.0/24              |
| Internet Gateway   | IGW                      |
| NAT Gateway        | NAT-Gateway              |
| Elastic IP         | Allocated EIP            |
| Bastion Host       | t3.micro                 |
| Operating System   | Amazon Linux 2023        |
| Web Server         | NGINX                    |
| Database           | MariaDB                  |
| Security Groups    | Bastion-SG, MariaDB-SG   |

---

## 2. Create VPC

**Navigation:**

AWS Console → VPC → Your VPCs → Create VPC

**Configuration:**

| Parameter | Value       |
| --------- | ----------- |
| Name      | Vpc         |
| IPv4 CIDR | 10.0.0.0/16 |
| Tenancy   | Default     |

Create the VPC.

---

## 3. Create Public Subnet

**Navigation:**

VPC → Subnets → Create Subnet

| Parameter         | Value         |
| ----------------- | ------------- |
| Name              | Public-Subnet |
| Availability Zone | ap-south-1a   |
| IPv4 CIDR         | 10.0.1.0/24   |

## 4. Create Private Subnet 1

| Parameter         | Value            |
| ----------------- | ---------------- |
| Name              | Private-Subnet-1 |
| Availability Zone | ap-south-1a      |
| IPv4 CIDR         | 10.0.2.0/24      |

## 5. Create Private Subnet 2

| Parameter         | Value            |
| ----------------- | ---------------- |
| Name              | Private-Subnet-2 |
| Availability Zone | ap-south-1b      |
| IPv4 CIDR         | 10.0.3.0/24      |

---

## 6. Enable Auto-Assign Public IP

Navigate to:

VPC → Subnets → Public-Subnet → Edit Subnet Settings

Enable:

- Auto-assign public IPv4 address.

This allows EC2 instances launched in the public subnet to receive public IPv4 addresses automatically.

Private subnets must not have automatic public IPv4 assignment enabled.

---

## 7. Create Internet Gateway

**Navigation:**

VPC → Internet Gateways → Create Internet Gateway

| Parameter | Value       |
| --------- | ----------- |
| Name      | Internet-GW |

Create the Internet Gateway.

### Attach Internet Gateway to VPC

1. Select Internet-GW.
2. Choose Actions.
3. Select Attach to VPC.
4. Select Vpc.
5. Attach the Internet Gateway.

---

## 8. Create Public Route Table

**Navigation:**

VPC → Route Tables → Create Route Table

| Parameter | Value     |
| --------- | --------- |
| Name      | Public-RT |
| VPC       | Vpc       |

### Configure Internet Route

Navigate to:

Public-RT → Routes → Edit Routes

Add the following route:

| Destination | Target           |
| ----------- | ---------------- |
| 10.0.0.0/16 | Local            |
| 0.0.0.0/0   | Internet Gateway |

### Associate Public Subnet

Navigate to:

Public-RT → Subnet Associations → Edit

Select:

- Public-Subnet

---

## 9. Allocate Elastic IP

**Navigation:**

VPC → Elastic IPs → Allocate Elastic IP Address

Allocate a new Elastic IP.

The Elastic IP will be associated with the NAT Gateway to provide a stable public IPv4 address for outbound internet connectivity.

---

## 10. Create NAT Gateway

**Navigation:**

VPC → NAT Gateways → Create NAT Gateway

| Parameter         | Value         |
| ----------------- | ------------- |
| Name              | NAT-Gateway   |
| Subnet            | Public-Subnet |
| Connectivity Type | Public        |
| Elastic IP        | Allocated EIP |

Create the NAT Gateway and wait until its state becomes Available.

---

## 11. Create Private Route Table

**Navigation:**

VPC → Route Tables → Create Route Table

| Parameter | Value      |
| --------- | ---------- |
| Name      | Private-RT |
| VPC       | Vpc        |

### Configure NAT Route

Navigate to:

Private-RT → Routes → Edit Routes

| Destination | Target      |
| ----------- | ----------- |
| 10.0.0.0/16 | Local       |
| 0.0.0.0/0   | NAT Gateway |

### Associate Private Subnets

Associate the following subnets:

- Private-Subnet-1
- Private-Subnet-2

This configuration allows private instances to access the internet through the NAT Gateway without requiring public IP addresses.

---

## 12. Create Security Groups

### A. Bastion-SG

**Name:** Bastion-SG

**Inbound Rules**

| Type | Protocol | Port | Source    |
| ---- | -------- | ---- | --------- |
| SSH  | TCP      | 22   | My IP     |
| HTTP | TCP      | 80   | 0.0.0.0/0 |

**Outbound Rules**

| Type        | Protocol | Port | Destination |
| ----------- | -------- | ---- | ----------- |
| All Traffic | All      | All  | 0.0.0.0/0   |

### B. MariaDB-SG

**Name:** MariaDB-SG

**Inbound Rules**

| Type         | Protocol | Port | Source     |
| ------------ | -------- | ---- | ---------- |
| SSH          | TCP      | 22   | Bastion-SG |
| MYSQL/Aurora | TCP      | 3306 | Bastion-SG |

**Outbound Rules**

| Type        | Protocol | Port | Destination |
| ----------- | -------- | ---- | ----------- |
| All Traffic | All      | All  | 0.0.0.0/0   |

**Security Implementation:**

- SSH access to the Bastion Host is restricted to the administrator's IP.
- Private servers accept SSH connections only from Bastion-SG.
- MariaDB access is restricted to Bastion-SG.
- Private EC2 instances do not require public IP addresses.

---

## 13. Launch Bastion Host

**Navigation:**

AWS Console → EC2 → Instances → Launch Instance

| Parameter             | Value             |
| --------------------- | ----------------- |
| Name                  | Bastion-Host      |
| AMI                   | Amazon Linux 2023 |
| Instance Type         | t3.micro          |
| Key Pair              | vpc-key           |
| VPC                   | Vpc               |
| Subnet                | Public-Subnet     |
| Auto-Assign Public IP | Enable            |
| Security Group        | Bastion-SG        |

Launch the instance.

---

## 14. Install and Configure NGINX

Connect to the Bastion Host from your local terminal:

```bash
ssh -i vpc-key.pem ec2-user@<Public-IP>
```

Update the system:

```bash
sudo dnf update -y
```

Install NGINX:

```bash
sudo dnf install nginx -y
```

Start NGINX:

```bash
sudo systemctl start nginx
```

Enable NGINX at system startup:

```bash
sudo systemctl enable nginx
```

Verify NGINX:

```bash
sudo systemctl status nginx
```

### Verify NGINX in Browser

Open:

```text
http://<Bastion-Public-IP>
```

The NGINX welcome page should be displayed.

---

## 15. Launch Private MariaDB Server 1

**Navigation:**

EC2 → Instances → Launch Instance

| Parameter      | Value             |
| -------------- | ----------------- |
| Name           | MariaDB-1         |
| AMI            | Amazon Linux 2023 |
| Instance Type  | t3.micro          |
| VPC            | Vpc               |
| Subnet         | Private-Subnet-1  |
| Public IP      | Disabled          |
| Security Group | MariaDB-SG        |

Launch the instance.

---

## 16. Launch Private MariaDB Server 2

| Parameter      | Value             |
| -------------- | ----------------- |
| Name           | MariaDB-2         |
| AMI            | Amazon Linux 2023 |
| Instance Type  | t3.micro          |
| VPC            | Vpc               |
| Subnet         | Private-Subnet-2  |
| Public IP      | Disabled          |
| Security Group | MariaDB-SG        |

Launch the instance.

---

## 17. Connect to Private Servers Through Bastion Host

The Bastion Host acts as an intermediate server for securely accessing EC2 instances in private subnets.

### Copy SSH Key to Bastion Host

From your local terminal:

```bash
scp -i vpc-key.pem vpc-key.pem ec2-user@<Bastion-Public-IP>:/home/ec2-user/
```

Connect to Bastion Host:

```bash
ssh -i vpc-key.pem ec2-user@<Bastion-Public-IP>
```

Set correct key permissions:

```bash
chmod 400 vpc-key.pem
```

### Connect to MariaDB Server 1

```bash
ssh -i vpc-key.pem ec2-user@<Private-IP-MariaDB-1>
```

### Connect to MariaDB Server 2

```bash
ssh -i vpc-key.pem ec2-user@<Private-IP-MariaDB-2>
```

**Security Note:** Copying a private SSH key to a Bastion Host is suitable only as a controlled lab demonstration. For production, prefer AWS Systems Manager Session Manager or SSH agent forwarding to avoid storing private keys on the Bastion Host.

---

## 18. Install MariaDB on Both Private Servers

Execute the following commands on MariaDB-1 and MariaDB-2.

Update packages:

```bash
sudo dnf update -y
```

Install MariaDB Server:

```bash
sudo dnf install mariadb105-server -y
```

Start MariaDB:

```bash
sudo systemctl start mariadb
```

Enable MariaDB at startup:

```bash
sudo systemctl enable mariadb
```

Check service status:

```bash
sudo systemctl status mariadb
```

---

## 19. Configure MariaDB Database

Login to MariaDB:

```bash
sudo mariadb
```

### Create Database

```sql
CREATE DATABASE projectdb;
```

### Create Database User

```sql
CREATE USER 'admin'@'%' IDENTIFIED BY '<Strong-Password>';
```

### Grant Privileges

```sql
GRANT ALL PRIVILEGES ON projectdb.* TO 'admin'@'%';
```

Apply privileges:

```sql
FLUSH PRIVILEGES;
```

Exit MariaDB:

```sql
EXIT;
```

Repeat the configuration on both MariaDB servers.

**Note:** The `%` host pattern allows the database account to match connections from any host. Network access is still restricted by MariaDB-SG. For production, use a more restrictive database account host pattern and a securely managed password.

---

## 20. Validation and Testing

### A. Verify Bastion Host NGINX

Open the browser:

```text
http://<Bastion-Public-IP>
```

Expected Result:

- NGINX welcome page should load.
- HTTP access should be available through the Bastion Host.

### B. Verify Private Server Internet Connectivity

Connect to each private MariaDB instance through the Bastion Host.

Execute:

```bash
curl -I https://google.com
```

Expected Result:

An HTTP response confirming outbound internet connectivity through the NAT Gateway.

### C. Verify MariaDB Service

On MariaDB-1:

```bash
sudo systemctl status mariadb
```

On MariaDB-2:

```bash
sudo systemctl status mariadb
```

Expected Result:

MariaDB service should be active (running).

### D. Verify Database Creation

Login:

```bash
sudo mariadb
```

Execute:

```sql
SHOW DATABASES;
```

Expected Result:

```text
information_schema
mysql
performance_schema
projectdb
```

### E. Verify Private EC2 Public IP

Navigate to:

AWS Console → EC2 → Instances

Check both private instances.

| Instance  | Public IPv4 Address |
| --------- | ------------------- |
| MariaDB-1 | None                |
| MariaDB-2 | None                |

Both private instances should have no public IPv4 address.

---

## 21. Network Security and Best Practices

| Security Component    | Implementation                           |
| --------------------- | ---------------------------------------- |
| VPC Isolation         | Custom VPC with CIDR 10.0.0.0/16         |
| Public Access         | Only Bastion Host                        |
| Private Instances     | No public IPv4 addresses                 |
| SSH Access            | Restricted to administrator IP           |
| Private SSH           | Allowed only through Bastion-SG          |
| Database Access       | Restricted to Bastion-SG                 |
| Internet Connectivity | NAT Gateway                              |
| Routing               | Separate public and private route tables |
| Availability          | Private subnets across two AZs           |

### Important Production Considerations

- Use AWS Systems Manager Session Manager for administrative access.
- Enable encryption for EBS volumes.
- Store database credentials in AWS Secrets Manager.
- Avoid unrestricted database user access.
- Enable VPC Flow Logs for network monitoring.
- Use separate NAT Gateways per Availability Zone when higher availability is required.
- Enable automated database backups.

---

## 22. Troubleshooting

| Issue                          | Possible Cause                  | Resolution                         |
| ------------------------------ | ------------------------------- | ---------------------------------- |
| Bastion SSH connection failed  | Incorrect key or Security Group | Verify SSH key and inbound port 22 |
| NGINX not accessible           | HTTP port blocked               | Check Bastion-SG port 80           |
| Private instance SSH failed    | Incorrect Bastion-SG reference  | Verify MariaDB-SG inbound SSH rule |
| Private internet access failed | NAT route missing               | Verify Private-RT default route    |
| NAT Gateway unavailable        | Incorrect subnet or EIP         | Verify NAT Gateway configuration   |
| MariaDB connection failed      | Port 3306 blocked               | Verify MariaDB-SG                  |
| MariaDB service failed         | Installation or service issue   | Check systemctl status and logs    |

---

## 23. Project Outcome

Successfully implemented an AWS Secure VPC Architecture with:

- Custom VPC and subnet configuration.
- Public and private network segmentation.
- Internet Gateway and NAT Gateway integration.
- Public Bastion Host deployment.
- Secure SSH connectivity to private EC2 instances.
- NGINX web server installation.
- Two private MariaDB server deployments.
- Database creation and configuration.
- Network connectivity and security validation.

### Technologies Used

`AWS VPC` `EC2` `Internet Gateway` `NAT Gateway` `Elastic IP` `Route Tables` `Security Groups` `Amazon Linux 2023` `NGINX` `MariaDB` `SSH`

---

## 24. Official AWS Documentation

- [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)

---

\<p align="center">
&#x20; \<b>AWS Cloud Networking | Secure Infrastructure | Hands-on Implementation\</b>
\</p>

\<p align="center">
&#x20; Designed and implemented as an AWS hands-on networking project.
\</p>
