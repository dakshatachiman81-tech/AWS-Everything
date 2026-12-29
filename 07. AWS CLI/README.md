# AWS CLI (Command Line Interface)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-CLI-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Automation-DevOps-blue?style=for-the-badge" />
</p>

> AWS CLI is an open-source tool that allows users to interact with and manage AWS services through command-line commands.

## 1. What is AWS CLI?

**AWS CLI (Amazon Web Services Command Line Interface)** is a unified command-line tool used to manage AWS resources and services directly from a terminal.

It allows DevOps engineers and cloud administrators to automate AWS operations, manage infrastructure, monitor resources, and execute AWS service commands without using the AWS Management Console.

## 2. AWS CLI Architecture

```mermaid
flowchart TD
    A[DevOps Engineer] --> B[Terminal / Command Prompt]
    B --> C[AWS CLI]
    C --> D[AWS Credentials]
    D --> E[AWS API]
    E --> F[Amazon EC2]
    E --> G[Amazon S3]
    E --> H[Amazon RDS]
    E --> I[IAM]
    E --> J[Amazon VPC]
```

## 3. Key Features

| Feature               | Description                                     |
| --------------------- | ----------------------------------------------- |
| Resource Management   | Create, update and delete AWS resources         |
| Automation            | Automate AWS operations using scripts           |
| Multi-Service Support | Manage multiple AWS services                    |
| Scripting             | Integrate commands with Bash and PowerShell     |
| Output Formatting     | Supports JSON, YAML, text and table             |
| Profiles              | Manage multiple AWS accounts and configurations |
| Region Management     | Execute commands in different AWS Regions       |
| CI/CD Integration     | Integrate AWS operations into pipelines         |

## 4. AWS CLI Installation

### Windows

1. Download AWS CLI from the official AWS website.
2. Run the MSI installer.
3. Complete the installation.
4. Open Command Prompt or PowerShell.

Verify installation:

```bash
aws --version
```

### Linux

Install AWS CLI version 2 using the official AWS installation instructions.

Verify installation:

```bash
aws --version
```

## 5. AWS CLI Configuration

Configure AWS credentials and default settings.

```bash
aws configure
```

Enter the following details:

| Configuration         | Description               |
| --------------------- | ------------------------- |
| AWS Access Key ID     | IAM access key            |
| AWS Secret Access Key | IAM secret key            |
| Default Region        | Example: ap-south-1       |
| Default Output Format | json, yaml, text or table |

Verify AWS identity:

```bash
aws sts get-caller-identity
```

## 6. AWS CLI Command Structure

General command syntax:

```bash
aws <service> <operation> [options]
```

Example:

```bash
aws ec2 describe-instances
```

| Component          | Description           |
| ------------------ | --------------------- |
| aws                | AWS CLI executable    |
| ec2                | AWS service           |
| describe-instances | Operation             |
| options            | Additional parameters |

## 7. Important AWS CLI Commands

### IAM Commands

```bash
# List IAM users
aws iam list-users

# List IAM roles
aws iam list-roles

# List IAM policies
aws iam list-policies --scope Local
```

### EC2 Commands

```bash
# List EC2 instances
aws ec2 describe-instances

# Start EC2 instance
aws ec2 start-instances --instance-ids i-xxxxxxxx

# Stop EC2 instance
aws ec2 stop-instances --instance-ids i-xxxxxxxx

# Terminate EC2 instance
aws ec2 terminate-instances --instance-ids i-xxxxxxxx

# List security groups
aws ec2 describe-security-groups
```

### S3 Commands

```bash
# List S3 buckets
aws s3 ls

# Create S3 bucket
aws s3 mb s3://my-demo-bucket

# Upload file
aws s3 cp file.txt s3://my-demo-bucket/

# Download file
aws s3 cp s3://my-demo-bucket/file.txt .

# Sync directory
aws s3 sync ./data s3://my-demo-bucket/
```

### VPC Commands

```bash
# List VPCs
aws ec2 describe-vpcs

# List subnets
aws ec2 describe-subnets

# List route tables
aws ec2 describe-route-tables

# List network ACLs
aws ec2 describe-network-acls
```

### RDS Commands

```bash
# List RDS instances
aws rds describe-db-instances

# List database snapshots
aws rds describe-db-snapshots

# List RDS events
aws rds describe-events
```

### DynamoDB Commands

```bash
# List DynamoDB tables
aws dynamodb list-tables

# Describe DynamoDB table
aws dynamodb describe-table --table-name my-table

# List table backups
aws dynamodb list-backups
```

### CloudWatch Commands

```bash
# List CloudWatch alarms
aws cloudwatch describe-alarms

# List available metrics
aws cloudwatch list-metrics

# Get EC2 CPU utilization metrics
aws cloudwatch get-metric-statistics \
--namespace AWS/EC2 \
--metric-name CPUUtilization \
--dimensions Name=InstanceId,Value=i-xxxxxxxx \
--start-time 2026-12-28T00:00:00Z \
--end-time 2026-12-29T00:00:00Z \
--period 3600 \
--statistics Average
```

## 8. AWS CLI Profiles

AWS CLI profiles allow users to configure multiple AWS accounts or environments.

Create a profile:

```bash
aws configure --profile dev
```

Configure another profile:

```bash
aws configure --profile prod
```

Execute commands using a specific profile:

```bash
aws ec2 describe-instances --profile dev
```

List configured profiles:

```bash
aws configure list-profiles
```

## 9. AWS CLI Output Formats

AWS CLI supports different output formats.

| Format | Description            |
| ------ | ---------------------- |
| JSON   | Structured JSON output |
| YAML   | YAML-formatted output  |
| Text   | Tab-delimited output   |
| Table  | Human-readable table   |

Example:

```bash
aws ec2 describe-instances --output json

aws ec2 describe-instances --output table

aws ec2 describe-instances --output text
```

## 10. AWS CLI with DevOps Automation

AWS CLI can be integrated with shell scripts and CI/CD pipelines to automate infrastructure operations.

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[AWS CLI]
    D --> E[AWS Authentication]
    E --> F[AWS Services]
    F --> G[Deployment / Automation]
```

**Common DevOps use cases:**

- Starting and stopping EC2 instances.
- Managing S3 bucket operations.
- Creating and managing infrastructure.
- Checking AWS resource status.
- Automating database backups.
- Retrieving CloudWatch metrics.
- Deploying applications through CI/CD pipelines.

## 11. AWS CLI Security Best Practices

- Prefer IAM roles and temporary credentials over long-term access keys.
- Use least-privilege IAM policies.
- Never commit AWS credentials to GitHub.
- Avoid hardcoding credentials in scripts.
- Use AWS IAM Identity Center for supported workforce access.
- Use separate profiles for different environments.
- Rotate access keys when long-term credentials are necessary.
- Secure AWS configuration and credential files.
- Enable CloudTrail for API activity auditing.

## 12. Common AWS CLI Troubleshooting

| Error                        | Possible Cause                                | Solution                                     |
| ---------------------------- | --------------------------------------------- | -------------------------------------------- |
| Unable to locate credentials | Credentials not configured                    | Run `aws configure` or configure an IAM role |
| AccessDenied                 | Insufficient IAM permissions                  | Check IAM policies                           |
| InvalidClientTokenId         | Invalid credentials                           | Verify credential configuration              |
| SignatureDoesNotMatch        | Incorrect secret key or signing configuration | Verify credentials and system configuration  |
| ResourceNotFoundException    | Resource does not exist                       | Verify resource name and Region              |
| IncorrectRegion              | Wrong AWS Region                              | Specify `--region`                           |
| CommandNotFound              | AWS CLI not installed or PATH issue           | Verify installation                          |

## 13. AWS CLI vs AWS Management Console

| Feature             | AWS CLI               | AWS Console           |
| ------------------- | --------------------- | --------------------- |
| Interface           | Command line          | Graphical interface   |
| Automation          | Excellent             | Limited               |
| Scripting           | Supported             | Not directly          |
| Resource Management | Command-based         | Visual                |
| CI/CD Integration   | Excellent             | Limited               |
| Best For            | DevOps and automation | Manual administration |

## 14. Official AWS Documentation

- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
- [AWS CLI Installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [AWS CLI Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)
- [AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/index.html)
- [AWS CLI Profiles](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html)

---

<p align="center">
  <b>☁️ AWS CLI – Automate and Manage AWS Infrastructure Through the Command Line</b>
</p>
