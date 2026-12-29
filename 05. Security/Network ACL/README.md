# AWS Network ACL (Network Access Control List)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Network%20ACL-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

## Overview

A Network Access Control List (NACL) is a network security layer associated with an AWS subnet inside a VPC.

It controls inbound and outbound traffic using allow and deny rules.

NACLs are **stateless**, meaning inbound and outbound traffic are evaluated independently.

## 1. NACL Architecture

```mermaid
flowchart TD
    A[Internet] --> B[Internet Gateway]
    B --> C[VPC]
    C --> D[Network ACL]
    D --> E[Subnet]
    E --> F[EC2 Instance]

    style D fill:#FF9900,color:#fff
```

## 2. Key NACL Components

| Component      | Description                                   |
| -------------- | --------------------------------------------- |
| Inbound Rules  | Control incoming network traffic.             |
| Outbound Rules | Control outgoing network traffic.             |
| Rule Number    | Determines evaluation order.                  |
| Protocol       | Defines network protocol.                     |
| Port Range     | Specifies allowed or denied ports.            |
| Source         | Defines source CIDR for inbound rules.        |
| Destination    | Defines destination CIDR for outbound rules.  |
| Default Rule   | Denies traffic not matching an explicit rule. |

## 3. NACL Rule Evaluation

NACL rules are evaluated in ascending numerical order.

The first matching rule determines whether traffic is allowed or denied.

```mermaid
flowchart TD
    A[Incoming Traffic] --> B[Evaluate NACL Rules]
    B --> C{Rule Match?}
    C -->|Yes| D{Allow or Deny?}
    C -->|No| E[Next Rule]
    D -->|Allow| F[Traffic Allowed]
    D -->|Deny| G[Traffic Denied]
    E --> H[Default Deny]

    style F fill:#228B22,color:#fff
    style G fill:#D9534F,color:#fff
```

## 4. Example NACL Rules

| Rule Number | Type  | Protocol | Port | Source    | Action |
| ----------- | ----- | -------- | ---- | --------- | ------ |
| 100         | HTTP  | TCP      | 80   | 0.0.0.0/0 | Allow  |
| 110         | HTTPS | TCP      | 443  | 0.0.0.0/0 | Allow  |
| 120         | SSH   | TCP      | 22   | Admin IP  | Allow  |

**Note:** Outbound rules must also be configured independently. The final `*` rule is the default deny rule.

## 5. NACL Hands-on Implementation

1. Open VPC Console.
2. Select Network ACLs.
3. Click Create network ACL.
4. Select the required VPC.
5. Enter a name tag.
6. Select the created NACL.
7. Configure inbound rules.
8. Configure outbound rules.
9. Associate the NACL with the required subnet.
10. Verify connectivity.

## 6. NACL Best Practices

- Configure inbound and outbound rules separately.
- Use appropriate CIDR ranges.
- Follow rule numbering carefully.
- Restrict unnecessary ports.
- Allow required ephemeral ports for return traffic.
- Regularly review network access rules.

## 7. NACL Troubleshooting

| Issue                    | Resolution                                     |
| ------------------------ | ---------------------------------------------- |
| Traffic Blocked          | Check inbound and outbound rules.              |
| SSH Not Working          | Verify port 22 rules.                          |
| Response Traffic Blocked | Check ephemeral port rules.                    |
| Unexpected Deny          | Review rule numbering and matching conditions. |

## 8. Official Documentation

[AWS VPC Network ACL Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)

<p align="center">
  <b>Control Network Traffic • Protect Subnets • Secure VPC</b>
</p>
