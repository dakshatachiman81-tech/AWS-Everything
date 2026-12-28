# Amazon Elastic Container Service (ECS)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Amazon%20ECS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Service-Container%20Orchestration-232F3E?style=for-the-badge" />
</p>

## 1. Overview

**Amazon Elastic Container Service (Amazon ECS)** is a fully managed container orchestration service provided by AWS.

It helps users deploy, manage, scale, and monitor containerized applications without manually managing the container orchestration infrastructure.

ECS supports two infrastructure options:

- **AWS Fargate:** Serverless compute engine for running containers.
- **Amazon EC2:** Run containers on EC2 instances that you manage.

### Key Features

- Managed container orchestration.
- Supports Docker-compatible container images.
- Automatic application scaling.
- Integration with Application Load Balancers.
- Supports AWS Fargate and EC2 launch types.
- Integration with Amazon ECR.
- Centralized monitoring through CloudWatch.
- IAM-based access control.

## 2. Why Amazon ECS?

Amazon ECS simplifies container deployment and management.

| Benefit              | Description                                       |
| -------------------- | ------------------------------------------------- |
| Container Management | Deploy and manage containerized applications.     |
| Scalability          | Automatically adjust the number of running tasks. |
| Flexibility          | Supports EC2 and Fargate infrastructure.          |
| AWS Integration      | Integrates with ECR, IAM, ALB, and CloudWatch.    |
| High Availability    | Run tasks across multiple Availability Zones.     |
| Automation           | Automate deployment and application management.   |

## 3. ECS Architecture

Amazon ECS consists of clusters, services, task definitions, and tasks.

```mermaid
flowchart TD
    U["Users"] --> ALB["Application Load Balancer"]
    ALB --> S["ECS Service"]

    subgraph ECS["Amazon ECS Cluster"]
        S --> T1["Task 1"]
        S --> T2["Task 2"]
        T1 --> C1["Container"]
        T2 --> C2["Container"]
    end

    ECR["Amazon ECR"] --> T1
    ECR --> T2
    CW["Amazon CloudWatch"] --> ECS

    style ALB fill:#FF9900,color:#fff
    style ECS fill:#FFF3E0,stroke:#FF9900
    style ECR fill:#E8F0FE,stroke:#4285F4
    style CW fill:#E8F0FE,stroke:#4285F4
```

### Architecture Components

| Component                 | Description                                                                 |
| ------------------------- | --------------------------------------------------------------------------- |
| Cluster                   | Logical grouping of ECS services and tasks.                                 |
| Task Definition           | Blueprint that defines how containers should run.                           |
| Task                      | Running instance of a task definition.                                      |
| Container                 | Application environment running inside a task.                              |
| Service                   | Maintains the desired number of running tasks.                              |
| Container Instance        | EC2 instance registered with an ECS cluster when using the EC2 launch type. |
| Amazon ECR                | Container image registry.                                                   |
| Application Load Balancer | Distributes incoming application traffic.                                   |

## 4. Important ECS Concepts

### 4.1 ECS Cluster

An ECS Cluster is a logical grouping of resources used to run containerized applications.

It provides an environment where ECS services and standalone tasks can run.

### 4.2 Task Definition

A Task Definition is a configuration blueprint that defines how an application container should run.

It includes:

- Container image.
- CPU and memory requirements.
- Container ports.
- Environment variables.
- IAM task roles.
- Logging configuration.
- Networking settings.

### 4.3 Task

A Task is a running instance of a Task Definition.

A task can contain one or more containers that are deployed and managed together.

### 4.4 ECS Service

An ECS Service maintains the desired number of tasks in a cluster.

If a task stops unexpectedly, the service can launch a replacement task to maintain the configured desired count.

### 4.5 Container

A container packages an application and its dependencies into an isolated execution environment.

ECS manages the deployment and lifecycle of these containers through tasks.

## 5. ECS Task and Service Relationship

```mermaid
flowchart TD
    A["ECS Cluster"] --> B["ECS Service"]
    A --> C["Standalone Task"]

    B --> D["Task Definition"]
    D --> E["Task 1"]
    D --> F["Task 2"]
    D --> G["Task 3"]

    E --> H["Container"]
    F --> I["Container"]
    G --> J["Container"]

    style A fill:#FF9900,color:#fff
    style B fill:#FFF3E0,stroke:#FF9900
    style D fill:#FFF3E0,stroke:#FF9900
```

**Example:**

An ECS Service is configured with a desired count of 3.

ECS attempts to maintain three running tasks. If one task fails, the service scheduler can start another task to restore the desired count.

## 6. ECS Launch Types

Amazon ECS supports two primary launch types.

### 6.1 EC2 Launch Type

The EC2 launch type runs containers on EC2 instances registered with the ECS cluster.

The user is responsible for managing the underlying EC2 infrastructure.

**Responsibilities:**

- EC2 instance management.
- Instance capacity planning.
- Operating system maintenance.
- ECS container instance management.
- Container deployment.

```mermaid
flowchart TD
    ECS["ECS Cluster"] --> EC2["EC2 Container Instances"]
    EC2 --> T1["Task 1"]
    EC2 --> T2["Task 2"]
    T1 --> C1["Container"]
    T2 --> C2["Container"]

    style ECS fill:#FF9900,color:#fff
    style EC2 fill:#FFF3E0,stroke:#FF9900
```

### 6.2 AWS Fargate

AWS Fargate is a serverless compute engine for containers.

It allows users to run ECS tasks without provisioning or managing EC2 instances.

**Benefits:**

- No server management.
- Automatic infrastructure provisioning.
- Task-level resource configuration.
- Simplified container deployment.
- Pay for allocated compute resources.

```mermaid
flowchart TD
    ECS["ECS Cluster"] --> F["AWS Fargate"]
    F --> T1["Task 1"]
    F --> T2["Task 2"]
    T1 --> C1["Container"]
    T2 --> C2["Container"]

    style ECS fill:#FF9900,color:#fff
    style F fill:#FFF3E0,stroke:#FF9900
```

### EC2 vs Fargate

| Feature             | EC2 Launch Type                            | Fargate                                   |
| ------------------- | ------------------------------------------ | ----------------------------------------- |
| Infrastructure      | EC2 instances                              | Serverless compute                        |
| Server Management   | User managed                               | AWS managed                               |
| Capacity Management | User managed                               | AWS managed                               |
| Resource Allocation | Instance and task level                    | Task level                                |
| Customization       | Greater host-level control                 | Less host-level control                   |
| Suitable For        | Workloads requiring infrastructure control | Workloads requiring simplified operations |

## 7. ECS Application Deployment Workflow

The following diagram shows a typical container deployment workflow using Amazon ECS and ECR.

```mermaid
flowchart TD
    A["Application Source Code"] --> B["Build Docker Image"]
    B --> C["Push Image to Amazon ECR"]
    C --> D["Create ECS Task Definition"]
    D --> E["Create ECS Service"]
    E --> F["Launch ECS Tasks"]
    F --> G["Run Application Containers"]
    G --> H["Application Available"]

    style C fill:#FFF3E0,stroke:#FF9900
    style E fill:#FF9900,color:#fff
    style H fill:#E8F0FE,stroke:#4285F4
```

### Deployment Steps

| Step | Operation                             |
| ---- | ------------------------------------- |
| 01   | Develop the application.              |
| 02   | Build a Docker image.                 |
| 03   | Push the image to Amazon ECR.         |
| 04   | Create an ECS Task Definition.        |
| 05   | Create an ECS Service.                |
| 06   | ECS launches the required tasks.      |
| 07   | Application containers start running. |

## 8. ECS Service Auto Scaling

ECS Service Auto Scaling automatically adjusts the desired number of running tasks based on application demand.

It integrates with Application Auto Scaling and CloudWatch metrics.

### Scaling Workflow

```mermaid
flowchart TD
    A["Application Traffic"] --> B["Amazon CloudWatch"]
    B --> C["Scaling Policy"]
    C --> D{"Workload Level"}

    D -->|"High Demand"| E["Scale Out"]
    D -->|"Low Demand"| F["Scale In"]

    E --> G["Increase ECS Tasks"]
    F --> H["Decrease ECS Tasks"]

    G --> I["Maintain Application Capacity"]
    H --> I

    style B fill:#E8F0FE,stroke:#4285F4
    style E fill:#FF9900,color:#fff
    style F fill:#FFF3E0,stroke:#FF9900
```

### Scaling Metrics

- ECS Service Average CPU Utilization.
- ECS Service Average Memory Utilization.
- Application Load Balancer request count per target.
- Custom CloudWatch metrics.

### Benefits

- Automatically adjusts task count.
- Maintains application performance.
- Handles changing workloads.
- Reduces unnecessary compute usage.

## 9. ECS with Application Load Balancer

An Application Load Balancer distributes incoming traffic across ECS tasks registered in a target group.

```mermaid
flowchart TB
    U["Users"] --> ALB["Application Load Balancer"]
    ALB --> TG["Target Group"]

    subgraph ECS["ECS Cluster"]
        S["ECS Service"]
        S --> T1["Task 1"]
        S --> T2["Task 2"]
        S --> T3["Task 3"]
    end

    TG --> T1
    TG --> T2
    TG --> T3

    style ALB fill:#FF9900,color:#fff
    style ECS fill:#FFF3E0,stroke:#FF9900
    style TG fill:#E8F0FE,stroke:#4285F4
```

### Benefits

- Distributes incoming application requests.
- Supports health checks.
- Integrates with ECS services.
- Supports multiple application tasks.
- Improves application availability.

## 10. Hands-on Practical: Deploy an Application on ECS

### Objective

Deploy a containerized web application using Amazon ECS with AWS Fargate.

### Prerequisites

- AWS account.
- AWS Management Console access.
- Container image available in Amazon ECR.
- Appropriate IAM permissions.
- VPC and subnet configuration.

### Step 1: Create an ECR Repository

1. Open the AWS Management Console.
2. Search for Amazon ECR.
3. Select **Repositories**.
4. Select **Create repository**.
5. Enter a repository name.
6. Configure the repository settings.
7. Create the repository.

### Step 2: Create an ECS Cluster

1. Open Amazon ECS.
2. Navigate to **Clusters**.
3. Select **Create cluster**.
4. Enter a cluster name.
5. Select the appropriate infrastructure option for Fargate workloads.
6. Create the cluster.

### Step 3: Create a Task Definition

1. Navigate to **Task Definitions**.
2. Select **Create new task definition**.
3. Enter a task definition family name.
4. Select AWS Fargate as the launch infrastructure.
5. Configure CPU and memory.
6. Select the container image from ECR.
7. Configure the container port.
8. Configure logging and IAM roles.
9. Create the task definition.

### Step 4: Create an ECS Service

1. Open the ECS Cluster.
2. Select **Create service**.
3. Choose the task definition.
4. Select Fargate as the compute option.
5. Configure desired task count.
6. Select the VPC and subnets.
7. Configure the Security Group.
8. Configure load balancing if required.
9. Create the service.

### Step 5: Verify Deployment

1. Open the ECS Cluster.
2. Navigate to the Services section.
3. Select the created service.
4. Open the Tasks tab.
5. Verify that tasks are in the Running state.
6. Check container logs in CloudWatch.

**Expected Result:** The application container runs successfully as an ECS task.

> Cost Warning: ECS Fargate, load balancers, and related AWS resources may incur charges. Review pricing and remove test resources when finished.

## 11. Security and Cost Optimization

### Security Best Practices

- Use IAM task roles for application permissions.
- Use task execution roles for ECS infrastructure operations.
- Follow least-privilege IAM policies.
- Store container images in private ECR repositories.
- Use Security Groups to restrict network traffic.
- Enable container logging through CloudWatch.
- Scan container images for vulnerabilities.
- Use private subnets for application tasks where appropriate.

### Cost Optimization

- Select appropriate task CPU and memory.
- Configure ECS Service Auto Scaling.
- Use Fargate Spot for interruption-tolerant workloads.
- Monitor container resource utilization.
- Remove unused ECS services and clusters.
- Review AWS Cost Explorer regularly.

## 12. Troubleshooting Common ECS Issues

| Issue                                     | Possible Cause                        | Solution                                                      |
| ----------------------------------------- | ------------------------------------- | ------------------------------------------------------------- |
| ECS task fails to start                   | Invalid task definition               | Review task definition configuration.                         |
| Image cannot be pulled                    | ECR permissions or connectivity issue | Verify IAM permissions and network access.                    |
| Task stops unexpectedly                   | Application crash or resource issue   | Review container logs and exit status.                        |
| ECS service cannot maintain desired count | Task placement or launch failure      | Review service events and available capacity.                 |
| Application is not accessible             | Incorrect port or Security Group      | Verify networking and load balancer configuration.            |
| Task is unhealthy                         | Failed health check                   | Review application health endpoint and target group settings. |
| Container logs are missing                | Incorrect logging configuration       | Verify CloudWatch log configuration and permissions.          |

## 13. Best Practices

- Use Task Definitions to maintain consistent container configurations.
- Use Amazon ECR for private container image management.
- Use Fargate when server management is unnecessary.
- Use EC2 launch type when host-level control is required.
- Integrate ECS services with Application Load Balancers.
- Enable CloudWatch logging and monitoring.
- Configure Service Auto Scaling.
- Use IAM roles instead of embedded credentials.
- Deploy across multiple Availability Zones.
- Regularly update and scan container images.

## 14. Official AWS Documentation

| Resource         | Documentation                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------ |
| Amazon ECS       | [Official Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)     |
| ECS Clusters     | [Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/clusters.html)             |
| Task Definitions | [Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html)     |
| ECS Services     | [Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html)         |
| AWS Fargate      | [Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)          |
| ECS Auto Scaling | [Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html) |
| Amazon ECR       | [Documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)               |
| ECS Pricing      | [AWS Pricing](https://aws.amazon.com/ecs/pricing/)                                                     |

---

<p align="center">
  <b>Amazon ECS | Container Orchestration on AWS</b><br/>
  <sub>Technical Documentation | Containers | Cloud Infrastructure</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built%20for-AWS%20Learning-FF9900?style=flat-square&logo=amazonaws&logoColor=white" />
</p>
