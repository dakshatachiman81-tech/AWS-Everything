# Amazon Elastic Kubernetes Service (EKS)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Amazon%20EKS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
</p>

## 1. Overview

**Amazon Elastic Kubernetes Service (Amazon EKS)** is a fully managed Kubernetes service provided by AWS.

It allows users to deploy, manage, and scale containerized applications using Kubernetes without managing the Kubernetes control plane infrastructure themselves.

EKS provides a managed Kubernetes control plane and supports different compute options for running application workloads.

### Key Features

- Managed Kubernetes control plane.
- Supports Kubernetes workloads.
- Integrates with AWS networking and security services.
- Supports EC2 and AWS Fargate compute options.
- Automatic application scaling through Kubernetes components.
- Integration with Amazon ECR.
- Supports load balancing through AWS Load Balancer Controller.
- Monitoring and logging integrations.

## 2. Why Amazon EKS?

Amazon EKS helps organizations run Kubernetes workloads on AWS.

| Benefit               | Description                                                           |
| --------------------- | --------------------------------------------------------------------- |
| Managed Control Plane | AWS manages Kubernetes control plane availability and infrastructure. |
| Scalability           | Supports scaling of Kubernetes workloads and worker capacity.         |
| High Availability     | Managed control plane and multi-AZ worker deployment options.         |
| Security              | Integrates with IAM, Kubernetes RBAC, and AWS security services.      |
| Flexibility           | Supports multiple compute options.                                    |
| Integration           | Works with ECR, VPC, CloudWatch, and other AWS services.              |

## 3. Kubernetes Architecture in EKS

Amazon EKS uses Kubernetes architecture consisting of a control plane and worker nodes.

```mermaid
flowchart TB
    U["Users / Developers"] --> API["Kubernetes API Server"]

    subgraph EKS["Amazon EKS Cluster"]
        subgraph CP["Managed Control Plane"]
            API
            S["Scheduler"]
            CM["Controller Manager"]
            ETCD["Cluster State Store"]
        end

        subgraph WORKERS["Worker Nodes"]
            N1["Worker Node 1"]
            N2["Worker Node 2"]

            N1 --> P1["Application Pods"]
            N2 --> P2["Application Pods"]
        end

        API --> S
        API --> CM
        API --> ETCD
        S --> N1
        S --> N2
    end

    style EKS fill:#FFF3E0,stroke:#FF9900
    style CP fill:#FFF3E0,stroke:#FF9900
    style WORKERS fill:#E8F0FE,stroke:#4285F4
```

### Main Architecture Components

| Component           | Description                                               |
| ------------------- | --------------------------------------------------------- |
| Control Plane       | Manages Kubernetes cluster operations.                    |
| API Server          | Entry point for Kubernetes API requests.                  |
| Scheduler           | Assigns pending Pods to suitable worker nodes.            |
| Controller Manager  | Runs controllers that maintain the desired cluster state. |
| Cluster State Store | Stores Kubernetes cluster state and configuration.        |
| Worker Node         | Compute environment where application Pods run.           |
| Pod                 | Smallest deployable unit in Kubernetes.                   |
| Container           | Application runtime inside a Pod.                         |

**Important:** In EKS, AWS manages the Kubernetes control plane. Customers remain responsible for their workloads, cluster configuration, access management, and selected infrastructure components.

## 4. Important EKS and Kubernetes Concepts

### 4.1 EKS Cluster

An EKS Cluster is a Kubernetes environment managed by Amazon EKS.

It consists of:

- Managed Kubernetes control plane.
- Worker nodes or other supported compute capacity.
- Kubernetes networking.
- Cluster access configuration.
- Kubernetes workloads.

### 4.2 Control Plane

The Kubernetes Control Plane manages the overall cluster state.

It includes important components such as:

- API Server.
- Scheduler.
- Controller Manager.
- Cluster State Store.

AWS manages the control plane infrastructure for EKS.

### 4.3 Worker Nodes

Worker Nodes provide compute capacity for running Kubernetes application workloads.

They execute application Pods and communicate with the Kubernetes control plane.

EKS supports managed node groups, self-managed nodes, and Fargate-based workloads.

### 4.4 Pods

A Pod is the smallest deployable unit in Kubernetes.

It can contain one or more containers that share networking and can share configured volumes.

**Example:** A Pod can run a web application container.

### 4.5 Deployments

A Deployment manages the desired number of application Pod replicas.

It supports:

- Rolling updates.
- Replica management.
- Application version updates.
- Rollback to previous revisions.

### 4.6 Services

A Kubernetes Service provides a stable network endpoint for accessing a group of Pods.

| Service Type | Description                                                                                        |
| ------------ | -------------------------------------------------------------------------------------------------- |
| ClusterIP    | Exposes the application internally within the cluster.                                             |
| NodePort     | Exposes the application through a port on worker nodes.                                            |
| LoadBalancer | Provisions or integrates with an external load balancer through the appropriate cloud integration. |
| ExternalName | Maps a service to an external DNS name.                                                            |

## 5. EKS Compute Options

Amazon EKS supports multiple ways to run Kubernetes workloads.

### 5.1 Managed Node Groups

Managed Node Groups allow AWS to manage the provisioning and lifecycle operations of EC2 worker nodes.

AWS handles tasks such as node group creation and managed updates, while users configure node capacity and workload requirements.

**Benefits:**

- Managed EC2 worker node lifecycle.
- Integration with Auto Scaling Groups.
- Supports multiple Availability Zones.
- Simplified node group management.

```mermaid
flowchart TD
    EKS["Amazon EKS Cluster"] --> MNG["Managed Node Group"]

    MNG --> EC2A["EC2 Worker Node 1"]
    MNG --> EC2B["EC2 Worker Node 2"]

    EC2A --> P1["Application Pods"]
    EC2B --> P2["Application Pods"]

    style EKS fill:#FF9900,color:#fff
    style MNG fill:#FFF3E0,stroke:#FF9900
```

### 5.2 Self-Managed Nodes

Self-Managed Nodes are EC2 instances that users provision and manage as Kubernetes worker nodes.

Users have more control over the node infrastructure but also take on additional maintenance responsibilities.

### 5.3 AWS Fargate

AWS Fargate allows supported Kubernetes Pods to run without users managing EC2 worker nodes.

It provides serverless compute capacity for supported workloads.

**Benefits:**

- No worker node management.
- Pod-level compute configuration.
- Simplified infrastructure operations.
- AWS-managed underlying compute infrastructure.

```mermaid
flowchart TD
    EKS["Amazon EKS Cluster"] --> F["AWS Fargate"]
    F --> P1["Application Pod 1"]
    F --> P2["Application Pod 2"]

    style EKS fill:#FF9900,color:#fff
    style F fill:#FFF3E0,stroke:#FF9900
```

### EKS Compute Comparison

| Feature                | Managed Node Groups          | Self-Managed Nodes               | Fargate                                     |
| ---------------------- | ---------------------------- | -------------------------------- | ------------------------------------------- |
| Compute                | EC2                          | EC2                              | Serverless                                  |
| Node Management        | AWS-managed lifecycle        | User managed                     | No EC2 worker nodes to manage               |
| Infrastructure Control | Moderate                     | High                             | Limited                                     |
| Scaling                | Node group scaling           | User configured                  | Pod-level compute provisioning              |
| Suitable For           | General Kubernetes workloads | Specialized infrastructure needs | Supported workloads without node management |

## 6. EKS Application Deployment Workflow

The following diagram shows a typical CI/CD workflow for deploying an application to EKS.

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["GitHub Repository"]
    B --> C["CI/CD Pipeline"]
    C --> D["Build Docker Image"]
    D --> E["Push Image to Amazon ECR"]
    E --> F["Deploy to Amazon EKS"]
    F --> G["Kubernetes Deployment"]
    G --> H["Application Pods"]
    H --> I["Application Running"]

    style C fill:#FFF3E0,stroke:#FF9900
    style E fill:#FFF3E0,stroke:#FF9900
    style F fill:#FF9900,color:#fff
    style I fill:#E8F0FE,stroke:#4285F4
```

### Deployment Steps

| Step | Operation                                                                  |
| ---- | -------------------------------------------------------------------------- |
| 01   | Developer pushes application code to GitHub.                               |
| 02   | CI/CD pipeline starts.                                                     |
| 03   | Docker image is built.                                                     |
| 04   | Image is pushed to Amazon ECR.                                             |
| 05   | Kubernetes deployment is updated.                                          |
| 06   | EKS schedules the application Pods.                                        |
| 07   | Application becomes available through the configured networking resources. |

## 7. Kubernetes Workload Scaling in EKS

EKS supports workload scaling through Kubernetes and AWS scaling components.

### 7.1 Horizontal Pod Autoscaler (HPA)

HPA automatically adjusts the number of Pods based on observed metrics.

For example, it can increase Pod replicas when CPU utilization increases.

```mermaid
flowchart TD
    A["Application Pods"] --> B["Metrics Server"]
    B --> C["Horizontal Pod Autoscaler"]
    C --> D{"CPU Utilization"}

    D -->|"Above Target"| E["Increase Pod Replicas"]
    D -->|"Below Target"| F["Decrease Pod Replicas"]

    E --> G["More Application Pods"]
    F --> H["Fewer Application Pods"]

    style C fill:#FF9900,color:#fff
    style B fill:#E8F0FE,stroke:#4285F4
```

### 7.2 Cluster Autoscaler

Cluster Autoscaler adjusts the size of supported node groups when Pods cannot be scheduled due to insufficient resources or when nodes are underutilized and can be removed.

### 7.3 Karpenter

Karpenter is an open-source Kubernetes node provisioning solution that can automatically launch and terminate appropriately sized compute capacity based on Pod scheduling requirements.

### Scaling Components

| Component          | Responsibility                                                               |
| ------------------ | ---------------------------------------------------------------------------- |
| HPA                | Scales the number of application Pods.                                       |
| Cluster Autoscaler | Adjusts node group capacity.                                                 |
| Karpenter          | Provisions and consolidates compute capacity based on workload requirements. |

**Important:** HPA scales Pods, while Cluster Autoscaler and Karpenter manage compute capacity. They solve different scaling requirements.

## 8. EKS Networking Architecture

EKS integrates Kubernetes networking with AWS VPC networking.

The Amazon VPC CNI plugin assigns VPC IP addresses to Pods and supports communication within the VPC.

```mermaid
flowchart TB
    U["Users"] --> ALB["Application Load Balancer"]
    ALB --> S["Kubernetes Service"]

    subgraph VPC["AWS VPC"]
        subgraph EKS["EKS Cluster"]
            S --> P1["Pod 1"]
            S --> P2["Pod 2"]

            P1 --> N1["Worker Node 1"]
            P2 --> N2["Worker Node 2"]
        end
    end

    style ALB fill:#FF9900,color:#fff
    style VPC fill:#FFF3E0,stroke:#FF9900
    style EKS fill:#E8F0FE,stroke:#4285F4
```

### Important Networking Components

| Component                    | Description                                                   |
| ---------------------------- | ------------------------------------------------------------- |
| VPC                          | Provides network isolation for the EKS environment.           |
| Subnets                      | Provide network placement for cluster resources.              |
| VPC CNI                      | Assigns VPC networking to Pods.                               |
| Security Groups              | Control network traffic.                                      |
| Application Load Balancer    | Routes HTTP and HTTPS application traffic.                    |
| Kubernetes Service           | Provides stable access to application Pods.                   |
| AWS Load Balancer Controller | Manages supported AWS load balancer resources for Kubernetes. |

## 9. EKS with Application Load Balancer

AWS Load Balancer Controller integrates Kubernetes workloads with AWS Elastic Load Balancing.

It can provision Application Load Balancers for supported Kubernetes Ingress resources.

```mermaid
flowchart TB
    U["Users"] --> ALB["Application Load Balancer"]
    ALB --> ING["Kubernetes Ingress"]
    ING --> S["Kubernetes Service"]

    S --> P1["Application Pod 1"]
    S --> P2["Application Pod 2"]
    S --> P3["Application Pod 3"]

    style ALB fill:#FF9900,color:#fff
    style ING fill:#FFF3E0,stroke:#FF9900
    style S fill:#E8F0FE,stroke:#4285F4
```

### Benefits

- Routes HTTP and HTTPS traffic.
- Supports host-based routing.
- Supports path-based routing.
- Integrates with Kubernetes Ingress.
- Distributes traffic across application Pods.

## 10. Hands-on Practical: Deploy an Application on EKS

### Objective

Create an Amazon EKS cluster and deploy a containerized application using Kubernetes.

### Prerequisites

- AWS account.
- AWS Management Console access.
- Appropriate IAM permissions.
- Amazon ECR container image.
- VPC and subnet configuration.
- Kubernetes application manifest files.

### Step 1: Create an EKS Cluster

1. Open the AWS Management Console.
2. Search for Amazon EKS.
3. Navigate to **Clusters**.
4. Select **Create cluster**.
5. Enter a cluster name.
6. Select a supported Kubernetes version.
7. Configure the cluster IAM role.
8. Select the VPC and subnets.
9. Review the configuration.
10. Create the cluster.

### Step 2: Configure Compute

1. Open the created EKS cluster.
2. Navigate to the **Compute** tab.
3. Select **Add node group**.
4. Enter the node group name.
5. Configure the node IAM role.
6. Select an EC2 instance type.
7. Configure scaling capacity.
8. Select the required subnets.
9. Create the node group.
10. Wait until the node group becomes Active.

### Step 3: Prepare the Application Image

1. Open Amazon ECR.
2. Create or select a repository.
3. Make sure your application image is available.
4. Note the image URI.
5. Ensure the worker nodes or Fargate execution environment have the required image-pull permissions.

### Step 4: Prepare a Kubernetes Deployment

Create a Kubernetes Deployment manifest referencing your ECR image.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: web-app
          image: YOUR_ECR_IMAGE_URI
          ports:
            - containerPort: 80
```

Replace `YOUR_ECR_IMAGE_URI` with your actual ECR image URI.

### Step 5: Create a Kubernetes Service

Create a Service manifest to expose the application.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-app-service
spec:
  type: ClusterIP
  selector:
    app: web-app
  ports:
    - port: 80
      targetPort: 80
```

### Step 6: Deploy the Application

1. Configure access to the EKS cluster from an authorized Kubernetes client.
2. Apply the Deployment manifest.
3. Apply the Service manifest.
4. Verify the application Pods.
5. Check the deployment status.
6. Review application logs.

**Expected Result:** Two application Pods should be created and managed by the Kubernetes Deployment.

> Note: The practical requires a Kubernetes client and appropriate cluster access. Creating an EKS cluster, worker nodes, and related resources can incur charges.

## 11. Security and Cost Optimization

### Security Best Practices

- Use IAM roles for cluster and workload permissions.
- Configure Kubernetes RBAC.
- Enable EKS control plane logging as required.
- Use private subnets for worker nodes where appropriate.
- Restrict Security Group access.
- Use ECR image scanning.
- Keep Kubernetes versions and add-ons updated.
- Use encryption for sensitive application data.
- Avoid exposing the Kubernetes API endpoint unnecessarily.
- Apply least-privilege access to workloads.

### Cost Optimization

- Select appropriate EC2 instance types.
- Use managed node groups where suitable.
- Configure HPA and node scaling.
- Consider Fargate for supported workloads.
- Use Spot Instances for interruption-tolerant workloads.
- Remove unused node groups and clusters.
- Monitor resource utilization using CloudWatch.
- Review EKS, EC2, and networking charges.

## 12. Troubleshooting Common EKS Issues

| Issue                        | Possible Cause                             | Solution                                                 |
| ---------------------------- | ------------------------------------------ | -------------------------------------------------------- |
| Worker nodes are not joining | IAM or networking configuration issue      | Verify node IAM role and cluster connectivity.           |
| Pods remain Pending          | Insufficient node resources                | Review CPU, memory, and node capacity.                   |
| Pods enter CrashLoopBackOff  | Application startup failure                | Review container logs and configuration.                 |
| ImagePullBackOff             | Image URI or IAM permission issue          | Verify ECR image and image-pull permissions.             |
| Service is not accessible    | Service or networking configuration issue  | Review Service, Ingress, and Security Groups.            |
| Load Balancer is not created | Controller or IAM configuration issue      | Verify AWS Load Balancer Controller and its permissions. |
| HPA is not scaling           | Metrics unavailable or configuration issue | Verify Metrics Server and HPA metrics.                   |
| Nodes become NotReady        | Node health or connectivity issue          | Review node conditions and system logs.                  |

## 13. Best Practices

- Use managed node groups for simplified node management.
- Deploy workloads across multiple Availability Zones.
- Use Kubernetes Deployments for application management.
- Configure resource requests and limits.
- Use HPA for workload scaling.
- Use Cluster Autoscaler or Karpenter for node capacity management.
- Integrate EKS with Amazon ECR.
- Use AWS Load Balancer Controller for supported load balancing requirements.
- Enable CloudWatch monitoring and logging.
- Apply Kubernetes RBAC and IAM least privilege.
- Regularly update Kubernetes versions and add-ons.
- Monitor cluster and application health.

## 14. Official AWS Documentation

| Resource                     | Documentation                                                                                       |
| ---------------------------- | --------------------------------------------------------------------------------------------------- |
| Amazon EKS                   | [Official Documentation](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)         |
| EKS Architecture             | [Documentation](https://docs.aws.amazon.com/eks/latest/userguide/clusters.html)                     |
| Managed Node Groups          | [Documentation](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)          |
| AWS Fargate                  | [Documentation](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)                      |
| EKS Networking               | [Documentation](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html)             |
| EKS Cluster Autoscaling      | [Documentation](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html)                  |
| AWS Load Balancer Controller | [Documentation](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html) |
| EKS Pricing                  | [AWS Pricing](https://aws.amazon.com/eks/pricing/)                                                  |

---

<p align="center">
  <b>Amazon EKS | Managed Kubernetes on AWS</b><br/>
  <sub>Technical Documentation | Kubernetes | Container Orchestration</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built%20for-AWS%20Learning-FF9900?style=flat-square&logo=amazonaws&logoColor=white" />
</p>
